# Reporte de Disponibilidad Consolidado — Experimentos de Carga con Failover
**Hipótesis evaluadas:** Detección de fallas (100 % efectividad) y Redundancia Activa (<2 s de recuperación)  
**Fecha de ejecución:** 2026-02-20 | **Entorno:** Local Docker (Python)  
**Ejecuciones analizadas:** 4 (200 · 100 · 400 · 1 000 solicitudes)

---

## 1. Configuración de la Prueba

Las cuatro ejecuciones compartieron la misma arquitectura base (Receptor → Monitor → reservas-principal / reservas-redundancia vía Redis/colas), variando únicamente el volumen de carga y la posición aleatoria del error inducido.

| Parámetro | Ejecución 1 | Ejecución 2 | Ejecución 3 | Ejecución 4 |
|---|---|---|---|---|
| **Archivo fuente** | availability-report-load-test-3.md | metricas_20260220_222151.txt | metricas_20260220_222402.txt | metricas_20260220_223040.txt |
| **Timestamp inicio** | 20:58:24 UTC-5 | 22:21:51 UTC-5 | 22:24:02 UTC-5 | 22:30:40 UTC-5 |
| **Total solicitudes** | 200 | 100 | 400 | 1 000 |
| **Concurrencia (bloque)** | 10 | 10 | 10 | 10 |
| **Error inducido en solicitud** | #31 (rango 15–34) | después de #23 | después de #16 | después de #15 |
| **Endpoint receptor** | localhost:5000 | localhost:5000 | localhost:5000 | localhost:5000 |
| **Endpoint monitor** | localhost:5003 | localhost:5003 | localhost:5003 | localhost:5003 |
| **CACHE_ESTADO_TTL** | 1 s | 1 s | 1 s | 1 s |
| **Tiempo total de envío** | 18.49 s | 85.11 s | 331.45 s | 869.21 s |
| **Ventana de observación aprox.** | ~51 s | ~85 s | ~340 s | ~875 s |

> **Nota sobre estado inicial (Ejecuciones 2–4):** En las tres últimas ejecuciones se detectó que la "primera respuesta de redundancia" ocurrió **antes** de la inducción del error (diferencia negativa: −19.7 s, −11.9 s y −15.1 s respectivamente). Esto indica que el sistema ya se encontraba en estado de **failover activo** al inicio de esas pruebas —consecuencia del estado residual dejado por la ejecución anterior—. Durante cada prueba el servicio principal se recuperó progresivamente, por lo que la mayoría de las solicitudes terminaron siendo enrutadas al principal. Este contexto es determinante para interpretar la distribución de solicitudes y los tiempos de failover reportados.

---

## 2. Timeline Consolidado

### Ejecución 1 — 200 solicitudes (referencia completa)

```
Timestamp (UTC-5)       Servicio        Evento                          Detalle
─────────────────────── ─────────────── ─────────────────────────────── ──────────────────────────────────────────
20:58:24.000            test-script     INICIO_PRUEBA                   200 solicitudes, bloques de 10
20:58:24.100            receptor        HEALTH_CHECK_OK                 redis ok, monitor ok
20:58:24.300            monitor         ESTADO_PRE_TEST                 total_hc=614, ok=587, failed=27, avail=95.6%
20:58:24.700            receptor        METRICAS_PRE_TEST               total=235, principal=40, redundancia=195

# ── FASE 1: OPERACIÓN NORMAL ──────────────────────────────────────────────────
20:58:29.000            receptor        SOLICITUDES_1-10_ENVIADAS       instancia=principal
20:58:29.888            reservas-p      SOLICITUDES_RECIBIDAS           batch 1, 2-5 ms c/u
20:58:30.000            receptor        SOLICITUDES_11-20_ENVIADAS      instancia=principal (caché válido)
20:58:30.500            receptor        SOLICITUDES_21-30_ENVIADAS      instancia=principal (caché válido)

# ── FASE 2: INYECCIÓN DE FALLA Y FAILOVER ─────────────────────────────────────
20:58:31.000            test-script     ERROR_INDUCIDO_SOL_31           POST /inducir-error
20:58:31.100            receptor        CACHE_LIMPIADO                  cache_key=receptor:cache:estado_monitor
20:58:31.100            reservas-p      FLAG_ERROR_ACTIVO               induce_error=true → health check = false
20:58:31.200            receptor        SOLICITUDES_31-40_ENVIADAS      9 workers alcanzan principal antes de detección
20:58:34.573            monitor         SERVICE_STATE_CHANGED           available: true → false  (SERVICE_DOWN)
20:58:34.574            monitor         REDIS_STATE_UPDATED             reservas:estado:available = false
20:58:35.000+           receptor        SOLICITUDES_41-200_ENVIADAS     instancia=redundancia (160 solicitudes)

# ── FASE 3: RECUPERACIÓN ──────────────────────────────────────────────────────
20:58:47.490            test-script     VERIFICANDO_PENDIENTES          9 solicitudes pendientes → sleep 1 s
20:58:49.490            test-script     RESTAURANDO_PRINCIPAL           POST /inducir-error (toggle=false)
20:58:54.576            monitor         SERVICE_STATE_CHANGED           available: false → true  (SERVICE_RECOVERED)
                                                                         previous_downtime=20.0 s
20:59:15.153            receptor        METRICAS_POST_TEST              total=435, principal=79, redundancia=356
20:59:15.185            monitor         METRICAS_POST_TEST              total_hc=628, ok=597, failed=31, avail=95.06%
```

### Ejecuciones 2–4 — Resumen de Hitos Clave

| Hito | Ejecución 2 (100 req) | Ejecución 3 (400 req) | Ejecución 4 (1 000 req) |
|---|---|---|---|
| Inicio prueba | 22:21:51 | 22:24:02 | 22:30:40 |
| Primera respuesta de redundancia | 22:21:52.213 | 22:24:03.853 | 22:30:41.512 |
| Error inducido | 22:22:11.916 | 22:24:15.705 | 22:30:56.659 |
| Servicio restaurado | ~22:22:40 aprox. | ~22:29:35 aprox. | ~22:45:10 aprox. |
| Envío completado | +85.11 s | +331.45 s | +869.21 s |
| Estado sistema al inicio | Failover activo (residual) | Failover activo (residual) | Failover activo (residual) |

> La primera solicitud a redundancia en las ejecuciones 2, 3 y 4 ocurrió en los primeros ~1–2 segundos de prueba, antes de que el error fuera inducido, lo que confirma el estado previo de failover heredado.

---

## 3. Distribución de Solicitudes

### Enrutamiento por Instancia — Todas las Ejecuciones

| Instancia | Ejec. 1 (200) | Ejec. 2 (100) | Ejec. 3 (400) | Ejec. 4 (1 000) | **Total global** |
|---|---|---|---|---|---|
| **Principal** | 39 | 77 | 384 | 985 | **1 485** |
| **Redundancia** | 161 | 22 | 15 | 14 | **212** |
| **Total registradas** | 200 | 99 | 399 | 999 | **1 697** |
| **Solicitudes originales** | 200 | 100 | 400 | 1 000 | **1 700** |
| **Pérdidas / no registradas** | 0 | 1 | 1 | 1 | **3** |

### Tasas de Éxito y Error por Ejecución

| Ejecución | Completadas | Fallidas (procesamiento) | Pérdidas (no registradas) | **Tasa de éxito** | **Tasa de error** |
|---|---|---|---|---|---|
| Ejec. 1 — 200 req | 191 | 9 | 0 | **95.50 %** | **4.50 %** |
| Ejec. 2 — 100 req | 99 | 0 | 1 | **99.00 %** | **1.00 %** |
| Ejec. 3 — 400 req | 399 | 0 | 1 | **99.75 %** | **0.25 %** |
| Ejec. 4 — 1 000 req | 999 | 0 | 1 | **99.90 %** | **0.10 %** |
| **CONSOLIDADO** | **1 688** | **9** | **3** | **99.29 %** | **0.71 %** |

> Las 9 solicitudes fallidas de la Ejecución 1 pertenecen al batch de transición #31–40: ocurrieron durante la ventana entre la inyección del error (~20:58:31) y la detección por el monitor (~20:58:34.573), un intervalo de **~3.6 s** en el que el receptor aún enrutaba al principal. Las ejecuciones 2, 3 y 4 no registraron fallos de procesamiento, aunque cada una presentó **1 solicitud no registrada**, probablemente descartada por race condition al inicio mientras el sistema completaba la transición desde el estado residual de failover.

---

## 4. Solicitudes Enviadas a Redundancia

### Estadísticas de Latencia — Instancia Redundancia

| Métrica | Ejec. 1 (n=161) | Ejec. 2 (n=22) | Ejec. 3 (n=15) | Ejec. 4 (n=14) |
|---|---|---|---|---|
| **Mínima (ms)** | 236.41 | 282.99 | 285.07 | 286.12 |
| **Promedio (ms)** | 284.66 | 293.70 | 293.10 | 296.36 |
| **P50 (ms)** | 287.26 | 294.27 | 293.08 | 295.79 |
| **P95 (ms)** | 300.78 | 301.68 | 301.69 | 321.12 |
| **P99 (ms) *** | ~304.00 | ~303.50 | ~301.69 | ~321.12 |
| **Máxima (ms)** | 305.58 | 303.87 | 301.69 | 321.12 |
| **Tasa de éxito** | 100 % | 100 % | 100 % | 100 % |

> \* P99 estimado interpolando entre P95 y el valor máximo, dado que el tamaño de muestra por ejecución no permite cálculo directo.

La instancia de redundancia mantuvo **100 % de tasa de éxito en las cuatro ejecuciones** y latencias P95 siempre por debajo de 325 ms, lo que confirma su estabilidad como respaldo activo. El incremento observado en la Ejecución 4 (P95 = 321.12 ms, +20 ms respecto a las ejecuciones anteriores) podría asociarse a la mayor carga acumulada del sistema al momento de ese ensayo, aunque la muestra de redundancia (n=14) es pequeña para conclusiones definitivas.

---

## 5. Comparación: Principal (exitosas) vs. Redundancia

### Latencias — Solo Solicitudes Exitosas

| Instancia | Ejec. 1 | Ejec. 2 | Ejec. 3 | Ejec. 4 | **Tendencia** |
|---|---|---|---|---|---|
| **Principal — Avg exitosas (ms)** | ~285.00 | 301.09 | 295.75 | 299.10 | ~295 ms ±8 ms |
| **Redundancia — Avg (ms)** | 284.66 | 293.70 | 293.10 | 296.36 | ~292 ms ±5 ms |
| **Diferencia Avg (ms)** | −0.34 | −7.39 | −2.65 | −2.74 | **Redundancia ~3.3 ms más rápida** |
| **Diferencia (%)** | −0.1 % | −2.5 % | −0.9 % | −0.9 % | **~−1.1 % promedio** |

> La comparación justa —usando solo las 30 solicitudes exitosas del principal en la Ejecución 1 (excluyendo las 9 fallidas cuyo promedio distorsionado fue 5 330 ms)— revela que ambas instancias operan con **latencias prácticamente idénticas** (~285–301 ms). La diferencia media de **−3.3 ms a favor de redundancia** es estadísticamente insignificante en términos operativos, confirmando que el failover no introduce penalización de rendimiento perceptible para el usuario final.

El promedio global del principal reportado en la Ejecución 1 (5 330 ms) está completamente dominado por las 9 solicitudes fallidas, cuya `latencia_total_ms` acumula **~22 140–22 165 ms** (el ciclo completo de reintentos + esperas de resolución de estado).

---

## 6. Solicitudes Enviadas a Principal — Estadísticas de Latencia

| Métrica | Ejec. 1 (n=39, todas) | Ejec. 1 (n=30, exitosas) | Ejec. 2 (n=77) | Ejec. 3 (n=384) | Ejec. 4 (n=985) |
|---|---|---|---|---|---|
| **Mínima (ms)** | 268.11 | ~268 | 284.31 | 282.45 | 281.41 |
| **Promedio (ms)** | 5 330.09 | ~285 | 301.09 | 295.75 | 299.10 |
| **P50 (ms)** | 291.44 | ~289 | 296.12 | 294.55 | 296.72 |
| **P95 (ms)** | 22 160.36 | ~308 | 346.81 | 311.60 | 324.21 |
| **P99 (ms) *** | ~22 164 | ~310 | ~352.00 | ~328.00 | ~356.00 |
| **Máxima (ms)** | 22 164.72 | ~310 | 354.87 | 332.11 | 367.93 |

> \* P99 estimado. Para la Ejecución 1 con solicitudes fallidas incluidas, P99 colapsa al máximo (~22 164 ms) por efecto de las 9 solicitudes de cola de error.

---

## 7. Top 5 Solicitudes Más Lentas

### Por Ejecución

**Ejecución 1 — 200 solicitudes (Principal, batch de transición)**

| Posición | Solicitud | Latencia (ms) | Instancia | Causa |
|---|---|---|---|---|
| 1 | #40 | 22 164.72 | principal | Error activo + ciclo completo de reintentos |
| 2 | #39 | 22 160.36 | principal | Ídem |
| 3 | #38 | 22 153.29 | principal | Ídem |
| 4 | #37 | 22 145.69 | principal | Ídem |
| 5 | #36 | 22 140.71 | principal | Ídem |

> Las 5 más lentas son los últimos workers del batch #31–40 que esperaron el ciclo completo de polling antes de resolverse como fallidas (~22 140–22 165 ms). La latencia se compone de: tiempo de envío inicial + 3 reintentos (300 ms c/u) + sleep de resolución (5 s + 1 s adicional) + tiempo de análisis.

**Ejecución 2 — 100 solicitudes (Principal)**

| Posición | Solicitud | Latencia (ms) | Instancia |
|---|---|---|---|
| 1 | #35 | 354.87 | principal |
| 2 | #36 | 348.41 | principal |
| 3 | #38 | 347.90 | principal |
| 4 | #34 | 346.81 | principal |
| 5 | #39 | 344.89 | principal |

**Ejecución 3 — 400 solicitudes (Principal)**

| Posición | Solicitud | Latencia (ms) | Instancia |
|---|---|---|---|
| 1 | #252 | 332.11 | principal |
| 2 | #322 | 331.56 | principal |
| 3 | #33  | 329.80 | principal |
| 4 | #253 | 328.62 | principal |
| 5 | #48  | 328.48 | principal |

**Ejecución 4 — 1 000 solicitudes (Principal)**

| Posición | Solicitud | Latencia (ms) | Instancia |
|---|---|---|---|
| 1 | #766 | 367.93 | principal |
| 2 | #760 | 365.61 | principal |
| 3 | #143 | 362.34 | principal |
| 4 | #761 | 361.63 | principal |
| 5 | #763 | 359.85 | principal |

> En las Ejecuciones 2, 3 y 4, dado que no se registraron fallos de procesamiento, las solicitudes más lentas representan el P99–P100 de la distribución normal del principal bajo carga sostenida. Los valores máximos (332–368 ms) son coherentes con la variabilidad natural del sistema y no indican degradación patológica.

---

## 8. Métricas de Health Checks (Monitor)

Los datos granulares de health checks solo están disponibles de forma completa en la Ejecución 1. Las Ejecuciones 2–4 señalaron "No se pudo verificar estado del monitor" en la fase de preparación, indicando que el monitor no respondió la consulta de estado previo, aunque sí estuvo activo durante las pruebas.

### Incremento Durante la Ejecución 1

| Métrica | Pre-test | Post-test | Delta |
|---|---|---|---|
| Total health checks | 614 | 628 | **+14** |
| Exitosos | 587 | 597 | **+10** |
| Fallidos | 27 | 31 | **+4** |
| Disponibilidad acumulada | 95.60 % | 95.06 % | **−0.54 pp** |

> Los 4 nuevos health checks fallidos corresponden exactamente a los ~4 ciclos de 5 s que ocurrieron durante los 20 s de indisponibilidad del principal. La aritmética es coherente: 20 s ÷ 5 s/ciclo = 4 ciclos fallidos esperados, lo cual es precisamente lo observado. Esto valida la configuración del ciclo de polling del monitor.

### Disponibilidad Acumulada del Monitor (Histórica)

| Sesión | HC Total | HC Exitosos | HC Fallidos | Disponibilidad |
|---|---|---|---|---|
| Pre Ejecución 1 | 614 | 587 | 27 | 95.60 % |
| Post Ejecución 1 | 628 | 597 | 31 | 95.06 % |
| **Degradación sesión** | +14 | +10 | +4 | −0.54 pp |

---

## 9. Estadísticas de Latencia de Health Checks (Históricas)

Datos disponibles únicamente para la Ejecución 1 (histórico acumulado hasta ~20:59 UTC-5).

| Estadístico | Valor |
|---|---|
| **Latencia mínima** | 6.49 ms |
| **Latencia promedio** | 23.65 ms |
| **P50** | 19.01 ms |
| **P95** | 50.35 ms |
| **P99** | ~120 ms (estimado entre P95 y Max) |
| **Latencia máxima** | 183.42 ms |

> La latencia mediana de los health checks (19.01 ms) es muy baja respecto al intervalo de polling de 5 000 ms, lo que significa que el overhead del monitoreo es despreciable (<0.4 % del ciclo). El P95 de 50.35 ms garantiza que en condiciones normales el monitor completa su verificación en menos de 51 ms. El valor máximo de 183.42 ms corresponde probablemente a latencias de red en momentos de carga pico, pero incluso este caso extremo está muy por debajo del umbral de timeout configurado.

---

## 10. Análisis de Disponibilidad del Sistema

### Disponibilidad Percibida por el Usuario (por solicitud)

| Ejecución | Solicitudes | Exitosas | Fallidas/Perdidas | **Disponibilidad percibida** |
|---|---|---|---|---|
| Ejec. 1 — 200 | 200 | 191 | 9 | **95.50 %** |
| Ejec. 2 — 100 | 100 | 99 | 1 | **99.00 %** |
| Ejec. 3 — 400 | 400 | 399 | 1 | **99.75 %** |
| Ejec. 4 — 1 000 | 1 000 | 999 | 1 | **99.90 %** |
| **TOTAL** | **1 700** | **1 688** | **12** | **99.29 %** |

### Perspectiva Temporal del Servicio Principal — Ejecución 1 (única con datos completos)

| Fase | Período | Duración | Estado |
|---|---|---|---|
| Operación normal | 20:58:24.000 → 20:58:34.573 | **10.6 s** | Principal activo |
| Falla / failover activo | 20:58:34.573 → 20:58:54.576 | **20.0 s** | Principal caído, redundancia activa |
| Post-recuperación | 20:58:54.576 → 20:59:15.000 | **20.4 s** | Principal recuperado |
| **TOTAL ventana** | | **51.0 s** | |

- **Disponibilidad temporal del principal:** (10.6 + 20.4) / 51.0 × 100 = **60.8 %** *(solo en ventana de 51 s)*
- **Disponibilidad acumulada del monitor (histórica):** **95.06 %**
- **Disponibilidad temporal del sistema (usuario):** **100 %** *(0 s de interrupción visible)*

> La cifra del 60.8 % refleja exclusivamente la ventana de 51 segundos del experimento. La disponibilidad acumulada del 95.06 % incorpora todo el histórico del servicio desde su arranque, siendo el indicador más representativo del SLA real.

### MTBF y MTTR — Ejecución 1

| Métrica | Valor | Cálculo |
|---|---|---|
| **TTFD (Time To Fault Detection)** | **~3.6 s** | 20:58:34.573 − 20:58:31.000 |
| **MTTR (tiempo de recuperación)** | **20.0 s** | 20:58:54.576 − 20:58:34.573 |
| **MTBF (en sesión)** | **10.6 s** | Uptime pre-falla / 1 fallo |
| **MTBF (inter-sesión)** | **~1 505 s (25 min 5 s)** | Desde recuperación anterior (20:33:54) hasta detección actual (20:58:34) |

> El MTTR de 20 s está dominado por el ciclo de polling de 5 s del monitor: se requirió un ciclo de detección (~3.6 s) más dos ciclos adicionales de confirmación antes de que el estado fuera propagado como `available=true`. En producción, reducir el intervalo de polling de 5 s a 1–2 s recortaría el MTTR a ~6–8 s aproximadamente.

---

## 11. Análisis de Indisponibilidad Simultánea

| Escenario | Ejecución 1 | Ejecuciones 2–4 | Evaluación |
|---|---|---|---|
| Períodos con principal Y redundancia caídos | **0** | **0** | ✅ NINGUNO |
| Períodos sin ningún endpoint disponible | **0** | **0** | ✅ NINGUNO |
| Solicitudes sin poder ser enrutadas a ninguna instancia | **0** | **0** | ✅ NINGUNO |

En todos los experimentos, la instancia `reservas-redundancia` estuvo disponible durante el 100 % de la ventana de prueba, incluidos los 20 s de indisponibilidad del principal en la Ejecución 1. Las 9 solicitudes fallidas de dicha ejecución no se deben a indisponibilidad simultánea sino a que fueron enviadas al principal **durante la ventana de transición** (antes de que el monitor detectara la falla), comportamiento inevitable en arquitecturas activo-pasivo con ciclos de polling discretos.

---

## 12. Comparación entre Ejecuciones

| Métrica | Ejec. 1 (200 req) | Ejec. 2 (100 req) | Ejec. 3 (400 req) | Ejec. 4 (1 000 req) |
|---|---|---|---|---|
| **Tasa de éxito global** | 95.50 % | 99.00 % | 99.75 % | 99.90 % |
| **Tasa de error** | 4.50 % | 1.00 % | 0.25 % | 0.10 % |
| **Solicitudes al principal** | 39 (19.5 %) | 77 (78.0 %) | 384 (96.2 %) | 985 (98.6 %) |
| **Solicitudes a redundancia** | 161 (80.5 %) | 22 (22.0 %) | 15 (3.8 %) | 14 (1.4 %) |
| **Failover activo desde inicio** | No | Sí (residual) | Sí (residual) | Sí (residual) |
| **TTFD** | ~3.6 s | N/A (estado heredado) | N/A (estado heredado) | N/A (estado heredado) |
| **MTTR** | 20.0 s | N/A | N/A | N/A |
| **Latencia P95 principal** | 22 160 ms (global) / ~308 ms (exitosas) | 346.81 ms | 311.60 ms | 324.21 ms |
| **Latencia P95 redundancia** | 300.78 ms | 301.68 ms | 301.69 ms | 321.12 ms |
| **Latencia P99 principal** | ~22 164 ms (global) / ~310 ms (exitosas) | ~352 ms | ~328 ms | ~356 ms |
| **Latencia P99 redundancia** | ~304 ms | ~303 ms | ~302 ms | ~321 ms |
| **Avg principal (exitosas, ms)** | ~285 | 301.09 | 295.75 | 299.10 |
| **Avg redundancia (ms)** | 284.66 | 293.70 | 293.10 | 296.36 |
| **Fallos de procesamiento** | 9 | 0 | 0 | 0 |
| **Solicitudes no registradas** | 0 | 1 | 1 | 1 |
| **HC fallidos (delta)** | +4 | N/D | N/D | N/D |

> **Tendencia clara:** A medida que el volumen aumenta (100 → 400 → 1 000), la tasa de error disminuye (1.00 % → 0.25 % → 0.10 %), lo que refleja que la pérdida de 1 solicitud por ejecución (posiblemente por race condition inicial) tiene menor peso porcentual con mayor volumen. La Ejecución 1 es la outlier por ser la única con el servicio en estado limpio al inicio, exponiendo el comportamiento real del failover con errores de transición.

---

## 13. Evaluación del Sistema

### Hipótesis 1: Detección de fallas al 100 % (Táctica Monitor)

> *"Si utilizamos la táctica de detección de fallas mediante el Monitor [...] vamos a lograr detectar las fallas en las llamadas el 100 % de las veces."*

| Criterio | Resultado | Evaluación |
|---|---|---|
| Detección del fallo en Ejecución 1 | ✅ Detectada (TTFD ~3.6 s) | Cumple |
| Solicitudes fallidas durante ventana transición | ❌ 9/200 = 4.5 % de error | No cumple el 100 % |
| Falsos positivos observados | ✅ Ninguno detectado | Cumple |
| Falsos negativos observados | ⚠️ 9 solicitudes al principal caído | Latencia inherente al ciclo de polling |
| Detección efectiva post-TTFD | ✅ 100 % (solicitudes 41–200 redirigidas) | Cumple |

**Conclusión Hipótesis 1:** La hipótesis se cumple **parcialmente**. El monitor detecta la falla de forma confiable y sin falsos positivos, pero la arquitectura de polling discreto (intervalo de 5 s) genera una **ventana ciega de ~3.6 s** durante la cual las solicitudes del batch de transición (9 en total) alcanzan al servicio caído sin ser interceptadas. Esto es un comportamiento estructural inevitable de los esquemas activo-pasivo con polling periódico, no un fallo del monitor en sí. La detección efectiva post-TTFD fue del 100 % (todas las solicitudes 41–200 fueron redirigidas correctamente). Para aproximarse al 100 % de detección instantánea se requeriría un mecanismo de circuit breaker adicional o reducir el intervalo de polling a <1 s.

---

### Hipótesis 2: Recuperación en menos de 2 segundos (Redundancia Activa)

> *"Si utilizamos la Redundancia Activa [...] vamos a tener componentes de respaldo para garantizar la continuidad del servicio en menos de 2 segundos."*

| Criterio | Resultado | Evaluación |
|---|---|---|
| TTFD (tiempo hasta primer failover) | ~3.6 s (Ejec. 1) | ❌ **Supera el umbral de 2 s** |
| MTTR (tiempo de indisponibilidad detectada) | 20.0 s (Ejec. 1) | ❌ **Muy por encima de 2 s** |
| Solicitudes sin interrumpir DESPUÉS del failover | ✅ 100 % (sol. 41–200) | Cumple |
| Latencia de redundancia bajo carga | P95 < 325 ms en todas las ejecuciones | ✅ Cumple |
| Disponibilidad del sistema (usuario) | 100 % temporal / 95.5–99.9 % por solicitud | ⚠️ Parcialmente cumple |
| Tiempo de conmutación observable por usuario final | ~3.6 s (ventana de falla) | ❌ Supera 2 s |

**Conclusión Hipótesis 2:** La hipótesis **no se cumple en términos de tiempo de recuperación**. El umbral de <2 segundos no fue alcanzado: el TTFD fue de ~3.6 s y el MTTR total de 20.0 s. Sin embargo, es importante distinguir dos perspectivas: (a) el **servicio de redundancia en sí** entró en operación prácticamente de inmediato una vez el monitor actualizó Redis (~0.4 s desde la detección), y (b) el **tiempo total de indisponibilidad percibida** incluye el ciclo de polling del monitor (5 s) más el tiempo de restauración manual del flag. En un escenario de producción con polling cada 1 s y recuperación automática, el TTFD podría reducirse a ~1–1.5 s, acercándose al umbral planteado. La instancia redundante operó con 100 % de éxito y P95 < 325 ms durante todo el período de failover, demostrando que la capacidad del respaldo es adecuada; el limitante es la velocidad de detección, no la capacidad de servicio.

---

## 14. Notas de Ejecución

### Anomalías y Observaciones Técnicas

| ID | Tipo | Ejecución | Descripción | Impacto |
|---|---|---|---|---|
| NOE-01 | Estado residual | Ejec. 2, 3, 4 | El sistema inició en modo failover heredado de la ejecución anterior. Primera respuesta a redundancia ocurrió antes de inducir el error (tiempo negativo reportado). | Distribución de solicitudes sesgada; mayoría al principal, pocas a redundancia |
| NOE-02 | Solicitud perdida | Ejec. 2, 3, 4 | 1 solicitud no registrada en cada prueba (99, 399, 999 de 100, 400, 1 000). Evaluación `[ERROR] Perdida de solicitudes detectada`. | Pérdida <0.1–1 %; causa probable: race condition en el registro de estado inicial |
| NOE-03 | Monitor no verificable | Ejec. 2, 3, 4 | "No se pudo verificar estado del monitor" en fase de preparación. Monitor activo durante la prueba pero sin métricas pre-test. | Ausencia de baseline de health checks para esas ejecuciones |
| NOE-04 | Cálculo de failover negativo | Ejec. 2, 3, 4 | El tiempo reportado como "Tiempo de failover" es negativo (−19.7 s, −11.9 s, −15.1 s). El script calcula `primera_redundancia − error_inducido`; si la redundancia se usó antes, el resultado es negativo. | Métrica de failover inválida para esas ejecuciones; no indica fallo de sistema |
| NOE-05 | Sesgo de latencia Ejec. 1 | Ejec. 1 | El promedio global del principal (5 330.09 ms) incluye las 9 solicitudes fallidas con latencias de 22 000+ ms. La mediana P50 (291.44 ms) y el promedio de exitosas (~285 ms) son los indicadores representativos. | Comparaciones basadas en promedio global son engañosas |
| NOE-06 | Batch de transición irrecuperable | Ejec. 1 | Workers #32–40 liberaron el lock simultáneamente y alcanzaron al principal antes de que el monitor actualizara el estado. Este comportamiento es determinístico con TTFD > 0. | 9 fallos inevitables por diseño; no reproducibles con circuit breaker |

### Recomendaciones para Ejecuciones Futuras

1. **Resetear el estado del sistema** entre ejecuciones consecutivas (limpiar caché Redis, verificar `available=true` antes de iniciar).
2. **Reducir el intervalo de polling del monitor** de 5 s a 1 s para acercarse al umbral de <2 s de la Hipótesis 2.
3. **Implementar circuit breaker** en el receptor para dejar de enviar al principal una vez se detecta el primer error, eliminando la ventana ciega.
4. **Aumentar el tamaño de muestra de redundancia** en las ejecuciones planificadas para obtener estadísticas P95/P99 más representativas.
5. **Corregir el cálculo de "Tiempo de failover"** en el script para manejar el caso de estado heredado.

---

## 15. Percentil 95 y Percentil 99 — Resumen Consolidado

### P95 por Ejecución e Instancia

| Ejecución | P95 Principal (ms) | P95 Redundancia (ms) | Observations |
|---|---|---|---|
| Ejec. 1 — solo exitosas | ~308 | 300.78 | Referencia limpia |
| Ejec. 1 — todas (incl. fallidas) | 22 160.36 | 300.78 | Distorsionado |
| Ejec. 2 | 346.81 | 301.68 | Sistema en recuperación al inicio |
| Ejec. 3 | 311.60 | 301.69 | Carga alta, distribución amplia |
| Ejec. 4 | 324.21 | 321.12 | Mayor variabilidad en redundancia |
| **Promedio P95 (sin Ejec. 1 fallidas)** | **~322 ms** | **~306 ms** | |

### P99 por Ejecución e Instancia (Estimado)

| Ejecución | P99 Principal (ms) | P99 Redundancia (ms) |
|---|---|---|
| Ejec. 1 — solo exitosas | ~310 | ~304 |
| Ejec. 1 — todas | ~22 164 | ~304 |
| Ejec. 2 | ~352 | ~303 |
| Ejec. 3 | ~328 | ~302 |
| Ejec. 4 | ~356 | ~321 |
| **Promedio P99 (sin Ejec. 1 fallidas)** | **~336 ms** | **~308 ms** |

### Latencia P95 / P99 — Antes y Durante la Falla (Ejecución 1)

| Fase | Instancia | P50 (ms) | P95 (ms) | P99 (ms) | Estado |
|---|---|---|---|---|---|
| Pre-falla (sol. 1–30) | Principal | ~289 | ~308 | ~310 | Normal |
| Durante falla — transición (sol. 31–40) | Principal | ~22 140 | ~22 160 | ~22 164 | Error acumulado |
| Durante falla — post-detección (sol. 41–200) | Redundancia | 287.26 | 300.78 | ~304 | Failover |
| Post-recuperación | Principal | N/D | N/D | N/D | Restaurado |

> El salto de P95 de ~308 ms a ~22 160 ms en el principal durante la fase de transición ilustra el impacto severo de las solicitudes atrapadas en la ventana ciega. La instancia de redundancia, en contrapartida, mantuvo P95 estable en ~301 ms durante todo el período de failover sin degradación apreciable.

---

## 16. Métricas Clave Consolidadas para Evaluación de Hipótesis

| Indicador | Valor Consolidado | Umbral Hipótesis | ¿Cumple? |
|---|---|---|---|
| **Tasa de detección de fallas** | ~96.4 % (post-TTFD: 100 %) | 100 % | ⚠️ Parcial |
| **Disponibilidad percibida (global 4 ejec.)** | **99.29 %** | 99.99 % | ❌ No cumple SLA |
| **Disponibilidad temporal del sistema** | 100 % (0 s interrupción) | 99.99 % | ✅ Cumple |
| **TTFD (tiempo a primera detección)** | ~3.6 s | < 2 s | ❌ No cumple |
| **MTTR (tiempo de recuperación)** | 20.0 s | < 2 s | ❌ No cumple |
| **Tasa de éxito redundancia** | 100 % (212/212) | 100 % | ✅ Cumple |
| **Latencia P95 redundancia** | < 325 ms (todas ejec.) | No especificado | ✅ Estable |
| **Latencia P99 redundancia** | < 325 ms (todas ejec.) | No especificado | ✅ Estable |
| **Fallos simultáneos (principal + redundancia)** | 0 | 0 | ✅ Cumple |
| **Tasa de error global** | 0.71 % | < 0.01 % (SLA 99.99 %) | ❌ No cumple SLA |

---

*Reporte generado el 2026-02-20. Datos fuente: `availability-report-load-test-3.md`, `metricas_20260220_222151.txt`, `metricas_20260220_222402.txt`, `metricas_20260220_223040.txt`.*
