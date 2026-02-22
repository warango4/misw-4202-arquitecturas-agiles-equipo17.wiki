## Conformación de equipo

| Nombres        | email uniandes               | Usuario github | 
|----------------|------------------------------|----------------|
| Wendy Arango    | w.arangoc@uniandes.edu.co    | warango4       |
| Andrés Echeverry| a.echeverryb@uniandes.edu.co | afecheverryb10 |
| Juan Vega | js.vega1@uniandes.edu.co     | jsebasvegag    |
| Julio Urian   | j.urianv@uniandes.edu.co     | jurianvilla    |


# Reporte de Resultados — Experimento de Disponibilidad con Redundancia Activa y Detección de Fallas

**Asignatura:** Arquitecturas Ágiles de Software  
**Programa:** Maestría en Ingeniería de Software — MISW  
**Fecha de ejecución:** 2026-02-20 | **Entorno:** Local, contenedores Docker, Python  
**Ejecuciones realizadas:** 4 escenarios de carga (200, 100, 400 y 1 000 solicitudes)

> El presente reporte consolida los resultados obtenidos en cuatro ejecuciones del experimento de disponibilidad orientado a validar las hipótesis de diseño arquitectónico planteadas para el sistema TravelHub. Se evalúan cuantitativamente las tácticas de detección de fallas mediante monitoreo activo y de recuperación por redundancia activa, contrastando los resultados medidos contra los umbrales establecidos en las historias de arquitectura HUD004 y HUD006.

---

## 1. Configuración de la Prueba

Las cuatro ejecuciones compartieron la misma arquitectura base (Receptor → Monitor → reservas-principal / reservas-redundancia vía Redis/colas), variando únicamente el volumen de carga y la posición aleatoria del error inducido.

| Parámetro | Ejecución 1 | Ejecución 2 | Ejecución 3 | Ejecución 4 |
|---|---|---|---|---|
| **Timestamp inicio** | 20:58:24 UTC-5 | 22:21:51 UTC-5 | 22:24:02 UTC-5 | 22:30:40 UTC-5 |
| **Total solicitudes** | 200 | 100 | 400 | 1 000 |
| **Concurrencia (bloque)** | 10 | 10 | 10 | 10 |
| **Error inducido en solicitud** | #31 (rango 15–34) | después de #23 | después de #16 | después de #15 |
| **Endpoint receptor** | localhost:5000 | localhost:5000 | localhost:5000 | localhost:5000 |
| **Endpoint monitor** | localhost:5003 | localhost:5003 | localhost:5003 | localhost:5003 |
| **CACHE_ESTADO_TTL** | 1 s | 1 s | 1 s | 1 s |
| **Tiempo total de envío** | 18.49 s | 85.11 s | 331.45 s | 869.21 s |
| **Ventana de observación aprox.** | ~51 s | ~85 s | ~340 s | ~875 s |

**Nota sobre el estado inicial en las Ejecuciones 2–4:** Al inicio de estas tres ejecuciones, el sistema se encontraba en un estado de conmutación heredado de la prueba inmediatamente anterior, en el cual la instancia de redundancia aún gestionaba las solicitudes entrantes. A medida que avanzaba cada prueba, el servicio principal fue retomando gradualmente la atención de solicitudes a medida que el monitor confirmó su disponibilidad. Esta condición inicial es determinante para interpretar la distribución de solicitudes entre instancias y los tiempos de conmutación reportados en cada escenario.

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
| Estado sistema al inicio | Conmutación activa (estado heredado) | Conmutación activa (estado heredado) | Conmutación activa (estado heredado) |

En las Ejecuciones 2, 3 y 4, las primeras solicitudes fueron atendidas por la instancia de redundancia durante los segundos iniciales de cada prueba, como consecuencia directa del estado heredado. A lo largo de cada ejecución, el monitor confirmó la recuperación del servicio principal y el receptor retomó progresivamente el enrutamiento hacia dicha instancia.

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

Las 9 solicitudes fallidas de la Ejecución 1 pertenecen al lote de transición #31–40: ocurrieron durante la ventana comprendida entre la inyección del error (~20:58:31) y la detección por el monitor (~20:58:34.573), un intervalo de **~3.6 s** en el que el receptor aún enrutaba solicitudes al servicio principal. Las Ejecuciones 2, 3 y 4 no registraron fallos de procesamiento; no obstante, cada una presentó **1 solicitud no registrada**, atribuible a una condición de carrera en el momento inicial mientras el sistema completaba la transición de estado entre ejecuciones consecutivas.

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

## 5. Métricas de Health Checks (Monitor)

Los datos granulares de health checks solo están disponibles de forma completa en la Ejecución 1. Las Ejecuciones 2–4 señalaron "No se pudo verificar estado del monitor" en la fase de preparación, indicando que el monitor no respondió la consulta de estado previo, aunque sí estuvo activo durante las pruebas.

### Incremento Durante la Ejecución 1

| Métrica | Pre-test | Post-test | Delta |
|---|---|---|---|
| Total health checks | 614 | 628 | **+14** |
| Exitosos | 587 | 597 | **+10** |
| Fallidos | 27 | 31 | **+4** |
| Disponibilidad acumulada | 95.60 % | 95.06 % | **−0.54 pp** |

Los 4 nuevos health checks fallidos corresponden exactamente a los ~4 ciclos de 5 s que ocurrieron durante los 20 s de indisponibilidad del principal.

### Disponibilidad Acumulada del Monitor (Histórica)

| Sesión | HC Total | HC Exitosos | HC Fallidos | Disponibilidad |
|---|---|---|---|---|
| Pre Ejecución 1 | 614 | 587 | 27 | 95.60 % |
| Post Ejecución 1 | 628 | 597 | 31 | 95.06 % |
| **Degradación sesión** | +14 | +10 | +4 | −0.54 pp |

---

## 6. Estadísticas de Latencia de Health Checks (Históricas)

Datos disponibles únicamente para la Ejecución 1 (histórico acumulado hasta ~20:59 UTC-5).

| Estadístico | Valor |
|---|---|
| **Latencia mínima** | 6.49 ms |
| **Latencia promedio** | 23.65 ms |
| **P50** | 19.01 ms |
| **P95** | 50.35 ms |
| **P99** | ~120 ms (estimado entre P95 y Max) |
| **Latencia máxima** | 183.42 ms |

La latencia mediana de los health checks (19.01 ms) es muy baja frente al intervalo de polling de 5 000 ms, lo que evidencia que el impacto del monitoreo sobre el sistema es prácticamente despreciable, ya que representa menos del 0.4 % del ciclo. El P95 de 50.35 ms indica que, en condiciones normales, el 95 % de las verificaciones se completan en menos de 51 ms. Aunque se observó una latencia máxima de 183.42 ms, probablemente asociada a picos de carga o variaciones en la red, este valor se mantiene muy por debajo del timeout configurado de 10 segundos, por lo que no supone un riesgo operativo para el sistema.

---

## 7. Análisis de Disponibilidad del Sistema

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

La disponibilidad del 60.8 % corresponde únicamente a la ventana experimental de 51 segundos y refleja el tiempo en que el servicio principal estuvo activo durante esa medición puntual. No obstante, esta cifra no representa el comportamiento real del sistema en operación continua.

Al considerar el histórico completo desde el arranque, la disponibilidad acumulada del monitor alcanza el 95.06 %, lo que constituye un indicador más representativo. Además, desde la perspectiva del usuario no se presentó interrupción visible del servicio gracias al mecanismo de redundancia, manteniéndose una disponibilidad percibida del 100 % durante la falla.

### MTBF y MTTR — Ejecución 1

| Métrica | Valor | Cálculo |
|---|---|---|
| **Tiempo hasta la detección de la falla - TTFD** | **~3.6 s** | 20:58:34.573 − 20:58:31.000 |
| **Tiempo Medio de Recuperación - MTTR** | **20.0 s** | 20:58:54.576 − 20:58:34.573 |
| **Tiempo Medio Entre Fallas (en sesión) - MTBF** | **10.6 s** | Uptime pre-falla / 1 fallo |
| **Tiempo Medio Entre Fallas (inter-sesión)- MTBF** | **~1 505 s (25 min 5 s)** | Desde recuperación anterior (20:33:54) hasta detección actual (20:58:34) |

El MTTR de 20 segundos está condicionado principalmente por el intervalo de polling de 5 segundos del monitor. La recuperación incluyó el tiempo de detección de la falla y ciclos adicionales de verificación antes de marcar nuevamente el servicio como disponible. Si el intervalo de polling se redujera a 1 o 2 segundos, el MTTR podría disminuir a un rango aproximado de 6 a 8 segundos.

---

## 8. Análisis de Indisponibilidad Simultánea

| Escenario | Ejecución 1 | Ejecuciones 2–4 | Evaluación |
|---|---|---|---|
| Períodos con principal Y redundancia caídos | **0** | **0** | NINGUNO |
| Períodos sin ningún endpoint disponible | **0** | **0** | NINGUNO |
| Solicitudes sin poder ser enrutadas a ninguna instancia | **0** | **0** | NINGUNO |

En todos los experimentos, la instancia `reservas-redundancia` estuvo disponible durante el 100 % de la ventana de prueba, incluidos los 20 s de indisponibilidad del principal en la Ejecución 1. Las 9 solicitudes fallidas de dicha ejecución no se deben a indisponibilidad simultánea sino a que fueron enviadas al principal **durante la ventana de transición** (antes de que el monitor detectara la falla), comportamiento inevitable en arquitecturas activo-pasivo con ciclos de polling discretos.

---

## 9. Comparación entre Ejecuciones

| Métrica | Ejec. 1 (200 req) | Ejec. 2 (100 req) | Ejec. 3 (400 req) | Ejec. 4 (1 000 req) |
|---|---|---|---|---|
| **Tasa de éxito** | 95.50 % | 99.00 % | 99.75 % | 99.90 % |
| **Tasa de error** | 4.50 % | 1.00 % | 0.25 % | 0.10 % |
| **Solicitudes al principal** | 39 (19.5 %) | 77 (78.0 %) | 384 (96.2 %) | 985 (98.6 %) |
| **Solicitudes a redundancia** | 161 (80.5 %) | 22 (22.0 %) | 15 (3.8 %) | 14 (1.4 %) |
| **Estado inicial del servicio** | Operación normal | Conmutación heredada | Conmutación heredada | Conmutación heredada |
| **TTFD** | ~3.6 s | N/A (estado heredado) | N/A (estado heredado) | N/A (estado heredado) |
| **MTTR** | 20.0 s | N/A | N/A | N/A |
| **Latencia P95 principal** | 22 160 ms (global) / ~308 ms (exitosas) | 346.81 ms | 311.60 ms | 324.21 ms |
| **Latencia P95 redundancia** | 300.78 ms | 301.68 ms | 301.69 ms | 321.12 ms |
| **Latencia P99 principal** | ~22 164 ms (global) / ~310 ms (exitosas) | ~352 ms | ~328 ms | ~356 ms |
| **Latencia P99 redundancia** | ~304 ms | ~303 ms | ~302 ms | ~321 ms |
| **Fallos de procesamiento** | 9 | 0 | 0 | 0 |
| **Solicitudes no registradas** | 0 | 1 | 1 | 1 |

**Tendencia observada**: A medida que aumenta el volumen de solicitudes (100, 400 y 1 000), la tasa de error disminuye progresivamente (1.00 %, 0.25 % y 0.10 %). Esto se debe a que la pérdida puntual de una solicitud por ejecución, asociada a una condición de carrera en el estado inicial, tiene un impacto porcentual cada vez menor a medida que crece el total de peticiones.

La Ejecución 1 funciona como escenario de referencia, ya que fue la única iniciada con el servicio en operación normal y permite observar con claridad el comportamiento del sistema durante la transición ante una falla inducida, incluyendo el impacto real del proceso de conmutación.

---

## 10. Evaluación del Sistema

### Hipótesis 1: Detección de fallas al 100 % (Táctica Monitor)

> *"Si utilizamos la táctica de detección de fallas mediante el Monitor [...] vamos a lograr detectar las fallas en las llamadas el 100 % de las veces."*

| Criterio | Resultado | Evaluación |
|---|---|---|
| Detección del fallo en Ejecución 1 | Detectada (TTFD ~3.6 s) | Cumple |
| Solicitudes fallidas durante ventana transición | 9/200 = 4.5 % de error | No cumple el 100 % |
| Falsos positivos observados | Ninguno detectado | Cumple |
| Falsos negativos observados | 9 solicitudes alcanzaron el servicio durante la ventana ciega | Limitación inherente al ciclo de polling |
| Detección efectiva post-TTFD | 100 % (solicitudes 41–200 redirigidas) | Cumple |

**Conclusión Hipótesis 1:** La hipótesis se valida de manera **parcial**. El componente Monitor demuestra un comportamiento confiable en la detección de fallas, sin incurrir en falsos positivos durante ninguna de las ejecuciones. Sin embargo, la arquitectura de polling discreto con intervalo de 5 s introduce una **ventana ciega de aproximadamente 3.6 s**, durante la cual las solicitudes del lote de transición (9 en total) alcanzaron el servicio con falla activa sin ser interceptadas. Este fenómeno constituye una limitación estructural inherente a los esquemas de monitoreo activo-pasivo con ciclos de verificación periódicos, y no representa un defecto en la lógica de detección del monitor. La tasa de detección efectiva una vez superado el TTFD fue del **100 %**, con todas las solicitudes posteriores al lote #31–40 correctamente redirigidas a la instancia de redundancia. Para alcanzar una detección más próxima al 100 % en tiempo real, sería necesario complementar la arquitectura con un mecanismo de disyuntor de circuito (*circuit breaker*) o reducir significativamente el intervalo de polling.

---

### Hipótesis 2: Recuperación en menos de 2 segundos (Redundancia Activa)

> *"Si utilizamos la Redundancia Activa [...] vamos a tener componentes de respaldo para garantizar la continuidad del servicio en menos de 2 segundos."*

| Criterio | Resultado | Evaluación |
|---|---|---|
| TTFD (tiempo hasta primer conmutación) | ~3.6 s (Ejec. 1) | **No cumple** el umbral de 2 s |
| MTTR (tiempo de indisponibilidad detectada) | 20.0 s (Ejec. 1) | **No cumple** — supera significativamente el umbral |
| Solicitudes sin interrumpir después de la conmutación | 100 % (sol. 41–200) | Cumple |
| Latencia de redundancia bajo carga | P95 < 325 ms en todas las ejecuciones | Cumple |
| Disponibilidad del sistema (usuario) | 100 % temporal / 95.5–99.9 % por solicitud | Cumple parcialmente |
| Tiempo de conmutación observable por usuario final | ~3.6 s (ventana de falla) | **No cumple** el umbral de 2 s |

**Conclusión Hipótesis 2:** La hipótesis **no se valida en los términos planteados**. El umbral de recuperación en menos de 2 segundos no fue alcanzado en el experimento controlado: el tiempo hasta la primera detección (TTFD) fue de ~3.6 s y el tiempo total de indisponibilidad del servicio principal (MTTR) ascendió a 20.0 s. No obstante, es preciso distinguir dos planos de análisis: (a) la **instancia de redundancia** entró en operación de forma prácticamente inmediata una vez que el monitor propagó el estado de no disponibilidad a Redis (~0.4 s desde la detección formal del fallo), y (b) el **tiempo total de indisponibilidad** incluye el ciclo completo de polling del monitor (5 s) más el proceso de restauración del servicio. Desde la perspectiva del usuario final, la continuidad del servicio fue garantizada por la instancia redundante con una tasa de éxito del 100 % y un P95 inferior a 325 ms durante toda la fase de operación degradada, lo que evidencia que la capacidad de respaldo es funcionalmente adecuada. El factor limitante no radica en la instancia de redundancia, sino en la velocidad de detección y propagación del estado de falla por parte del componente Monitor.

---

## 11. Percentil 95 y Percentil 99 — Resumen Consolidado

### P95 por Ejecución e Instancia

| Ejecución | P95 Principal (ms) | P95 Redundancia (ms) | Observations |
|---|---|---|---|
| Ejec. 1 — solo exitosas | ~308 | 300.78 | Referencia limpia |
| Ejec. 1 — todas (incl. fallidas) | 22 160.36 | 300.78 | Distorsionado |
| Ejec. 2 | 346.81 | 301.68 | Estado de conmutación heredado al inicio |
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
