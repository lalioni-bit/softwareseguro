# Módulo VI · Objetivo 3 — Actividad React: explicá el flujo de un ataque CSRF

Escenario: SPA React en `https://app.bitsion.example`, API en `https://api.bitsion.example`, sesión en una cookie, pago con `fetch` y `credentials: 'include'`.

## 1. Flujo del ataque paso a paso

```mermaid
sequenceDiagram
    autonumber
    actor V as Víctima (navegador)
    participant A as Sitio atacante (evil.example)
    participant S as SPA React (app.bitsion.example)
    participant P as API (api.bitsion.example)

    V->>S: 1. Abre la SPA e inicia sesión
    S->>P: 2. POST /login
    P-->>V: 3. Set-Cookie: sesión (viaja la cookie)
    Note over V,P: La víctima queda logueada; la cookie se guarda para api.bitsion.example

    V->>A: 4. Más tarde, visita una página del atacante
    A-->>V: 5. HTML con un formulario que apunta a la API y se autoenvía
    V->>P: 6. POST /api/payments con la COOKIE de sesión (la agrega el navegador)
    Note over V,P: NO viaja ningún token anti-CSRF ni header propio
    P-->>V: 7. 200 OK: el pago se procesó
    Note over A,P: El atacante nunca ve la respuesta (SOP), pero el pago ya se hizo
```

**Qué cookies viajan y cuáles no:**

- **Viaja** la cookie de sesión de `api.bitsion.example` en el paso 6, porque el navegador la adjunta sola a toda petición hacia ese dominio.
- **No viaja** ningún token anti-CSRF ni header personalizado, porque el atacante no puede generarlos ni leerlos.

## 2. HTML del sitio atacante

```html
<!-- Página en evil.example -->
<body onload="document.forms[0].submit()">
  <form action="https://api.bitsion.example/api/payments" method="POST">
    <input type="hidden" name="to" value="CBU-del-atacante">
    <input type="hidden" name="amount" value="50000">
  </form>
</body>
```

- **Por qué la víctima no ve nada raro.** El formulario está oculto y se envía solo al cargar la página; puede estar detrás de cualquier contenido de apariencia inocente. La víctima solo ve la página del atacante.
- **Por qué la API cree que la petición es legítima.** Llega con la cookie de sesión válida de la víctima, que el navegador adjuntó. Para la API es indistinguible de una petición hecha desde la SPA, porque no exige nada que solo la SPA pueda aportar.
- **Qué parte corre dónde.** En el **navegador de la víctima** corre el envío del formulario y viaja la cookie. En el **servidor** se procesa el pago. El atacante solo preparó el HTML; no ejecuta nada en el servidor ni ve la respuesta.

## 3. "Usamos React, que escapa todo, así que estamos protegidos" — refutación

**React no previene CSRF.** Lo que React hace es **escapar el contenido al renderizar** (protección contra XSS): evita que un dato se interprete como HTML/JS dentro de la página. CSRF es un problema distinto: la petición maliciosa **no se origina en la SPA ni pasa por React**; la arma una página externa y la dispara el navegador. React no interviene en absoluto en esa petición.

Son dos ejes que no se tocan: el escape de JSX protege *cómo se muestra un dato en la página*; CSRF ataca *la autenticidad de una petición que nace fuera de la aplicación*. Tener uno resuelto no dice nada del otro.

## 4. El código del componente

- **Qué hace `credentials: 'include'`.** Le indica a `fetch` que **incluya las cookies** (y credenciales) en la petición, incluso hacia otro origen. Es la pieza que hace que el `fetch` del componente mande la cookie de sesión. Y es también lo que vuelve explotable el ataque: la API acepta la operación basándose solo en esa cookie que viaja sola.
- **Si la API usa un JWT que React guarda en memoria y manda en `Authorization`.** El token **no lo agrega el navegador solo**: lo pone el código en cada petición. Una página atacante no puede hacer que el navegador adjunte ese header, así que **no hay CSRF**. Además, guardado en memoria (una variable del módulo), el token desaparece al cerrar la pestaña y **no es accesible para un XSS** por `document`/`localStorage`.
- **Si lo guarda en `localStorage`.** Sigue sin haber CSRF (el header lo pone el código), pero **aumenta el riesgo de XSS**: cualquier script inyectado puede leer `localStorage`, robar el token y reutilizarlo desde otro equipo.

Comparación:

| Dónde vive la credencial | Riesgo de CSRF | Riesgo ante XSS |
|---|---|---|
| Cookie (este caso) | Alto: viaja sola | El token no se puede leer si es `HttpOnly`, pero el XSS puede usar la sesión |
| JWT en memoria + header | Nulo | Bajo: no es accesible por `document`/`localStorage` |
| JWT en `localStorage` + header | Nulo | Alto: un XSS lo lee y lo roba |

## 5. ¿CORS protege contra CSRF?

**No.** CORS controla **si el JavaScript de un origen puede leer la respuesta** de otro origen; no controla si la petición **se envía ni si se ejecuta en el servidor**.

- **Qué bloquea CORS.** Que el script de `evil.example` **lea** la respuesta de `api.bitsion.example`. Por eso en el ataque el atacante no ve el resultado.
- **Qué NO bloquea.** Que la petición llegue y se procese. Las **peticiones simples** (como un `POST` de formulario con `Content-Type: application/x-www-form-urlencoded`) se envían **sin preflight**, y el servidor las ejecuta aunque después el navegador le niegue la respuesta al atacante. Para un CSRF eso alcanza: el daño (el pago) ya ocurrió. El **preflight** (`OPTIONS`) solo aparece con peticiones "no simples" (por ejemplo con header `Authorization` o `Content-Type: application/json`), y sirve para proteger la *lectura*, no para frenar el *efecto* de un formulario simple.

## 6. Solución para este stack

El patrón que encaja (y el que ASP.NET Core + Angular/React usan) es **Double Submit Cookie**:

1. **React obtiene el token.** Al iniciar y tras cada login, la SPA llama a un endpoint de la API que emite una cookie `XSRF-TOKEN` **legible por JavaScript** (`HttpOnly = false`).
2. **Dónde lo guarda.** No necesita guardarlo aparte: lo lee de esa cookie en cada petición. (Si API y SPA están en dominios distintos, ver más abajo.)
3. **Cómo lo agrega.** Un interceptor copia el valor de la cookie al header `X-XSRF-TOKEN` en cada petición que modifica estado:

```js
// Interceptor de axios
import axios from 'axios';

function getCookie(name) {
  return document.cookie.split('; ')
    .find(c => c.startsWith(name + '='))?.split('=')[1];
}

const api = axios.create({ baseURL: 'https://api.bitsion.example', withCredentials: true });

api.interceptors.request.use(config => {
  if (!['get', 'head', 'options'].includes(config.method)) {
    const token = getCookie('XSRF-TOKEN');
    if (token) config.headers['X-XSRF-TOKEN'] = decodeURIComponent(token);
  }
  return config;
});
```

4. **El servidor valida** que el header coincida con su propia cookie antiforgery. La página atacante no puede leer la cookie `XSRF-TOKEN` (same-origin policy) ni, por tanto, poner el header; su petición se rechaza.

**Flags de cookie:**

- Cookie de **sesión**: `HttpOnly`, `Secure`, y `SameSite` según el punto 7.
- Cookie **`XSRF-TOKEN`**: `HttpOnly = false` (el código tiene que leerla), `Secure`. Que sea legible es seguro porque sola no autentica nada.

## 7. Bonus: ¿y si el atacante está en un subdominio del mismo sitio?

Si la página maliciosa vive en `blog.bitsion.example` (un subdominio comprometido) y la API en `api.bitsion.example`, las dos comparten el **sitio** `bitsion.example`. Eso cambia el panorama:

- **`SameSite` no alcanza.** Para `SameSite`, dos subdominios del mismo sitio son "same-site": una petición desde `blog.bitsion.example` hacia `api.bitsion.example` **no se considera cross-site**, así que `Lax` o incluso `Strict` dejan viajar la cookie de sesión. La protección de `SameSite` desaparece entre subdominios.
- **El token anti-CSRF sigue protegiendo**, siempre que el subdominio comprometido **no pueda leer** la cookie `XSRF-TOKEN`. Para eso la cookie debe estar acotada a su host (sin `Domain=bitsion.example`) y conviene el prefijo `__Host-`, que impide fijar `Domain`. Si la cookie se emitiera para todo `.bitsion.example`, el subdominio la leería y la defensa caería.
- **Refuerzos:** validar el header `Origin`/`Referer` (el subdominio tiene un origen distinto) y tratar los subdominios como no confiables.

En resumen: entre subdominios, el token anti-CSRF bien acotado es la defensa que queda; `SameSite` deja de ayudar.

## Referencias

- [OWASP Cheat Sheet: CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [PortSwigger: CSRF y SameSite](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
