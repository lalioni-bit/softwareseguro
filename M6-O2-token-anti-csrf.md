# Módulo VI · Objetivo 2 — Ejercicio de defensa .NET + Angular: token anti-CSRF (Antiforgery)

## 1. Las tres acciones vulnerables

Las tres modifican el estado de la cuenta y se autorizan únicamente con la cookie de sesión, que el navegador adjunta sola a cualquier petición hacia la API. Ninguna exige un dato que solo la aplicación legítima conozca.

| | Acción | Método | Por qué es vulnerable |
|---|---|---|---|
| A | `transfer` | POST con datos de formulario | Un formulario HTML de cualquier sitio puede enviar exactamente ese formato |
| B | `password` | POST con JSON | Depende solo de la cookie. Que el cuerpo sea JSON dificulta el envío desde un formulario simple, pero es una característica del formato, no una defensa: no se debe confiar en eso |
| C | `email` | **GET** que modifica datos | Un GET se dispara con una simple navegación o con cualquier recurso embebido que apunte a esa URL |

**Cuál se explota incluso con `SameSite=Lax`: la (C).** Con `Lax` la cookie no viaja en peticiones POST iniciadas desde otro sitio, pero **sí** viaja cuando el usuario navega a la URL con un GET de nivel superior (por ejemplo, al seguir un enlace). Como la acción (C) cambia el email con un GET, esa navegación alcanza. Además es la más grave en consecuencias: quien controla el email de la cuenta puede usar la recuperación de contraseña para quedarse con ella.

**Página mínima del atacante por acción.** La víctima, con su sesión abierta, entra a una página del atacante y el navegador adjunta solo la cookie.

**A — `transfer` (POST con formulario).** Un formulario que se autoenvía:

```html
<body onload="document.forms[0].submit()">
  <form action="https://api.bitsion.example/api/account/transfer" method="POST">
    <input type="hidden" name="to" value="ES91...cuenta-del-atacante">
    <input type="hidden" name="amount" value="500">
  </form>
</body>
```

**B — `password` (POST con JSON).** Un formulario HTML solo puede mandar unos pocos `Content-Type`, no `application/json`, así que este endpoint es más difícil de disparar desde una página simple; no hay que tomar esa dificultad como una defensa. Si la API aceptara también datos de formulario, se explotaría igual que A.

**C — `email` (GET).** Basta con que el navegador cargue la URL; sirve hasta una etiqueta de imagen:

```html
<img src="https://api.bitsion.example/api/account/email?value=atacante@evil.example">
```

Esta es la que funciona **incluso con `SameSite=Lax`**, porque es una navegación GET, y la más grave: con el email cambiado, el atacante dispara la recuperación de contraseña y se queda con la cuenta.

---

## 2. Servidor corregido (`Program.cs`)

```csharp
using Microsoft.AspNetCore.Antiforgery;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.HttpOnly = true;                          // JavaScript no la lee
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // solo por HTTPS
        options.Cookie.SameSite = SameSiteMode.Lax;              // no viaja en POST cross-site
    });

// AddControllersWithViews (y no AddControllers) registra los servicios
// que necesitan los filtros de antiforgery.
builder.Services.AddControllersWithViews(options =>
{
    // Filtro global: valida el token en TODOS los métodos que modifican
    // estado (POST, PUT, PATCH, DELETE). No hay que acordarse de poner
    // un atributo en cada acción.
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
});

builder.Services.AddAntiforgery(options =>
{
    // Header en el que la SPA devuelve el token.
    options.HeaderName = "X-XSRF-TOKEN";
});

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

**Por qué filtro global y no atributo por atributo.** Con `[ValidateAntiForgeryToken]` en cada acción, la protección depende de que nadie se olvide de agregarlo cuando crea un endpoint nuevo. Con el filtro global la regla se invierte: todo lo que modifica estado queda protegido por defecto, y las excepciones se declaran a propósito con `[IgnoreAntiforgeryToken]`.

`AutoValidateAntiforgeryToken` no valida GET, HEAD, OPTIONS ni TRACE. Por eso es indispensable el punto 4: una acción que modifica datos con GET queda fuera de la protección.

---

## 3. Endpoint que entrega el token a la SPA

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class AntiforgeryController : ControllerBase
{
    private readonly IAntiforgery _antiforgery;
    public AntiforgeryController(IAntiforgery antiforgery) => _antiforgery = antiforgery;

    // GET /api/antiforgery/token
    // La SPA lo llama al iniciar y después de cada login.
    [HttpGet("token")]
    public IActionResult GetToken()
    {
        var tokens = _antiforgery.GetAndStoreTokens(HttpContext);

        Response.Cookies.Append("XSRF-TOKEN", tokens.RequestToken!, new CookieOptions
        {
            HttpOnly = false,                 // Angular necesita leerla
            Secure = true,
            SameSite = SameSiteMode.Strict,
            Path = "/"
        });

        return NoContent();
    }
}
```

`GetAndStoreTokens` genera dos valores relacionados: uno que guarda en una cookie propia del sistema antiforgery (`HttpOnly`), y el *request token*, que es el que se entrega a la SPA. Para aceptar una petición, el servidor exige que lleguen los dos y que correspondan entre sí y al usuario autenticado.

El token queda asociado a la identidad del usuario, por eso la SPA tiene que pedir uno nuevo después de iniciar sesión.

**Por qué esa cookie no es la de sesión**

- **No autentica a nadie.** Presentar solo el `XSRF-TOKEN` no da acceso a nada: sin la cookie de sesión la petición es anónima.
- **No sirve sola.** El valor únicamente es útil devuelto en el header `X-XSRF-TOKEN` y acompañado de las otras dos cookies.

**Por qué es aceptable que JavaScript la lea**

Justamente esa es su función. La defensa se apoya en que **solo el código que corre en el origen de la aplicación** puede leer sus cookies y copiar el valor a un header. Un sitio externo puede lograr que el navegador envíe las cookies, pero no puede leerlas. Que la SPA pueda leer el token es lo que le permite demostrar que la petición nace en ella.

La cookie de sesión, en cambio, sigue siendo `HttpOnly`: esa sí es una credencial y ningún script debe verla.

---

## 4. Cambio de email con PUT en lugar de GET

```csharp
// PUT /api/account/email
// Body (JSON): { "value": "nuevo@correo.com" }
[HttpPut("email")]
public async Task<IActionResult> ChangeEmail([FromBody] ChangeEmailDto dto)
{
    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    await _db.SetEmailAsync(userId!, dto.Value);
    return NoContent();
}

public record ChangeEmailDto([Required, EmailAddress] string Value);
```

Un GET nunca debe modificar datos: los navegadores, los proxies y los buscadores los tratan como operaciones de solo lectura que se pueden repetir, precargar o guardar en caché. Al pasar a PUT, la acción queda cubierta por el filtro global y por `SameSite=Lax`, y el nuevo email deja de quedar en el historial y en los logs de acceso como parte de la URL.

Las otras dos acciones (`transfer` y `password`) no necesitan cambios en su código: al ser POST quedan protegidas por el filtro global.

Como mejora adicional, las operaciones que cambian el email o la contraseña deberían pedir la contraseña actual.

---

## 5. Cómo Angular completa el circuito

Con `provideHttpClient(withXsrfConfiguration({ cookieName: 'XSRF-TOKEN', headerName: 'X-XSRF-TOKEN' }))` (que además son los nombres por defecto), `HttpClient` hace lo siguiente en cada petición:

1. Lee la cookie `XSRF-TOKEN` del documento.
2. Si existe, copia su valor al header `X-XSRF-TOKEN`.
3. El servidor compara ese header con su propia cookie antiforgery y con el usuario autenticado.

**A qué peticiones agrega el header**

- A las que modifican estado: POST, PUT, PATCH y DELETE.
- Dirigidas a **URLs relativas**, es decir, al mismo origen desde el que se sirvió la aplicación.

**Cuándo no lo agrega**

- En peticiones GET y HEAD.
- En peticiones a **URLs absolutas**, aunque apunten a un dominio propio. Es deliberado: evita enviarle el token a un tercero.
- Si la cookie no existe (la SPA todavía no llamó al endpoint del punto 3).
- Si la petición no se hace con `HttpClient` (por ejemplo, con `fetch` directo).

**Si la API vive en otro dominio**

El mecanismo automático deja de funcionar por dos motivos: el interceptor no actúa sobre URLs absolutas, y la SPA no puede leer con `document.cookie` una cookie que pertenece a otro dominio. Hay que resolverlo a mano:

- La API entrega el token en el **cuerpo** o en un header de la respuesta del endpoint de token.
- La SPA lo guarda en memoria y un interceptor propio lo agrega como `X-XSRF-TOKEN` en las peticiones que modifican estado hacia ese dominio, con `withCredentials: true`.
- La API configura CORS con el origen exacto de la SPA, `AllowCredentials` y el header `X-XSRF-TOKEN` entre los permitidos.
- Si los dos dominios no pertenecen al mismo sitio, la cookie de sesión necesita `SameSite=None; Secure`. En ese escenario `SameSite` ya no protege y el token pasa a ser la defensa principal.

Siempre que se pueda, es más simple y más seguro servir la SPA y la API bajo el mismo origen (por ejemplo, con un proxy inverso).

---

## 6. Por qué el atacante no puede leer ni adivinar el token

- **No puede leerlo.** La política del mismo origen impide que el código de un sitio lea las cookies o las respuestas de otro. Su página puede provocar peticiones hacia la API, pero no ver lo que la API devuelve ni lo que el navegador tiene guardado para ella.
- **No puede adivinarlo.** Es un valor largo, generado con un generador criptográfico y ligado al usuario y a su cookie antiforgery. No se repite entre usuarios ni se puede calcular.
- **No puede enviarlo aunque lo tuviera.** Un formulario HTML no permite agregar headers personalizados, y una petición con `fetch` que los incluya requiere un preflight CORS que la API rechaza para orígenes que no son el suyo.

**Si el servidor validara solo que el header exista**

La protección quedaría reducida a "las peticiones de otros sitios no pueden llevar headers personalizados". Eso es cierto para un formulario HTML, pero toda la seguridad pasaría a depender de la configuración de CORS: cualquier valor sería aceptado, así que bastaría con una política CORS demasiado permisiva, o con cualquier cliente que no sea un navegador, para cumplir el requisito. El header ya no probaría nada sobre **quién** originó la petición. Lo que hace sólida la defensa es que el valor recibido tiene que coincidir con uno que el servidor emitió para ese usuario.

---

## 7. Bonus: validación del header `Origin`

```csharp
var allowedOrigins = new HashSet<string>(StringComparer.OrdinalIgnoreCase)
{
    "https://app.bitsion.example"
};

app.Use(async (context, next) =>
{
    var method = context.Request.Method;
    var modifiesState = !(HttpMethods.IsGet(method) || HttpMethods.IsHead(method) ||
                          HttpMethods.IsOptions(method) || HttpMethods.IsTrace(method));

    if (modifiesState)
    {
        var origin = context.Request.Headers.Origin.ToString();

        // Si el navegador informa el origen y no es el propio, se rechaza.
        if (!string.IsNullOrEmpty(origin) && !allowedOrigins.Contains(origin))
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            return;
        }
    }

    await next();
});
```

Se registra antes de `UseAuthentication`. Los navegadores envían `Origin` en las peticiones que modifican estado, y el código de una página no puede falsificarlo.

**Qué cubre que el token no cubre**

- **Peticiones anteriores a que exista un token**, como el propio login. Sin sesión todavía no hay token asociado a un usuario, y un login forzado desde otro sitio es un ataque posible.
- **Fallas en el manejo del token:** un endpoint excluido por error con `[IgnoreAntiforgeryToken]`, o un token expuesto por otra vía. El control de origen no depende de ningún secreto.
- **Subdominios.** Un subdominio comprometido puede, en algunos esquemas, escribir cookies para el dominio padre. El header `Origin` indica el origen exacto de la petición, subdominio incluido.

Es una capa barata e independiente. No reemplaza al token: las peticiones sin `Origin` (clientes que no son navegadores) las sigue decidiendo el token.

## Referencias

- [Prevenir ataques XSRF/CSRF en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/anti-request-forgery)
- [Angular: guía de seguridad (XSRF)](https://angular.dev/best-practices/security)
- [OWASP Cheat Sheet: CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
