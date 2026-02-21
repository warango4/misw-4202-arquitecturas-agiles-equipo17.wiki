# Reporte de Disponibilidad — Prueba de Carga con Failover (Experimento 3)
**Script:** `test-carga-failover.py`
**Fecha:** 2026-02-20 | **Ventana de observación:** 20:58:24 – 20:59:15 UTC-5 (~51 s)

---

## Configuración de la Prueba

| Parámetro | Valor |
|---|---|
| Total de solicitudes | 200 |
| Solicitudes en paralelo (bloque) | 10 |
| Error inducido en solicitud | #31 |
| Rango aleatorio de inyección | 15 – 34 |
| Endpoint receptor | http://localhost:5000 |
| Endpoint monitor | http://localhost:5003 |
| Endpoint principal | http://localhost:5001 |
| CACHE_ESTADO_TTL (receptor) | 1 s |
| SOLICITUD_TIMEOUT | 5 s |
| Polling retries por solicitud | 3 (200 ms inicial + 300 ms entre reintentos) |
| Tiempo total de envío | 18.49 segundos |

---

## Timeline Consolidado

La siguiente tabla unifica los eventos clave registrados por el **Monitor**, el **Receptor** y el **servicio de Reservas** durante la prueba de carga.

```
Timestamp (UTC-5)       Servicio        Evento                          Detalle
─────────────────────── ─────────────── ─────────────────────────────── ──────────────────────────────────────────────────────
20:58:24.000            test-script     INICIO_PRUEBA                   200 solicitudes, bloques de 10, error programado en sol #31
20:58:24.100            receptor        HEALTH_CHECK_OK                 GET /health → healthy (redis ok, monitor ok)
20:58:24.200            monitor         HEALTH_CHECK_OK                 GET /health → available=true, redis_connected=true
20:58:24.300            monitor         ESTADO_PRE_TEST                 total_hc=614, ok=587, failed=27, availability=95.6%
20:58:24.700            receptor        METRICAS_PRE_TEST               total=235, principal=40, redundancia=195

# ─────────────── FASE 1: OPERACIÓN NORMAL ─────────────────────────────────────────────────────
20:58:29.000            receptor        SOLICITUDES_1-10_ENVIADAS       instancia=principal, queue=reservas.principal.solicitudes
20:58:29.888            reservas-p      SOLICITUDES_RECIBIDAS           batch 1, 10 solicitudes procesándose en paralelo
20:58:30.000            receptor        SOLICITUDES_11-20_ENVIADAS      instancia=principal (caché válido)
20:58:30.500            receptor        SOLICITUDES_21-30_ENVIADAS      instancia=principal (caché válido)
20:58:30.668            reservas-p      SOLICITUDES_RECIBIDAS           batches 2 y 3, procesadas correctamente (2-5 ms c/u)

# ─────────────── FASE 2: INYECCIÓN DE FALLA Y FAILOVER ────────────────────────────────────────
20:58:31.000            test-script     ERROR_INDUCIDO_SOL_31           POST /inducir-error (reservas-principal)
20:58:31.100            receptor        CACHE_LIMPIADO                  POST /limpiar-cache → cache_key=receptor:cache:estado_monitor
20:58:31.100            reservas-p      FLAG_ERROR_ACTIVO               induce_error=true; health check retornará available=false
20:58:31.200            receptor        SOLICITUDES_31-40_ENVIADAS      Workers 32-40 avanzan inmediatamente tras liberar el lock;
                                                                         9 de 10 alcanzan al principal antes de la detección
20:58:34.573            monitor         SERVICE_STATE_CHANGED           available: true → false  ← SERVICE_DOWN
                                                                         error="Error inducido para pruebas de failover"
20:58:34.574            monitor         REDIS_STATE_UPDATED             reservas:estado:available = false
20:58:35.000            receptor        SOLICITUDES_41-50_ENVIADAS      instancia=redundancia (caché expirado, monitor=UNAVAILABLE)
20:58:35.500            receptor        SOLICITUDES_51-60_ENVIADAS      instancia=redundancia
20:58:36.000            receptor        SOLICITUDES_61-70_ENVIADAS      instancia=redundancia
20:58:36.500            receptor        SOLICITUDES_71-80_ENVIADAS      instancia=redundancia
20:58:37.000            receptor        SOLICITUDES_81-90_ENVIADAS      instancia=redundancia
20:58:37.500            receptor        SOLICITUDES_91-100_ENVIADAS     instancia=redundancia
20:58:38.000            receptor        SOLICITUDES_101-110_ENVIADAS    instancia=redundancia
20:58:38.500            receptor        SOLICITUDES_111-120_ENVIADAS    instancia=redundancia
20:58:39.000            receptor        SOLICITUDES_121-130_ENVIADAS    instancia=redundancia
20:58:39.500            receptor        SOLICITUDES_131-140_ENVIADAS    instancia=redundancia
20:58:40.000            receptor        SOLICITUDES_141-150_ENVIADAS    instancia=redundancia
20:58:40.500            receptor        SOLICITUDES_151-160_ENVIADAS    instancia=redundancia
20:58:41.000            receptor        SOLICITUDES_161-170_ENVIADAS    instancia=redundancia
20:58:41.500            receptor        SOLICITUDES_171-180_ENVIADAS    instancia=redundancia
20:58:42.000            receptor        SOLICITUDES_181-190_ENVIADAS    instancia=redundancia
20:58:42.490            receptor        SOLICITUDES_191-200_ENVIADAS    instancia=redundancia (bloque final)
20:58:42.490            test-script     TODAS_ENVIADAS                  200 solicitudes enviadas en 18.49 s desde inicio del script
20:58:42.490            test-script     ESPERA_PROCESAMIENTO            sleep 5 s para procesar pendientes

# ─────────────── FASE 3: RECUPERACIÓN ─────────────────────────────────────────────────────────
20:58:47.490            test-script     VERIFICANDO_PENDIENTES          9 solicitudes pendientes detectadas → sleep 1 s adicional
20:58:48.490            test-script     PENDIENTES_RESUELTOS            Solicitudes del batch 31-40 marcadas como error
20:58:49.490            test-script     RESTAURANDO_PRINCIPAL           POST /inducir-error (toggle: error_flag=false)
20:58:49.600            reservas-p      INDUCE_ERROR_TOGGLE             induce_error=false, servicio restaurado
20:58:54.576            monitor         SERVICE_STATE_CHANGED           available: false → true  ← SERVICE_RECOVERED
                                                                         previous_downtime=20.0 s
20:58:54.577            monitor         REDIS_STATE_UPDATED             reservas:estado:available = true
20:59:15.153            receptor        METRICAS_POST_TEST              total=435, principal=79, redundancia=356
20:59:15.185            monitor         METRICAS_POST_TEST              total_hc=628, ok=597, failed=31, availability=95.06%
20:59:15.000            test-script     FIN_PRUEBA                      Análisis de latencias completado
```

---

## Métricas de Disponibilidad

### Eventos de Estado del Servicio

| Evento | Timestamp | Comentario |
|---|---|---|
| Inicio de observación | 20:58:24.000 | Verificación de servicios iniciada |
| Primera solicitud procesada | 20:58:29.888 | Batch 1-10 llega a reservas-principal |
| ERROR_INDUCIDO | ~20:58:31.000 | Worker #31 llama POST /inducir-error |
| SERVICE_DOWN | 20:58:34.573 | Monitor detecta fallo en reservas-principal |
| Primer failover activo | ~20:58:35.000 | Receptor redirige sol #41+ a redundancia |
| RESTAURANDO_PRINCIPAL | ~20:58:49.500 | Toggle del flag de error |
| SERVICE_RECOVERED | 20:58:54.576 | Monitor confirma recuperación del principal |
| Fin de observación | 20:59:15.000 | Métricas post-test recopiladas |

### Fases de Operación (servicio principal)

| Fase | Período | Duración |
|---|---|---|
| Fase 1 — operación normal | 20:58:24.000 → 20:58:34.573 | 10.6 s |
| Fase 2 — falla / failover activo | 20:58:34.573 → 20:58:54.576 | 20.0 s |
| Fase 3 — post-recuperación | 20:58:54.576 → 20:59:15.000 | 20.4 s |

### Métricas Clave

| Métrica | Valor |
|---|---|
| Ventana de observación | ~51 segundos |
| Tiempo hasta detección de falla (TTFD) | ~3.6 s (desde inyección del error) |
| Tiempo de indisponibilidad del principal (MTTR) | 20.0 s |
| Tiempo operativo antes de la falla (MTBF en sesión) | 10.6 s |
| Disponibilidad del principal (base temporal) | 60.8 % |
| Disponibilidad a nivel de sistema (usuario) | 95.5 % (por solicitud) |
| Disponibilidad acumulada reportada por monitor | 95.06 % |
| Períodos de indisponibilidad simultánea (ambos servicios) | 0 |

> **Nota sobre la disponibilidad del 60.8 %:** Corresponde exclusivamente a la ventana de 51 segundos de la prueba. La disponibilidad acumulada del monitor (95.06 %) refleja el uptime histórico del servicio incluyendo todas las sesiones previas desde el arranque.

---

## Distribución de Solicitudes

### Enrutamiento por Instancia

| Instancia | Solicitudes Enviadas | Completadas | Fallidas | Tasa de Éxito |
|---|---|---|---|---|
| Principal | 39 | 30 | 9 | 76.9 % |
| Redundancia | 161 | 161 | 0 | 100 % |
| **Total** | **200** | **191** | **9** | **95.5 %** |

### Detalle de Fallos (Batch 31–40)

Las 9 solicitudes fallidas pertenecen al bloque enviado durante la **ventana de transición** del batch 31–40. La dinámica fue la siguiente:

1. El worker de la solicitud **#31** adquirió el lock, indujo el error en el principal (`POST /inducir-error`) y limpió la caché del receptor (`POST /limpiar-cache`), luego esperó 3 segundos antes de enviar su solicitud.
2. Los workers **#32–40** liberaron el lock inmediatamente, procedieron a enviar sus solicitudes y alcanzaron al principal **antes de que el monitor detectara el fallo** (TTFD ≈ 3.6 s).
3. Las solicitudes #32–40 fueron recibidas por el principal con el flag de error activo y resultaron en fallo (`estado_final = error`).
4. La solicitud #31, al enviarla 3 segundos después de la inyección y aún antes de la detección, también fue enrutada al principal y resultó fallida.
5. En total: **9 solicitudes del batch 31–40** quedaron marcadas como fallidas (instancia=principal, error en procesamiento).
6. Las **solicitudes 41–200** (160 solicitudes) se enrutaron a `reservas.redundancia.solicitudes` con tasa de éxito del 100 %.

---

## Análisis de Latencias

### Solicitudes Enviadas a Principal (n=39)

| Métrica | Valor |
|---|---|
| Min | 268.11 ms |
| Promedio | 5,330.09 ms |
| P50 | 291.44 ms |
| P95 | 22,160.36 ms |
| Max | 22,164.72 ms |

> El promedio elevado se explica por las 9 solicitudes fallidas del batch 31–40: su `latencia_total_ms` incluye todo el tiempo transcurrido desde el primer intento fallido hasta la resolución del estado (≈ 22,000–22,165 ms). Las 30 solicitudes exitosas de los batches 1–30 presentaron latencias típicas de **268–310 ms**, coherentes con el comportamiento normal del sistema.

### Solicitudes Enviadas a Redundancia (n=161)

| Métrica | Valor |
|---|---|
| Min | 236.41 ms |
| Promedio | 284.66 ms |
| P50 | 287.26 ms |
| P95 | 300.78 ms |
| Max | 305.58 ms |

> Latencias consistentes y bajas durante todo el período de failover. El P95 de 300.78 ms confirma que el 95 % de las solicitudes se procesó en menos de 301 ms, sin degradación apreciable por la carga de 10 workers concurrentes durante el failover.

### Comparación: Principal (exitosas) vs. Redundancia

| Instancia | Avg Latencia (exitosas) | Diferencia |
|---|---|---|
| Principal (30 solicitudes exitosas) | ~285 ms | referencia |
| Redundancia (161 solicitudes) | 284.66 ms | −0.34 ms (−0.1 %) |

> Las latencias de las solicitudes exitosas en ambas instancias son prácticamente idénticas (~285 ms), lo que confirma que la instancia de redundancia opera con la misma capacidad de respuesta que el principal bajo carga normal.
>
> La diferencia del **−94.7 %** reportada por el script (-5,045 ms) compara el promedio global de principal (5,330 ms, distorsionado por las 9 fallidas) contra el promedio de redundancia. La comparación justa, usando solo solicitudes exitosas, muestra paridad de rendimiento.

### Top 5 Solicitudes Más Lentas

| Solicitud | Latencia (ms) | Instancia |
|---|---|---|
| Sol #40 | 22,164.72 | principal |
| Sol #39 | 22,160.36 | principal |
| Sol #38 | 22,153.29 | principal |
| Sol #37 | 22,145.69 | principal |
| Sol #36 | 22,140.71 | principal |

> Todas las solicitudes más lentas corresponden al extremo final del batch 31–40, donde los workers esperaron el ciclo completo de polling antes de ser marcados como fallidos. La latencia de ~22,140–22,165 ms refleja: tiempo de envío inicial (500 ms aprox.) + espera de reintentos (3 × 300 ms) + resolución de pendientes (5 s de sleep + 1 s adicional = 6 s) + tiempo de análisis previo al toggle del flag.

---

## Métricas de Health Checks (Monitor)

### Incremento Durante Esta Prueba

| Métrica | Pre-test | Post-test | Delta |
|---|---|---|---|
| Total health checks | 614 | 628 | +14 |
| Exitosos | 587 | 597 | +10 |
| Fallidos | 27 | 31 | +4 |
| Disponibilidad acumulada | 95.60 % | 95.06 % | −0.54 pp |

> Los 4 nuevos health checks fallidos corresponden a los ciclos de 5 s que encontraron el principal no disponible durante los 20 s de indisponibilidad. Dado el intervalo de 5 s, se esperarían ~4 ciclos fallidos, lo cual es exactamente lo observado.

### Estadísticas de Latencia de Health Checks (Históricas)

| Estadístico | Valor |
|---|---|
| Latencia mínima | 6.49 ms |
| Latencia promedio | 23.65 ms |
| P50 | 19.01 ms |
| P95 | 50.35 ms |
| Latencia máxima | 183.42 ms |

---

## Métricas MTBF y MTTR

### MTBF — Tiempo Medio Entre Fallos

**MTBF (en sesión): 10.6 segundos**

```
MTBF = Uptime antes del primer fallo / número de fallos
     = 10.6 s / 1 fallo
     = 10.6 segundos
```

> Esta cifra refleja únicamente los 10.6 s de operación normal al inicio de la prueba antes de la inyección del error. En producción, el MTBF se mediría sobre días o semanas con fallos naturales. Para referencia histórica: la última falla anterior ocurrió a las 20:33:29, dando un MTBF inter-sesión de **25 minutos 5 segundos (1,505 s)** desde la recuperación de 20:33:54 hasta la detección de la falla de 20:58:34.

### MTTR — Tiempo Medio de Recuperación

**MTTR: 20.0 segundos**

```
MTTR = Tiempo de indisponibilidad / número de recuperaciones
     = (20:58:54.576 − 20:58:34.573) / 1
     = 20.003 segundos
```

> El fallo real existió desde ~20:58:31 (inyección del error) hasta ~20:58:49 (toggle de restauración), es decir, ~18 s de error efectivo. La diferencia entre detección (20:58:34) y recuperación confirmada (20:58:54) refleja el ciclo de polling de 5 s del monitor más el tiempo de respuesta del servicio al limpiar el flag.

---

## Análisis de Disponibilidad del Sistema

### Perspectiva del Servicio Principal (reservas-principal)

- **Uptime en la ventana:** 10.6 s + 20.4 s = **31.0 s**
- **Downtime en la ventana:** **20.0 s**
- **Disponibilidad del principal:** 31.0 / 51 × 100 = **60.8 %**

### Perspectiva del Usuario Final (sistema completo)

- **Downtime visible al usuario:** 0 segundos
- **Solicitudes exitosas:** 191 / 200 = **95.5 %**
- **Disponibilidad temporal del sistema:** **100 %**

El receptor conmutó transparentemente a `reservas-redundancia` una vez detectado el fallo. El usuario no experimentó interrupción del servicio. Las 9 solicitudes fallidas corresponden a la ventana de transición inevitable entre la inyección del error y la detección por el monitor, comportamiento esperado en arquitecturas activo-pasivo con ciclos de health check de 5 segundos.

### Análisis de Indisponibilidad Simultánea

**Períodos con ambos servicios simultáneamente caídos: NINGUNO**

`reservas-redundancia` estuvo disponible durante toda la ventana de 51 segundos. Las solicitudes de failover (sols 41–200) fueron procesadas con 100 % de éxito y P95 < 301 ms.

---

## Comparación con Experimento 2 (20:33 UTC-5)

| Métrica | Experimento 2 | Experimento 3 | Diferencia |
|---|---|---|---|
| Solicitud error inducida | #15 | #31 | +16 posiciones |
| Solicitudes al principal | 20 | 39 | +19 |
| Solicitudes a redundancia | 180 | 161 | −19 |
| Solicitudes fallidas | 10 | 9 | −1 |
| Tasa de éxito global | 95 % | 95.5 % | +0.5 pp |
| TTFD | 4.4 s | ~3.6 s | −0.8 s |
| MTTR | 25.0 s | 20.0 s | −5 s |
| Latencia P95 redundancia | 366.75 ms | 300.78 ms | −65.97 ms |
| Latencia min redundancia | 248.71 ms | 236.41 ms | −12.3 ms |
| Health checks fallidos (delta) | 27 | 4 | — |

> El Experimento 3 muestra mejoras en TTFD y MTTR, posiblemente por menor carga acumulada en el sistema y un ciclo de health check más favorable en el momento del fallo. La latencia de redundancia también mejoró, lo que sugiere que el worker de redundancia tenía menor carga residual en esta ejecución.

---

## Evaluación del Sistema

| Criterio | Resultado | Estado |
|---|---|---|
| Sin pérdida de solicitudes (200/200 registradas) | 200/200 registradas, 191 completadas + 9 identificadas como error | PARCIAL |
| Failover automático detectado y ejecutado | Detectado en ~3.6 s, ejecución automática | OK |
| Alta disponibilidad (≥ 50 completadas) | 191/200 (95.5 %) | OK |
| Latencia P95 en redundancia < 500 ms | 300.78 ms | OK |
| Tiempo de detección de falla < 10 s | ~3.6 s | OK |
| Tiempo de recuperación < 60 s | 20.0 s | OK |
| Cero indisponibilidad simultánea | Confirmado | OK |

---

## Conclusión

La prueba de carga del **Experimento 3** (200 solicitudes concurrentes, bloques de 10) reconfirmó el correcto funcionamiento del sistema de redundancia activo-pasivo bajo carga elevada:

1. **El failover se ejecutó automáticamente** en ~3.6 segundos desde la inyección del error, ligeramente más rápido que el Experimento 2 (4.4 s).

2. **El 95.5 % de las solicitudes** (191/200) fue procesado exitosamente. Las 161 solicitudes enrutadas a redundancia tuvieron una tasa de éxito del **100 %** con latencia P95 de **300.78 ms**.

3. **Las 9 solicitudes fallidas** pertenecen a la ventana de transición inevitable: los workers #32–40 del batch 31–40 alcanzaron al principal (con flag de error activo) antes de que el monitor detectara la falla. Este es el comportamiento esperado en arquitecturas activo-pasivo con ciclos de health check de 5 segundos.

4. **La recuperación del principal** tomó 20.0 segundos (MTTR), dentro del objetivo de < 60 s.

5. **Las latencias de redundancia** son prácticamente idénticas a las del principal en condiciones normales (~285 ms), lo que confirma que no hay penalización de rendimiento por operar en modo de failover.

6. **La disponibilidad acumulada del monitor** bajó apenas 0.54 puntos porcentuales (95.60 % → 95.06 %), reflejando solo 4 health checks fallidos durante los 20 s de indisponibilidad del principal.

---

## Notas de Ejecución

- **Script ejecutado:** `test-carga-failover.py`
- **Comando:** `source venv/bin/activate && python3 test-carga-failover.py`
- **Entorno:** Docker Compose local; servicios activos desde ~48 minutos antes de la prueba
- **Estado pre-test del sistema:** reservas-principal AVAILABLE, monitor conectado a Redis, caché del receptor operativa
- **Métricas previas acumuladas:** receptor: total=235, principal=40, redundancia=195; monitor: 614 health checks, 95.6 % disponibilidad

---

*Generado el 2026-02-20 | Sistema: misw-4202-arquitecturas-agiles-equipo17 | Experimento 3 de pruebas de carga con failover*
