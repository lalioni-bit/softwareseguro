# Módulo V · Objetivo 8 — Content Security Policy y cookies seguras

Defensa en profundidad para una aplicación ASP.NET Core que sirve un frontend Angular o React. La codificación de salida sigue siendo la defensa principal; lo que se implementa acá limita el daño si algo se escapa.

---

## 1 y 2. Middleware de cabeceras de seguridad con nonce por petición

### `SecurityHeadersMiddleware.cs`

```csharp
using System.Security.Cryptography;

public class SecurityHeadersMiddleware
{
    private readonly RequestDelegate _next;
    public SecurityHeadersMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        // Nonce aleatorio de 128 bits, generado con un generador criptográfico.
        // Se crea uno nuevo en cada petición.
        var nonce = Convert.ToBase64String(RandomNumberGenerator.GetBytes(16));

        // Queda disponible para las vistas.
        context.Items["CspNonce"] = nonce;

        // OnStarting se ejecuta justo antes de enviar las cabeceras, así cubre
        // todas las respuestas: páginas, archivos estáticos, errores y redirecciones.
        context.Response.OnStarting(() =>
        {
            var headers = context.Response.Headers;

            headers["Content-Security-Policy"] = string.Join("; ",
                "default-src 'self'",
                $"script-src 'self' 'nonce-{nonce}'",
                "object-src 'none'",
                "base-uri 'self'",
                "frame-ancestors 'none'",
                "form-action 'self'",
                "report-uri /csp-reports",
                "report-to csp-endpoint");

            headers["Reporting-Endpoints"] = "csp-endpoint=\"/csp-reports\"";
            headers["X-Content-Type-Options"] = "nosniff";
            headers["Referrer-Policy"] = "strict-origin-when-cross-origin";

            return Task.CompletedTask;
        });

        await _next(context);
    }
}
```

Qué hace cada directiva:

| Directiva | Efecto |
|---|---|
| `default-src 'self'` | Todo recurso sin una directiva propia solo se carga desde el mismo origen |
| `script-src 'self' 'nonce-…'` | Solo se ejecutan los archivos `.js` del propio origen y los scripts que lleven el nonce de esta respuesta. No incluye `'unsafe-inline'` ni `'unsafe-eval'` |
| `object-src 'none'` | Bloquea `<object>` y `<embed>` |
| `base-uri 'self'` | Impide que una etiqueta `<base>` inyectada cambie adónde apuntan las rutas relativas |
| `frame-ancestors 'none'` | La aplicación no puede mostrarse dentro de un iframe de otro sitio |
| `form-action 'self'` | Los formularios solo pueden enviarse al propio origen (agregado, no lo pedía la consigna) |
| `report-uri` / `report-to` | Adónde informa el navegador cada violación de la política |

### Uso del nonce en las vistas

```cshtml
<script nonce="@Context.Items["CspNonce"]">
    initApp();
</script>
```

Los bundles de Angular o React se cargan como archivos del mismo origen (`<script src="/main.js">`), así que ya quedan permitidos por `'self'` y no necesitan nonce. El nonce hace falta solo para scripts inline propios, y en ese caso el `index.html` tiene que ser generado por el servidor en cada petición (no servido como archivo estático), para poder escribirle el valor.

Un detalle con Angular: los estilos de los componentes se insertan en tiempo de ejecución como etiquetas `<style>`, y `default-src 'self'` las bloquea. Para que funcionen sin recurrir a `'unsafe-inline'` se agrega `style-src 'self' 'nonce-…'` a la política y se le pasa el mismo nonce a Angular con el atributo `ngCspNonce` del componente raíz.

### Por qué el nonce debe ser distinto en cada respuesta

El nonce funciona como una contraseña de un solo uso entre el servidor y el navegador: "ejecutá únicamente los scripts que traigan este valor". Quien inyecta contenido en la página no puede marcar su script como válido porque no conoce el valor.

Si el nonce fuera fijo o predecible, alcanzaría con verlo una vez (está en el HTML de cualquier respuesta) para reutilizarlo, y la política dejaría de distinguir los scripts propios de los inyectados. Por la misma razón:

- se genera con `RandomNumberGenerator`, no con `Random` ni a partir de la hora;
- las páginas HTML que llevan nonce no deben guardarse en una caché compartida (CDN), porque todos los usuarios recibirían el mismo valor.

---

## 3. Cookie de autenticación y registro del middleware

### `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name = "__Host-Bitsion.Auth";
        options.Cookie.HttpOnly = true;                          // JavaScript no puede leerla
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // solo viaja por HTTPS
        options.Cookie.SameSite = SameSiteMode.Lax;              // no viaja en peticiones cross-site que modifican estado
        options.ExpireTimeSpan = TimeSpan.FromMinutes(30);
        options.SlidingExpiration = true;
    });

var app = builder.Build();

// Primero: así las cabeceras se agregan a todas las respuestas.
app.UseMiddleware<SecurityHeadersMiddleware>();

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseAuthentication();
app.UseAuthorization();

// Endpoint que recibe los reportes de violaciones de CSP (punto 4).
app.MapPost("/csp-reports", async (HttpRequest request, ILogger<Program> logger) =>
{
    using var reader = new StreamReader(request.Body);
    var body = await reader.ReadToEndAsync();

    // Es un endpoint anónimo: se recorta lo que se registra.
    var report = body.Length > 4000 ? body[..4000] : body;
    logger.LogWarning("Violación de CSP: {Report}", report);

    return Results.NoContent();
}).AllowAnonymous();

app.Run();
```

**Orden del middleware.** `SecurityHeadersMiddleware` va primero para que las cabeceras alcancen también a los archivos estáticos, las redirecciones y las respuestas de error. Después siguen `UseHttpsRedirection`, `UseAuthentication` y `UseAuthorization`, en ese orden.

**Flags de la cookie**

| Flag | Qué aporta |
|---|---|
| `HttpOnly` | La cookie no es accesible desde `document.cookie` |
| `Secure` | El navegador solo la envía por HTTPS |
| `SameSite` | Controla si viaja en peticiones originadas desde otro sitio |
| Prefijo `__Host-` | El navegador solo acepta la cookie si tiene `Secure`, `Path=/` y no define `Domain`, así que un subdominio no puede pisarla |

**Elección de SameSite: `Lax`.** Con `Lax` la cookie no viaja en peticiones `POST`, `PUT` o `DELETE` iniciadas desde otro sitio, pero sí cuando el usuario llega navegando desde un enlace externo (un correo, un enlace de Teams). Con `Strict` tampoco viajaría en ese caso: el usuario aparecería deslogueado al entrar desde un enlace y tendría que recargar. `Lax` da la protección necesaria sin romper ese uso, con dos condiciones: ninguna operación que modifique datos se expone por `GET`, y las operaciones críticas llevan además token anti-CSRF (Módulo VI). Para una aplicación interna a la que nunca se entra desde enlaces externos, `Strict` es la mejor opción.

---

## 4. Prueba de la política

> **Pendiente de completar con capturas propias:** esta parte hay que ejecutarla sobre la aplicación corriendo y agregar las capturas del navegador.

**Prueba de bloqueo.** Con la aplicación abierta, en la consola de las herramientas de desarrollo:

```js
const s = document.createElement('script');
s.textContent = 'console.log("script inline sin nonce")';
document.body.appendChild(s);
```

Resultado esperado: el mensaje no aparece y el navegador informa en la consola que se negó a ejecutar el script inline porque viola la directiva `script-src 'self' 'nonce-…'`.

`[captura 1: error de CSP en la consola del navegador]`

**Modo Report-Only.** Para probar una política sin bloquear nada, se cambia el nombre de la cabecera:

```csharp
headers["Content-Security-Policy-Report-Only"] = /* misma política */;
```

En este modo el navegador no bloquea, pero envía un reporte por cada violación al endpoint `/csp-reports`. Es la forma segura de desplegar una CSP en una aplicación existente: primero Report-Only, se corrigen las violaciones legítimas que aparezcan en los logs, y recién después se pasa a la cabecera que bloquea.

Se declaran las dos directivas de reporte porque `report-to` (con la cabecera `Reporting-Endpoints`) es el mecanismo actual, y `report-uri` cubre a los navegadores que todavía no lo soportan.

`[captura 2: reporte recibido en el log de la aplicación]`

---

## 5. ¿Qué ataques de XSS no detiene una CSP? ¿Por qué no reemplaza al output encoding?

Una CSP controla **qué puede ejecutar o cargar el navegador**. No impide que el contenido no confiable llegue a la página. Casos que quedan fuera:

- **Orígenes permitidos que alojan código aprovechable.** Si la política admite un dominio externo completo (un CDN, por ejemplo) y ese dominio ofrece endpoints JSONP o versiones antiguas de librerías con fallas conocidas, un script cargado desde ahí cumple la política y puede ser usado por el atacante. Por eso conviene una política basada en nonce o hash antes que una lista de dominios.
- **Inyección de HTML sin scripts.** La CSP de scripts no evita que se inserte marcado: un formulario falso dentro del dominio legítimo, enlaces o contenido engañoso, o etiquetas que hagan que el navegador envíe datos de la página hacia otro sitio. Directivas como `form-action`, `img-src` y `base-uri` lo acotan, pero no lo eliminan.
- **Archivos subidos por usuarios y servidos desde el mismo origen.** Para la política son `'self'`.
- **Scripts propios que hacen un uso inseguro de datos.** Si el JavaScript legítimo de la aplicación toma un dato controlable y lo usa de forma peligrosa, el código que se ejecuta es el propio y está permitido.
- **Políticas debilitadas.** Con `'unsafe-inline'` o `'unsafe-eval'` la protección prácticamente desaparece (punto 6).
- **Navegadores que no aplican CSP** o respuestas que salen sin la cabecera por un error de configuración.

**Por qué no reemplaza a la codificación de salida.** La codificación corrige la causa: el dato del usuario se trata como texto y nunca como código, en cualquier navegador. La CSP actúa después, cuando la inyección ya ocurrió, y solo reduce lo que el atacante puede hacer con ella. Además depende de que la política esté bien escrita y de que el navegador la aplique. Son capas distintas: la codificación previene y la CSP contiene.

---

## 6. Por qué `script-src 'self' 'unsafe-inline'` prácticamente no protege

`'unsafe-inline'` vuelve a permitir todo el JavaScript escrito dentro del propio HTML: los bloques `<script>` sin nonce, los atributos manejadores de eventos y las URLs `javascript:`. Esa es justamente la forma que toma la mayoría de las inyecciones XSS, porque el atacante escribe su código dentro de la página, no en un archivo externo.

Con esa política la CSP solo impide cargar scripts desde otros dominios, que es la parte que el atacante menos necesita. Lo que da valor a una CSP frente a XSS es prohibir el código inline y habilitar únicamente los scripts propios mediante nonce o hash.

---

## Referencias

- [Content Security Policy (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [OWASP Cheat Sheet: Content Security Policy](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [CSP Evaluator (Google)](https://csp-evaluator.withgoogle.com/)
- [Autenticación con cookies en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/authentication/cookie)
