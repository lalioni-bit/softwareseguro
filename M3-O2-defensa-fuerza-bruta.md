# Módulo III · Objetivo 2 — Defensa contra fuerza bruta y abuso de credenciales

**Criterio general.** Ningún control alcanza solo. La defensa se arma en capas: frenar la velocidad de los intentos, hacer que adivinar la contraseña no alcance para entrar (MFA) y detectar el ataque mientras ocurre. Cada capa tiene que cuidar además que el propio mecanismo de defensa no se convierta en una forma de dejar sin servicio a los usuarios legítimos.

---

## 1. ¿Limitarías la cantidad de intentos fallidos? ¿Cómo y durante cuánto tiempo?

Sí, con dos contadores independientes:

- **Por cuenta:** después de 5 intentos fallidos consecutivos, bloqueo temporal de 15 minutos. Si los fallos continúan después del desbloqueo, la espera crece (15, 30, 60 minutos). El contador vuelve a cero con un inicio de sesión correcto.
- **Por IP:** un límite de peticiones al endpoint de login (por ejemplo 10 por minuto), que responde `429 Too Many Requests` al superarlo.

El bloqueo es siempre **temporal y se levanta solo**. Con 5 intentos cada 15 minutos, un atacante puede probar unas 480 contraseñas por día contra una cuenta, lo que vuelve inviable recorrer un diccionario.

En ASP.NET Core Identity el bloqueo por cuenta ya viene implementado:

```csharp
builder.Services.Configure<IdentityOptions>(options =>
{
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    options.Lockout.AllowedForNewUsers = true;
});

// En el login hay que pedir explícitamente que los fallos cuenten:
var result = await _signInManager.PasswordSignInAsync(
    email, password, isPersistent: false, lockoutOnFailure: true);
```

Y el límite por IP se resuelve con el middleware de rate limiting:

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("login", httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: httpContext.Connection.RemoteIpAddress?.ToString() ?? "desconocida",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 10,
                Window = TimeSpan.FromMinutes(1),
                QueueLimit = 0
            }));
});

app.UseRateLimiter();

[HttpPost("login")]
[EnableRateLimiting("login")]
public async Task<IActionResult> Login(LoginRequest request) { /* ... */ }
```

Si la aplicación está detrás de un proxy inverso, la IP real solo está disponible si `ForwardedHeaders` está bien configurado (Módulo I, Objetivo 1); de lo contrario todos los usuarios compartirían el mismo contador.

---

## 2. ¿Bloquearías la cuenta, la IP o implementarías otra estrategia?

Una combinación, porque cada opción por separado tiene un punto débil:

| Estrategia | Qué frena | Punto débil |
|---|---|---|
| Bloquear la cuenta | Muchos intentos contra un mismo usuario | Permite dejar sin acceso a un tercero a propósito (ver punto 5) |
| Bloquear la IP | Muchos intentos desde un mismo origen | Castiga a todos los usuarios detrás de un mismo NAT (una oficina entera) y no sirve contra ataques repartidos entre muchas IP |
| Demora progresiva | Baja la velocidad sin cortar el acceso | Por sí sola no detiene un ataque lento y paciente |

La estrategia elegida:

1. Bloqueo temporal y demora progresiva por cuenta.
2. Rate limiting por IP.
3. CAPTCHA adaptativo cuando hay señales de automatización (punto 4).
4. **MFA** como control de fondo: aunque la contraseña se adivine o se filtre, no alcanza para entrar.
5. Rechazar contraseñas débiles o que figuran en filtraciones conocidas al momento de crearlas o cambiarlas.

---

## 3. ¿Cómo detectarías intentos distribuidos desde distintas IP?

Cuando el ataque se reparte entre muchas IP, el contador por IP no ve nada. Hay que mirar otras dimensiones:

- **Contador por cuenta, sin importar la IP.** Diez fallos contra el mismo usuario desde diez orígenes distintos son un ataque a esa cuenta.
- **Métricas globales del endpoint de login.** Un salto en la tasa de fallos respecto del valor habitual es la señal más clara, aunque ninguna IP ni cuenta supere su límite individual.
- **Muchas cuentas con uno o dos fallos cada una en poco tiempo.** Es el patrón de quien prueba una misma contraseña común contra todos los usuarios, justamente para quedar por debajo del límite por cuenta.
- **Muchos intentos sobre usuarios que no existen.** Indica que alguien está probando listas de credenciales obtenidas de otro sitio.
- **Agrupar por algo más que la IP:** user-agent, proveedor de red (ASN), país, huella del dispositivo. Un ataque repartido suele compartir alguno de esos rasgos.
- **Anomalías por usuario:** país o dispositivo nunca vistos, o inicios de sesión desde lugares incompatibles en poco tiempo.

Estas señales se calculan sobre los logs centralizados (punto 6), con alertas automáticas al superar umbrales.

---

## 4. ¿Implementarías CAPTCHA? ¿En qué momento?

Sí, pero **adaptativo**, no en todos los inicios de sesión. Pedirlo siempre empeora la experiencia y la accesibilidad de los usuarios legítimos.

Se mostraría cuando:

- la cuenta acumula 2 o 3 intentos fallidos;
- la IP está cerca de su límite de peticiones;
- el intento viene de un dispositivo o una ubicación no habituales;
- el sistema detecta un ataque en curso (tasa global de fallos elevada).

También en los formularios que un atacante puede automatizar: recuperación de contraseña y registro.

El CAPTCHA es una capa que encarece el ataque, no un control suficiente: existen servicios que los resuelven. Por eso acompaña al rate limiting y al MFA, no los reemplaza.

---

## 5. ¿Cómo evitarías que un atacante bloquee intencionalmente la cuenta de otra persona?

Si cinco fallos bloquean una cuenta, cualquiera que conozca un email puede dejar a su dueño sin acceso. Medidas:

- **Bloqueo siempre temporal y con desbloqueo automático**, nunca permanente ni dependiente de que intervenga soporte.
- **Preferir la demora y el CAPTCHA antes que el bloqueo duro.** El atacante se frena igual y el usuario legítimo sigue pudiendo entrar.
- **Reconocer dispositivos de confianza.** Un navegador que ya inició sesión correctamente guarda una cookie que lo identifica; los intentos desde ese dispositivo no quedan sujetos al bloqueo provocado por fallos que llegan de otros orígenes.
- **Aplicar el contador a la combinación cuenta + origen** además del contador global de la cuenta, para que los fallos de un tercero no pesen igual sobre el dueño.
- **No revelar el estado de la cuenta.** El mensaje es siempre el mismo ("usuario o contraseña incorrectos"), esté bloqueada o no. Así el atacante no puede confirmar que logró el bloqueo.
- **Avisarle al usuario** por email cuando su cuenta recibe muchos intentos fallidos, con un camino para recuperar el acceso.

---

## 6. ¿Qué información registrarías para detectar y analizar estos ataques?

Por cada evento de autenticación:

- fecha y hora (UTC);
- tipo de evento: login correcto, login fallido, bloqueo, desbloqueo, desafío MFA correcto o fallido, pedido de recuperación de contraseña, cambio de contraseña;
- identificador de la cuenta, o el nombre de usuario intentado si no existe;
- IP de origen (la real, resuelta con `ForwardedHeaders`) y user-agent;
- motivo interno del fallo (usuario inexistente, contraseña incorrecta, cuenta bloqueada), aunque al cliente se le responda un mensaje genérico;
- identificador de correlación de la petición.

**Lo que nunca se registra:** contraseñas (ni las incorrectas), códigos OTP, tokens de recuperación ni tokens de sesión.

Los logs se envían a un sistema centralizado con retención definida, acceso restringido y alertas configuradas. Contienen datos personales (emails, IP), así que quedan alcanzados por la Ley 25.326.

```csharp
_logger.LogWarning(
    "Login fallido. Cuenta={UserId} Ip={Ip} Motivo={Reason}",
    user?.Id ?? "inexistente", remoteIp, reason);
```

---

## 7. ¿Qué mecanismos adicionales aplicarías para proteger la recuperación de contraseña?

La recuperación es una segunda puerta de entrada a la cuenta y tiene que estar tan protegida como el login:

- **Respuesta idéntica exista o no la cuenta** ("si el email está registrado, vas a recibir un mensaje"), con tiempos de respuesta similares, para no revelar qué emails están registrados.
- **Token de un solo uso**, generado con un generador criptográfico, largo, con vencimiento corto (15 a 60 minutos) y guardado en la base como hash. Se invalida al usarlo y cuando se emite uno nuevo. En ASP.NET Core Identity: `GeneratePasswordResetTokenAsync` y `ResetPasswordAsync`.
- **Rate limiting** de los pedidos por cuenta y por IP, y CAPTCHA en el formulario, para que no se use para inundar de correos a un usuario.
- **El enlace se envía solo al email registrado.** Nunca se envía la contraseña actual ni una nueva por correo.
- **Sin preguntas de seguridad:** sus respuestas suelen poder averiguarse.
- **La recuperación no saltea el MFA.** Si la cuenta tiene segundo factor, se lo exige también en este flujo.
- **Al completar el cambio:** se cierran todas las sesiones activas, se invalidan los tokens de recuperación pendientes y se notifica al usuario por email.
- **Misma política de contraseñas** que en el alta: longitud mínima y rechazo de contraseñas filtradas.
- **Proteger el token en tránsito:** el enlace usa HTTPS y la página de cambio lleva `Referrer-Policy: no-referrer`, para que el token de la URL no se filtre a otros sitios.

---

## Referencias

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [Limitación de velocidad en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/performance/rate-limit)
