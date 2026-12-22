# Módulo III · Objetivo 3 — Auditoría de implementación 2FA en ASP.NET Core

## 1. Vulnerabilidad que permite intentos ilimitados

El endpoint `verify-otp` **no lleva ninguna cuenta de los intentos fallidos**:

```csharp
// Verificar OTP
if (user.PhoneNumber != request.Code)
    return Unauthorized("Código incorrecto");
```

Cuando el código es incorrecto solo responde 401. No incrementa un contador, no bloquea la cuenta, no invalida el código y no aplica ninguna demora ni límite de peticiones. El mismo código sigue siendo válido indefinidamente (no tiene vencimiento), así que se puede probar un valor tras otro hasta acertar.

Otras debilidades del mismo código que agravan el problema:

| Debilidad | Dónde |
|---|---|
| El código tiene solo 4 dígitos | `Random.Shared.Next(0, 10000).ToString("D4")` |
| Se genera con `Random.Shared`, que no es un generador criptográfico | Misma línea |
| No vence nunca ni se invalida después de usarse | No hay fecha de expiración; tras un acierto el valor queda guardado |
| Se guarda en texto plano, reutilizando el campo `PhoneNumber` | `user.PhoneNumber = otp;` |
| `verify-otp` identifica al usuario solo por el email | No comprueba que quien llama haya pasado antes el paso de la contraseña |
| El login tampoco limita los intentos de contraseña | `Login` |

---

## 2. Combinaciones posibles del OTP

Cuatro dígitos decimales: 10 × 10 × 10 × 10 = **10.000 combinaciones** (de 0000 a 9999).

---

## 3. Tiempo para probarlas todas a 10 solicitudes por segundo

10.000 ÷ 10 = **1.000 segundos ≈ 16 minutos y 40 segundos** en el peor caso.

En promedio se acierta al recorrer la mitad: unos **8 minutos y 20 segundos**. Como el código no vence, ese tiempo alcanza.

Para comparar, con un código de 6 dígitos y un máximo de 5 intentos por código, la probabilidad de acertar es de 5 en 1.000.000.

---

## 4. Código modificado para limitar los intentos fallidos

Se reemplaza el OTP casero por los mecanismos de ASP.NET Core Identity, que ya resuelven la generación del código, su vencimiento y el bloqueo por intentos fallidos.

### Configuración (`Program.cs`)

```csharp
builder.Services
    .AddIdentityCore<IdentityUser>(options =>
    {
        options.Lockout.MaxFailedAccessAttempts = 5;
        options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
        options.Lockout.AllowedForNewUsers = true;
    })
    .AddEntityFrameworkStores<AppDbContext>()
    .AddDefaultTokenProviders();   // proveedor de códigos por email
```

### `AuthController.cs`

```csharp
[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private const string GenericOtpError = "Código incorrecto o vencido";

    private readonly UserManager<IdentityUser> _userManager;
    private readonly IJwtService _jwtService;
    private readonly IEmailService _emailService;
    private readonly ILogger<AuthController> _logger;

    public AuthController(
        UserManager<IdentityUser> userManager,
        IJwtService jwtService,
        IEmailService emailService,
        ILogger<AuthController> logger)
    {
        _userManager = userManager;
        _jwtService = jwtService;
        _emailService = emailService;
        _logger = logger;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user == null)
            return Unauthorized();

        // Cuenta bloqueada: no se evalúa nada más.
        if (await _userManager.IsLockedOutAsync(user))
            return Unauthorized();

        if (!await _userManager.CheckPasswordAsync(user, request.Password))
        {
            // Los fallos de contraseña también cuentan.
            await _userManager.AccessFailedAsync(user);
            return Unauthorized();
        }

        // Código de 6 dígitos con vencimiento, generado por Identity.
        // No se guarda en ningún campo del usuario.
        var otp = await _userManager.GenerateTwoFactorTokenAsync(
            user, TokenOptions.DefaultEmailProvider);

        await _emailService.SendAsync(user.Email!, otp);

        return Ok(new
        {
            message = "Se envió un código de verificación",
            requiresTwoFactor = true
        });
    }

    [HttpPost("verify-otp")]
    public async Task<IActionResult> VerifyOtp(VerifyOtpRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user == null)
            return Unauthorized(GenericOtpError);

        // 1. Si la cuenta está bloqueada, el código ni se evalúa.
        if (await _userManager.IsLockedOutAsync(user))
            return Unauthorized(GenericOtpError);

        // 2. Verificación del código.
        var valid = await _userManager.VerifyTwoFactorTokenAsync(
            user, TokenOptions.DefaultEmailProvider, request.Code);

        if (!valid)
        {
            // 3. Cada fallo incrementa el contador. Al llegar al máximo
            //    configurado, Identity bloquea la cuenta por 15 minutos.
            await _userManager.AccessFailedAsync(user);

            _logger.LogWarning(
                "Segundo factor fallido. Usuario={UserId} Ip={Ip}",
                user.Id, HttpContext.Connection.RemoteIpAddress);

            return Unauthorized(GenericOtpError);
        }

        // 4. Acierto: se reinicia el contador y recién ahí se emite el JWT.
        await _userManager.ResetAccessFailedCountAsync(user);

        var token = _jwtService.GenerateToken(user);
        return Ok(new { access_token = token });
    }
}
```

**Qué cambia**

- **Intentos limitados.** Con 5 fallos la cuenta se bloquea 15 minutos, y mientras está bloqueada los códigos no se evalúan. Recorrer las combinaciones deja de ser viable.
- **El código vence solo** a los pocos minutos y tiene 6 dígitos (un millón de combinaciones en lugar de diez mil).
- **El código ya no se guarda** en `PhoneNumber` ni en ningún otro campo: Identity lo deriva y lo valida a partir del sello de seguridad del usuario.
- **La respuesta de error es siempre la misma**, exista o no el usuario, esté o no bloqueado.
- **Los fallos quedan registrados** en el log, sin incluir el código ingresado.

---

## 5. Protecciones adicionales contra ataques automatizados

- **Rate limiting por IP** en `login` y `verify-otp` con el middleware de ASP.NET Core (`AddRateLimiter`), independiente del bloqueo por cuenta.
- **Vincular el segundo paso con el primero.** Al aprobar la contraseña, el servidor entrega un ticket temporal (firmado, de pocos minutos, de un solo uso) que `verify-otp` exige. Así nadie puede llamar a `verify-otp` conociendo solo el email.
- **Invalidar el código después de un acierto** y cuando se pide uno nuevo, para que no pueda reutilizarse.
- **Límite de reenvíos** del código por cuenta, para que el endpoint no sirva para inundar de correos a un usuario.
- **CAPTCHA adaptativo** después de los primeros fallos.
- **Avisar al usuario** cuando su cuenta acumula segundos factores fallidos o queda bloqueada: es una señal de que alguien ya tiene su contraseña.
- **Preferir un segundo factor más fuerte** que un código por email: aplicación autenticadora (TOTP) o passkeys/WebAuthn, que además resisten el phishing.
- **Monitoreo y alertas** sobre la tasa de fallos de segundo factor por cuenta y global.
- Si por algún motivo se mantiene un código propio: generarlo con `RandomNumberGenerator`, guardarlo como hash con fecha de vencimiento y compararlo con `CryptographicOperations.FixedTimeEquals`.
