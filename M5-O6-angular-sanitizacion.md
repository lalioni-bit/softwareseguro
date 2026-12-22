# Módulo V · Objetivo 6 — Ejercicio de defensa Angular: sanitización y bypassSecurityTrust

## 1 y 2. Puntos vulnerables y qué hace cada API

| | Código | API | Qué hace exactamente |
|---|---|---|---|
| A | `sanitizer.bypassSecurityTrustHtml(t.message)` | `bypassSecurityTrustHtml` | Envuelve el valor en un objeto `SafeHtml` que le indica a Angular "esto ya es seguro". Al enlazarlo con `[innerHTML]`, Angular **omite su sanitización** e inserta el HTML tal cual. No limpia nada: solo cambia la marca |
| B | `sanitizer.bypassSecurityTrustUrl(t.authorWebsite)` | `bypassSecurityTrustUrl` | Lo mismo para URLs. Sin el bypass, Angular neutraliza en `[href]` y `[src]` las URLs con esquemas peligrosos; con el bypass las deja pasar |
| C | `el.nativeElement.querySelector('#title').innerHTML = t.title` | `ElementRef.nativeElement` | Da acceso directo al elemento del DOM, por fuera del motor de plantillas. Lo que se asigna a `innerHTML` por esta vía nunca pasa por la sanitización de Angular |
| D | `window.location.href = this.returnUrl` | API del navegador | Navega a la URL indicada sin ninguna validación. El valor viene del parámetro `returnUrl`, que cualquiera puede armar en un enlace |

`document.write`, que la consigna también menciona, pertenece a la misma familia que (C): es una API del navegador que escribe HTML directamente en el documento. Angular no interviene y no sanitiza nada.

El patrón común: en los cuatro casos el dato llega a la página **por un camino que esquiva las protecciones de Angular**, ya sea porque se las desactivó a propósito (A y B) o porque se usó una API del navegador directamente (C y D).

Datos controlados por el atacante: el campo `message` del ticket (A) y el parámetro `returnUrl` de la ruta (D). Según cómo se carguen, también `authorWebsite` (B) y `title` (C).

**Payload de ejemplo e impacto por punto** (payloads de demostración con `alert`; el impacto real es ejecutar cualquier acción en la sesión de la víctima):

| | Valor enviado | Impacto |
|---|---|---|
| A | `message = <img src=x onerror=alert(document.domain)>` | Se ejecuta porque `bypassSecurityTrustHtml` desactivó la sanitización. Todo el que abre ese ticket, incluido un agente de soporte, ejecuta el código |
| B | `authorWebsite = javascript:alert(document.domain)` | El enlace del perfil ejecuta código al hacer clic, porque `bypassSecurityTrustUrl` dejó pasar el esquema `javascript:` |
| C | `title = <img src=x onerror=alert(document.domain)>` | Se escribe con `innerHTML` directo sobre el DOM, sin pasar por Angular, y se ejecuta |
| D | `returnUrl = javascript:alert(document.domain)` | Al tocar "Volver", `window.location.href` navega a esa URL. En su variante de open-redirect (`returnUrl = https://sitio-falso.example`) lleva a la víctima a una página de phishing que parece la del sistema |

El impacto común: con una sesión de soporte comprometida, el atacante puede leer tickets de otros, ejecutar acciones como ese agente o robar datos que la página muestra.

---

## 3. Componente corregido

### `ticket-detail.component.ts`

```ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { TicketService } from './ticket.service';

// Rutas internas a las que se permite volver.
const ALLOWED_RETURN_URLS = ['/', '/tickets', '/dashboard'];

@Component({
  selector: 'app-ticket-detail',
  templateUrl: './ticket-detail.component.html'
})
export class TicketDetailComponent implements OnInit {
  title = '';
  message = '';
  profileUrl: string | null = null;
  returnUrl = '/';

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private tickets: TicketService
  ) {}

  ngOnInit() {
    // (D) returnUrl se valida contra la lista de rutas internas.
    const requested = this.route.snapshot.queryParamMap.get('returnUrl') ?? '/';
    this.returnUrl = ALLOWED_RETURN_URLS.includes(requested) ? requested : '/';

    this.tickets.get(this.route.snapshot.params['id']).subscribe(t => {
      this.title = t.title;                             // (C) texto plano
      this.message = t.message;                         // (A) texto plano
      this.profileUrl = toHttpUrl(t.authorWebsite);     // (B) solo http/https
    });
  }

  goBack() {
    // Navegación interna con el Router, no con window.location.
    this.router.navigateByUrl(this.returnUrl);
  }
}

// Devuelve la URL solo si es http o https; en cualquier otro caso, null.
function toHttpUrl(value: string | null | undefined): string | null {
  if (!value) return null;
  try {
    const url = new URL(value);
    return url.protocol === 'http:' || url.protocol === 'https:' ? url.href : null;
  } catch {
    return null;
  }
}
```

### `ticket-detail.component.html`

```html
<!-- (C) Interpolación: Angular escribe el valor como texto. -->
<h2>{{ title }}</h2>

<!-- (A) Texto plano. -->
<p>{{ message }}</p>

<!-- (B) El enlace solo existe si la URL pasó la validación. -->
<a *ngIf="profileUrl" [href]="profileUrl" rel="noopener noreferrer">Sitio del autor</a>

<button (click)="goBack()">Volver</button>
```

**Qué cambió**

- Ya no se inyectan `DomSanitizer` ni `ElementRef`: el componente no los necesita.
- El título y el mensaje se muestran con interpolación, que trata el valor como texto.
- La URL del perfil se valida además de enlazarse con `[href]` sin bypass, de modo que hay dos controles: el propio y el de Angular.
- `goBack()` solo puede ir a rutas internas conocidas.

**Si el mensaje necesita HTML enriquecido**, se enlaza con `[innerHTML]` **sin bypass**:

```html
<div [innerHTML]="message"></div>
```

Angular sanitiza el contenido antes de insertarlo y elimina lo que considera peligroso. Lo ideal es que además el servidor ya lo haya sanitizado con lista blanca al guardarlo.

---

## 4. Cuándo sí es legítimo usar `bypassSecurityTrust*`

Solo cuando se cumplen **todas** estas condiciones:

1. **El contenido es propio:** lo escribió el equipo y forma parte del código o de los assets de la aplicación.
2. **Es estático:** no contiene, ni completo ni en parte, datos de usuarios, de la URL ni de una API que almacene contenido de terceros.
3. **Angular lo estaría bloqueando sin motivo:** por ejemplo, un SVG propio con atributos que el sanitizador elimina, o la URL de un reproductor embebido que se arma con un dominio fijo y un identificador ya validado.
4. **El alcance es mínimo:** se aplica a ese valor puntual, lo más cerca posible de donde se usa, y queda documentado por qué es seguro.

"El HTML se veía mal" no es un motivo: si Angular elimina algo del contenido de un usuario es porque era peligroso. La solución en ese caso es ajustar qué formato se admite, no desactivar la protección.

Una regla práctica: si en la expresión que recibe `bypassSecurityTrust*` aparece una variable cuyo valor no controla el equipo, no se debe usar.

---

## 5. Por qué la API .NET sigue necesitando validar y codificar

- **Angular no es el único cliente.** Los mismos datos pueden consumirse desde otra aplicación web, una app móvil, un reporte en PDF, un email generado por el servidor o una herramienta interna hecha con otra tecnología que no escapa por defecto.
- **La API se puede usar sin Angular.** Las validaciones del frontend no existen para quien envía la petición directamente.
- **Las protecciones del frontend se pueden desactivar**, como muestra este mismo ejercicio. Un solo `bypassSecurityTrustHtml` alcanza para que el contenido almacenado se vuelva peligroso.
- **Los datos duran más que el frontend.** Lo que hoy se guarda sin control seguirá en la base cuando la interfaz se reescriba.

Reparto de responsabilidades:

| Capa | Rol |
|---|---|
| API .NET | Primera línea: valida formatos y URLs, sanitiza con lista blanca el HTML enriquecido antes de guardarlo y devuelve JSON con el `Content-Type` correcto |
| Angular | Segunda línea: escapa al interpolar y sanitiza en `[innerHTML]`, `[href]` y `[src]`. Cubre lo que se le haya escapado al servidor, siempre que no se lo desactive |
| CSP | Tercera línea: limita lo que el navegador puede ejecutar si las dos anteriores fallan (Objetivo 8) |

## Referencias

- [Seguridad en Angular (angular.dev)](https://angular.dev/best-practices/security)
- [OWASP Cheat Sheet: DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
