# Módulo VII · Objetivo 2 — Codificación, hashes y cifrado simétrico AES-256

Herramientas usadas: utilidades de línea de comandos (`base64`, `basenc`, `md5sum`, `sha1sum`, `sha256sum`, `od`) y OpenSSL 3.0.13. En Windows están disponibles desde Git Bash.

---

## Actividad A · Codificación

### 1. "HOLA que tal" a Base64

```text
$ echo -n "HOLA que tal" | base64
SE9MQSBxdWUgdGFs
```

### 2. Decodificar `QklUU0lPTg==`

```text
$ echo -n "QklUU0lPTg==" | base64 -d
BITSION
```

### 3. "¿Seguro?>>" en Base64 estándar y en Base64 URL safe

```text
$ echo -n '¿Seguro?>>' | base64
wr9TZWd1cm8/Pj4=

$ echo -n '¿Seguro?>>' | basenc --base64url
wr9TZWd1cm8_Pj4=
```

**Qué cambia.** En este texto cambia un solo carácter: la `/` del estándar pasa a ser `_`. La regla completa de la variante URL safe es: `+` se reemplaza por `-` y `/` por `_`. Además, muchas veces se omite el relleno `=` del final (así se hace en los JWT).

**Por qué existe.** Los caracteres `+`, `/` y `=` tienen significado propio dentro de una URL: `/` separa partes de la ruta, `+` se interpreta como un espacio en los parámetros y `=` separa clave y valor. Un valor en Base64 estándar puesto en una URL o en un nombre de archivo se rompe o hay que volver a codificarlo. La variante URL safe usa solo caracteres que pueden viajar tal cual.

### 4. ¿Por qué codificar no es cifrar? ¿Qué se necesitó para revertir el punto 2?

Para revertir el valor del punto 2 no hizo falta **nada más que conocer el algoritmo**, que es público: ninguna clave, ningún secreto. Cualquiera que vea `QklUU0lPTg==` puede obtener `BITSION`.

Esa es la diferencia: la codificación cambia la *representación* de un dato para poder transportarlo o guardarlo (por ejemplo, bytes binarios dentro de un texto), y es reversible por cualquiera. El cifrado protege la *confidencialidad*: sin la clave no se puede recuperar el contenido. Guardar una contraseña o un dato sensible en Base64 equivale a guardarlo en texto plano.

---

## Actividad B · Hashes

### 1. MD5, SHA-1 y SHA-256 de "materia"

```text
$ echo -n "materia" | md5sum
ea9f44d47a98e4434fe1ad9105c0c64a

$ echo -n "materia" | sha1sum
f5c44c2be5afe425d84f46d68bcbb61a8266be85

$ echo -n "materia" | sha256sum
3aa1015400c951594b548626c190d7fe3f7ecfde09302f9c9ec1b6f592d36926
```

| Algoritmo | Caracteres hexadecimales | Bits (4 por carácter) |
|---|---|---|
| MD5 | 32 | 128 |
| SHA-1 | 40 | 160 |
| SHA-256 | 64 | 256 |

La longitud de la salida es siempre la misma para cada algoritmo, sin importar el tamaño de la entrada.

### 2. Hashes de "Materia" y de "materib"

| Entrada | MD5 | SHA-1 | SHA-256 |
|---|---|---|---|
| `materia` | `ea9f44d4…05c0c64a` | `f5c44c2b…8266be85` | `3aa10154…92d36926` |
| `Materia` | `73eb7809…304e2325` | `b815bae6…1a292846` | `b237127a…7e2aa044` |
| `materib` | `485f507f…27e5ccc8` | `5c2577f7…8665b14b` | `5724be2e…e8c142e5` |

Valores completos:

```text
Materia
  MD5     73eb7809b96d7a1ab80473be304e2325
  SHA-1   b815bae6c03719081b316e1d9a474fd91a292846
  SHA-256 b237127a30c92a3b8920b54f0ededf173d39bacf037afb9465f4cf8e7e2aa044

materib
  MD5     485f507fcd2ff54282cf4f2a27e5ccc8
  SHA-1   5c2577f745083f09064bb3387ac850aa8665b14b
  SHA-256 5724be2e6c27aa6eada9d6e39f4c689be73fcb151dcfbc20c22ea55de8c142e5
```

**No se parecen en nada.** Cambiar una sola letra (o solo pasarla a mayúscula) produce un hash completamente distinto, sin ninguna relación visible con el anterior. Es el **efecto avalancha**: un cambio mínimo en la entrada modifica aproximadamente la mitad de los bits de la salida. Gracias a eso no se puede deducir cuánto se parecen dos entradas mirando sus hashes, ni acercarse de a poco a una entrada a partir de un hash.

### 3. Integridad de archivos

```text
$ echo 'Total a pagar: $1000' > factura.txt
$ sha256sum factura.txt
724ad84ffe34db8a104591eaaf1b39ee84a5cc08f8e8f796ce3cdf6dd7ab1716  factura.txt

$ echo 'Total a pagar: $9000' > factura.txt
$ sha256sum factura.txt
097a615904550b7b3e85a7fec7d1531a5896fed3108bb0c67f8f308aa8d71201  factura.txt
```

Cambió un solo dígito y el hash es totalmente otro.

**Cómo se usa para detectar una modificación.** Se calcula el hash del archivo original y se guarda o se publica por un canal distinto del archivo (por ejemplo, el sitio oficial publica el SHA-256 de cada descarga). Quien recibe el archivo vuelve a calcular el hash y lo compara: si coincide, el contenido es idéntico bit a bit; si no, el archivo fue alterado o se dañó.

Un límite importante: el hash solo detecta cambios si quien modifica el archivo **no puede cambiar también el hash guardado**. Para protegerse de alguien que controla ambos hace falta una firma digital o un HMAC, que requieren una clave (Módulo VIII).

### 4. ¿Por qué MD5 y SHA-1 se consideran obsoletos?

Porque para los dos se conocen **colisiones prácticas**: es posible fabricar dos contenidos distintos con el mismo hash. En MD5 se logra en segundos con una computadora común; en SHA-1 se demostró públicamente en 2017. Con eso se rompe la garantía que se espera de un hash en firmas digitales, certificados y verificación de integridad: alguien podría hacer firmar un documento y presentar después otro con el mismo hash.

A eso se suma que sus salidas son cortas (128 y 160 bits) y que son muy rápidos de calcular, lo que los hace especialmente malos para guardar contraseñas. Hoy se usa SHA-256 o superior (familias SHA-2 y SHA-3) para integridad y firmas, y algoritmos lentos diseñados para ese fin (Argon2, bcrypt, PBKDF2) para contraseñas.

---

## Actividad C · Cifrado simétrico AES-256

```text
Clave (256 bits): 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
IV    (16 bytes): a1b2c3d4e5f60718293a4b5c6d7e8f90
```

### 1. "Reunion secreta a las 18hs" con AES-256-CBC, en Base64

```text
$ echo -n "Reunion secreta a las 18hs" | openssl enc -aes-256-cbc \
    -K 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f \
    -iv a1b2c3d4e5f60718293a4b5c6d7e8f90 -base64
Nw7yz5q/zrHXqE8eHnLETA0p7ewAbAJGV8wU9GV/qvE=
```

Comprobación: descifrando ese resultado con la misma clave y el mismo IV se recupera `Reunion secreta a las 18hs`.

**Para qué sirve el IV.** El vector de inicialización es un valor que se mezcla con el primer bloque antes de cifrarlo. Gracias a él, cifrar dos veces el mismo mensaje con la misma clave produce resultados distintos, y un observador no puede saber que se envió el mismo contenido ni reconocer mensajes que empiezan igual.

- **No es secreto:** se envía junto con el texto cifrado.
- **No se reutiliza:** tiene que ser distinto, y en CBC además impredecible, para cada mensaje cifrado con la misma clave. Se genera con un generador criptográfico.
- **No reemplaza a la clave:** conocer el IV sin la clave no permite descifrar.

El IV fijo de este ejercicio sirve para que todos obtengamos el mismo resultado; en un sistema real sería un error.

### 3. Dos bloques iguales con AES-256-ECB y con AES-256-CBC

Texto: `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` (32 letras A = dos bloques idénticos de 16 bytes).

```text
$ echo -n "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" | openssl enc -aes-256-ecb -K <clave> | od -An -tx1 -v -w16 | tr -d ' '
72ada3664473c418c917a496fcc37066      <- bloque 1
72ada3664473c418c917a496fcc37066      <- bloque 2 (idéntico al 1)
9f3b7504926f8bd36e3118e903a4cd4a      <- bloque de relleno

$ echo -n "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" | openssl enc -aes-256-cbc -K <clave> -iv <iv> | od -An -tx1 -v -w16 | tr -d ' '
31efae976cd18296f2ab323715190d08      <- bloque 1
a213aee5b27d1acfda3b231a6d12d189      <- bloque 2 (distinto del 1)
6fbc77109072ec390ca48db66b8340a3      <- bloque de relleno
```

**Diferencia.** En ECB los dos primeros bloques cifrados son idénticos; en CBC son completamente distintos.

**Por qué.** ECB cifra cada bloque por separado y siempre de la misma forma: a bloques de texto iguales les corresponden bloques cifrados iguales. CBC combina cada bloque con el bloque cifrado anterior (y el primero con el IV) antes de cifrarlo, así que dos bloques iguales dan resultados diferentes.

**Qué filtra ECB.** Los **patrones** del mensaje. Sin conocer la clave, quien ve el texto cifrado puede saber qué bloques se repiten, dónde se repiten y si dos mensajes distintos comparten partes. En datos con mucha repetición (imágenes, registros con campos fijos) la estructura del original sigue siendo reconocible después de cifrar. Por eso ECB no se usa para cifrar datos.

### 4. ¿Qué modo de AES se usa con mayor frecuencia en TLS 1.3?

**GCM** (Galois/Counter Mode), en las suites `TLS_AES_128_GCM_SHA256` y `TLS_AES_256_GCM_SHA384`.

TLS 1.3 solo admite cifrados autenticados (AEAD), que además de cifrar verifican que el mensaje no fue modificado. GCM cumple esas dos funciones en una sola operación y es muy rápido en procesadores con instrucciones AES. CBC, que en versiones anteriores de TLS dio lugar a varios ataques, quedó fuera de TLS 1.3.
