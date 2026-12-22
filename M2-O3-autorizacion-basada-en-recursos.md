# Módulo II · Objetivo 3 — Autorización basada en recursos (IAuthorizationService)

## Reglas a implementar

| Quién | Leer | Editar | Eliminar |
|---|---|---|---|
| Propietario (`OwnerId`) | Sí | Sí | Sí |
| Usuario incluido en `SharedWithUserIds` | Sí | No | No |
| Rol `Auditor` | Sí (cualquier documento) | No | No |
| Cualquier otro caso | No | No | No |

---

## 1. `DocumentAuthorizationHandler` completo

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Authorization.Infrastructure;

public class DocumentAuthorizationHandler
    : AuthorizationHandler<OperationAuthorizationRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement requirement,
        Document resource)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);

        // Sin identificador de usuario no hay nada que evaluar: queda denegado.
        if (string.IsNullOrEmpty(userId))
            return Task.CompletedTask;

        var isOwner = resource.OwnerId == userId;
        var isSharedWith = resource.SharedWithUserIds.Contains(userId);
        var isAuditor = context.User.IsInRole("Auditor");

        var allowed = requirement.Name switch
        {
            // Leer: propietario, usuarios con los que se compartió, o auditor.
            nameof(DocumentOperations.Read) => isOwner || isSharedWith || isAuditor,

            // Editar y eliminar: únicamente el propietario.
            nameof(DocumentOperations.Update) => isOwner,
            nameof(DocumentOperations.Delete) => isOwner,

            // Operación desconocida: denegada.
            _ => false
        };

        if (allowed)
            context.Succeed(requirement);

        // Si no se llama a Succeed, el acceso queda denegado.
        return Task.CompletedTask;
    }
}
```

**Decisiones de diseño**

- **Denegar por defecto.** El `switch` enumera lo que está permitido y todo lo demás cae en `false`. Si mañana se agrega una operación nueva (por ejemplo `Share`) y nadie actualiza el handler, queda denegada en lugar de abierta.
- **El rol Auditor solo aparece en la rama de lectura.** Así no hay forma de que un auditor edite o elimine por un descuido en otra condición.
- **Nunca se llama a `context.Fail()`.** Alcanza con no llamar a `Succeed`. `Fail()` forzaría la denegación aunque otro handler quisiera conceder el acceso, y acá no hace falta.
- **El identificador sale de los claims del token**, no de la petición.

El registro en `Program.cs` es el del enunciado:

```csharp
builder.Services.AddScoped<IAuthorizationHandler, DocumentAuthorizationHandler>();
```

---

## 2. `DocumentsController` con GET, PUT y DELETE

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class DocumentsController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly IAuthorizationService _authz;

    public DocumentsController(AppDbContext db, IAuthorizationService authz)
    {
        _db = db;
        _authz = authz;
    }

    [HttpGet("{id:int}")]
    public async Task<IActionResult> Get(int id)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Read);
        if (!result.Succeeded) return NotFound();

        return Ok(new { doc.Id, doc.Title, doc.Content });
    }

    // PUT /api/documents/{id}
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, UpdateDocumentDto dto)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Update);
        if (!result.Succeeded) return NotFound();

        // Solo se copian los campos editables.
        doc.Title = dto.Title;
        doc.Content = dto.Content;

        await _db.SaveChangesAsync();
        return NoContent();
    }

    // DELETE /api/documents/{id}
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Delete);
        if (!result.Succeeded) return NotFound();

        _db.Documents.Remove(doc);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}

public record UpdateDocumentDto(string Title, string Content);
```

**Decisiones de diseño**

- **El patrón es siempre el mismo:** cargar el recurso, preguntarle a `IAuthorizationService` y recién después actuar. La regla vive en un solo lugar (el handler) y los endpoints no repiten `if`.
- **`UpdateDocumentDto` solo tiene `Title` y `Content`.** Como el PUT no recibe la entidad `Document`, el cliente no puede cambiar `OwnerId` ni `SharedWithUserIds` mandándolos en el JSON.
- **Se responde `404 Not Found` cuando la autorización falla**, igual que el GET del esqueleto. Con un `403` el servidor estaría confirmando que ese Id existe, y eso permite enumerar documentos ajenos. Una variante válida es devolver `403` cuando el usuario sí puede *leer* el documento pero no modificarlo (un auditor o un usuario con el que se compartió): en ese caso ya sabe que existe y el `403` describe mejor lo que pasó.

---

## 3. Resultado esperado por caso

| Usuario | GET | PUT | DELETE |
|---|---|---|---|
| Propietario | 200 | 204 | 204 |
| Usuario en `SharedWithUserIds` | 200 | 404 | 404 |
| Rol `Auditor` | 200 | 404 | 404 |
| Otro usuario autenticado | 404 | 404 | 404 |
| Sin autenticar | 401 | 401 | 401 |

---

## Por qué este enfoque previene IDOR

Un atributo `[Authorize(Roles = "...")]` se evalúa **antes** de cargar el documento, así que solo puede responder "¿este usuario tiene tal rol?". La pregunta que evita un IDOR es otra: "¿este usuario puede hacer esta operación sobre **este** documento?". Para contestarla hay que tener el recurso en la mano, y eso es lo que hace la autorización basada en recursos: la verificación ocurre dentro de la acción, con el documento ya cargado, y con todas las reglas centralizadas en el handler.

## Referencia

- [Autorización basada en recursos en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)
