# Módulo VIII · Objetivo 1 — Clave pública y clave privada: cifrar y firmar con RSA

Práctica ejecutada con OpenSSL 3.0.13. No se incluye la clave privada en esta entrega.

---

## Respuestas

### 1. ¿Qué archivo le pasarías a un compañero y cuál no compartirías nunca? ¿Por qué?

Le pasaría `publica.pem` y no compartiría nunca `privada.pem`.

La clave pública está hecha para circular: con ella los demás solo pueden cifrar mensajes para mí y verificar mis firmas. No sirve para descifrar ni para firmar, así que no pasa nada si la ve cualquiera.

La clave privada es la que descifra lo que me envían y la que genera mis firmas. Quien la tenga puede leer todo lo que fue cifrado para mí y firmar haciéndose pasar por mí. Por eso no se comparte ni siquiera por un canal seguro: si un compañero necesita cifrar o firmar, genera su propio par.

### 2. Para mandarte un mensaje secreto, ¿qué clave usa tu compañero para cifrar? ¿Con cuál lo descifrás vos?

Mi compañero cifra con **mi clave pública** (`publica.pem`) y yo descifro con **mi clave privada** (`privada.pem`).

En el paso 2 el mensaje se cifró con `-pubin -inkey publica.pem` y se descifró con `-inkey privada.pem`. El archivo cifrado `mensaje.enc` ocupa 256 bytes (el tamaño de la clave de 2048 bits) y al descifrarlo se recupera el texto original:

```text
$ openssl pkeyutl -decrypt -inkey privada.pem -pkeyopt rsa_padding_mode:oaep -in mensaje.enc
Hola Bitsion
```

### 3. Para firmar un mensaje, ¿qué clave usás? ¿Con cuál verifican los demás la firma?

Firmo con **mi clave privada** y los demás verifican con **mi clave pública**.

Es el uso inverso al del cifrado: como solo yo tengo la privada, solo yo puedo generar esa firma, y como la pública la tiene cualquiera, cualquiera puede comprobarla.

### 4. ¿Qué pasó al verificar la firma después de modificar el mensaje? ¿Qué demuestra eso?

La verificación falló. La firma se calculó sobre el hash SHA-256 del texto "Hola Bitsion"; al cambiar el contenido a "Chau Bitsion" el hash es otro y ya no coincide con el que quedó firmado.

Eso demuestra dos cosas:

- **Integridad:** la firma está atada al contenido exacto. Cualquier cambio, aunque sea de un carácter, la invalida.
- **Autenticidad:** una firma válida solo puede haberla generado quien tiene la clave privada. Quien modifica el mensaje no puede volver a firmarlo sin esa clave.

### 5. ¿Qué problema del cifrado simétrico (Módulo VII) resuelve tener dos claves?

El de la **distribución de la clave**. En el cifrado simétrico las dos partes necesitan la misma clave secreta, y antes de poder comunicarse de forma segura tienen que hacérsela llegar por algún canal que ya sea seguro. Además hace falta una clave distinta por cada par de personas.

Con dos claves, lo único que se intercambia es la pública, que no es secreta: se puede publicar o enviar por un canal inseguro sin comprometer nada. Cada persona necesita un solo par, sin importar con cuántas se comunique.

Como beneficio adicional aparece la firma digital, que con una clave compartida no es posible: si dos personas tienen la misma clave, no se puede probar cuál de las dos generó un mensaje.

---

## Salida de los comandos de verificación de firma

### Paso 3 — Verificación con el mensaje original

```text
$ openssl dgst -sha256 -sign privada.pem -out firma.bin mensaje.txt
$ openssl dgst -sha256 -verify publica.pem -signature firma.bin mensaje.txt
Verified OK
```

### Paso 4 — Verificación de la misma firma con el mensaje modificado

```text
$ echo "Chau Bitsion" > mensaje.txt
$ openssl dgst -sha256 -verify publica.pem -signature firma.bin mensaje.txt
4027E46D7D7F0000:error:02000068:rsa routines:ossl_rsa_verify:bad signature:../crypto/rsa/rsa_sign.c:430:
4027E46D7D7F0000:error:1C880004:Provider routines:rsa_verify:RSA lib:../providers/implementations/signature/rsa_sig.c:774:
Verification failure
```

El primer comando termina con código de salida 0 y el segundo con código 1. Las dos líneas de error son el detalle que agrega OpenSSL 3 (`bad signature`); el identificador hexadecimal del comienzo cambia en cada ejecución.
