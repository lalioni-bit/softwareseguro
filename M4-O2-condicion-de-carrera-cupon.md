# Módulo IV · Objetivo 2 — Condición de carrera al canjear un cupón (TOCTOU)

## 1. Línea del CHECK y línea del USE

```csharp
var coupon = await _db.Coupons.SingleOrDefaultAsync(c => c.Code == code);
if (coupon is null || coupon.Used)                 // <-- CHECK
    return BadRequest("Cupón inválido o ya usado");

var wallet = await _db.Wallets.SingleAsync(w => w.UserId == userId);
wallet.Balance += coupon.Amount;
coupon.Used = true;                                // <-- USE (en memoria)
await _db.SaveChangesAsync();                      // <-- recién acá llega a la base
```

- **CHECK:** `if (coupon is null || coupon.Used)`. Se decide con el valor de `Used` que se leyó un instante antes.
- **USE:** `coupon.Used = true;`, que solo se hace efectivo en `SaveChangesAsync()`.

Entre el CHECK y el momento en que el USE queda guardado hay dos operaciones asíncronas (leer la billetera y guardar). Durante esa ventana, cualquier otra petición que lea el cupón lo sigue viendo como no usado.

---

## 2. Línea de tiempo con dos peticiones simultáneas

Cupón `BIENVENIDA500` por $500, saldo inicial $1000.

| Tiempo | Petición A | Petición B | Estado en la base |
|---|---|---|---|
| t1 | Lee el cupón: `Used = false` | | Used = false, saldo 1000 |
| t2 | | Lee el cupón: `Used = false` | Used = false, saldo 1000 |
| t3 | CHECK: pasa | | |
| t4 | | CHECK: pasa | |
| t5 | Lee la billetera (1000), suma 500, marca `Used = true` y guarda | | Used = true, saldo **1500** |
| t6 | | Lee la billetera (1500), suma 500, marca `Used = true` y guarda | Used = true, saldo **2000** |

**Resultado:** el cupón de un solo uso acreditó $1000 en lugar de $500.

**Por qué pasa.** B hizo su verificación en t4, cuando A todavía no había guardado nada. La verificación de B era correcta para el estado que B vio, pero ese estado ya no era el real cuando B actuó. Ninguna de las dos peticiones hace nada "mal" por separado; el problema es que verificar y actuar son dos pasos distintos y nada impide que otra petición se meta en el medio.

Con más peticiones en paralelo el efecto se multiplica. Y si el orden cambia un poco (las dos leen la billetera antes de que alguna guarde), el resultado es otro error: ambas escriben 1500 y una de las dos sumas se pierde. En los dos casos el estado final no corresponde a ninguna ejecución ordenada.

---

## 3. Por qué `lock` de C# no alcanza con múltiples instancias

`lock` (y su equivalente asíncrono, `SemaphoreSlim`) es un candado **en la memoria de un proceso**. Garantiza que dos hilos del mismo proceso no ejecuten el bloque al mismo tiempo, pero cada instancia de la API tiene su propio candado, independiente de los demás.

Si la API corre en tres instancias detrás de un balanceador, la petición A puede caer en la instancia 1 y la B en la instancia 2. Cada una toma *su* candado sin esperar a la otra, y la carrera ocurre exactamente igual. Lo mismo pasa con un solo servidor si el proceso se reinicia o si hay varios procesos de trabajo.

**Qué tipo de solución sirve.** La exclusión mutua tiene que estar en un recurso que **todas las instancias comparten**. En este caso ese recurso ya existe: la base de datos. Opciones, de la más simple a la más pesada:

1. **Hacer el CHECK y el USE en una sola sentencia atómica** (la elegida abajo): un `UPDATE` condicional que solo marca el cupón si todavía no fue usado. La base garantiza que una sola petición lo logra.
2. **Concurrencia optimista:** una columna `rowversion` en el cupón. La segunda petición que intenta guardar recibe `DbUpdateConcurrencyException` porque la fila cambió desde que la leyó.
3. **Bloqueo de la fila dentro de una transacción:** leer el cupón con un bloqueo de actualización, de modo que la segunda petición espere a que termine la primera.
4. **Candado distribuido** (por ejemplo con Redis o `sp_getapplock` de SQL Server), cuando lo que hay que proteger no es una fila de la base.

Como red de seguridad adicional, una **restricción de unicidad**: si los canjes se registran en una tabla `CouponRedemptions` con índice único sobre `CouponId`, la base rechaza el segundo canje aunque el código tenga un error.

---

## Código corregido

```csharp
[Authorize]
[ApiController]
[Route("api/coupons")]
public class CouponsController : ControllerBase
{
    private readonly AppDbContext _db;
    public CouponsController(AppDbContext db) => _db = db;

    // POST /api/coupons/BIENVENIDA500/redeem
    [HttpPost("{code}/redeem")]
    public async Task<IActionResult> Redeem(string code)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

        await using var tx = await _db.Database.BeginTransactionAsync();

        // CHECK y USE en una única sentencia:
        //   UPDATE Coupons SET Used = 1 WHERE Code = @code AND Used = 0
        // Devuelve la cantidad de filas modificadas.
        var claimed = await _db.Coupons
            .Where(c => c.Code == code && !c.Used)
            .ExecuteUpdateAsync(s => s.SetProperty(c => c.Used, true));

        // 0 filas: el cupón no existe o ya lo canjeó otra petición.
        if (claimed == 0)
            return BadRequest("Cupón inválido o ya usado");

        var amount = await _db.Coupons
            .Where(c => c.Code == code)
            .Select(c => c.Amount)
            .SingleAsync();

        // El saldo también se suma en la base, no en memoria:
        //   UPDATE Wallets SET Balance = Balance + @amount WHERE UserId = @userId
        await _db.Wallets
            .Where(w => w.UserId == userId)
            .ExecuteUpdateAsync(s => s.SetProperty(w => w.Balance, w => w.Balance + amount));

        await tx.CommitAsync();

        var balance = await _db.Wallets
            .Where(w => w.UserId == userId)
            .Select(w => w.Balance)
            .SingleAsync();

        return Ok(new { balance });
    }
}
```

**Por qué funciona**

- El `UPDATE ... WHERE Used = 0` verifica y marca en la misma operación. Si dos peticiones llegan juntas, la base las ordena: la primera modifica una fila; la segunda espera, vuelve a evaluar la condición con el dato ya actualizado y modifica cero.
- `Balance = Balance + @amount` se calcula en la base con el valor actual, así que tampoco se pierden sumas si el usuario canjea dos cupones distintos al mismo tiempo.
- Las dos actualizaciones van en una transacción: si la acreditación falla, el cupón no queda marcado como usado.
- Funciona igual con una instancia o con veinte, porque el punto de coordinación es la base.

`ExecuteUpdateAsync` requiere EF Core 7 o superior. En versiones anteriores se logra lo mismo con `ExecuteSqlInterpolatedAsync` y la sentencia SQL equivalente.

### Variante con concurrencia optimista

```csharp
public class Coupon
{
    public int Id { get; set; }
    public string Code { get; set; } = "";
    public decimal Amount { get; set; }
    public bool Used { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; } = default!;
}

// En la acción, manteniendo la lógica original:
try
{
    await _db.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException)
{
    return BadRequest("Cupón inválido o ya usado");
}
```

EF Core agrega `WHERE RowVersion = @valorLeido` a su `UPDATE`. La petición que guarda segunda no modifica ninguna fila y recibe la excepción. Conviene aplicar `RowVersion` también a `Wallet`.
