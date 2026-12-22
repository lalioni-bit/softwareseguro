# Módulo V · Objetivo 1 — ¿Qué es XSS? (Tipos, contextos e impacto)

## 1. Definición y quién es la víctima

**XSS (Cross-Site Scripting)** es una falla que permite a un atacante **inyectar código (normalmente JavaScript) que el navegador de otra persona ejecuta como si fuera parte del sitio legítimo.** Ocurre cuando una aplicación toma un dato que viene del usuario y lo inserta en la página sin tratarlo como texto, de modo que el navegador lo interpreta como código.

**La víctima real es el usuario, no el servidor.** El código se ejecuta en el navegador de quien visita la página, con los permisos y la sesión de esa persona. El servidor, en el caso clásico, solo sirve de vehículo: guarda o refleja el dato y se lo entrega a la víctima.

Se dice que el navegador **"confía" en el script inyectado** porque llega dentro de una página del dominio legítimo. El navegador no tiene forma de saber que ese fragmento lo escribió un atacante y no los desarrolladores del sitio: lo ejecuta con el mismo origen que el resto de la página, y por eso puede leer sus cookies, su almacenamiento y hacer peticiones en su nombre. Esa confianza en el origen (la *same-origin policy*) es justamente lo que el ataque aprovecha.

## 2. Relación con OWASP A03:2021 y CWE-79

- **OWASP Top 10 A03:2021 – Injection.** Desde 2021 XSS dejó de ser una categoría propia y quedó dentro de "Injection", junto con SQLi y otras inyecciones, porque comparten la misma raíz: datos no confiables que se mezclan con código.
- **CWE-79 – *Improper Neutralization of Input During Web Page Generation*.** Es el identificador técnico preciso: la aplicación genera una página web sin neutralizar correctamente la entrada.

Se lo considera una **inyección del lado del cliente** porque, a diferencia de SQLi (que ejecuta en el motor de base de datos, del lado del servidor), el código inyectado se ejecuta en el navegador de la víctima. El dato puede pasar por el servidor, pero el daño sucede en el cliente.

## 3. Reflejado, Almacenado y basado en DOM

| Tipo | Dónde se inyecta | ¿El payload pasa por el servidor? | Ejemplo en una app de Bitsion (endpoint inventado) |
|---|---|---|---|
| **Reflejado** | El payload viaja en la petición (normalmente la URL) y el servidor lo devuelve en la misma respuesta | Sí, va y vuelve en la misma petición, pero no se guarda | `GET /buscar?q=<payload>` y la página de resultados muestra "Resultados para: \<payload\>" sin codificar |
| **Almacenado (Stored)** | El payload se guarda en el servidor y se sirve después a todo el que ve el contenido | Sí, y queda persistido | Un comentario en `POST /api/tickets/123/comentarios` que luego ven todos los agentes de soporte |
| **Basado en DOM** | La inyección ocurre en el JavaScript del cliente, que toma un dato controlable y lo lleva a un sink peligroso | Puede que no: el servidor quizá nunca ve el payload | El front lee `location.hash` y hace `elemento.innerHTML = location.hash.slice(1)` |

La diferencia clave del DOM-based es que la falla está en el código JavaScript del front, no en lo que arma el servidor. El payload puede viajar en la parte de la URL después del `#`, que el navegador no envía al servidor.

## 4. Cuatro contextos de salida con un payload para cada uno

El mismo dato es peligroso de forma distinta según dónde caiga. Payloads de demostración:

| Contexto | Cómo queda en la página | Payload |
|---|---|---|
| Cuerpo HTML | `<div>DATO</div>` | `<img src=x onerror=alert(document.domain)>` |
| Valor de atributo | `<input value="DATO">` | `"><script>alert(document.domain)</script>` (el `">` cierra el atributo y la etiqueta) |
| Dentro de JavaScript | `var u = 'DATO';` | `';alert(document.domain);//` (cierra el string y agrega código) |
| URL (`href`/`src`) | `<a href="DATO">` | `javascript:alert(document.domain)` |

(Un quinto contexto, dentro de CSS, permite exfiltrar datos con selectores y `url()`, aunque hoy es menos directo para ejecutar código.)

## 5. Tres impactos reales y por qué `HttpOnly` no elimina el riesgo

Más allá de un `alert`, un XSS permite:

1. **Robo de sesión.** El script lee `document.cookie` o el token de `localStorage` y lo envía al atacante, que entra como la víctima.
2. **Acciones en nombre de la víctima.** El script hace peticiones a la aplicación (cambiar el email, transferir, aprobar algo) usando la sesión que ya está abierta. No necesita robar nada: actúa desde adentro.
3. **Keylogging y phishing dentro del dominio legítimo.** El script registra lo que la víctima teclea, o dibuja un formulario de login falso dentro de la página real. Como la URL y el candado son los del sitio verdadero, la víctima no desconfía.

**Por qué `HttpOnly` no alcanza.** La flag `HttpOnly` impide que el script *lea* la cookie con `document.cookie`, así que corta el impacto 1 (robo del valor de la cookie). Pero no corta los impactos 2 y 3: el script sigue ejecutándose en la página y puede hacer peticiones que el navegador acompaña automáticamente con la cookie, aunque el script nunca la vea. Es decir, puede **usar** la sesión sin **leerla**. `HttpOnly` reduce el daño; no evita el XSS.

## 6. Por qué filtrar `<script>` con lista negra no sirve

Filtrar la cadena `<script>` parte de una idea equivocada: que el único modo de ejecutar código es esa etiqueta. No lo es. Hay muchísimas otras formas, y una lista negra tiene que preverlas **todas**, mientras que al atacante le alcanza con encontrar una. Además se evade con variantes de escritura (mayúsculas, espacios raros, codificaciones) que terminan siendo lo mismo para el navegador.

Dos payloads que no usan `<script>`:

- `<img src=x onerror=alert(document.domain)>` — la imagen falla a propósito y dispara el manejador `onerror`.
- `<svg onload=alert(document.domain)>` — el evento `onload` del SVG ejecuta el código al renderizarse.

La defensa correcta no es filtrar entradas, sino **codificar la salida según el contexto** (punto 4) y, cuando se necesita HTML enriquecido, **sanitizar con lista blanca** de etiquetas y atributos permitidos.

## Referencias

- [OWASP: Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/)
- [OWASP Cheat Sheet: XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 A03:2021 – Injection](https://owasp.org/Top10/A03_2021-Injection/)
- [CWE-79](https://cwe.mitre.org/data/definitions/79.html)
- [PortSwigger Web Security Academy: Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
