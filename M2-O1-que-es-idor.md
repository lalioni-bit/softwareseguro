# Módulo II · Objetivo 1 — ¿Qué es un IDOR? (Conceptos y clasificación)

## 1. Definición y por qué es una falla de autorización

Un **IDOR (Insecure Direct Object Reference)** es una falla que aparece cuando una aplicación usa un identificador que manda el usuario (el `id` de una factura, de un documento, de un pedido) para acceder a un objeto **sin verificar que ese usuario tenga permiso sobre ese objeto en particular.** Cambiando el identificador, el usuario llega a datos o acciones de otros.

Es una falla de **autorización** y no de **autenticación**, y la diferencia importa:

- **Autenticación** es "¿quién sos?". En un IDOR típico este paso está bien: el usuario inició sesión y la aplicación sabe quién es.
- **Autorización** es "¿podés acceder a *esto*?". Es el paso que falla: la aplicación confirma que hay un usuario válido, pero no comprueba que ese recurso puntual le corresponda.

Por eso un IDOR se explota con un usuario legítimo y autenticado: no hace falta robar ninguna identidad, alcanza con pedir un recurso ajeno.

## 2. Relación con OWASP y CWE

- **OWASP Top 10 A01:2021 – Broken Access Control.** IDOR es uno de los casos más comunes de control de acceso roto, la categoría N.º 1 del Top 10.
- **OWASP API Security API1:2023 – BOLA (Broken Object Level Authorization).** Es el mismo problema expresado para APIs: falta la autorización a nivel de *objeto*. Es el riesgo N.º 1 del Top 10 de APIs.
- **CWE-639 – *Authorization Bypass Through User-Controlled Key*.** El identificador controlado por el usuario es la "llave" que permite saltear la autorización.

## 3. Escalamiento horizontal vs. vertical

| | Escalamiento horizontal | Escalamiento vertical |
|---|---|---|
| Qué es | Acceder a datos de **otro usuario del mismo rol** | Acceder a **funciones de un rol superior** |
| Ejemplo en Bitsion | `GET /api/facturas/1043` siendo mía la 1042: veo la factura de otro cliente | `POST /api/admin/usuarios/5/rol` siendo un usuario común: me asigno rol de administrador |

En los dos casos el identificador o el endpoint están al alcance del usuario; lo que falta es la comprobación de que le corresponda.

## 4. Cuatro lugares (además de la URL) donde puede viajar el identificador vulnerable

El identificador no siempre está en la ruta. También aparece en:

1. **Query string:** `GET /api/facturas?id=1043`.
2. **Cuerpo JSON:** `{ "facturaId": 1043 }` en un POST/PUT.
3. **Headers / cookies:** un `X-Account-Id` o un valor en una cookie que la aplicación usa para elegir el recurso.
4. **Nombre de archivo:** `GET /descargas/contrato_1043.pdf`, donde cambiar el número entrega un archivo ajeno.

La lección: hay que verificar la propiedad **venga de donde venga** el identificador, no solo cuando está en la URL.

## 5. ¿Usar GUIDs en lugar de IDs numéricos soluciona un IDOR?

**No lo soluciona; solo lo dificulta un poco.** Un GUID (por ejemplo `a3f2...-...`) es largo y no se puede recorrer secuencialmente como un número, así que **adivinarlo** es inviable. Pero un IDOR no depende de adivinar: depende de que falte el control de acceso. Si el atacante consigue el GUID por otra vía —aparece en una URL compartida, en un log, en una respuesta de otra parte de la API, en un correo, en el historial del navegador—, el acceso sigue funcionando igual, porque la aplicación nunca verifica la propiedad.

Usar GUIDs es una capa útil (hace más difícil la enumeración masiva y evita filtrar cuántos registros hay), pero es **defensa por oscuridad**. La solución real es verificar, en cada acceso, que el recurso pertenece al usuario autenticado o que este tiene permiso sobre él (ver el Objetivo 2 del módulo).

## Referencias

- [OWASP Cheat Sheet: IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 A01:2021 – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP API1:2023 – Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [CWE-639](https://cwe.mitre.org/data/definitions/639.html)
