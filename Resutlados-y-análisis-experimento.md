# Análisis Técnico — Experimento de Failover

## Resumen

Este documento presenta un análisis técnico del experimento de failover realizado sobre la arquitectura de microservicios. Se evalúan los resultados obtenidos, la eficiencia del mecanismo de failover, y se identifican oportunidades de mejora.

---

## Objetivos del Experimento

- Validar la capacidad de failover automático ante la indisponibilidad del servicio principal.
- Medir la latencia, throughput y disponibilidad durante la transición.
- Identificar el impacto de la conmutación en la experiencia del usuario.

---

## Resultados Clave

- El failover se ejecutó correctamente, con una transición rápida y mínima pérdida de solicitudes.
- El sistema mantuvo una alta disponibilidad, procesando el 95.5 % de las solicitudes exitosamente.
- La latencia de procesamiento se mantuvo baja y estable en ambas instancias.
- El throughput se mantuvo constante durante el failover.

---

## Métricas Relevantes

- **Tiempo de failover total:** 124.16 ms
- **Solicitudes procesadas:** 200
- **Solicitudes exitosas:** 191
- **Solicitudes fallidas:** 9
- **Latencia P95:** 12.33 ms
- **Latencia P99:** 20.64 ms
- **Disponibilidad del sistema:** 95.5 %

---

## Observaciones Técnicas

- El mecanismo de notificación push permitió una detección de falla casi instantánea.
- Las solicitudes fallidas corresponden a la ventana de transición inevitable entre la activación del error y la detección por el monitor.
- La redundancia procesó todas las solicitudes de failover sin errores.
- No se detectaron períodos de indisponibilidad simultánea en ambos servicios.

---

## Oportunidades de Mejora

- Optimizar el intervalo de health checks para reducir aún más el tiempo de detección.
- Implementar mecanismos de reintento para solicitudes fallidas durante la transición.
- Monitorear el rendimiento bajo cargas mayores para validar la escalabilidad.

---

## Conclusión

El experimento confirma la efectividad del sistema de failover, logrando una transición rápida y transparente para el usuario. La arquitectura cumple con los objetivos de alta disponibilidad y resiliencia ante fallos.

---

*Generado el 2026-02-20 | Sistema: misw-4202-arquitecturas-agiles-equipo17 | Versión 2 del análisis técnico de failover*
