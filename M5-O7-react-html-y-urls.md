# Módulo V · Objetivo 7 — Ejercicio de defensa React: dangerouslySetInnerHTML y URLs peligrosas

## 1 y 2. Puntos vulnerables, clasificación y por qué React no los bloquea

| | Código | Clasificación | Por qué React no lo bloquea |
|---|---|---|---|
| A | `dangerouslySetInnerHTML={{ __html: comment.body }}` | HTML inyectado | Es la vía explícita para insertar HTML sin escapar. React asume que quien la usa ya verificó el contenido; por eso el nombre |
| B | `<a href={comment.website}>` | URL con esquema peligroso | React escapa el *valor* del atributo, pero una URL con un esquema que ejecuta código no contiene nada que escapar. El problema es el esquema, no los caracteres |
| C | `bioRef.current.innerHTML = comment.authorBio` | Acceso directo al DOM | Un `ref` entrega el elemento real del navegador. Lo que se le asigne por esa vía no pasa por React |
| D | `eval(comment.formula)` | Evaluación de código | `eval` es JavaScript puro: ejecuta como código el texto que recibe. React no interviene |
| E | `window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}` | Estado inicial incrustado en el HTML | Ocurre en el servidor, al armar la página como texto, antes de que React exista en el navegador. `JSON.stringify` genera JSON válido, pero no está pensado para ir dentro de una etiqueta `<script>` |

React protege un solo camino: lo que se renderiza entre llaves `{}` se inserta como texto. Los cinco puntos usan caminos distintos de ese.

**Sobre `href` y la advertencia de React.** Históricamente React trató `href` como un atributo de texto más. Desde la versión 16.9 muestra en la consola de desarrollo una advertencia que avisa que una versión futura bloqueará las URLs `javascript:` como medida de seguridad, y React 19 ya las bloquea. Aun así la validación propia sigue siendo necesaria: hay proyectos en versiones anteriores y el bloqueo de React no cubre otros esquemas ni otros usos de la URL.

**Payload de ejemplo por punto** (de demostración, con `alert`; valen las mismas consecuencias reales que en los puntos anteriores):

| | Valor enviado | Por qué React no lo frena |
|---|---|---|
| A | `comment.body = <img src=x onerror=alert(document.domain)>` | `dangerouslySetInnerHTML` inserta el HTML sin escapar |
| B | `comment.website = javascript:alert(document.domain)` | React escapa el valor del atributo, pero no bloquea el esquema `javascript:` (en React 19 sí lo bloquea, pero no hay que depender de eso) |
| C | `comment.authorBio = <img src=x onerror=alert(document.domain)>` | Se asigna a `innerHTML` por un `ref`, por fuera de React |
| D | `comment.formula = alert(document.domain)` | `eval` ejecuta como código el texto recibido |
| E | `initialState` con un valor que contenga `</script><script>alert(document.domain)</script>` | `JSON.stringify` arma JSON válido, pero sin escapar el `<` el navegador cierra la etiqueta `<script>` del HTML e interpreta lo que sigue |

---

## 3. Componente corregido

### `CommentCard.jsx`

```jsx
// Devuelve la URL solo si es http o https; si no, null.
function safeUrl(value) {
  try {
    const u = new URL(value);
    return ['http:', 'https:'].includes(u.protocol) ? u.href : null;
  } catch {
    return null;
  }
}

export default function CommentCard({ comment }) {
  const website = safeUrl(comment.website);

  return (
    <article>
      <h3>{comment.author}</h3>

      {/* (A) Texto renderizado con llaves: React lo escapa. */}
      <p>{comment.body}</p>

      {/* (B) El enlace solo se muestra si la URL es http/https. */}
      {website && (
        <a href={website} rel="noopener noreferrer">
          Sitio web del autor
        </a>
      )}

      {/* (C) Sin ref ni innerHTML: la bio es texto. */}
      <div>{comment.authorBio}</div>

      {/* (D) El resultado de la fórmula llega calculado desde la API. */}
      {comment.result != null && <p>Resultado: {comment.result}</p>}
    </article>
  );
}
```

Ya no hacen falta `useRef` ni `useEffect`.

**Sobre (D).** Se elimina `eval` (lo mismo vale para `new Function`). No existe una forma segura de ejecutar como código un texto que escribió un usuario. Si la funcionalidad de fórmulas es necesaria, el cálculo se hace en el servidor con un analizador de expresiones aritméticas que solo admita números y operadores, y el componente muestra el resultado.

### Variante: si el comentario necesita HTML enriquecido

```jsx
import DOMPurify from 'dompurify';

function RichBody({ html }) {
  // Se sanitiza justo antes de renderizar, con lista blanca restrictiva.
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br'],
    ALLOWED_ATTR: []
  });

  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

Es el único lugar donde queda `dangerouslySetInnerHTML`, y lo que recibe es siempre la salida de DOMPurify.

### `server-render.js`

```js
export function renderPage(appHtml, initialState) {
  // (E) Se escapa el carácter "menor que" para que el contenido del estado
  //     no pueda cerrar la etiqueta <script> donde queda incrustado.
  const safeJson = JSON.stringify(initialState).replace(/</g, '\\u003c');

  return `<!DOCTYPE html>
<html>
  <body>
    <div id="root">${appHtml}</div>
    <script>
      window.__INITIAL_STATE__ = ${safeJson};
    </script>
    <script src="/bundle.js"></script>
  </body>
</html>`;
}
```

`\u003c` es la forma de escribir ese carácter dentro de un string JSON: JavaScript lo interpreta igual, pero el analizador de HTML ya no lo ve como el comienzo de una etiqueta. Librerías como `serialize-javascript` hacen este escapado de forma más completa.

---

## 4. Por qué conviene sanitizar al renderizar y no solo al guardar

- **No todo lo que está en la base pasó por el sanitizador.** Hay registros anteriores a que existiera, importaciones, datos cargados por otros sistemas y ediciones hechas directamente en la base.
- **Los sanitizadores se corrigen con el tiempo.** Cuando se descubre una forma de evadir una versión, lo que se sanitizó con la versión vieja queda guardado tal cual. Sanitizando al renderizar, actualizar la librería protege también el contenido antiguo.
- **La configuración cambia.** Si hoy se decide permitir menos etiquetas, el contenido ya guardado sigue teniendo las anteriores.
- **El contexto correcto se conoce al mostrar.** El mismo contenido puede necesitar un tratamiento para la web, otro para un email y otro para texto plano.
- **Se conserva el original.** Guardando lo que el usuario escribió y sanitizando en la salida no se pierde información si las reglas cambian.

Lo más sólido es hacer las dos cosas: validar al guardar y sanitizar **siempre** al renderizar, lo más cerca posible del punto donde el contenido se inserta en la página.

---

## 5. Bonus: JWT en `localStorage` frente a cookie `HttpOnly`

| | JWT en `localStorage` | Cookie `HttpOnly` |
|---|---|---|
| ¿Un script de la página puede leer la credencial? | Sí: `localStorage` es accesible para cualquier JavaScript del mismo origen | No |
| Efecto de un XSS | El token puede copiarse y usarse desde otro equipo hasta que venza, aunque la víctima cierre la pestaña | El script puede actuar dentro de la sesión mientras la página está abierta, pero no llevarse la credencial |
| Exposición a CSRF | Baja: el token no viaja solo, hay que agregarlo en un header | Existe: la cookie viaja sola. Se controla con `SameSite` y token anti-CSRF |

Con el token en `localStorage`, un XSS pasa de ser un problema acotado a la sesión abierta a ser un robo de credencial reutilizable. Es la misma decisión que se documenta en el Objetivo 1 del Módulo III (cookie o JWT, y qué flags tiene): dónde se guarda la credencial define cuánto daño hace un XSS. Ninguna de las dos opciones lo evita; lo que cambia es el alcance.

## Referencias

- [React: dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
- [DOMPurify (GitHub)](https://github.com/cure53/DOMPurify)
