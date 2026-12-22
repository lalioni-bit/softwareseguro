# Módulo II · Objetivo 4 — Probar la defensa IDOR con tests de integración

> **Nota.** La consigna pide hacerlo sobre un proyecto de Bitsion y adjuntar una captura de la ejecución. Yo no tengo acceso a ese repo, así que entrego un test de integración **completo y funcional** sobre el controlador de órdenes del Objetivo 2, listo para adaptar a tu proyecto cambiando nombres de endpoints y entidades. La **captura de la ejecución** (el test en verde) la tenés que agregar vos corriéndolo en tu entorno.

## Idea del test

Un test de integración de IDOR verifica que **un usuario autenticado no pueda acceder a un recurso de otro usuario**. El patrón es:

1. Sembrar datos de dos usuarios distintos (A y B).
2. Autenticarse como B.
3. Intentar leer, modificar o eliminar un recurso de A.
4. Afirmar que la respuesta **no** expone el recurso (404, o 403 según la política) y que el recurso **no** cambió.

Se usa `WebApplicationFactory<Program>` (paquete `Microsoft.AspNetCore.Mvc.Testing`), que levanta la aplicación en memoria, con una base de datos de prueba (SQLite en memoria o EF InMemory) y un esquema de autenticación de test que permite inyectar el usuario actual sin pasar por el login real.

## Código del test (xUnit)

### Autenticación de prueba

```csharp
// Handler que autentica con el userId que se pase en un header de test.
public class TestAuthHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    public const string Scheme = "Test";

    public TestAuthHandler(IOptionsMonitor<AuthenticationSchemeOptions> o,
        ILoggerFactory l, UrlEncoder e) : base(o, l, e) { }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("X-Test-User", out var userId))
            return Task.FromResult(AuthenticateResult.NoResult());

        var claims = new[] { new Claim(ClaimTypes.NameIdentifier, userId!) };
        var identity = new ClaimsIdentity(claims, Scheme);
        var ticket = new AuthenticationTicket(new ClaimsPrincipal(identity), Scheme);
        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}
```

### Factory de prueba

```csharp
public class TestAppFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Reemplaza la base real por EF InMemory.
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase("idor-tests"));

            // Reemplaza la autenticación por el handler de prueba.
            services.AddAuthentication(TestAuthHandler.Scheme)
                .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>(
                    TestAuthHandler.Scheme, _ => { });

            // Siembra datos: una orden de A (id 1) y una de B (id 2).
            using var scope = services.BuildServiceProvider().CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            db.Database.EnsureCreated();
            if (!db.Orders.Any())
            {
                db.Orders.AddRange(
                    new Order { Id = 1, UserId = "user-A", Total = 100, ShippingAddress = "Calle A 123" },
                    new Order { Id = 2, UserId = "user-B", Total = 200, ShippingAddress = "Calle B 456" });
                db.SaveChanges();
            }
        });
    }
}
```

### Los tests

```csharp
public class OrdersIdorTests : IClassFixture<TestAppFactory>
{
    private readonly TestAppFactory _factory;
    public OrdersIdorTests(TestAppFactory factory) => _factory = factory;

    private HttpClient ClientAs(string userId)
    {
        var client = _factory.CreateClient();
        client.DefaultRequestHeaders.Add("X-Test-User", userId);
        return client;
    }

    [Fact]
    public async Task UsuarioB_NoPuedeLeerLaOrdenDeA()
    {
        var client = ClientAs("user-B");

        var resp = await client.GetAsync("/api/orders/1"); // la orden 1 es de A

        Assert.Equal(HttpStatusCode.NotFound, resp.StatusCode);

        // Y que no se haya filtrado nada del recurso ajeno.
        var body = await resp.Content.ReadAsStringAsync();
        Assert.DoesNotContain("Calle A 123", body);
    }

    [Fact]
    public async Task UsuarioB_NoPuedeCancelarLaOrdenDeA()
    {
        var client = ClientAs("user-B");

        var resp = await client.DeleteAsync("/api/orders/1");

        Assert.Equal(HttpStatusCode.NotFound, resp.StatusCode);

        // La orden de A debe seguir existiendo.
        using var scope = _factory.Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        Assert.NotNull(await db.Orders.FindAsync(1));
    }

    [Fact]
    public async Task UsuarioB_SiPuedeLeerLaPropia()
    {
        var client = ClientAs("user-B");

        var resp = await client.GetAsync("/api/orders/2"); // la orden 2 es de B

        resp.EnsureSuccessStatusCode(); // caso de control: lo propio sí se accede
    }

    [Fact]
    public async Task ListadoDeB_NoIncluyeOrdenesDeA()
    {
        var client = ClientAs("user-B");

        var body = await client.GetStringAsync("/api/orders");

        Assert.Contains("Calle B 456", body);     // lo suyo
        Assert.DoesNotContain("Calle A 123", body); // nada de A
    }
}
```

## Qué comprueba y por qué sirve

- **El caso negativo** (B intenta leer/cancelar la orden de A) debe dar 404 y, en el delete, dejar la orden intacta. Es la prueba directa de que la defensa de propiedad funciona.
- **El caso de control** (B accede a lo suyo) evita un falso positivo: si *todo* diera 404, el test pasaría sin que la autorización esté bien.
- **El listado** verifica que un endpoint de colección no mezcle datos de otros usuarios.
- Al menos **un** caso negativo cumple el mínimo que pide la consigna; los otros refuerzan la cobertura.

Si la aplicación responde 403 en lugar de 404 para recursos ajenos, se cambia la aserción. Lo importante es que el recurso ajeno **no se lea ni se modifique**.

## Para adaptarlo a tu proyecto

1. Cambiá `Order` / `AppDbContext` / rutas por los de tu dominio.
2. Ajustá el claim de identidad al que use tu app (`sub`, `ClaimTypes.NameIdentifier`, etc.).
3. Si usás otra base de prueba (SQLite en memoria), reemplazá el registro del `DbContext`.
4. Corré `dotnet test` y **adjuntá la captura** de la ejecución en verde.

## Referencia

- [Pruebas de integración en ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/aspnet/core/test/integration-tests)
