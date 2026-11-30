# Ranking vivo de proyectos

**Proyecto activo:** Libro Mayor y Conciliación

**Ejecución:** 2026-11-30 (Δ contra el ranking del 2026-11-23)

> Nota de método: las fechas de las fuentes son la fecha de consulta (2026-11-30) salvo que se indique la fecha de publicación. La descarga directa de páginas siguió bloqueada desde el entorno (building.nubank.com y stripe.dev no resolvieron); toda la evidencia proviene de resultados de búsqueda y de sus extractos. Los blogs primarios citados NO se leyeron en completo y varias ofertas aparecen como cerradas o sin fecha de publicación visible.

## Top 5

| # | Proyecto | Dominio | Carga | Total | Δ |
|---|----------|---------|-------|-------|---|
| 1 | Torre de Control Logística | Logística | Consumo de API | 4.05 | ▲3 |
| 2 | Telemetría de Flota en Vivo | Movilidad | Streaming | 3.85 | = (0) |
| 3 | Sensores Industriales en Series de Tiempo | IoT/industria | Streaming | 3.80 | = (0) |
| 4 | Señales de Fraude en Pagos en Tiempo Real | Finanzas | Streaming | 3.80 | nuevo |
| 5 | Observatorio de Calidad Clínica | Salud | Batch | 3.50 | = (0) |

Variedad: top 3 con dominios distintos (logística, movilidad, IoT/industria); 3 tipos de carga en el top 5 (consumo de API, streaming, batch). Los 5 proyectos tienen "desafío real que replica" con enlace a blog de ingeniería de la empresa (sin lectura completa; ver nota de método).

## Ficha completa #1 — Torre de Control Logística

- **Dominio:** Logística
- **Tipo de carga:** Consumo de API (APIs abiertas de clima/tráfico + eventos de envíos simulados; reto principal: modelado)
- **Resumen:** Un operador logístico simulado necesita saber, cada pocas horas, qué envíos vienen atrasados, en qué etapa (asignación, retiro, traslado, entrega) se origina el retraso y si factores externos como clima o tráfico lo explican. Hoy esos datos viven en APIs y sistemas separados, sin historia ni indicadores confiables.
- **Stack:** SQL, PostgreSQL, dbt (snapshots e incrementales), Docker, VPS, arquitectura medallón (dominados) + **Python para ingesta de APIs: paginación, reintentos, límites de tasa, logging (hueco prioritario)**, **pandas (hueco prioritario)**, **pytest con mocks de APIs (nuevo)**, **Dagster (nuevo; en aprendizaje en el proyecto activo)**. GitHub Actions ya se usó en el proyecto CDC Retail. Tres herramientas nuevas como máximo: no exige Fase 1.
- **Huecos que cierra:** Python (scripts de ingesta robustos, pandas, manejo de errores, logging, pytest), orquestación (schedules y sensores sobre APIs, reprocesos por partición), modelado dimensional (hecho de eventos de envío, dimensiones con historial), SQL avanzado (duración por etapa con ventanas, percentiles de retraso), testing de datos, CI/CD y git con ramas y PRs. No cubre streaming (ya trabajado en CDC Retail Orquestado).
- **Pros:**
  - Es el proyecto del pool donde Python carga más peso, y Python es el hueco de mayor prioridad del perfil.
  - No se solapa con el proyecto activo (finanzas, batch) ni con CDC Retail (streaming/CDC); los complementa con ingesta por API.
  - La secuencia v1 a mano → v2 dbt + Dagster encaja de forma natural: el mismo problema pasa de cron a assets orquestados.
- **Contras:**
  - Sin streaming ni volumen relevante: la escala no es el argumento.
  - Las APIs abiertas pueden cambiar formato o cortar el acceso; exige diseñar el contrato y el manejo de fallas desde el inicio.
  - Riesgo de que el proyecto quede como "otro dashboard" si el modelado por etapas no se explica bien en el README.
- **Puntajes (1-5):** Cierre de huecos 5 | Valor para portafolio 4 | Demanda 3.0 (Latam 3 / global 3) | Dificultad/aprendizaje 3 | Reutilización del stack 5
- **Total:** 5×0.30 + 4×0.25 + 3.0×0.20 + 3×0.15 + 5×0.10 = 1.50 + 1.00 + 0.60 + 0.45 + 0.50 = **4.05**
- **Evidencia de demanda:**
  - Latam: Compara, "Ingeniero de Datos" semi-senior remoto, pide pandas, SQLAlchemy, psycopg2, Airflow y PostgreSQL (https://www.getonbrd.com/jobs/ingeniero-de-datos-compara-remote-10fe); Compara, "Data Engineer" remoto, pide pandas, Airflow y prácticas DevOps para datos (versionado, testing y CI/CD de pipelines) (https://www.getonbrd.com/jobs/data-science-analytics/data-engineer-compara-remote-457d); ambas marcadas como cerradas. Improving South America, Data Engineer remoto, pide pandas (joins, agregaciones, deduplicación) y manejo de archivos en Python (https://www.getonbrd.com/jobs/ingeniero-de-datos-aws-sql-y-python-3it-remote/previous). 3IT, Data Engineer Sr en Santiago, orquestación ETL/ELT con dbt o Airflow (https://www.getonbrd.com/jobs/data-engineer-sr-3it-santiago). Todas consultadas 2026-11-30, fecha de publicación no visible. Empresa logística latinoamericana con vacante de Data Engineer remoto: 99minutos (https://www.getonbrd.com/jobs/data-science-analytics/data-engineer-99minutos-remote, consultada 2026-11-30; requisitos no visibles en el extracto). Latam = 3 (ofertas cerradas o sin fecha: no alcanza 4).
  - Global/remoto: PadSplit, Data Engineer totalmente remoto, trabajo por PRs sobre jobs, assets y sensores de Dagster más modelos y tests dbt, rango 150–165 mil USD (https://jobs.lever.co/padsplit/a037c79a-6664-4fbb-842c-800c34cb1b68, consultada 2026-11-30); Prefect, Staff Data Engineer remoto con dbt y Dagster, publicada 2026-09-09 (https://www.purpose.jobs/discover/companies/prefect/jobs/92570689-staff-data-engineer, consultada 2026-11-30). Ofertas individuales, sin dato agregado: global = 3.
  - Contexto de herramientas: el sitio de Dagster ya muestra el aviso "Dagster is now part of Prefect" (https://dagster.io/blog/dagster-asset-checks, consultado 2026-11-30); la documentación oficial sigue recomendando mapear cada test de dbt a un asset check de Dagster (https://docs.dagster.io/integrations/libraries/dbt/dbt-patterns, consultada 2026-11-30).
- **Desafío real que replica:** detectar ralentizaciones de entrega a partir de señales operativas agregadas por ventanas de tiempo y atribuirlas a una etapa concreta del proceso, usando señales externas como contexto. Fuentes primarias (DoorDash Engineering, sin leer en completo): https://careersatdoordash.com/?p=1393 (señales en tiempo real para estimar tiempos de entrega) y https://careersatdoordash.com/?p=15341 (alertas de ralentización, oct. 2025), consultadas 2026-11-23. Escalado al entorno del usuario: APIs abiertas + eventos simulados en Postgres, procesamiento por lotes frecuentes, sin servicios de pago.
- **Fase 1:** no aplica (3 herramientas nuevas como máximo). Alcance sugerido de 3-4 semanas:
  - **v1 a mano (semanas 1-2):** repo con ramas/PRs, CI con lint y pytest, diagrama y README desde el día 1; scripts Python de ingesta con reintentos, logging estructurado y validación con pandas; carga a bronce en Postgres; transformaciones SQL a plata/oro; ejecución por cron en el VPS.
  - **v2 migración (semanas 3-4):** mismas capas en dbt (snapshots para estados de envío, tests de relaciones y frescura), ingesta y modelos como assets de Dagster con particiones por día y asset checks; comparación documentada v1 vs. v2.

## Fichas resumidas #2–#5

**#2 Telemetría de Flota en Vivo** (Movilidad, streaming; reto: latencia). Feed de posiciones de vehículos (datos abiertos de transporte) por Redpanda, consumidores en Python y agregación por ventanas de tiempo y celdas geográficas en Postgres. Puntajes: huecos 4 | portafolio 4 | demanda 3.0 (Latam 3 / global 3) | dificultad 5 | reutilización 3 → **3.85**. Latam se mantiene en 3 por ofertas con Kafka de la semana anterior (BC Tecnología: https://www.getonbrd.com/jobs/data-science-analytics/ingeniero-a-senior-de-plataforma-de-datos-kafka-nifi-bc-tecnologia-remote, consultada 2026-11-23); esta semana no apareció oferta nueva en GetOnBoard que combine Kafka con dbt/Airflow. Contra: el transporte por Redpanda ya se trabajó en CDC Retail; el aporte nuevo está en los consumidores Python y las ventanas. Desafío real: agregar eventos por celda geográfica y ventana de un minuto en tiempo casi real. Fuente primaria (Uber Engineering, sin leer en completo): https://www.uber.com/en-MY/blog/building-scalable-streaming-pipelines (consultado 2026-10-07).

**#3 Sensores Industriales en Series de Tiempo** (IoT/industria, streaming; reto: volumen). Sensores simulados por Redpanda hacia Postgres con particionado por tiempo, retención automática, rollups (minuto/hora/día) y archivo frío consultable. Puntajes: huecos 4 | portafolio 4 | demanda 3.0 (Latam 3 / global 3) | dificultad 4 | reutilización 4 → **3.80**. Desafío real: mantener series de tiempo de sensores en Postgres con particiones que se eliminan pasado un umbral y datos fríos descargados a almacenamiento abierto sin perder consultabilidad. Fuente primaria (blog de ingeniería de Snowflake, sin leer en completo; se replica solo con Postgres): https://www.snowflake.com/en/engineering-blog/postgres-time-series-iceberg/ (consultado 2026-11-23). Queda detrás de #2 por menor peso de Python.

**#4 Señales de Fraude en Pagos en Tiempo Real** (Finanzas, streaming; reto: latencia) — nuevo. Transacciones simuladas por Redpanda, consumidor Python que calcula señales por ventana (velocidad de transacciones por tarjeta, montos atípicos, cambios de dispositivo) y marca sospechas en Postgres; extiende el proyecto activo usando su libro mayor como fuente de verdad para medir falsos positivos. Puntajes: huecos 4 | portafolio 4 | demanda 3.0 (Latam 3 por la oferta Kafka de BC Tecnología / global 3 por Pavago, Kafka en tiempo real con dbt preferido: https://apply.workable.com/pavago/jobs/view/840B07360B.md, consultada 2026-11-30) | dificultad 4 | reutilización 4 → **3.80**. Contra: mismo dominio que el proyecto activo. Desafío real: los umbrales estáticos de fraude quedan obsoletos rápido y las decisiones necesitan señales calculadas sobre flujos en tiempo real. Fuentes primarias (sin leer en completo): Nubank Engineering, plataforma Avalanche y ajuste dinámico de medidas antifraude (https://building.nubank.com/avalanche-stack-and-real-time-streaming-applications-at-nu/), y Brex Engineering, uso de logs en tiempo real para detectar fraude (https://medium.com/brexeng/using-real-time-log-data-for-fraud-detection-dd63bd8181f5), consultadas 2026-11-30.

**#5 Observatorio de Calidad Clínica** (Salud, batch; reto: calidad de datos). Datos de salud abiertos o sintéticos con reglas de calidad por niveles (críticos vs. secundarios), pruebas dbt y CI que bloquea PRs. Puntajes: huecos 4 | portafolio 3 | demanda 3.0 (Latam 3 / global 3) | dificultad 3 | reutilización 5 → **3.50**. Desafío real: clasificar datasets por niveles con SLA por defecto y un conjunto estándar de checks (frescura, completitud, semántica, consistencia). Fuente primaria (Uber Engineering, 2021, sin leer en completo): https://www.uber.com/blog/operational-excellence-data-quality/ (consultada 2026-11-23).

## Banca (#6–#10)

6. Medidores Inteligentes y Tarifas — Energía (batch; SQL avanzado, volumen; sin fuente primaria: solo material de proveedores) — **3.20**
7. CDR Telecom con Evolución de Esquema — Telecom (streaming/batch; evolución de esquema; sin fuente primaria: solo blogs de terceros y docs de IBM) — **3.15**
8. Disponibilidad de Inventario en Tiempo Real — Retail/e-commerce (streaming; latencia; extiende CDC Retail; fuente primaria: https://company.instacart.com/tech-innovation/instacarts-item-availability-architecture-solving-for-scale-and-consistency) — **3.10**
9. Monitor de Precios y Promociones — Retail/e-commerce (consumo de API; calidad de datos) — **2.75**
10. Demanda Energética con APIs Abiertas — Energía (consumo de API; modelado) — **2.70**

## Qué cambió esta semana y por qué

- **Libro Mayor y Conciliación sale del pool** por ser el Proyecto activo (regla de exclusión). Se repone con **Señales de Fraude en Pagos en Tiempo Real** (#4), que extiende el proyecto activo sumando streaming sobre el mismo dominio; entra al top 5 con fuente primaria (Nubank y Brex Engineering).
- **Torre de Control Logística sube de #4 a #1:** se re-puntuó el cierre de huecos de 4 a 5. Con streaming/CDC ya trabajado en CDC Retail y modelado/SQL avanzado en el proyecto activo, el hueco más grande que queda es Python (ingesta, pandas, errores, logging, pytest), y este es el proyecto del pool donde Python tiene más peso. Además aparecieron ofertas Latam que piden exactamente pandas + Airflow + PostgreSQL + CI/CD (Compara, Improving), aunque cerradas o sin fecha, por lo que Latam se mantiene en 3.
- **Streaming (#2, #3, #4):** puntajes sin cambio; se anota que Redpanda ya se usó en CDC Retail, así que su valor incremental depende de los consumidores en Python.
- **Contexto:** el sitio de Dagster ya presenta a Dagster como parte de Prefect (adquisición anunciada en julio de 2026). No cambia la recomendación.
- **Pendientes para la próxima ejecución:**
  - CDC Retail Orquestado tiene carpeta en proyectos/ pero no figura en "Proyectos previos" ni es el Proyecto activo; se mantuvo fuera del pool. Conviene que el usuario lo agregue a "Proyectos previos".
  - Leer en completo los blogs primarios (Nubank, Brex, DoorDash, Stripe) y confirmar fechas y estado de las ofertas cuando la red lo permita (building.nubank.com, stripe.dev y getonbrd.com deben habilitarse en la configuración de red).
  - Buscar fuente primaria para Medidores Inteligentes y CDR Telecom; esta semana solo aparecieron materiales de proveedores (Databricks, AWS, MongoDB) y blogs de terceros.
  - Buscar una oferta Latam abierta y fechada con Kafka + dbt/orquestación para sostener el puntaje Latam de los proyectos de streaming.

## Proyectos previos

_(Sección fija: la edita el usuario. Aún vacía.)_
