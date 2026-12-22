# Módulo VI · Objetivo 1 — ¿Qué es CSRF? (Anatomía, SameSite y token anti-CSRF)

## 1. Definición: víctima, confianza abusada y por qué no hace falta robar la cookie

Un **CSRF (Cross-Site Request Forgery)** engaña al navegador de una víctima —que tiene una sesión abierta en un sitio— para que **envíe una petición que ella no quiso hacer** a ese sitio. El ejemplo clásico: la víctima está logueada en su banco, entra a una página del atacante, y esa página hace que su navegador mande una transferencia.

- **La víctima** es el usuario autenticado.
- **La confianza que se abusa** es la del servidor en el navegador: el servidor asume que toda petición que llega con la cookie de sesión válida fue iniciada por el usuario a propósito.
- **No hace falta robar la cookie** porque el navegador **la adjunta solo**. El atacante nunca ve la cookie ni la respuesta; solo necesita que la petición se dispare, y el navegador se encarga de acompañarla con las credenciales del sitio destino.

## 2. Relación con CWE-352 y OWASP

- **CWE-352 – Cross-Site Request Forgery.** Es el identificador propio de esta falla.
- **OWASP Top 10:** hoy queda cubierta por **A01:2021 – Broken Access Control** (antes tenía categoría propia).

Se la considera una falla de **autenticidad de la petición**, no de autenticación. El usuario está correctamente autenticado y la petición lleva una sesión válida; lo que falla es que el servidor no verifica que la petición **haya sido originada intencionalmente por el usuario desde la aplicación legítima.**

## 3. Las tres condiciones para que un CSRF sea posible

1. **Una acción relevante.** Existe una operación que al atacante le interesa provocar (transferir, cambiar el email, borrar algo).
2. **Sesión basada en cookies que el navegador envía automáticamente.** La autenticación depende de algo que viaja solo en cada petición al sitio.
3. **Parámetros predecibles.** El atacante puede armar de antemano la petición completa, porque no hay ningún valor impredecible que deba conocer.

**Si falta una, el ataque no funciona:** si no hay acción que valga la pena, no hay motivo; si la sesión no viaja sola (por ejemplo, un token en un header que el navegador no agrega por su cuenta), la petición falsa llega sin credenciales; y si hay un parámetro impredecible (un token anti-CSRF), el atacante no puede completar la petición.

## 4. SameSite: Strict, Lax y None

`SameSite` controla si la cookie viaja en peticiones originadas desde **otro** sitio.

| Valor | ¿La cookie viaja en un `<form method="POST">` de otro sitio? | Comentario |
|---|---|---|
| **Strict** | No | Tampoco viaja al llegar desde un enlace externo, lo que puede hacer que el usuario aparezca deslogueado al entrar desde un correo |
| **Lax** | No | Pero **sí** viaja en navegaciones GET de nivel superior (seguir un enlace). Es el valor por defecto de los navegadores modernos |
| **None** | Sí | Requiere además `Secure`. Necesario para escenarios cross-site legítimos, pero deja la cookie expuesta a CSRF |

**Por qué `Lax` no alcanza si un endpoint modifica datos con GET.** `Lax` bloquea la cookie en POST cross-site, pero la deja pasar en una navegación GET de nivel superior. Si una operación que cambia estado se puede disparar con un GET (`GET /cambiar-email?...`), el atacante solo tiene que lograr que la víctima **navegue** a esa URL (un enlace, una redirección), y la cookie viaja. Por eso ninguna operación que modifique datos debe usar GET.

## 5. Token anti-CSRF: Synchronizer Token y Double Submit Cookie

La defensa principal es exigir, en cada operación que modifica estado, un **valor impredecible que solo la página legítima conoce**.

- **Synchronizer Token Pattern.** El **servidor genera** el token, lo **guarda asociado a la sesión** del usuario y lo incrusta en la página (en un campo oculto o entregado a la SPA). El cliente **lo devuelve** en cada petición que modifica estado, y el servidor compara el recibido con el guardado.
- **Double Submit Cookie.** El servidor manda el token en una cookie **legible por JavaScript** y el cliente lo **repite en un header** (`X-XSRF-TOKEN`). El servidor acepta la petición si el valor del header coincide con el de la cookie. No requiere guardar estado en el servidor. Es el modelo que usa ASP.NET Core con Angular.

**Por qué un sitio atacante no puede leer el token.** Por la **same-origin policy**: el código de un sitio no puede leer las cookies ni las respuestas de otro origen. El atacante puede provocar que el navegador envíe las cookies, pero **no puede leer su contenido** para copiarlo al header o al campo del formulario. Sin el token correcto, el servidor rechaza la petición.

## 6. ¿Una API con JWT en el header está expuesta a CSRF?

- **JWT en el header `Authorization`: no es vulnerable a CSRF.** Ese header **no lo agrega el navegador solo**: lo tiene que poner el código JavaScript de la aplicación en cada petición. Una página atacante no puede hacer que el navegador adjunte ese header con el token de la víctima, así que la condición 2 no se cumple.
- **El mismo JWT guardado en una cookie: sí es vulnerable.** Si el token viaja en una cookie, el navegador lo adjunta automáticamente como cualquier cookie de sesión, y vuelve a haber CSRF. En ese caso hay que proteger con `SameSite` y token anti-CSRF, igual que con una sesión por cookie.

Resumen: lo que determina la exposición no es "JWT vs sesión", sino **dónde se guarda la credencial**. Si viaja sola (cookie), hay CSRF; si la pone el código en un header, no.

## 7. ¿Un XSS permite saltear un token anti-CSRF?

**Sí, completamente.** El token anti-CSRF se apoya en la same-origin policy: funciona porque un sitio *externo* no puede leerlo. Pero un XSS ejecuta código **dentro del propio origen** de la aplicación. Desde ahí el script puede leer el token (del campo oculto, de la cookie legible o pidiéndolo al endpoint que lo entrega) y usarlo en una petición falsa, exactamente como lo haría la aplicación legítima.

Por eso el token anti-CSRF **no** protege contra XSS: son fallas distintas. Un XSS rompe la frontera de origen en la que se basa toda la defensa anti-CSRF. La conclusión práctica: hay que cerrar el XSS (Módulo V) *además* de poner tokens anti-CSRF; uno no cubre al otro.

## Referencias

- [OWASP: Cross Site Request Forgery (CSRF)](https://owasp.org/www-community/attacks/csrf)
- [OWASP Cheat Sheet: CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [CWE-352](https://cwe.mitre.org/data/definitions/352.html)
- [PortSwigger Web Security Academy: CSRF](https://portswigger.net/web-security/csrf)
