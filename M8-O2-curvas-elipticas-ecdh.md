# Módulo VIII · Objetivo 2 — Introducción a las curvas elípticas (ECC)

Práctica ejecutada con OpenSSL 3.0.13. No se incluyen las claves privadas en esta entrega.

---

## Parte A — Una curva de juguete

Curva: **y² = x³ + 2x + 2 (mod 17)**

Un punto (x, y) pertenece a la curva si los dos lados de la ecuación dan el mismo resto al dividir por 17.

| Punto | Lado izquierdo: y² mod 17 | Lado derecho: (x³ + 2x + 2) mod 17 | ¿Pertenece? |
|---|---|---|---|
| (5, 1) | 1² = 1 → **1** | 125 + 10 + 2 = 137 → 137 − 8·17 = **1** | **Sí** |
| (6, 3) | 3² = 9 → **9** | 216 + 12 + 2 = 230 → 230 − 13·17 = **9** | **Sí** |
| (5, 2) | 2² = 4 → **4** | 125 + 10 + 2 = 137 → **1** | **No** (4 ≠ 1) |
| (0, 6) | 6² = 36 → 36 − 2·17 = **2** | 0 + 0 + 2 = **2** | **Sí** |

**Resultado:** pertenecen a la curva (5, 1), (6, 3) y (0, 6). El punto (5, 2) no pertenece.

Una observación: (5, 1) pertenece y (5, 2) no, aunque tienen la misma x. Para x = 5 el lado derecho vale 1, así que los únicos valores de y posibles son los que cumplen y² ≡ 1 (mod 17), es decir y = 1 e y = 16.

---

## Parte B — Acordar un secreto con ECDH

### Salida de los comandos

Paso 4 — Comparación de los secretos:

```text
$ openssl dgst -sha256 secreto_ana.bin secreto_beto.bin
SHA2-256(secreto_ana.bin)= 86f41258f4e920f477f66e664bbbb3b745df8f274316882c4dc1ae5861f9f46e
SHA2-256(secreto_beto.bin)= 86f41258f4e920f477f66e664bbbb3b745df8f274316882c4dc1ae5861f9f46e
```

Paso 5 — Tamaño de las claves públicas:

```text
$ wc -c ana_publica.pem publica.pem
178 ana_publica.pem
451 publica.pem
629 total
```

### 1. ¿Coinciden los hashes de los dos secretos? ¿Qué claves usó cada uno para calcularlo?

Sí, son idénticos: los dos archivos contienen el mismo secreto de 32 bytes.

- **Ana** lo calculó con **su clave privada** y **la clave pública de Beto**.
- **Beto** lo calculó con **su clave privada** y **la clave pública de Ana**.

Coinciden porque las dos cuentas llegan al mismo punto de la curva. Si la privada de Ana es el número *a* y la de Beto el número *b*, sus claves públicas son A = a × G y B = b × G. Ana calcula a × B = a × (b × G) y Beto calcula b × A = b × (a × G), que es el mismo punto. Ninguno de los dos tuvo que enviar su clave privada ni el secreto.

### 2. Si alguien intercepta las dos claves públicas, ¿puede calcular el secreto? ¿Por qué?

No. Para calcular el secreto hace falta al menos una de las dos claves privadas, y las públicas no alcanzan para obtenerlas.

Quien intercepta la comunicación conoce G, A = a × G y B = b × G. Para llegar al secreto tendría que recuperar *a* a partir de A (o *b* a partir de B), y eso es justamente lo que las curvas elípticas hacen inviable: multiplicar un punto por un número es rápido, pero deshacer esa operación no tiene ningún método eficiente conocido para una curva como P-256.

Una aclaración: esto protege contra quien solo **escucha**. ECDH por sí solo no dice de quién es cada clave pública, así que alguien capaz de **reemplazar** las claves en tránsito podría acordar un secreto con cada parte por separado. Por eso en la práctica las claves públicas se autentican, por ejemplo con certificados y firmas en TLS.

### 3. Compará el tamaño de `ana_publica.pem` con el de `publica.pem` (RSA, Objetivo 1). ¿Qué ventaja tiene usar claves más chicas?

| Archivo | Algoritmo | Tamaño |
|---|---|---|
| `ana_publica.pem` | Curva elíptica P-256 | 178 bytes |
| `publica.pem` | RSA de 2048 bits | 451 bytes |

La clave pública de curva elíptica ocupa menos de la mitad, y aun así ofrece más seguridad: P-256 equivale aproximadamente a un RSA de 3072 bits.

Ventajas de las claves más chicas:

- **Menos datos en cada conexión.** Certificados, firmas y mensajes de negociación más livianos, lo que acelera el inicio de las conexiones TLS.
- **Operaciones más rápidas.** Generar el par y firmar cuesta mucho menos cómputo que con RSA.
- **Menor consumo.** Importa en celulares, dispositivos chicos y servidores que atienden muchas conexiones.
- **Firmas y tokens más cortos.** Un JWT firmado con ES256 lleva una firma de 64 bytes, contra 256 bytes de uno firmado con RS256.
