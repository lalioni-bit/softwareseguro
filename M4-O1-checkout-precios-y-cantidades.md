# Módulo IV · Objetivo 1 — Revisión de código: precios y cantidades que manda el cliente

## 1. Datos que la API toma del cliente y en los que no debería confiar

```csharp
public record CartItem(int ProductId, int Quantity, decimal UnitPrice);   // (1) (2) (3)

[HttpPost]
public async Task<IActionResult> Checkout(List<CartItem> items)           // (4)
{
    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

    decimal total = 0;
    foreach (var item in items)
        total += item.Quantity * item.UnitPrice;                          // (1) (2)

    _db.Orders.Add(new Order { UserId = userId, Total = total });         // (5)
    await _db.SaveChangesAsync();
    await _payments.ChargeAsync(userId, total);                           // (5)

    return Ok(new { total });
}
```

| # | Dato | Dónde | Por qué es un problema | Consecuencia |
|---|---|---|---|---|
| 1 | `UnitPrice` | Definición de `CartItem` y línea del `total +=` | El precio es un dato del negocio. La API lo acepta del cliente en lugar de leerlo de su propia base | El comprador decide cuánto paga por cada producto |
| 2 | `Quantity` | Línea del `total +=` | No se valida ningún rango: admite cero, negativos y valores enormes | Una cantidad negativa resta del total; combinada con otros ítems permite bajar el importe o llevarlo a cero o menos |
| 3 | `ProductId` | Nunca se consulta | No se verifica que el producto exista, esté a la venta o tenga stock | Se pueden crear órdenes sobre productos inexistentes o no disponibles |
| 4 | La lista `items` | Parámetro de la acción | No se controla que tenga elementos, ni su tamaño, ni que no repita productos | Órdenes vacías con total cero, o repeticiones que esquivan un tope por ítem |
| 5 | `total` | `Orders.Add` y `ChargeAsync` | Se usa tal como salió de la cuenta, sin comprobar que sea positivo | Se registra una compra por importe cero o negativo; según la pasarela, un cobro negativo puede transformarse en una acreditación |

La única pieza en la que la API hace bien en confiar es `userId`, porque sale de los claims del token y no de la petición.

Fuera de la consigna, un problema de consistencia: la orden se guarda **antes** de cobrar. Si `ChargeAsync` falla, queda una orden registrada sin pago. Lo correcto es crearla en estado "pendiente" y confirmarla cuando la pasarela responde.

---

## 2. Body JSON de ejemplo para cada falla

| Falla | Body enviado a `POST /api/checkout` | Qué consigue |
|---|---|---|
| Precio manipulado (1) | `[{ "productId": 7, "quantity": 1, "unitPrice": 1 }]` | Compra un producto de $100.000 pagando $1 |
| Cantidad negativa (2) | `[{ "productId": 7, "quantity": 2, "unitPrice": 50000 }, { "productId": 9, "quantity": -1, "unitPrice": 99000 }]` | La línea con cantidad negativa resta del total: la compra sale mucho menos, o incluso cero |
| Producto inexistente (3) | `[{ "productId": 999999, "quantity": 1, "unitPrice": 0 }]` | Crea una orden sobre un producto que no existe |
| Carrito vacío / total cero (4-5) | `[]` o `[{ "productId": 7, "quantity": 0, "unitPrice": 0 }]` | Registra una compra por total $0 |

Son manipulaciones de lógica de negocio: el cliente simplemente envía en el JSON valores distintos de los que mostraba la pantalla.

---

## 3. ¿Por qué el `min={1}` del input en React no protege a la API?

Porque `min={1}` es una restricción del formulario que se ejecuta en el navegador del usuario, y la API recibe peticiones HTTP de cualquier origen: quien la llama directamente, sin pasar por la pantalla de React, puede enviar el valor que quiera. Las validaciones del frontend mejoran la experiencia de uso; las que protegen el negocio tienen que estar en el servidor.

---

## 4. Endpoint corregido

```csharp
// El cliente ya no envía el precio.
public record CartItem(int ProductId, int Quantity);

[Authorize]
[ApiController]
[Route("api/checkout")]
public class CheckoutController : ControllerBase
{
    private const int MinQuantity = 1;
    private const int MaxQuantity = 99;
    private const int MaxItems = 100;

    private readonly AppDbContext _db;
    private readonly IPaymentGateway _payments;

    public CheckoutController(AppDbContext db, IPaymentGateway payments)
    {
        _db = db;
        _payments = payments;
    }

    [HttpPost]
    public async Task<IActionResult> Checkout(List<CartItem> items)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

        // 1. El carrito tiene que tener contenido y un tamaño razonable.
        if (items is null || items.Count == 0 || items.Count > MaxItems)
            return BadRequest("El carrito es inválido.");

        // 2. Cantidad de cada línea entre 1 y 99.
        if (items.Any(i => i.Quantity < MinQuantity || i.Quantity > MaxQuantity))
            return BadRequest("La cantidad debe estar entre 1 y 99.");

        // 3. Si un producto viene repetido, se suman sus cantidades
        //    y el tope se aplica al total por producto.
        var quantities = items
            .GroupBy(i => i.ProductId)
            .ToDictionary(g => g.Key, g => g.Sum(i => i.Quantity));

        if (quantities.Values.Any(q => q > MaxQuantity))
            return BadRequest("La cantidad debe estar entre 1 y 99.");

        // 4. El precio se busca en la base de datos.
        var ids = quantities.Keys.ToList();
        var prices = await _db.Products
            .Where(p => ids.Contains(p.Id))
            .ToDictionaryAsync(p => p.Id, p => p.Price);

        // 5. Todos los productos tienen que existir.
        if (prices.Count != ids.Count)
            return BadRequest("Alguno de los productos no existe.");

        // 6. El total se calcula solo con datos del servidor.
        decimal total = 0;
        foreach (var (productId, quantity) in quantities)
            total += quantity * prices[productId];

        // 7. Un total de cero o menos se rechaza.
        if (total <= 0)
            return BadRequest("El total de la compra es inválido.");

        _db.Orders.Add(new Order { UserId = userId, Total = total });
        await _db.SaveChangesAsync();
        await _payments.ChargeAsync(userId, total);

        return Ok(new { total });
    }
}
```

Se asume que `AppDbContext` expone `Products` con las propiedades `Id` y `Price`.

**Qué cambió**

- `UnitPrice` desapareció del contrato: aunque el cliente lo envíe, el model binding lo ignora. El precio sale siempre de la tabla de productos.
- La cantidad se valida por línea y también por producto acumulado, para que repetir el mismo producto no permita superar el tope.
- Se comprueba que cada `ProductId` exista comparando cuántos se pidieron con cuántos se encontraron.
- El total se calcula íntegramente en el servidor y se rechaza si no es positivo.

La idea general: **el cliente dice qué quiere comprar y cuánto; el servidor decide cuánto cuesta.**
