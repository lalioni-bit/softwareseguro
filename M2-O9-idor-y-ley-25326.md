# Módulo II · Objetivo 9 — Evaluación de riesgo de hallazgos IDOR y Ley 25.326

## 1. La Ley 25.326 de Protección de Datos Personales

La Ley 25.326 (Habeas Data), sancionada en 2000 y **plenamente vigente** en Argentina, protege los datos personales asentados en archivos, registros y bases de datos, públicos o privados. Hay proyectos de reforma en el Congreso, pero a la fecha ninguno fue sancionado. El órgano de control es la Agencia de Acceso a la Información Pública (AAIP).

Obligaciones relevantes para la protección, confidencialidad y seguridad de los datos:

| Artículo | Qué establece |
|---|---|
| **Art. 2 (definiciones)** | "Dato personal": información sobre personas determinadas o determinables. "Dato sensible": origen racial o étnico, opiniones políticas, convicciones religiosas, afiliación sindical, salud y vida sexual |
| **Art. 4 (calidad)** | Los datos deben ser ciertos, adecuados, pertinentes y **no excesivos**; usarse solo para la finalidad declarada; y destruirse cuando dejan de ser necesarios |
| **Art. 5 (consentimiento)** | El tratamiento requiere consentimiento libre, expreso e informado, salvo excepciones (fuentes públicas, relación contractual, obligación legal) |
| **Art. 6 (información)** | Antes de recolectar hay que informar finalidad, destinatarios, responsable y los derechos del titular |
| **Art. 7 (datos sensibles)** | Nadie está obligado a darlos; su tratamiento está muy restringido |
| **Art. 9 (seguridad)** | **El responsable debe adoptar las medidas técnicas y organizativas necesarias para garantizar la seguridad y confidencialidad y evitar adulteración, pérdida, consulta o tratamiento no autorizado.** Está prohibido registrar datos en archivos que no reúnan condiciones técnicas de integridad y seguridad |
| **Art. 10 (confidencialidad)** | Responsable y quienes intervienen en el tratamiento están obligados al secreto profesional, aun después de terminada la relación |
| **Art. 11 (cesión)** | Los datos solo se ceden con consentimiento y para fines legítimos; el cesionario queda sujeto a las mismas obligaciones |
| **Art. 14 y 16 (derechos)** | Acceso: respuesta en **10 días corridos**. Rectificación, actualización o supresión: en **5 días hábiles** |
| **Art. 31 y 32 (sanciones)** | Sanciones administrativas (apercibimiento, multa, clausura) y figuras penales (arts. 117 bis y 157 bis del Código Penal) para el acceso ilegítimo a bancos de datos y la revelación de información protegida |

El artículo clave para un hallazgo de seguridad es el **9**: un IDOR que deja ver datos personales ajenos es, directamente, un incumplimiento del deber de adoptar medidas de seguridad adecuadas.

## 2. ¿El proyecto presentó vulnerabilidades IDOR?

> **PENDIENTE: requiere el repositorio de Bitsion.** Esta parte pide revisar un proyecto real de la empresa y yo no tengo acceso a su código ni a su historial. Para completarla con tu repo, dejo el procedimiento y una lista de verificación.

**Dónde buscar antecedentes**

- Historial de issues/tickets y de seguridad del repo, y correcciones etiquetadas como control de acceso o autorización.
- Resultados de auditorías o pentests previos.

**Revisión de código: patrones que delatan un IDOR**

- Endpoints que reciben un identificador (`id`, `userId`, `cuentaId`) por ruta, query, body o header y lo usan para buscar el recurso **sin** una condición de propiedad.
- Consultas `Find(id)` / `FirstOrDefault(x => x.Id == id)` sin `&& x.OwnerId == userIdDelToken`.
- Control de propiedad hecho con un `if` **después** de traer el registro, en lugar de dentro de la consulta.
- Descargas de archivos armadas con un nombre o número que viene del usuario.
- Endpoints de listado que reciben el `userId` por parámetro en vez de tomarlo del token.

Por cada hallazgo, documentar: endpoint, cómo se reproduce, qué dato queda expuesto y la corrección (ver Objetivo 2: filtrar por propietario en la consulta, identificador desde los claims, respuesta 404). La defensa automatizada se prueba con el test del Objetivo 4.

## 3. ¿Un IDOR puede exponer datos protegidos por la ley? Caso

**Sí, y es el escenario habitual.** Un IDOR permite acceder a recursos de otras personas, y esos recursos casi siempre contienen datos personales. En cuanto eso ocurre, la falla deja de ser solo técnica y se vuelve un incumplimiento de la Ley 25.326.

**Caso concreto (endpoint inventado).** En una aplicación de gestión multiempresa, el endpoint:

```
GET /api/facturas/1043
```

no verifica que la factura pertenezca al usuario autenticado. Un cliente cambia el número y recorre `1042`, `1041`, `1040`… Cada factura incluye **nombre, CUIT, domicilio y detalle de compras** de otros clientes: todos **datos personales** en el sentido del art. 2.

Encuadre legal:

- Se viola el **art. 9 (seguridad)**: no se adoptaron las medidas técnicas para evitar la consulta no autorizada.
- Se viola el **art. 10 (confidencialidad)**: datos sujetos a deber de secreto quedan accesibles para terceros.
- Si entre los datos hubiera alguno **sensible** (art. 7) —por ejemplo, en una aplicación de salud, diagnósticos o tratamientos—, la gravedad y las exigencias son mayores.
- Puede derivar en **sanciones administrativas** de la AAIP (art. 31) y, para quien accede o revela a sabiendas, en las **figuras penales** del art. 32.

Por eso, al evaluar el riesgo de un IDOR, el impacto no se mide solo en términos técnicos: si expone datos personales, hay además una responsabilidad legal concreta, y eso lo empuja hacia la máxima prioridad de corrección.

## Referencias

- [Ley 25.326 de Protección de los Datos Personales (texto actualizado, argentina.gob.ar)](https://www.argentina.gob.ar/normativa/nacional/ley-25326-2000-64790)
- [AAIP — Agencia de Acceso a la Información Pública](https://www.argentina.gob.ar/aaip)
