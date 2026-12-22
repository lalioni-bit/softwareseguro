# Módulo I · Objetivo 1 — Mapeo de arquitectura lógica (ASP.NET Core)

**Aplicación de referencia:** aplicación de ejemplo con el stack típico de Bitsion: SPA (Angular o React) que consume una Web API en ASP.NET Core, la cual accede a SQL Server mediante Entity Framework Core. No incluye información de ningún proyecto real.

**Caso que se sigue:** el usuario completa el formulario "Nuevo cliente" y presiona Guardar (`POST /api/clientes`).

---

## 1. Diagrama: el viaje del dato

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant B as Navegador (SPA Angular o React)
    participant P as Proxy inverso (IIS, Nginx o App Service)
    participant K as Kestrel y pipeline de middleware
    participant C as Controller y servicio
    participant E as EF Core (DbContext)
    participant D as SQL Server

    U->>B: Completa el formulario y guarda
    B->>P: HTTPS POST /api/clientes con JSON y credencial (cookie o Bearer)
    Note over B,P: Tramo 1 - Internet, cifrado con TLS
    P->>K: Reenvía la petición y agrega X-Forwarded-For y X-Forwarded-Proto
    Note over P,K: Tramo 2 - red interna, HTTP plano o TLS según la configuración
    K->>K: ForwardedHeaders, HSTS, HttpsRedirection, Routing, CORS, Authentication, Authorization
    K->>C: Endpoint elegido, model binding y validación del DTO
    C->>E: Agrega la entidad y llama a SaveChangesAsync
    E->>D: INSERT parametrizado
    Note over E,D: Tramo 3 - conexión a la base, cifrada con Encrypt=True
    D-->>E: Fila insertada
    E-->>C: Entidad con su Id
    C-->>K: 201 Created con el DTO de salida
    K-->>P: La respuesta recorre el pipeline en orden inverso
    P-->>B: HTTPS 201
    B-->>U: Actualiza la vista
```

### Paso a paso

1. **Frontend.** El componente arma un objeto con los campos del formulario y lo envía con `HttpClient` (Angular) o `fetch`/`axios` (React). El navegador adjunta la credencial: la cookie de sesión, o el JWT en el header `Authorization`.
2. **Tramo navegador → borde.** La petición viaja por Internet dentro de un túnel TLS. Nadie en el medio puede leerla ni modificarla.
3. **Proxy inverso.** Termina el TLS, y reenvía la petición a Kestrel agregando los headers `X-Forwarded-*` con el esquema y la IP originales.
4. **Pipeline de middleware.** Kestrel recibe la petición y la pasa por cada middleware en el orden en que fue registrado (sección 2).
5. **Endpoint.** El framework elige el controller y la acción, convierte el JSON en un DTO (model binding) y lo valida. El controller llama al servicio de aplicación.
6. **EF Core.** El servicio agrega la entidad al `DbContext` y llama a `SaveChangesAsync()`. EF Core genera un `INSERT` con parámetros: el dato del usuario viaja como valor, nunca como parte del texto SQL.
7. **SQL Server.** Ejecuta la sentencia y devuelve el resultado.
8. **Vuelta.** La respuesta recorre el camino inverso: el controller devuelve `201 Created`, los middlewares agregan sus cabeceras y el proxy la cifra de nuevo hacia el navegador.

---

## 2. Pipeline de middleware y por qué importa el orden

```mermaid
flowchart TD
    A["Petición entrante en Kestrel"] --> B["UseForwardedHeaders"]
    B --> C["UseExceptionHandler y UseHsts"]
    C --> D["UseHttpsRedirection"]
    D --> E["UseRouting"]
    E --> F["UseCors"]
    F --> G["UseAuthentication"]
    G --> H["UseAuthorization"]
    H --> I["Endpoint: controller y acción"]
    I --> J["EF Core: DbContext"]
    J --> K[("SQL Server")]
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders =
        ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    // Solo se confía en el proxy propio
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));
});

var app = builder.Build();

app.UseForwardedHeaders();           // 1. restaura esquema e IP reales

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/error");
    app.UseHsts();                   // 2. cabecera Strict-Transport-Security
}

app.UseHttpsRedirection();           // 3. redirige HTTP a HTTPS
app.UseRouting();                    // 4. elige el endpoint
app.UseCors("spa");                  // 5. política CORS para el origen de la SPA
app.UseAuthentication();             // 6. ¿quién sos?
app.UseAuthorization();              // 7. ¿podés hacer esto?

app.MapControllers();
app.Run();
```

Cada middleware decide si pasa la petición al siguiente o la corta ahí mismo. Por eso el orden de registro define el comportamiento:

| Middleware | Qué hace | Por qué va en ese lugar |
|---|---|---|
| `UseForwardedHeaders` | Lee `X-Forwarded-For` y `X-Forwarded-Proto` y corrige `Request.Scheme` y la IP remota | Tiene que ir primero: todos los que siguen toman decisiones según el esquema y la IP |
| `UseHsts` | Agrega `Strict-Transport-Security` para que el navegador use siempre HTTPS con este dominio | Solo se emite en respuestas HTTPS, así que necesita el esquema ya corregido. No se usa en desarrollo |
| `UseHttpsRedirection` | Redirige las peticiones HTTP a HTTPS | Va antes de cualquier middleware que procese datos, para que nada se atienda por HTTP |
| `UseRouting` | Determina qué endpoint atiende la petición | Authorization necesita saber qué endpoint se eligió para leer sus atributos `[Authorize]` |
| `UseCors` | Responde el preflight y agrega las cabeceras CORS | Después de Routing y antes de Authentication: el preflight `OPTIONS` no lleva credenciales y no debe ser rechazado |
| `UseAuthentication` | Valida la cookie o el JWT y arma `HttpContext.User` | Antes de Authorization |
| `UseAuthorization` | Evalúa `[Authorize]`, roles y políticas contra `HttpContext.User` | Después de Authentication |

**Qué pasa si se invierte el orden.** Si `UseAuthorization` se registra antes que `UseAuthentication`, la autorización se evalúa cuando todavía no hay un usuario identificado: todas las peticiones a endpoints protegidos se tratan como anónimas y fallan, aunque el token sea válido. El error inverso es más grave: un middleware que sirve contenido sensible y queda registrado antes de `UseAuthorization` responde sin ningún control de acceso.

---

## 3. Dónde ocurre la protección HTTPS y dónde termina el TLS

HTTPS protege **cada conexión por separado**, no el viaje completo. En el diagrama hay tres tramos:

| Tramo | Protección |
|---|---|
| 1. Navegador → borde (Internet) | TLS. Acá es donde HTTPS protege al usuario |
| 2. Proxy inverso → Kestrel (red interna) | Depende de la configuración: muchas veces HTTP plano |
| 3. API → SQL Server | TLS propio de la conexión a la base (`Encrypt=True` en la cadena de conexión) |

El TLS del tramo 1 termina en el **primer servidor que tiene el certificado**:

- **Kestrel como servidor de borde.** El certificado se configura en Kestrel y el túnel llega hasta el proceso de la aplicación. No existe el tramo 2.
- **Proxy inverso delante de la aplicación.** El TLS termina en el proxy, que abre una conexión nueva hacia Kestrel:
  - **IIS:** el certificado está en el binding del sitio. En el modelo *in-process* la aplicación corre dentro del proceso de IIS, así que no hay salto de red intermedio. En *out-of-process*, IIS reenvía a Kestrel por `localhost`.
  - **Nginx:** termina el TLS y reenvía con `proxy_pass`, normalmente a `http://localhost:5000`.
  - **Azure App Service:** el TLS termina en los front-ends de la plataforma, y la petición llega a la aplicación por HTTP con el header `X-Forwarded-Proto: https`.

---

## 4. Riesgo si el tramo proxy → Kestrel viaja en HTTP plano

**Riesgo de confidencialidad e integridad.** En ese tramo la petición viaja en texto claro. Cualquier equipo con acceso a ese segmento de red (un servidor vecino comprometido, un dispositivo de red mal configurado) puede leer o alterar credenciales, cookies de sesión, tokens y datos personales. El candado del navegador solo garantiza el tramo 1.

**Efectos sobre la propia aplicación.** Kestrel ve una petición HTTP que viene de la IP del proxy, y sin corrección:

- `Request.Scheme` vale `http`: `UseHttpsRedirection` puede entrar en un bucle de redirecciones y las URLs absolutas que genera la aplicación (por ejemplo el `redirect_uri` de un login con OpenID Connect) salen con `http://`.
- `UseHsts` no agrega su cabecera, porque solo lo hace en peticiones HTTPS.
- Las cookies configuradas con `CookieSecurePolicy.SameAsRequest` se emiten sin el flag `Secure`.
- La IP del cliente es siempre la del proxy: los logs de auditoría, el rate limiting y los bloqueos por IP dejan de servir.

### Para qué sirve ForwardedHeaders

El proxy anota los datos originales en `X-Forwarded-For` (IP del cliente) y `X-Forwarded-Proto` (esquema). El middleware `ForwardedHeaders` lee esos headers y reescribe `HttpContext.Connection.RemoteIpAddress` y `Request.Scheme`, de modo que el resto del pipeline trabaje con los valores reales.

Dos aclaraciones:

- **Hay que limitar en quién se confía.** Esos headers son texto que cualquiera puede enviar. Con `KnownProxies` o `KnownNetworks` se aceptan solo cuando la conexión viene del proxy propio; si no, un cliente podría falsificar su IP para evadir el rate limiting o ensuciar la auditoría.
- **No cifra nada.** Corrige lo que la aplicación *cree* sobre la petición, pero el tramo sigue en texto claro. Para protegerlo hay que usar TLS también entre el proxy y Kestrel, o dejar ambos en el mismo equipo comunicándose por `localhost`, o aislar esa red.

---

## Referencias

- [Middleware de ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Configurar ASP.NET Core para trabajar con servidores proxy y equilibradores de carga (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer)
- [Exigir HTTPS en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/enforcing-ssl)
