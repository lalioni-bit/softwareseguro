# Módulo VI · Objetivo 6 — Cliente HTTP seguro: listas blancas y validación de IP (SSRF)

## 1. Vulnerabilidades SSRF del controlador

Los dos endpoints hacen que **el servidor** se conecte a una URL que controla el usuario, sin validarla.

- **(A) `ImportAvatar`:** `await _http.GetAsync(dto.Url)` descarga cualquier URL y además **devuelve el cuerpo crudo** al cliente, así que es una SSRF con respuesta visible.
- **(B) `RegisterWebhook`:** `await _http.PostAsync(dto.Url, ...)` hace una petición a cualquier destino y devuelve el estado y el cuerpo: también visible.

**Peticiones de ejemplo** (de demostración):

Hacia el endpoint de metadatos de la nube:

```http
POST /api/import/avatar
Content-Type: application/json

{ "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/" }
```

Hacia un servicio interno:

```http
POST /api/import/webhook
Content-Type: application/json

{ "url": "http://10.0.0.5:8080/admin" }
```

En el primer caso, la respuesta del endpoint reenvía el contenido de metadatos; en el segundo, el estado y el cuerpo del panel interno.

## 2. Qué hace de peligroso `HttpClient` por defecto

| Comportamiento por defecto | Cómo permite saltear una validación ingenua |
|---|---|
| **Sigue las redirecciones automáticamente** | Se valida una URL pública "buena"; ese servidor responde `302` hacia `http://169.254.169.254/...` y `HttpClient` sigue el salto sin revalidar |
| **Acepta cualquier esquema que soporte** | Además de `https`, admite `http`; según el entorno pueden colarse otros. Una validación que solo mira el host y no el esquema deja pasar destinos no previstos |
| **Resuelve el DNS al momento de conectar** | Se valida el nombre, se resuelve a una IP pública para chequear, y al conectar `HttpClient` **vuelve a resolver**: entre los dos momentos el atacante cambia el registro DNS a una IP interna (DNS rebinding) |

## 3. `UrlGuard` con lista blanca y validación de IP

```csharp
using System.Net;
using System.Net.Sockets;

public class UrlGuard
{
    private readonly HashSet<string> _allowedHosts;

    public UrlGuard(IConfiguration config)
    {
        _allowedHosts = config.GetSection("Outbound:AllowedHosts")
            .Get<string[]>()!.ToHashSet(StringComparer.OrdinalIgnoreCase);
    }

    /// Valida la URL y devuelve la IP pública ya resuelta a la que se debe conectar.
    public async Task<IPAddress> ValidateAsync(string rawUrl, CancellationToken ct)
    {
        // (a) URL absoluta y esquema https.
        if (!Uri.TryCreate(rawUrl, UriKind.Absolute, out var uri) ||
            uri.Scheme != Uri.UriSchemeHttps)
            throw new SecurityException("La URL debe ser https absoluta.");

        // (b) Sin credenciales embebidas (https://interno@evil / user:pass@...).
        if (!string.IsNullOrEmpty(uri.UserInfo))
            throw new SecurityException("La URL no puede incluir credenciales.");

        // (c) Host en la lista blanca.
        if (!_allowedHosts.Contains(uri.Host))
            throw new SecurityException("Host no permitido.");

        // (d) Resolver el DNS y exigir que TODAS las IPs sean públicas.
        var addresses = await Dns.GetHostAddressesAsync(uri.Host, ct);
        if (addresses.Length == 0)
            throw new SecurityException("El host no resuelve.");

        foreach (var ip in addresses)
        {
            if (!IsPublic(Normalize(ip)))
                throw new SecurityException($"El host resuelve a una IP no pública: {ip}");
        }

        // Se devuelve una IP ya validada para conectarse a ESA (ver punto 4 y 5).
        return Normalize(addresses[0]);
    }

    // (e) IPv6 mapeada a IPv4 (::ffff:127.0.0.1) -> 127.0.0.1 antes de comprobar.
    private static IPAddress Normalize(IPAddress ip) =>
        ip.IsIPv4MappedToIPv6 ? ip.MapToIPv4() : ip;

    private static bool IsPublic(IPAddress ip)
    {
        if (IPAddress.IsLoopback(ip))                 return false; // 127.0.0.0/8, ::1
        if (ip.AddressFamily == AddressFamily.InterNetwork)
        {
            var b = ip.GetAddressBytes();
            if (b[0] == 10)                           return false; // 10.0.0.0/8
            if (b[0] == 172 && b[1] >= 16 && b[1] <= 31) return false; // 172.16.0.0/12
            if (b[0] == 192 && b[1] == 168)           return false; // 192.168.0.0/16
            if (b[0] == 169 && b[1] == 254)           return false; // link-local
            if (b[0] == 100 && b[1] >= 64 && b[1] <= 127) return false; // CGNAT 100.64/10
            if (b[0] == 0)                            return false; // 0.0.0.0/8
            if (b[0] >= 224)                          return false; // multicast / reservado
        }
        else if (ip.AddressFamily == AddressFamily.InterNetworkV6)
        {
            if (ip.IsIPv6LinkLocal)                   return false; // fe80::/10
            if (ip.IsIPv6Multicast)                   return false;
            var b = ip.GetAddressBytes();
            if ((b[0] & 0xFE) == 0xFC)                return false; // unique-local fc00::/7
        }
        return true;
    }
}
```

`SecurityException` es ilustrativa; puede ser una excepción propia que el controller traduzca a un `400` genérico.

## 4. `HttpClient` seguro en `Program.cs`

```csharp
builder.Services.AddSingleton<UrlGuard>();

builder.Services.AddHttpClient("outbound")
    .ConfigureHttpClient(c =>
    {
        c.Timeout = TimeSpan.FromSeconds(5);                 // timeout corto
        c.MaxResponseContentBufferSize = 5 * 1024 * 1024;   // tope de 5 MB
    })
    .ConfigurePrimaryHttpMessageHandler(sp =>
    {
        var guard = sp.GetRequiredService<UrlGuard>();

        return new SocketsHttpHandler
        {
            AllowAutoRedirect = false,   // no seguir redirecciones (punto 2)

            // Conectar SIEMPRE a la IP ya validada, sin volver a resolver el nombre.
            ConnectCallback = async (context, ct) =>
            {
                var host = context.DnsEndPoint.Host;
                var port = context.DnsEndPoint.Port;

                var ip = await guard.ValidateAsync($"https://{host}:{port}", ct);

                var socket = new Socket(SocketType.Stream, ProtocolType.Tcp)
                    { NoDelay = true };
                try
                {
                    await socket.ConnectAsync(new IPEndPoint(ip, port), ct);
                    return new NetworkStream(socket, ownsSocket: true);
                }
                catch
                {
                    socket.Dispose();
                    throw;
                }
            }
        };
    });
```

Con `AllowAutoRedirect = false`, si un destino responde con un `3xx` la aplicación no lo sigue sola: si hubiera que soportar redirecciones, se valida cada `Location` con `UrlGuard` antes de pedirla.

## 5. La ventana TOCTOU y cómo la cierra `ConnectCallback`

**TOCTOU (Time Of Check to Time Of Use).** Si se valida la URL resolviendo su DNS y después se le pasa el nombre a `HttpClient`, hay dos resoluciones distintas:

1. **Check:** `UrlGuard` resuelve `host` → IP pública → aprueba.
2. **Use:** `HttpClient` **vuelve a resolver** `host` al conectar.

Entre (1) y (2) el atacante, que controla el DNS de su dominio, cambia el registro de la IP pública a `169.254.169.254`. La validación aprobó una IP y la conexión usó otra: eso es **DNS rebinding**.

`ConnectCallback` cierra la ventana porque **la validación y la conexión usan la misma IP**: `UrlGuard.ValidateAsync` resuelve y aprueba una IP, y el socket se conecta exactamente a **esa** IP (`new IPEndPoint(ip, port)`), sin una segunda resolución del nombre. Ya no hay dos momentos distintos que puedan diferir.

## 6. Qué devuelve el endpoint

```csharp
[HttpPost("avatar")]
public async Task<IActionResult> ImportAvatar([FromBody] ImportDto dto, CancellationToken ct)
{
    var client = _httpFactory.CreateClient("outbound");

    HttpResponseMessage resp;
    try
    {
        resp = await client.GetAsync(dto.Url, ct);
    }
    catch
    {
        // Mismo error para "rechazada", "timeout", "no permitida": no se distingue.
        return BadRequest("No se pudo importar la imagen.");
    }

    // Validar que sea una imagen: Content-Type y firma de bytes.
    var contentType = resp.Content.Headers.ContentType?.MediaType ?? "";
    var allowed = new[] { "image/png", "image/jpeg", "image/gif", "image/webp" };
    if (!allowed.Contains(contentType))
        return BadRequest("No se pudo importar la imagen.");

    var bytes = await resp.Content.ReadAsByteArrayAsync(ct);
    if (!TieneFirmaDeImagen(bytes))     // magic numbers: PNG 89 50 4E 47, JPEG FF D8 FF, ...
        return BadRequest("No se pudo importar la imagen.");

    // No se reenvía el cuerpo crudo: se guarda y se sirve desde el propio dominio,
    // o se devuelve solo lo necesario, nunca lo que respondió el destino tal cual.
    var url = await _avatarStore.GuardarAsync(bytes, contentType, ct);
    return Ok(new { url });
}
```

**No reenviar el cuerpo crudo** evita que, si una validación fallara, el endpoint se convierta en un proxy que entrega la respuesta de un servicio interno. Se valida que sea realmente una imagen (tipo declarado **y** firma de bytes, porque el `Content-Type` se puede falsear) y se devuelve una referencia propia.

**Por qué conviene distinguir lo mínimo entre errores.** Si el endpoint respondiera distinto según "conexión rechazada", "timeout" o "host no permitido", el atacante usaría esas diferencias para **mapear la red interna**: un puerto cerrado rechaza rápido, uno filtrado agota el tiempo, uno abierto responde. Un único mensaje genérico le quita esa fuente de información.

## 7. Por qué las defensas de red siguen siendo necesarias

Aunque el código valide bien, hay que sumar defensas de red por **defensa en profundidad**:

- **Firewall de salida (egress).** Si la máquina de la aplicación tiene bloqueado el acceso a los rangos internos y al endpoint de metadatos, un error en el código, una dependencia vulnerable o un caso no contemplado no alcanzan esos destinos.
- **Segmentación de red.** Que el servidor expuesto no comparta red con bases de datos y paneles internos reduce lo que una SSRF puede tocar.
- **IMDSv2 en la nube** (Objetivo 9). Exige un token por `PUT` con header propio, lo que frena las SSRF que solo permiten un `GET` simple contra el endpoint de metadatos.

El código es la primera línea, pero una sola falla lo atraviesa; las defensas de red limitan el daño cuando eso pasa.

## Referencias

- [OWASP Cheat Sheet: SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [HttpClient e IHttpClientFactory (Microsoft Learn)](https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory)
- [SocketsHttpHandler.ConnectCallback (Microsoft Learn)](https://learn.microsoft.com/dotnet/api/system.net.http.socketshttphandler.connectcallback)
