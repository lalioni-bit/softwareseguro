# Módulo VI · Objetivo 9 — Análisis de riesgo: SSRF en la nube y previsualización de enlaces

Función: la API ASP.NET Core corre en una VM en la nube; el usuario pega una URL, la API la descarga y devuelve título e imagen para una tarjeta. Un pentester demostró SSRF.

## 1. El servicio de metadatos de instancia y por qué escala el ataque

**Qué es.** En AWS, Azure y GCP, cada instancia puede consultar un endpoint interno especial, `http://169.254.169.254/`, que le devuelve **metadatos sobre sí misma**. Solo es accesible desde la propia instancia; desde Internet no se llega.

**Qué información sensible contiene.** Entre otras cosas:

- **Credenciales temporales del rol asignado a la máquina** (rol IAM en AWS, identidad administrada en Azure/GCP): un token de acceso con los permisos que tenga ese rol.
- **user-data:** el script de arranque, que a veces incluye secretos.
- Datos de red y de configuración de la instancia.

**Por qué escala de "leer una URL" a "comprometer la cuenta en la nube".** La función de previsualización hace que **el servidor** consulte una URL del usuario. Si el usuario pone `http://169.254.169.254/.../security-credentials/...`, el servidor consulta ese endpoint interno —al que el atacante no llega directo— y, como la función devuelve el contenido en la tarjeta, le **entrega las credenciales del rol**. Con esas credenciales el atacante actúa con los permisos de la máquina sobre la cuenta en la nube: según el rol, leer buckets, tocar bases, crear recursos. Una falla que parecía "mostrar un título" termina en control de parte de la infraestructura.

```mermaid
sequenceDiagram
    autonumber
    actor At as Atacante
    participant API as API en la VM
    participant IMDS as 169.254.169.254
    participant Nube as API de la nube

    At->>API: 1. POST /api/preview { url: "http://169.254.169.254/.../security-credentials/rol" }
    API->>IMDS: 2. GET a los metadatos (la VM sí puede)
    IMDS-->>API: 3. Credenciales temporales del rol
    API-->>At: 4. Las credenciales, dentro de la "tarjeta"
    At->>Nube: 5. Usa las credenciales con los permisos del rol
```

## 2. IMDSv1 vs IMDSv2

| | IMDSv1 | IMDSv2 |
|---|---|---|
| Cómo se pide | `GET` directo al endpoint, sin nada más | Primero un `PUT` para obtener un token de sesión, con un header propio; después cada `GET` debe llevar ese token en un header |
| Protección de salto de red | Ninguna | El token tiene un **TTL de salto** (`hop limit`) bajo, pensado para que no atraviese un proxy o reenvío |

**Qué mitiga y qué no.** IMDSv2 frena las SSRF que **solo permiten un `GET` simple** sin control de headers: como primero hay que hacer un `PUT` con un header específico para conseguir el token, una SSRF limitada a `GET` no obtiene nada. **No** protege contra una SSRF más capaz, que permita elegir el método (`PUT`) y agregar headers arbitrarios: esa puede completar el protocolo de IMDSv2 igual. Por eso es una defensa importante pero no suficiente por sí sola.

## 3. Por qué validar en el frontend no es una defensa de seguridad

El componente valida la URL con una expresión regular antes de llamar a `/api/preview`. Eso corre **en el navegador**, y la API acepta peticiones de cualquier cliente. El atacante **no usa la SPA**: llama directo a la API.

```http
POST /api/preview
Content-Type: application/json

{ "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/" }
```

Con `curl` o Burp, la validación del `LinkPreview.jsx` ni se ejecuta. Las comprobaciones del frontend mejoran la experiencia (avisar al usuario de una URL mal escrita), pero **la seguridad tiene que estar en el servidor**, que es el que hace la petición peligrosa.

## 4. Diseño seguro de la función

- **En el servidor (aplicación):** lista blanca de destinos si es posible; si debe ser abierta, resolver el DNS y rechazar IPs no públicas (loopback, privadas, link-local incluido `169.254.0.0/16`), esquema solo `https`, no seguir redirecciones sin revalidar, conectarse a la IP ya validada (cerrando el DNS rebinding), timeout y tope de tamaño. Es el `UrlGuard` del Objetivo 6.
- **En la red (egress):** bloquear desde la VM el acceso a `169.254.169.254` y a los rangos internos que la función no necesita. Así, aunque el código falle, la petición no llega.
- **En la nube:** IMDSv2 obligatorio y **rol de mínimos privilegios** en la VM, para que, si se filtran credenciales, sirvan para lo menos posible.
- **En la respuesta:** no reenviar el cuerpo crudo. Extraer en el servidor solo título e imagen, validar que la imagen sea realmente una imagen y devolver únicamente esos campos. Mensajes de error genéricos, sin distinguir "rechazado" de "timeout".

## 5. Matriz de riesgo

Escala: Probabilidad y Impacto en Bajo / Medio / Alto; Riesgo residual como combinación.

| Escenario | Probabilidad | Impacto | Riesgo residual |
|---|---|---|---|
| **(a) Solo validación en el servidor** | Media | Alto | **Alto** — la validación cierra la mayoría de los casos, pero un bypass (redirección, DNS rebinding, una forma de IP no contemplada) sigue llegando a metadatos; el impacto sigue siendo el robo de credenciales |
| **(b) Validación + IMDSv2** | Baja | Alto | **Medio** — IMDSv2 frena las SSRF de solo-GET; el impacto, si se logra, sigue siendo alto, pero hacen falta dos fallas a la vez |
| **(c) Validación + IMDSv2 + egress filtering + rol de mínimos privilegios** | Baja | Bajo/Medio | **Bajo** — aunque algo falle, el egress bloquea el destino y, si aun así se filtraran credenciales, el rol mínimo limita lo que se puede hacer con ellas |

Justificación: cada capa ataca un eslabón distinto. La validación baja la probabilidad; IMDSv2 agrega una condición más para que el ataque funcione; el egress filtering corta el camino de red; el mínimo privilegio reduce el impacto final. Ninguna sola lleva el riesgo a bajo; las cuatro juntas sí.

## 6. Párrafo para un gerente no técnico

> Aunque la función solo muestre una tarjeta con el título de un enlace, para generarla nuestro servidor abre por su cuenta la dirección que pega el usuario. Un atacante puede aprovechar eso para que el servidor consulte, en su nombre, un recurso interno de la nube que guarda las llaves de acceso de la máquina: direcciones a las que él, desde afuera, no puede llegar, pero el servidor sí. Si obtiene esas llaves, pasa a operar con los permisos de nuestra infraestructura, no solo con los de una tarjeta. Por eso lo clasificamos como crítico: el daño no se mide por lo que la función muestra, sino por lo que el servidor puede alcanzar al hacer esa consulta. La corrección combina validar los destinos en el servidor, bloquear por red el acceso a esos recursos internos y reducir al mínimo los permisos de la máquina.

## Referencias

- [AWS: IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [OWASP Cheat Sheet: SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [PortSwigger: SSRF contra endpoints de metadatos de la nube](https://portswigger.net/web-security/ssrf)
