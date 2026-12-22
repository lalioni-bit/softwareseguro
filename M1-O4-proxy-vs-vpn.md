# Módulo I · Objetivo 4 — Instalación de proxy (Burp Suite) y proxy vs VPN

> **Nota.** La consigna tiene dos partes: la **captura de pantalla** que demuestra la intercepción del tráfico con Burp, y la **explicación** de qué es un proxy y en qué se diferencia de una VPN. La captura la tenés que tomar vos sobre tu entorno; dejo abajo los pasos para generarla y la explicación completa.

## Parte práctica: interceptar tráfico con Burp Suite — PENDIENTE (captura propia)

Pasos para configurar Burp y obtener la captura que pide la consigna:

1. **Instalar Burp Suite Community Edition** desde el sitio de PortSwigger.
2. **Configurar el navegador para que use el proxy de Burp** (por defecto `127.0.0.1:8080`). La forma más simple es usar el navegador embebido de Burp (*Proxy → Intercept → Open Browser*), que ya viene preconfigurado.
3. **Instalar el certificado CA de Burp** en el navegador, para poder interceptar también el tráfico HTTPS (si no, el navegador avisa que el certificado no es de confianza). Se descarga desde `http://burpsuite` con el proxy activo.
4. **Activar la intercepción** (*Proxy → Intercept → Intercept is on*).
5. **Entrar a uno de los laboratorios de Software Seguro** desde ese navegador. La petición queda retenida en Burp.
6. **Tomar la captura de pantalla** mostrando la petición HTTP interceptada (método, URL, headers y cuerpo) en la pestaña Proxy → Intercept o en el HTTP history.

`[captura: petición de un lab de Software Seguro interceptada en Burp]`

Con eso queda demostrado que el tráfico entre el navegador y el sitio pasa por Burp y puede verse y modificarse antes de llegar al servidor.

## ¿Qué es un proxy y cuál es la diferencia con una VPN?

### Qué es un proxy

Un **proxy** es un intermediario que se ubica entre un cliente (el navegador) y un servidor: en lugar de que el navegador hable directo con el sitio, le habla al proxy, y el proxy reenvía la petición y devuelve la respuesta. Como todo el tráfico pasa por él, puede **ver, registrar y modificar** las peticiones y respuestas.

Un proxy trabaja normalmente a **nivel de aplicación** (HTTP/HTTPS) y suele configurarse **por aplicación**: se le dice al navegador "usá este proxy", y solo ese navegador lo usa.

**Burp Suite** es un proxy de intercepción pensado para seguridad: se pone en el medio del tráfico web del navegador para poder examinar cada petición, detenerla, modificarla y reenviarla. Por eso es la herramienta base para los laboratorios del curso: permite ver exactamente qué envía la aplicación y cambiarlo para probar vulnerabilidades. Para interceptar HTTPS necesita que se confíe en su certificado, porque técnicamente hace un "hombre en el medio" consentido sobre el propio tráfico.

### Qué es una VPN

Una **VPN (Virtual Private Network)** crea un **túnel cifrado** entre el dispositivo y un servidor de la VPN, y hace que **todo el tráfico de red del dispositivo** salga por ese túnel. Trabaja a un nivel más bajo (de red), así que no afecta a una sola aplicación sino a todo el equipo, y su objetivo principal es **privacidad y conectividad**: ocultar el origen del tráfico frente a terceros y, muchas veces, dar acceso a una red remota (por ejemplo, la red interna de una empresa) como si el dispositivo estuviera físicamente ahí.

### Diferencias principales

| | Proxy (tipo Burp) | VPN |
|---|---|---|
| **Para qué se usa** | Ver y modificar el tráfico (inspección, pruebas de seguridad, filtrado) | Privacidad y acceso remoto a una red |
| **Nivel** | Aplicación (HTTP/HTTPS, por app) | Red (todo el tráfico del dispositivo) |
| **Alcance** | Normalmente una aplicación configurada | Todo el equipo |
| **Cifrado** | No cifra por sí mismo; de hecho un proxy de intercepción descifra el HTTPS para poder leerlo | Cifra todo el tráfico dentro del túnel |
| **Visibilidad del contenido** | El objetivo es justamente ver y poder cambiar el contenido | El objetivo es que nadie *fuera* del túnel vea el contenido |
| **Quién lo opera** | Lo controla quien analiza el tráfico (en Burp, uno mismo) | Un proveedor o la propia organización |

En una frase: **un proxy como Burp se mete en el medio del tráfico para inspeccionarlo y modificarlo; una VPN encapsula y cifra todo el tráfico para protegerlo y para conectarse a una red remota.** Son herramientas con fines casi opuestos en cuanto a la visibilidad del contenido, aunque ambas se ubiquen "en el camino" de la comunicación.

## Referencia

- [Descargar Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
