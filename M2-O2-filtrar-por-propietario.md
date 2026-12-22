# Módulo II · Objetivo 2 — Ejercicio de defensa .NET #1: filtrar por propietario (Ownership Check)

## 1. Las tres vulnerabilidades IDOR

Los tres endpoints exigen `[Authorize]`, así que saben *quién* hace la petición. Lo que ninguno comprueba es si ese usuario es el *dueño* del recurso que pide.

| | Endpoint | Qué falta | Qué permite |
|---|---|---|---|
| A | `GET /api/orders?userId=…` | El identificador del usuario llega por la query string y se usa tal cual en el filtro | Listar las órdenes de cualquier usuario con solo cambiar el valor de `userId`, incluidas sus direcciones de envío |
| B | `GET /api/orders/{id}` | `FindAsync(id)` busca solo por Id, sin condición de propiedad | Leer el detalle de órdenes ajenas recorriendo los Id, que son enteros consecutivos |
| C | `DELETE /api/orders/{id}` | Igual que B, pero en una operación que modifica datos | Cancelar órdenes de otros usuarios |

**Petición de ejemplo por caso** (el atacante es un usuario autenticado legítimo; manda su propia cookie o token):

- **A:** `GET /api/orders?userId=<id-de-otra-persona>` — cambia el valor de `userId` por el de otro usuario y recibe sus órdenes con sus direcciones de envío.
- **B:** `GET /api/orders/1044`, luego `1045`, `1046`… — como los Id son enteros consecutivos, recorriéndolos lee el detalle de órdenes ajenas.
- **C:** `DELETE /api/orders/1044` — con el Id de una orden que no es suya, la cancela.

---

## 2. Controlador corregido

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(AppDbContext db, ILogger<OrdersController> logger)
    {
        _db = db;
        _logger = logger;
    }

    // El identificador sale SIEMPRE de los claims del token.
    private string CurrentUserId =>
        User.FindFirstValue(ClaimTypes.NameIdentifier)!;

    // (A) GET /api/orders
    // Ya no recibe userId: cada usuario lista únicamente lo suyo.
    [HttpGet]
    public async Task<IEnumerable<OrderDto>> List()
    {
        var userId = CurrentUserId;

        return await _db.Orders
            .Where(o => o.UserId == userId)
            .Select(o => new OrderDto(o.Id, o.Total, o.ShippingAddress))
            .ToListAsync();
    }

    // (B) GET /api/orders/1043
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> Get(int id)
    {
        var userId = CurrentUserId;

        // La condición de propiedad va DENTRO de la consulta.
        var order = await _db.Orders
            .Where(o => o.Id == id && o.UserId == userId)
            .Select(o => new OrderDto(o.Id, o.Total, o.ShippingAddress))
            .SingleOrDefaultAsync();

        if (order is null)
        {
            await LogIfForeignOrderAsync(id, userId, "lectura");
            return NotFound();
        }

        return order;
    }

    // (C) DELETE /api/orders/1043
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Cancel(int id)
    {
        var userId = CurrentUserId;

        var order = await _db.Orders
            .SingleOrDefaultAsync(o => o.Id == id && o.UserId == userId);

        if (order is null)
        {
            await LogIfForeignOrderAsync(id, userId, "cancelación");
            return NotFound();
        }

        _db.Orders.Remove(order);
        await _db.SaveChangesAsync();
        return NoContent();
    }

    // Bonus: log de seguridad.
    // Solo se registra cuando la orden existe pero es de otro usuario.
    private async Task LogIfForeignOrderAsync(int orderId, string userId, string action)
    {
        if (await _db.Orders.AnyAsync(o => o.Id == orderId))
        {
            _logger.LogWarning(
                "Intento de acceso a una orden ajena. Usuario={UserId} Orden={OrderId} Accion={Action}",
                userId, orderId, action);
        }
    }
}

public record OrderDto(int Id, decimal Total, string ShippingAddress);
```

**Por qué la condición va dentro de la consulta y no en un `if` posterior**

- **No se puede olvidar ni saltear.** Si el filtro forma parte del `Where`, la orden ajena directamente no sale de la base. Con un `if` después de `FindAsync`, el registro ajeno ya está cargado en memoria y cualquier cambio futuro en el método (un `return` anticipado, un nuevo camino de código) puede dejarlo expuesto.
- **No se trae información que no corresponde.** Los datos de otro usuario nunca llegan al proceso de la aplicación.
- **La respuesta es idéntica** para "no existe" y "no es tuya", sin necesidad de código adicional.

---

## 3. ¿403 Forbidden o 404 Not Found?

Conviene **404 Not Found**.

Un 403 le confirma a quien pregunta que la orden con ese Id **existe** y pertenece a otro. Recorriendo Id consecutivos y mirando cuáles devuelven 403 y cuáles 404 se obtiene un mapa de qué órdenes existen y cuántas hay, aunque no se pueda leer ninguna. Esa información sirve para dimensionar el negocio y para apuntar mejor otros intentos.

Con 404 en los dos casos, la respuesta no distingue entre "no existe" y "no te pertenece", y la enumeración no aporta nada. Desde el punto de vista del usuario que consulta también es coherente: dentro de *sus* órdenes, esa no existe.

El 403 es apropiado cuando el usuario ya sabe legítimamente que el recurso existe y lo que no tiene es permiso para una operación puntual (por ejemplo, puede ver un documento compartido pero no editarlo).

---

## 4. Bonus: log de seguridad

El método `LogIfForeignOrderAsync` deja registro cuando un usuario pide una orden que existe y no es suya:

- **Qué registra:** identificador del usuario, Id de la orden y la acción intentada. La fecha la agrega el propio sistema de logs.
- **Qué no registra:** dirección de envío, importe ni ningún otro dato de la orden o de su dueño.
- **Nivel `Warning`**, para poder generar alertas: un usuario con muchos de estos eventos en poco tiempo está recorriendo identificadores.
- **Plantilla estructurada** (`{UserId}`, `{OrderId}`) en lugar de concatenar strings, para que los valores queden como campos consultables.

La consulta extra solo se ejecuta en el camino de error, no en el uso normal.

## Referencia

- [Introducción a la autorización en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/authorization/introduction)
