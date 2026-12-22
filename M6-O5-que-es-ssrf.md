# Módulo VI · Objetivo 5 — ¿Qué es SSRF? (Conceptos, tipos e impacto)

## 1. Definición: quién hace la petición y qué confianza se abusa

Un **SSRF (Server-Side Request Forgery)** es una falla en la que el atacante logra que **el servidor** haga una petición de red a un destino que el atacante elige. El patrón aparece en cualquier función donde la aplicación descarga o consulta una URL que el usuario proporciona (importar una imagen desde un enlace, un webhook, una previsualización de enlaces, un generador de PDF).

- **La petición maliciosa la hace el servidor, no el atacante.** El atacante solo entrega la URL; es la aplicación la que se conecta.
- **La confianza que se abusa es la de la red interna en el propio servidor.** La aplicación está dentro de la red de confianza y puede llegar a recursos que desde Internet no son accesibles (servicios internos, paneles de administración, el endpoint de metadatos de la nube). El atacante, que desde afuera no alcanza esos destinos, los alcanza **a través** del servidor, que sí tiene acceso.

## 2. Relación con OWASP A10:2021 y CWE-918, y por qué creció

- **OWASP Top 10 A10:2021 – Server-Side Request Forgery.** Entró al Top 10 en 2021, elegida directamente por la comunidad por su creciente importancia.
- **CWE-918 – Server-Side Request Forgery.**

**Por qué creció tanto.** Las aplicaciones modernas hacen muchas peticiones salientes con datos del usuario: webhooks, previsualización de enlaces en chats, importadores de URLs, generadores de PDF o capturas que renderizan una página, integraciones con APIs de terceros. Cada una de esas funciones es un punto donde el servidor sale a la red con un destino influido por el usuario. Además, el auge de la nube volvió el impacto mucho más grave por el endpoint de metadatos (punto 5).

## 3. Visible, ciega y semi-ciega

| Tipo | Qué ve el atacante | Cómo se detecta |
|---|---|---|
| **Con respuesta visible** | El contenido de la respuesta del destino interno | Directo: se lee lo que vuelve |
| **Ciega (blind)** | Nada del contenido | Haciendo que el servidor se conecte a un dominio controlado por el atacante y observando esa conexión |
| **Semi-ciega** | Solo señales indirectas: código de estado, tiempos de respuesta, tamaño | Comparando esas señales entre un destino que existe y uno que no |

**Cómo se detecta una SSRF ciega.** Se le pide al servidor que acceda a una URL única controlada por el atacante (por ejemplo `http://<id-unico>.collaborator.example`). Si llega la conexión a ese dominio, la SSRF existe aunque la aplicación no muestre nada. **Burp Collaborator** cumple ese rol: genera dominios únicos y registra las conexiones DNS/HTTP entrantes, de modo que se confirma la falla y se puede incluso extraer datos por ese canal.

## 4. Cuatro lugares en una app .NET donde el servidor hace una petición con un dato del usuario

1. **Una URL en un campo JSON:** el típico `{ "url": "..." }` de un importador de avatar o un webhook.
2. **Un header como `Host` o `Referer`:** la aplicación los usa para construir un enlace y luego lo consulta.
3. **Un XML con entidades externas (XXE):** el documento referencia una entidad externa y el parser sale a buscarla.
4. **Una imagen o un HTML que se renderiza en el servidor:** un generador de PDF o de miniaturas que descarga los recursos (`<img src>`, hojas de estilo) referenciados por el usuario.

(Un quinto caso frecuente: un parámetro de redirección o de "callback" que la aplicación consulta.)

## 5. Cuatro objetivos internos y su impacto

| Objetivo | Qué es | Impacto |
|---|---|---|
| **localhost / 127.0.0.1** | Servicios que corren en el mismo servidor y solo escuchan local | Acceso a paneles de administración o APIs internas sin autenticación |
| **Rangos privados** (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) | Otros equipos de la red interna | Alcance a bases de datos, colas, servicios internos no expuestos |
| **169.254.169.254** (metadatos de la nube) | Endpoint de metadatos de instancia en AWS/Azure/GCP | **El más grave:** puede entregar credenciales temporales del rol de la máquina y comprometer la cuenta en la nube (ver Objetivo 9) |
| **Paneles / servicios sin autenticación** | Consolas internas, bases, colas que confían en estar "dentro" | Lectura o control de esos servicios usando la confianza de la red |

## 6. Por qué un filtro de "localhost"/"127.0.0.1" no sirve

Filtrar esas cadenas asume que hay una sola forma de escribir cada dirección, y no la hay. La **misma dirección** se puede expresar de muchas maneras que el filtro no reconoce pero que el sistema sí resuelve a loopback:

1. **Decimal:** `http://2130706433/` (es 127.0.0.1 como entero).
2. **Hexadecimal:** `http://0x7f000001/`.
3. **IPv6:** `http://[::1]/`, o la forma mapeada `http://[::ffff:127.0.0.1]/`.
4. **Un dominio que resuelve a 127.0.0.1** (hay servicios y dominios propios configurados así).

**Bypass por redirección.** El atacante da una URL pública que el filtro acepta (`http://sitio-del-atacante.example`), pero ese servidor responde con un `302` que redirige a `http://169.254.169.254/...`. Si la aplicación sigue las redirecciones automáticamente, valida la URL "buena" y termina conectándose a la interna.

Por eso la defensa no es una lista negra de cadenas, sino: lista **blanca** de destinos permitidos, **resolver el DNS y validar la IP resultante** (rechazando loopback, privadas, link-local), **no seguir redirecciones** sin revalidar, y conectarse a la IP ya validada para cerrar la ventana de DNS rebinding (ver Objetivo 6).

## 7. SSRF vs CSRF

| | SSRF | CSRF |
|---|---|---|
| ¿Quién envía la petición? | El **servidor** vulnerable | El **navegador** de la víctima |
| ¿A quién va dirigida? | A recursos internos o de la red a los que el atacante no llega directo | Al propio sitio donde la víctima tiene sesión |
| ¿Qué confianza se abusa? | La de la red interna en el servidor | La del servidor en el navegador (la cookie que viaja sola) |
| Defensa principal | Lista blanca de destinos + validación de IP + control de salida de red | Token anti-CSRF + `SameSite` |

En una frase: **CSRF engaña al navegador para que actúe contra el servidor; SSRF engaña al servidor para que actúe contra la red interna.**

## Referencias

- [OWASP Top 10 A10:2021 – SSRF](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)
- [OWASP: Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
- [OWASP Cheat Sheet: SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf)
