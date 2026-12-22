# Módulo V · Objetivo 5 — Ejercicio de defensa .NET: codificación de salida en Razor y Web API

## 1. Puntos vulnerables

| | Dónde | Contexto de salida | Tipo | Qué falla |
|---|---|---|---|---|
| A | `@Html.Raw(Request.Query["q"])` | Cuerpo HTML | Reflejado | `Html.Raw` desactiva la codificación de Razor. El valor viene de la URL y vuelve en la misma respuesta |
| B | `@Html.Raw(c.Body)` | Cuerpo HTML | Almacenado | El comentario se guarda tal cual y se muestra como HTML a todos los que abren la página, incluido el administrador |
| C | `var currentUser = '@Model.CurrentUserName';` | Dentro de un bloque `<script>` | Almacenado (el nombre lo define el usuario) | El dato se inserta como parte de un string de JavaScript, donde la codificación HTML no es la adecuada |
| D | `<a href="@c.Website">` | Atributo `href` | Almacenado | Razor codifica el valor, pero no controla el esquema de la URL. Se ejecuta cuando alguien hace clic |

La consigna habla de tres vulnerabilidades y sus propias reglas de corrección cubren estos cuatro puntos; por eso se incluye también el `href`.

**Payload de ejemplo por punto** (payloads de demostración; un atacante real reemplaza el `alert` por código que roba la sesión o actúa en nombre de la víctima):

| | Valor enviado | Qué pasa |
|---|---|---|
| A | `q = <script>alert(document.domain)</script>` | Se ejecuta al cargar la página de resultados (reflejado) |
| B | `body = <img src=x onerror=alert(document.domain)>` | La imagen falla a propósito y dispara el `onerror` para todos los que ven el comentario (almacenado). No usa la etiqueta `<script>`, así que un filtro que solo bloquee `<script>` no lo frena |
| C | `CurrentUserName = ';alert(document.domain);//` | Cierra el string de JavaScript y agrega código dentro del bloque `<script>` |
| D | `Website = javascript:alert(document.domain)` | El enlace "Sitio del autor" ejecuta código al hacer clic, porque Razor codifica el valor pero no valida el esquema de la URL |

---

## 2. Código corregido

### `Comments.cshtml`

```cshtml
@page
@model CommentsModel
@using System.Text.Json

@* (A) Sin Html.Raw: Razor codifica el valor al escribirlo. *@
<h2>Resultados para: @Model.Query</h2>

@foreach (var c in Model.Comments)
{
    <div class="comment">
        <b>@c.Author</b>

        @* (B) Texto plano, codificado por Razor. *@
        <p>@c.Body</p>

        @* (D) El enlace solo se muestra si la URL ya fue validada. *@
        @if (c.Website is not null)
        {
            <a href="@c.Website" rel="noopener noreferrer nofollow">Sitio del autor</a>
        }
    </div>
}

<script>
    // (C) El dato pasa por JsonSerializer, que genera un literal
    //     de JavaScript válido y seguro (comillas incluidas).
    var currentUser = @Html.Raw(JsonSerializer.Serialize(Model.CurrentUserName));
    initWidget(currentUser);
</script>
```

En el `PageModel`, `Query` se llena desde la query string (`Query = Request.Query["q"].ToString();`).

Sobre (C): este es el único `Html.Raw` que queda, y es correcto porque lo que recibe ya no es el dato del usuario sino la salida del serializador. `JsonSerializer` con su codificador por defecto escapa las comillas y también los caracteres `<`, `>` y `&`, de modo que el valor no puede cerrar el string ni el bloque `<script>`. Una alternativa todavía más limpia es no generar JavaScript desde la vista: poner el dato en un atributo `data-usuario="@Model.CurrentUserName"` y leerlo desde un archivo `.js`.

### `CommentsController.cs`

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class CommentsController : ControllerBase
{
    private readonly AppDbContext _db;
    public CommentsController(AppDbContext db) => _db = db;

    [HttpPost]
    public async Task<IActionResult> Create(CommentDto dto)
    {
        // Las URLs del usuario se validan: solo http y https.
        string? website = null;
        if (!string.IsNullOrWhiteSpace(dto.Website))
        {
            if (!Uri.TryCreate(dto.Website, UriKind.Absolute, out var uri) ||
                (uri.Scheme != Uri.UriSchemeHttp && uri.Scheme != Uri.UriSchemeHttps))
            {
                return BadRequest("La URL del sitio no es válida.");
            }
            website = uri.AbsoluteUri;
        }

        var comment = new Comment
        {
            Author = User.Identity!.Name!,
            Body = dto.Body,      // texto plano: se codifica al mostrarlo
            Website = website     // null o una URL http/https validada
        };

        _db.Comments.Add(comment);
        await _db.SaveChangesAsync();
        return Ok(comment.Id);
    }
}

public record CommentDto(string Body, string? Website);
```

### Variante: si realmente se necesita HTML enriquecido

Solo en ese caso se sanitiza en el servidor con lista blanca y se muestra con `Html.Raw`:

```csharp
var sanitizer = new HtmlSanitizer();
sanitizer.AllowedTags.Clear();
sanitizer.AllowedTags.UnionWith(new[] { "b", "i", "em", "strong", "p", "br" });
sanitizer.AllowedAttributes.Clear();

comment.BodyHtml = sanitizer.Sanitize(dto.Body);
```

```cshtml
<div>@Html.Raw(c.BodyHtml)</div>
```

La lista es **blanca**: se enumera lo permitido y todo lo demás se elimina. Con una lista negra hay que anticipar todas las etiquetas, atributos y variantes de escritura peligrosas, y siempre queda alguna afuera. Conviene que el campo sanitizado tenga un nombre distinto (`BodyHtml`) para que sea evidente cuál es el único valor que puede pasar por `Html.Raw`.

---

## 3. Por qué la codificación de salida depende del contexto

Codificar es traducir los caracteres que tienen significado especial **en el lugar donde se va a insertar el dato**. Cada lugar tiene los suyos:

| Contexto | Qué tiene significado especial | Defensa adecuada |
|---|---|---|
| Cuerpo HTML | Los caracteres que abren etiquetas y entidades | Codificación HTML (lo que hace Razor con `@`) |
| Valor de un atributo | Además, las comillas que cierran el atributo | Codificación HTML, con el atributo siempre entre comillas |
| Dentro de `<script>` | Las reglas son las de JavaScript: comillas del string, barra invertida, saltos de línea y la secuencia que cierra el bloque | Serializar a JSON con `JsonSerializer` |
| `href` / `src` | El **esquema** de la URL | Validar que sea `http` o `https` |

`HtmlEncode` no alcanza en los dos últimos casos por razones distintas:

- **Dentro de un bloque `<script>`** el navegador no interpreta entidades HTML: lo que hay ahí es código JavaScript, y sus caracteres peligrosos son otros. Una codificación pensada para HTML puede dejar pasar justamente los que importan en ese lenguaje.
- **En un `href`** el problema no es ningún carácter. Una URL cuyo esquema hace que el navegador ejecute código en lugar de navegar no contiene nada que `HtmlEncode` deba transformar: pasa intacta. Acá no hay nada que codificar; hay que validar.

---

## 4. Por qué validar la entrada no reemplaza a codificar la salida

- **Al momento de la entrada no se sabe dónde se va a usar el dato.** El mismo comentario puede terminar en una página, en un email, en un PDF o en una app móvil, y cada destino tiene reglas distintas. El único punto donde se conoce el contexto es la salida.
- **Rechazar caracteres rompe datos legítimos.** Un comentario sobre programación o una fórmula con el signo "menor que" es contenido válido.
- **Un carácter prohibido no cubre todos los contextos.** Hay inserciones peligrosas que no necesitan ese carácter (un atributo, un string de JavaScript, una URL).
- **No todos los datos entran por ese formulario.** Hay importaciones, integraciones con otros sistemas, cargas directas en la base y registros anteriores a la validación.

La validación de entrada sigue siendo útil como capa adicional (longitudes, formatos, tipos), pero la defensa contra XSS es codificar en la salida, siempre.

---

## 5. Bonus: `HttpOnly` y `SameSite` en la cookie de sesión

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Lax;
    });
```

| Flag | Qué parte del impacto reduce | Qué parte no |
|---|---|---|
| `HttpOnly` | El script no puede leer la cookie, así que no se puede llevar la sesión a otro equipo | El script sigue ejecutándose en la página de la víctima y puede hacer peticiones que el navegador envía con la cookie. También puede leer y modificar lo que la página muestra |
| `SameSite` | La cookie no viaja en peticiones iniciadas desde otros sitios (protege contra CSRF) | Un XSS se ejecuta dentro del propio sitio, así que para el navegador sus peticiones son del mismo origen |

Los dos flags limitan el daño, pero no evitan el XSS. La corrección es la de los puntos anteriores.

## Referencias

- [Evitar ataques XSS en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/cross-site-scripting)
- [HtmlSanitizer (GitHub)](https://github.com/mganss/HtmlSanitizer)
