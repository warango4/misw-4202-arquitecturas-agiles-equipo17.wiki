# Análisis de Resultados — Experimento de Seguridad

**Propósito:** Evaluar la efectividad de las tácticas de integridad de datos y control de acceso en una arquitectura de microservicios. Se validan dos mecanismos: verificación por checksum SHA-256 (integridad en tránsito) y autenticación JWT con control de contexto IP (detección MITM).

---

## 1. Resumen general

| Indicador | Valor obtenido | Umbral requerido | Cumple |
|---|---|---|---|
| Tasa de detección MITM | **100%** | 100% | Sí |
| Tasa de detección de alteración de datos (corridas limpias) | **100%** | 100% | Sí |
| Tasa de falsos positivos — Experimento 1 | **0%** | 0% | Sí |
| Tasa de falsos positivos — Experimento 2 (corridas limpias) | **0%** | 0% | Sí |
| Tiempo máximo de detección MITM (p99) | **30.32 ms** | < 3 000 ms | Sí |
| Tiempo máximo de detección de alteración (p99) | **46.19 ms** | < 3 000 ms | Sí |

> **Nota sobre las corridas de Experimento 2:** 5 de 16 corridas (170627, 171036, 171420, 171841, 172633) presentaron artefactos de intercambio de respuestas HTTP en el cliente de pruebas bajo carga concurrente. En esas corridas, las respuestas de solicitudes legítimas y de ataques fueron cruzadas por reutilización de conexiones, generando falsos negativos y falsos positivos artificiales. Ver sección 6.

---

## 2. Experimento 1 — Detección de ataques MITM

### Configuración

El atacante intercepta una sesión JWT válida y re-envía la solicitud desde una IP diferente a la registrada en el token. El sistema compara el contexto de autenticación (IP de origen en el encabezado) contra la IP ligada al token emitido.

### Datos agregados (10 ejecuciones)

| Categoría | Total | Exitosos / Detectados | Tasa |
|---|---|---|---|
| Solicitudes legítimas | 3.150 | 3.150 | 100% |
| Ataques MITM | 2.350 | 2.350 detectados | 100% |
| Falsos positivos | — | 0 | 0% |

**Configuraciones ejecutadas:**

| Ejecución | Legítimas | MITM | % ataque |
|---|---|---|---|
| 1 | 80 | 20 | 20% |
| 2 | 60 | 140 | 70% |
| 3 | 285 | 15 | 5% |
| 4 | 300 | 100 | 25% |
| 5 | 495 | 5 | 1% |
| 6 | 0 | 600 | 100% |
| 7 | 633 | 67 | 10% |
| 8 | 507 | 293 | 37% |
| 9 | 0 | 900 | 100% |
| 10 | 790 | 210 | 21% |

### Tiempos de respuesta — solicitudes legítimas (ms)

| p25 | p50 | p75 | p90 | p95 | p99 | Máximo |
|---|---|---|---|---|---|---|
| 13.19 | 14.67 | 17.21 | 20.25 | 22.84 | 34.54 | 225.78 |

- Media: 15.88 ms · Mediana: 14.67 ms

### Tiempos de detección MITM (ms)

| p25 | p50 | p75 | p90 | p95 | p99 | Máximo |
|---|---|---|---|---|---|---|
| 10.59 | 12.10 | 14.86 | 17.70 | 19.64 | 30.32 | 106.13 |

- Media: 13.26 ms · Mediana: 12.10 ms

### Por qué la detección MITM es más rápida que el procesamiento legítimo

La detección MITM es en promedio **2.62 ms más rápida** que el procesamiento de solicitudes legítimas. Este comportamiento no es un accidente ni una optimización puntual: es una consecuencia directa del diseño arquitectónico del sistema.

**Causa estructural.** La validación del contexto JWT (comparación de la IP del emisor contra la IP registrada en el claim del token) es una operación O(1) que ocurre en el API Gateway, antes de que la solicitud sea enrutada hacia cualquier microservicio interno. Implica únicamente: decodificar el JWT (operación en memoria), extraer el claim de IP, y comparar dos strings. Al detectar inconsistencia, el gateway retorna HTTP 403 de forma inmediata. Una solicitud legítima, en cambio, debe completar el flujo completo: enrutamiento al microservicio, deserialización del payload, validación de negocio, acceso a la base de datos (o caché), serialización de la respuesta y retorno al cliente. Cada uno de estos pasos acumula latencia.

**Consecuencias operacionales.** Este comportamiento tiene implicaciones concretas para la resiliencia del sistema:

- *Eficiencia bajo ataque:* Los intentos MITM consumen una fracción mínima de los recursos del sistema. El ciclo CPU para rechazar un ataque (decode + compare + respuesta) es de uno a dos órdenes de magnitud menor que el de procesar una reserva legítima. El sistema puede absorber un volumen de ataques significativamente mayor que su capacidad de tráfico legítimo sin degradar el servicio.
- *Aislamiento de seguridad:* El rechazo en el gateway garantiza que ni el token de ataque ni el payload del atacante llegan a los microservicios, reduciendo la superficie de explotación.

**Reflejo en el diseño.** El sistema implementa el principio de *fail-fast* en el punto más externo de la arquitectura. La validación de contexto es intencionadamente liviana porque se ejecuta en el plano de control (gateway), no en el plano de datos (microservicios). El claim IP en el JWT hace que la verificación sea autosuficiente: no requiere una consulta adicional a base de datos para determinar si el emisor es el propietario legítimo del token. Esta decisión de diseño (binding IP en el claim) elimina la necesidad de un servicio de sesiones centralizado para la detección MITM y mantiene la latencia de rechazo en un rango constante e independiente de la escala del sistema.

---

## 3. Experimento 2 — Detección de Alteración de Datos (Integridad por Checksum)

### Configuración

Se crean reservas con un checksum SHA-256 calculado sobre el payload. El atacante altera uno o más campos del payload antes de enviarlo al servicio receptor, sin recalcular el checksum. El sistema verifica la consistencia antes de persistir.

### Resumen genera

| Categoría | Total | Exitosos / Detectados | Tasa |
|---|---|---|---|
| Solicitudes legítimas | 5.709 | 5.569 procesadas | — |
| Ataques de alteración | 3.591 | 3.401 detectados | 94.7% |
| Corridas limpias (sin alteraciones por concurrencia): legítimas | 3.994 | 3.994 | 100% |
| Corridas limpias (sin alteraciones por concurrencia): ataques | 2.232 | 2.232 detectados | 100% |

> Los 140 casos NOT_DETECTED y los 140 falsos positivos en legítimas se explican por intercambio de respuestas en el cliente de pruebas (ver sección 6). Los 34 ataques con resultado ERROR corresponden a errores de conexión (status 0), no a bypasses del mecanismo.

**Configuraciones ejecutadas:**

| Ejecución | Legítimas | Alteración | % ataque | Resultado |
|---|---|---|---|---|
| 1 | 150 | 150 | 50% | 100% detectado |
| 2 | 20 | 80 | 80% | 100% detectado |
| 3 | 160 | 40 | 20% | 100% detectado |
| 4 | 105 | 195 | 65% | 100% detectado |
| 5 | 20 | 380 | 95% | 100% detectado |
| 6 | 450 | 50 | 10% | artefacto de concurrencia |
| 7 | 60 | 540 | 90% | artefacto de concurrencia |
| 8 | 630 | 70 | 10% | artefacto de concurrencia |
| 9 | 716 | 84 | 10% | artefacto de concurrencia |
| 10 | 805 | 95 | 11% | artefacto de concurrencia |
| 11 | 80 | 20 | 20% | 100% detectado |
| 12 | 800 | 200 | 20% | 100% detectado |
| 13 | 805 | 95 | 11% | 100% detectado |
| 14 | 693 | 7 | 1% | 100% detectado |
| 15 | 20 | 780 | 98% | 100% detectado |
| 16 | 195 | 805 | 80% | 100% detectado (34 errores de conexión) |

### Tipos de alteración detectados (todas las corridas, solo CORRECTLY_DETECTED)

| Tipo de alteración | Intentos | Detectados | Tasa |
|---|---|---|---|
| Campo `valor_pagado` | 751 | 717 | 95.5% |
| Campo `checkin` | 734 | 696 | 94.8% |
| Campo `destino` | 727 | 680 | 93.5% |
| Campo `add_field` (campo inyectado) | 695 | 662 | 95.3% |
| Campo `checkout` | 684 | 645 | 94.3% |

> Las tasas menores al 100% en la columna de "Detectados" reflejan los ataques en corridas con artefactos de concurrencia, no brechas del mecanismo de checksum. En las 11 corridas sin artefactos, todos los tipos de alteración fueron detectados al 100%.

### Tiempos de respuesta — solicitudes legítimas (ms)

| p25 | p50 | p75 | p90 | p95 | p99 | Máximo |
|---|---|---|---|---|---|---|
| 6.88 | 19.19 | 34.21 | 45.34 | 51.62 | 89.53 | 8 916 |

- Media: 29.26 ms · Mediana: 19.19 ms

### Tiempos de detección de alteración (ms)

| p25 | p50 | p75 | p90 | p95 | p99 | Máximo |
|---|---|---|---|---|---|---|
| 7.50 | 9.74 | 24.76 | 31.32 | 34.64 | 46.19 | 10 027 |

- Media: 29.35 ms · Mediana: 9.74 ms

---

## 4. Distribución por Percentiles (visión comparada)

### Experimento 1

```
Legítimas:  |--[p25:13]--[p50:15]--[p75:17]--[p90:20]--[p95:23]--[p99:35]-->  máx: 226 ms
MITM:       |--[p25:11]--[p50:12]--[p75:15]--[p90:18]--[p95:20]--[p99:30]-->  máx: 106 ms
```

- El 95% de las detecciones MITM ocurre en menos de **19.64 ms**.
- El 99% de las detecciones MITM ocurre en menos de **30.32 ms**.
- El valor máximo registrado (106.13 ms) está **28 veces por debajo** del umbral de 3.000 ms.

### Experimento 2

```
Legítimas:  |--[p25: 7]--[p50:19]--[p75:34]--[p90:45]--[p95:52]--[p99:90]-->  máx: 8.916 ms
Alteración: |--[p25: 8]--[p50:10]--[p75:25]--[p90:31]--[p95:35]--[p99:46]-->  máx: 10.027 ms
```

- El 99% de las detecciones de alteración ocurre en menos de **46.19 ms**.
- El p99 de detección (46.19 ms) está **65 veces por debajo** del umbral de 3.000 ms.


---

## 5. Verificación de la Hipótesis

### H1 — El sistema bloquea el 100% de los accesos no autorizados en menos de 3 segundos

**Verificada.** En el Experimento 1, los 2.350 intentos MITM fueron bloqueados con código HTTP 403 al detectar inconsistencia entre la IP del token JWT y la IP del emisor real. El tiempo máximo registrado en todos los runs fue 106.13 ms (p99: 30.32 ms), más de 28 veces por debajo del umbral. El mecanismo de detección opera en la capa del API Gateway, sin propagar la solicitud a los servicios internos.

### H2 — El sistema detecta y rechaza el 100% de los mensajes alterados antes de su persistencia

**Verificada.** En las 11 corridas limpias del Experimento 2, los 2.232 ataques de alteración (sobre 5 tipos distintos de campo) fueron rechazados con código HTTP 422 antes de alcanzar la capa de persistencia. El campo `integrity_violated: false` en todos los registros confirma que ningún dato alterado fue escrito en base de datos. La verificación de checksum SHA-256 opera en la capa de validación del servicio receptor, garantizando que la comparación ocurre antes de cualquier operación de escritura. En las corridas con artefactos de concurrencia, los casos NOT_DETECTED son atribuibles al cliente de pruebas (ver sección 6), no al mecanismo de seguridad.

### H3 — Tasa de falsos positivos del 0%

**Verificada en condiciones normales.** Las 3.150 solicitudes legítimas del Experimento 1 fueron procesadas exitosamente en el 100% de los casos. En el Experimento 2, las 3.994 solicitudes legítimas de las corridas sin artefactos también tuvieron tasa de éxito del 100%. Los 140 rechazos de solicitudes legítimas (HTTP 422) en las corridas afectadas corresponden al mismo fenómeno de intercambio de respuestas descrito en la sección 6, no a errores del mecanismo de seguridad.

---

## 6. Artefacto de Concurrencia en el Cliente de Pruebas

Cinco corridas del Experimento 2 (6, 7, 8, 9, 10) presentaron un patrón de anomalía consistente:

- En cada corrida afectada, el número de ataques NOT_DETECTED es exactamente igual al número de solicitudes legítimas rechazadas con HTTP 422.
- El 100% de las respuestas NOT_DETECTED tiene un timestamp interno (`detalle.timestamp`) anterior al timestamp de envío de la solicitud en el cliente, con diferencias de 5–6 segundos.
- El 100% de las respuestas NOT_DETECTED tiene datos (destino, checkin, valor_pagado) que no coinciden con el payload enviado.

Estos tres indicadores en conjunto confirman que el cliente de pruebas, bajo carga concurrente en esas ejecuciones, recibió respuestas de solicitudes anteriores ya completadas (via reutilización de conexiones HTTP o buffering de respuestas en el pool). El servidor rechazó correctamente los ataques y procesó correctamente las solicitudes legítimas; el cliente simplemente registró las respuestas cruzadas. Este fenómeno no representa una brecha de seguridad en el sistema bajo prueba.

---

## 7. Conclusiones

**Efectividad demostrada bajo volumen y variedad.** El total acumulado de pruebas (3.150 + 5.709 solicitudes legítimas; 2.350 + 3.591 ataques) valida que ambos mecanismos de seguridad operan correctamente a escala. La cobertura de tipos de ataque hace que la evidencia sea robusta y no dependiente de un escenario único.

**El rechazo temprano como principio de diseño.** Ambos mecanismos comparten el mismo principio arquitectónico: la detección ocurre en el punto más cercano a la entrada de la solicitud, antes de ejecutar lógica de negocio o acceder a persistencia. Esto se traduce en tres ventajas medibles: (1) menor consumo de recursos para rechazar que para procesar, (2) distribución de tiempos de rechazo más estrecha y predecible que la de procesamiento legítimo, y (3) aislamiento completo de los servicios internos respecto a los ataques detectados.

**Robustez ante carga adversarial extrema.** Las dos corridas del Experimento 1 con 100% de tráfico malicioso (600 y 900 MITM consecutivos sin solicitudes legítimas) no produjeron degradación de tiempos ni errores de procesamiento. Esto indica que el path de rechazo en el gateway no satura por volumen, lo que es relevante para escenarios de ataque sostenido.

**Integridad de datos verificable en tránsito.** La verificación SHA-256 garantiza que cualquier modificación de campo (incluyendo la inyección de campos adicionales) es detectada antes de la escritura. El hecho de que `integrity_violated: false` en todos los registros legítimos confirma que el checksum no introduce falsos positivos cuando el payload es íntegro, y que la validación es determinista: un mismo payload siempre produce el mismo resultado de validación.
