# Módulo VII · Objetivo 1 — Revisión de código .NET: SSTI en la firma de los emails

## 1. Dónde está el problema

La línea de la falla es la que arma la plantilla **concatenando la firma del vendedor**:

```csharp
string plantilla =
    "<p>Hola @Model.Nombre,</p>" +
    "<p>Tu pedido ya está en camino.</p>" +
    "<hr/>" + firma;        // <-- la firma del usuario se vuelve parte de la plantilla
```

y la que compila y ejecuta esa plantilla:

```csharp
string html = Engine.Razor.RunCompile(
    plantilla, Guid.NewGuid().ToString(), typeof(Usuario), vendedor);
```

**Por qué se ejecuta en lugar de mostrarse como texto.** `RazorEngine` trata su primer argumento como una **plantilla**: todo lo que tenga `@` se interpreta y se ejecuta, igual que en una vista Razor. Al concatenar `firma` dentro de ese string, lo que el vendedor escribió deja de ser un dato y pasa a ser **código de plantilla**. El motor lo compila y lo corre en el servidor.

Esto es **SSTI (Server-Side Template Injection, CWE-1336)**, y como RazorEngine compila y ejecuta C#, deriva directamente en **ejecución remota de código (RCE, CWE-94)**. La diferencia con un XSS es crucial: acá el código no corre en el navegador de la víctima, corre **en el servidor**, con los permisos de la aplicación.

## 2. Qué ve el vendedor con cada firma

| Firma escrita | Resultado en la vista previa | Por qué |
|---|---|---|
| `Saludos, @(7*7)` | `Saludos, 49` | El motor evalúa la expresión `7*7`. Ver `49` en vez del texto literal es la prueba clásica de que hay SSTI |
| `@Model.PasswordHash` | El hash de la contraseña del vendedor | El modelo que se le pasa al motor es la entidad `Usuario` completa, así que la plantilla puede leer **cualquier** propiedad, incluidas `PasswordHash` y `ApiKeyPagos` |
| Un bloque `@{ ... }` | Ejecuta código C# arbitrario en el servidor | Un bloque de código Razor permite instanciar tipos, leer archivos, variables de entino, abrir conexiones o lanzar procesos: control del servidor (RCE) |

El salto de gravedad es claro: de "me muestra 49" a "leo secretos de la cuenta" a "ejecuto lo que quiera en el servidor", todo con la misma falla.

## 3. Código corregido

Dos cambios: la **plantilla es fija** (la firma entra como **dato**, no como parte de la plantilla) y al motor se le pasa **solo lo que el email necesita**, no la entidad `Usuario`.

```csharp
[Authorize(Roles = "Vendedor")]
[HttpPost("perfil/firma/preview")]
public IActionResult PreviewFirma([FromForm] string firma)
{
    var vendedor = _db.Usuarios.Find(User.GetId());

    // Plantilla FIJA: la firma es un campo del modelo, no parte de la plantilla.
    const string plantilla =
        "<p>Hola @Model.Nombre,</p>" +
        "<p>Tu pedido ya está en camino.</p>" +
        "<hr/>" +
        "<div>@Model.Firma</div>";   // Razor codifica @Model.Firma como texto

    // Modelo mínimo: solo lo que el email usa. Nunca la entidad Usuario.
    var modelo = new FirmaEmailModel
    {
        Nombre = vendedor.Nombre,
        Firma = firma
    };

    string html = Engine.Razor.RunCompile(
        plantilla, "firma-email", typeof(FirmaEmailModel), modelo);

    return Content(html, "text/html");
}

public class FirmaEmailModel
{
    public string Nombre { get; set; } = "";
    public string Firma { get; set; } = "";
}
```

**Por qué esto cierra la falla**

- **La firma ya no es plantilla, es dato.** Al ser el valor de `@Model.Firma` dentro de una plantilla fija, Razor la **codifica como texto**: si el vendedor escribe `@(7*7)`, el cliente ve `@(7*7)`, no `49`.
- **El modelo es mínimo.** `FirmaEmailModel` solo tiene `Nombre` y `Firma`. Aunque alguien lograra influir en la plantilla, no hay forma de alcanzar `PasswordHash` ni `ApiKeyPagos`: no están en el modelo.
- **El nombre de la plantilla es fijo** (`"firma-email"`), lo que además permite que RazorEngine la cachee compilada en lugar de recompilar una distinta por cada preview (el `Guid.NewGuid()` original impedía el cacheo).

**Notas adicionales**

- Si la firma admite algún formato (negritas, saltos de línea), eso se resuelve **después**, sanitizando con lista blanca (como en el Módulo V), nunca dejando que el motor de plantillas interprete la entrada.
- `RazorEngine`/`RazorEngine.NetCore` está sin mantenimiento. Para componer emails conviene un motor que no compile C# en runtime (por ejemplo **Scriban** o **Fluid**, que tienen *sandbox* y no dan acceso a .NET), o `RazorLight` con plantillas fijas. La regla general: **nunca** construir la plantilla concatenando datos del usuario; la plantilla es código y los datos van por el modelo.

## Referencias

- [CWE-1336: Server-Side Template Injection](https://cwe.mitre.org/data/definitions/1336.html)
- [CWE-94: Code Injection](https://cwe.mitre.org/data/definitions/94.html)
- [PortSwigger Web Security Academy: Server-side template injection](https://portswigger.net/web-security/server-side-template-injection)
