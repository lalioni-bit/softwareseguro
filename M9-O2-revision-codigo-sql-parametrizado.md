# Módulo IX · Objetivo 2 — Revisión de código .NET: consultas parametrizadas

## 1. Las vulnerabilidades

En los cuatro métodos el texto que llega del usuario se **concatena dentro de la sentencia SQL**. El motor recibe un único string y no puede distinguir qué parte es la instrucción y qué parte es el dato.

| | Método | Tecnología | Cómo se arma la consulta |
|---|---|---|---|
| A | `Buscar(nombre)` | ADO.NET | Concatenación con `+` dentro de un `LIKE` |
| B | `PorCategoria(categoriaId)` | Dapper | Interpolación `$"…{categoriaId}"`. El valor es numérico y va sin comillas, pero el parámetro es un `string` y acepta cualquier texto |
| C | `PorMarca(marca)` | EF Core | `FromSqlRaw` con concatenación |
| D | `Listar(orden)` | EF Core | Concatenación en el `ORDER BY` |

Usar Dapper o Entity Framework no protege por sí solo: los tres permiten ejecutar SQL armado a mano, y en ese caso el riesgo es el mismo que con ADO.NET.

**Payload de ejemplo por caso** (son los ejemplos de manual de cada técnica):

| | Valor enviado | Qué logra |
|---|---|---|
| A (`Buscar`) | `nombre = %' OR '1'='1` | La condición del `LIKE` se vuelve siempre verdadera y devuelve todos los productos. Con `%' UNION SELECT Id, Email, Clave FROM Usuarios --` la misma respuesta de "productos" trae filas de otra tabla (in-band por UNION) |
| B (`PorCategoria`) | `categoriaId = 0 OR 1=1` | Como el valor va sin comillas, basta con eso para anular el filtro y listar todo. Es el caso que muestra que un parámetro numérico concatenado también es inyectable |
| C (`PorMarca`) | `marca = ' OR '1'='1` | Devuelve la tabla completa; con `' UNION SELECT ... --` se extraen columnas de otras tablas |

El objetivo típico es leer datos que no corresponden (credenciales, datos personales de otras tablas); con una cuenta de base de datos sobreprivilegiada, el daño escala (ver punto 5).

---

## 2. Corrección de A y B con consultas parametrizadas

### (A) ADO.NET con `SqlParameter`

```csharp
public List<Producto> Buscar(string nombre)
{
    var lista = new List<Producto>();
    using var cn = new SqlConnection(_cs);
    cn.Open();

    const string sql =
        "SELECT Id, Nombre, Precio FROM Productos WHERE Nombre LIKE @patron";

    using var cmd = new SqlCommand(sql, cn);
    // Los comodines se agregan al VALOR, no al texto de la consulta.
    cmd.Parameters.Add("@patron", SqlDbType.NVarChar, 200).Value = $"%{nombre}%";

    using var rd = cmd.ExecuteReader();
    while (rd.Read())
        lista.Add(new Producto
        {
            Id = rd.GetInt32(0),
            Nombre = rd.GetString(1),
            Precio = rd.GetDecimal(2)
        });

    return lista;
}
```

El texto SQL ahora es una constante. El valor viaja por separado, con tipo y longitud declarados, y el motor lo trata siempre como dato.

### (B) Dapper con parámetros

```csharp
// El parámetro pasa a ser int: lo que no sea un número ni siquiera llega al método.
public IEnumerable<Producto> PorCategoria(int categoriaId)
{
    using var cn = new SqlConnection(_cs);
    return cn.Query<Producto>(
        "SELECT Id, Nombre, Precio FROM Productos WHERE CategoriaId = @categoriaId",
        new { categoriaId });
}
```

Dos defensas juntas: el tipo `int` (con la restricción de ruta `{categoriaId:int}` en el controller) y el parámetro `@categoriaId`. Dapper convierte las propiedades del objeto anónimo en parámetros del comando.

---

## 3. Corrección de C: `FromSqlInterpolated` o LINQ

```csharp
// Opción 1: LINQ. Es la preferida, EF Core genera el SQL parametrizado.
public List<Producto> PorMarca(string marca)
{
    return _db.Productos
        .Where(p => p.Marca == marca)
        .ToList();
}

// Opción 2: SQL propio, parametrizado por EF Core.
public List<Producto> PorMarcaSql(string marca)
{
    return _db.Productos
        .FromSqlInterpolated($"SELECT * FROM Productos WHERE Marca = {marca}")
        .ToList();
}
```

En la opción 2 el marcador `{marca}` va **sin comillas**: no es texto pegado, es un parámetro.

### Diferencia entre `FromSqlRaw` con interpolación y `FromSqlInterpolated`

Las dos llamadas se escriben casi igual, pero reciben cosas distintas:

| | Qué recibe | Qué pasa con el valor |
|---|---|---|
| `FromSqlRaw($"… '{marca}'")` | Un `string` ya armado. C# resuelve la interpolación **antes** de llamar al método | El valor ya forma parte del texto SQL cuando llega a EF Core. No hay ningún parámetro |
| `FromSqlInterpolated($"… {marca}")` | Un `FormattableString`: la plantilla y los valores **por separado** | EF Core reemplaza cada `{…}` por un `DbParameter` (`@p0`, `@p1`…) y envía los valores aparte |

`FromSqlRaw` se puede usar de forma segura solo con marcadores posicionales y los valores como argumentos: `FromSqlRaw("… WHERE Marca = {0}", marca)`. Lo que nunca hay que pasarle es un string construido con `+` o con `$"…"`. Desde EF Core 7 existe `FromSql`, que se comporta como `FromSqlInterpolated`.

---

## 4. Ordenamiento por columna con lista blanca

Los parámetros SQL solo pueden ocupar el lugar de un **valor**. El nombre de una columna es parte de la estructura de la consulta y no se puede parametrizar. La solución es que el texto del usuario nunca llegue al SQL: se lo usa únicamente para **elegir** entre opciones definidas en el código.

```csharp
// Opción preferida: LINQ con las columnas permitidas.
public List<Producto> Listar(string? orden)
{
    IQueryable<Producto> query = _db.Productos;

    query = orden?.ToLowerInvariant() switch
    {
        "precio" => query.OrderBy(p => p.Precio),
        "marca"  => query.OrderBy(p => p.Marca),
        "nombre" => query.OrderBy(p => p.Nombre),
        _        => query.OrderBy(p => p.Nombre)   // valor por defecto
    };

    return query.ToList();
}
```

Si se necesita mantener el SQL a mano, la misma idea con un diccionario:

```csharp
private static readonly Dictionary<string, string> ColumnasOrden =
    new(StringComparer.OrdinalIgnoreCase)
    {
        ["nombre"] = "Nombre",
        ["precio"] = "Precio",
        ["marca"]  = "Marca"
    };

public List<Producto> ListarSql(string? orden)
{
    // El nombre que llega al SQL sale del diccionario, nunca del usuario.
    if (orden is null || !ColumnasOrden.TryGetValue(orden, out var columna))
        columna = "Nombre";

    return _db.Productos
        .FromSqlRaw($"SELECT * FROM Productos ORDER BY {columna}")
        .ToList();
}
```

Un valor que no está en la lista no produce un error con detalles: simplemente se usa el orden por defecto. La dirección (`ASC`/`DESC`) se resuelve igual, con un booleano o una segunda lista blanca.

---

## 5. Mínimo privilegio en la cuenta de la base de datos

La parametrización previene la inyección, pero depende de que **todas** las consultas del sistema estén bien escritas, hoy y después de cada cambio. Alcanza con un método nuevo, un reporte armado a las apuradas o una librería de terceros para que aparezca un punto vulnerable. El mínimo privilegio determina cuánto daño se puede hacer cuando eso pasa.

La cuenta con la que se conecta la aplicación debería tener solo lo que la aplicación usa:

- `SELECT`, `INSERT`, `UPDATE` y `DELETE` sobre sus propias tablas, o mejor aún, permisos por tabla según lo que cada una necesita.
- Sin `DROP`, `ALTER` ni `CREATE`: las migraciones de esquema se ejecutan con otra cuenta, en el despliegue.
- Sin roles administrativos (`db_owner`, `sysadmin`) y sin acceso a `xp_cmdshell` ni a otras funciones que salen de la base hacia el sistema operativo.
- Sin acceso a otras bases del mismo servidor.

Con una cuenta así, una consulta vulnerable expone como mucho los datos de esa aplicación. Con una cuenta administradora, el mismo error compromete el servidor de base de datos completo y todo lo que aloja.

Sirve además frente a otros problemas que no son inyección: una cadena de conexión filtrada o un error de programación que ejecuta la sentencia equivocada.

## Referencias

- [Consultas SQL en EF Core (Microsoft Learn)](https://learn.microsoft.com/ef/core/querying/sql-queries)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
