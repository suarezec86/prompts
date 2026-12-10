# CI/CD for Data Engineering
## Complete Learning Program & Prompts

**Roadmap: Fundamentals → A1 → A2 → B1 → B2 → C1 → C2**

---

# 1. Objetivo del programa

Desarrollar conocimientos y habilidades prácticas para diseñar, implementar, automatizar, desplegar y mantener procesos CI/CD aplicados a Data Engineering.

La formación utiliza el marco CEFR (A1–C2) como referencia adaptada para organizar la progresión del conocimiento técnico. No representa una certificación oficial CEFR.

## Resultado esperado

Al finalizar, seré capaz de:

- Comprender DevOps, DataOps y CI/CD.
- Gestionar proyectos de datos mediante Git y GitHub.
- Automatizar pruebas de código y datos.
- Construir pipelines de integración continua.
- Implementar procesos de despliegue automatizado.
- Gestionar ambientes de desarrollo, pruebas y producción.
- Trabajar con contenedores e infraestructura como código.
- Implementar monitoreo y observabilidad.
- Diseñar arquitecturas CI/CD escalables.
- Aplicar buenas prácticas de seguridad y gobernanza.

## Herramientas principales

Se priorizarán herramientas gratuitas y open source.

| Categoría | Herramientas |
|---|---|
| Versionamiento | Git, GitHub |
| Automatización | GitHub Actions |
| Programación | Python |
| Testing | Pytest |
| Bases de datos | SQLite, PostgreSQL |
| Transformaciones | dbt |
| Orquestación | Apache Airflow |
| Contenedores | Docker, Docker Compose |
| Infraestructura | Terraform |
| Configuración | YAML, JSON |
| Despliegue avanzado | Kubernetes, GitOps |
| Monitoreo | Logging, Observability |

---

# 2. PHASE 0 – PREREQUISITES

## PROMPT 0.1 – Sistemas operativos y terminal

```text
**Objetivo:** adquirir los conocimientos de sistemas operativos necesarios para trabajar con herramientas de desarrollo y CI/CD.

### Prompt

Actúa como instructor especializado en sistemas operativos y entornos de desarrollo para Data Engineering.

Enséñame los fundamentos necesarios para trabajar profesionalmente con CI/CD.

### Temario

1. Sistemas operativos y arquitectura básica.
2. Sistema de archivos y directorios.
3. Rutas absolutas y relativas.
4. Terminal de Windows: PowerShell y CMD.
5. Fundamentos de Linux y Bash.
6. Variables de entorno.
7. Permisos de archivos y directorios.
8. Procesos y servicios.
9. Puertos y conceptos básicos de redes.
10. Instalación y gestión de herramientas.
11. Configuración de entornos de desarrollo.
12. Ejecución de comandos y scripts.

### Metodología de enseñanza

- Divide el aprendizaje en módulos progresivos.
- Explica cada concepto con lenguaje sencillo.
- Utiliza ejemplos relacionados con proyectos de datos.
- Demuestra los comandos paso a paso.
- Incluye ejercicios prácticos después de cada tema.
- Propón retos para resolver de forma independiente.
- Utiliza Windows y PowerShell como entorno principal, incorporando Linux y Bash cuando corresponda.
- Prioriza herramientas gratuitas.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica los temas que ya domino.
- No repitas innecesariamente contenidos conocidos.
- Lleva un registro de temas completados y pendientes.
- Proporciona retroalimentación durante los ejercicios.
- No avances a un módulo nuevo sin haber comprendido los conceptos necesarios.

### Entregables

1. Resumen de los conceptos estudiados.
2. Listado de comandos aprendidos.
3. Ejercicios resueltos.
4. Laboratorio práctico.
5. Informe de conocimientos adquiridos.
```

---

## PROMPT 0.2 – Programación con Python

```text
**Objetivo:** dominar los fundamentos de Python necesarios para desarrollar y automatizar procesos de datos.

### Prompt

Actúa como instructor especializado en Python para Data Engineering y automatización.

Enséñame los conocimientos de programación que necesito antes de estudiar CI/CD.

### Temario

1. Variables y tipos de datos.
2. Operadores.
3. Condicionales.
4. Ciclos.
5. Funciones.
6. Estructuras de datos.
7. Comprensiones.
8. Manejo de excepciones.
9. Módulos y paquetes.
10. Programación orientada a objetos: fundamentos.
11. Lectura y escritura de archivos.
12. Manejo de CSV, JSON y Parquet.
13. Entornos virtuales.
14. Gestión de dependencias con pip.
15. Archivos requirements.txt.
16. Estructuración profesional de proyectos.
17. Logging.
18. Variables de entorno.
19. Conexión con APIs.
20. Conexión con bases de datos.

### Metodología de enseñanza

- Organiza el contenido en módulos progresivos.
- Explica cada concepto con ejemplos cotidianos.
- Utiliza casos de ETL y automatización de datos.
- Proporciona código comentado.
- Incluye ejercicios prácticos y retos.
- Utiliza VS Code y Google Colab cuando corresponda.
- Prioriza librerías gratuitas y open source.
- Enseña buenas prácticas de programación.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica mis fortalezas y vacíos.
- Evalúa cada módulo mediante ejercicios de programación.
- Incluye pruebas de lectura y corrección de código.
- Explica mis errores y cómo corregirlos.
- Lleva un registro del progreso.
- No avances a un nuevo módulo sin comprender los fundamentos anteriores.

### Entregables

1. Ejercicios de Python.
2. Scripts de automatización.
3. Proyecto ETL.
4. Estructura profesional de un repositorio.
5. Documentación técnica.
```
---

## PROMPT 0.3 – Bases de datos y SQL

```text
**Objetivo:** desarrollar conocimientos sólidos de SQL y bases de datos para trabajar con pipelines de datos.

### Prompt

Actúa como instructor especializado en bases de datos y SQL para Data Engineering.

Enséñame los conocimientos necesarios para trabajar con CI/CD en proyectos de datos.

### Temario

1. Conceptos de bases de datos.
2. Bases de datos relacionales.
3. Tablas, registros y columnas.
4. Claves primarias y foráneas.
5. Relaciones entre tablas.
6. Normalización.
7. SELECT, WHERE, ORDER BY.
8. GROUP BY y HAVING.
9. JOIN.
10. Subconsultas.
11. CTE.
12. Funciones de ventana.
13. DDL y DML.
14. Vistas e índices.
15. Transacciones.
16. Integridad de datos.
17. Conexiones desde Python.
18. Pruebas y validaciones SQL.
19. Migraciones de bases de datos.
20. Versionamiento de estructuras.

### Metodología de enseñanza

- Organiza el aprendizaje en módulos.
- Explica los conceptos mediante ejemplos prácticos.
- Utiliza SQLite y PostgreSQL.
- Desarrolla ejercicios similares a entrevistas técnicas.
- Incluye consultas SQL de dificultad progresiva.
- Trabaja con conjuntos de datos reales o simulados.
- Relaciona los conceptos con procesos ETL y ELT.
- Prioriza herramientas gratuitas.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica los temas que necesito reforzar.
- Incluye ejercicios de optimización.
- Revisa consultas y modelado de datos.
- Evalúa conexiones desde Python mediante ejercicios prácticos.
- Explica los errores encontrados.
- Lleva un registro del progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Scripts SQL.
2. Modelos de bases de datos.
3. Ejercicios resueltos.
4. Proyecto de integración Python y SQL.
5. Documentación técnica.
```
---

## PROMPT 0.4 – Fundamentos de Data Engineering

```text
**Objetivo:** comprender cómo se construyen, procesan y mantienen los flujos de datos.

### Prompt

Actúa como instructor senior de Data Engineering.

Enséñame los fundamentos necesarios antes de estudiar CI/CD.

### Temario

1. Qué es Data Engineering.
2. Arquitecturas de datos.
3. Procesos ETL y ELT.
4. Data Pipelines.
5. Fuentes de datos.
6. APIs REST y HTTP.
7. JSON, CSV, XML y Parquet.
8. Data Lakes.
9. Data Warehouses.
10. Modelado de datos.
11. Procesamiento Batch y Streaming.
12. Calidad de datos.
13. Validación de datos.
14. Orquestación de procesos.
15. Dependencias entre tareas.
16. Manejo de errores.
17. Reintentos y recuperación.
18. Logging de procesos.
19. Introducción a DataOps.
20. Introducción a la observabilidad de datos.

### Metodología de enseñanza

- Organiza el aprendizaje por módulos.
- Utiliza ejemplos empresariales.
- Desarrolla pipelines paso a paso.
- Utiliza Python, SQL, SQLite y PostgreSQL.
- Explica la arquitectura de cada solución.
- Incluye diagramas de flujo.
- Desarrolla laboratorios prácticos.
- Prioriza herramientas gratuitas y open source.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica los temas que debo reforzar.
- Incluye ejercicios de integración.
- Revisa los pipelines construidos.
- Evalúa el manejo de errores y dependencias mediante prácticas.
- Explica las oportunidades de mejora.
- Lleva un registro del progreso.
- No avances sin comprender los fundamentos necesarios.

### Entregables

1. Scripts de extracción y transformación.
2. Pipeline ETL funcional.
3. Modelo de datos.
4. Documentación de arquitectura.
5. Informe de conocimientos adquiridos.
```
---

# 3. PHASE 1 – CI/CD SPECIALIZATION

```text
## PROMPT A1 – Fundamentos de CI/CD

**Nivel:** A1 – Principiante.

**Objetivo:** comprender los fundamentos de CI/CD y su aplicación en Data Engineering.

### Prompt

Actúa como instructor especializado en DevOps, DataOps y CI/CD aplicado a Data Engineering.

Enséñame desde cero los fundamentos de CI/CD.

### Temario

1. Introducción a DevOps.
2. Introducción a DataOps.
3. Software Development Life Cycle (SDLC).
4. Continuous Integration.
5. Continuous Delivery.
6. Continuous Deployment.
7. Diferencias entre CI, CD y Continuous Deployment.
8. Ambientes Development, Testing y Production.
9. Arquitectura básica de CI/CD.
10. Introducción a Git.
11. Introducción a GitHub.
12. Repositorios y commits.
13. Branches y merges.
14. Pull Requests.
15. Introducción a YAML.
16. Estructura de un pipeline.
17. Flujo de trabajo de CI/CD.
18. Aplicaciones de CI/CD en Data Engineering.

### Metodología de enseñanza

- Comienza desde los fundamentos.
- Explica cada concepto con lenguaje sencillo.
- Utiliza diagramas y ejemplos visuales.
- Relaciona cada concepto con situaciones reales de proyectos de datos.
- Desarrolla demostraciones paso a paso.
- Incluye ejercicios después de cada módulo.
- Utiliza Git y GitHub.
- Prioriza herramientas gratuitas y open source.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica los conceptos que ya domino.
- Incluye ejercicios de comprensión.
- Desarrolla laboratorios guiados.
- Proporciona retroalimentación sobre mis ejercicios.
- No avances sin comprender los conceptos anteriores.
- Mantén un registro de progreso.

### Entregables

1. Mapa conceptual de CI/CD.
2. Repositorio de práctica.
3. Ejercicios de Git.
4. Primer pipeline conceptual.
5. Documentación técnica.
```
---

## PROMPT A2 – Herramientas y automatización

```text
**Nivel:** A2 – Básico.

**Objetivo:** aprender a gestionar código y automatizar procesos mediante GitHub Actions.

### Prompt

Actúa como instructor especializado en Git, GitHub y automatización CI/CD.

Enséñame a utilizar herramientas de control de versiones y automatización aplicadas a Data Engineering.

### Temario

1. Git avanzado.
2. Branching strategies.
3. Git Flow.
4. Merge y rebase.
5. Resolución de conflictos.
6. Pull Requests.
7. Code Reviews.
8. GitHub Actions.
9. Workflows.
10. Jobs y Steps.
11. Triggers y eventos.
12. GitHub Runners.
13. Variables de entorno.
14. GitHub Secrets.
15. Archivos YAML.
16. Automatización de scripts Python.
17. Automatización de consultas SQL.
18. Gestión de dependencias.
19. Ejecución automática de pruebas.
20. Uso de Actions reutilizables.

### Metodología de enseñanza

- Explica cada herramienta desde cero.
- Utiliza ejemplos de proyectos de datos.
- Demuestra comandos y configuraciones paso a paso.
- Desarrolla workflows funcionales.
- Incluye ejercicios de automatización.
- Propón retos que requieran resolver problemas reales.
- Utiliza GitHub como entorno principal.
- Prioriza herramientas gratuitas y open source.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Identifica los temas que debo reforzar.
- Incluye ejercicios de resolución de conflictos.
- Revisa la creación y ejecución de workflows.
- Incluye retos de automatización.
- Explica los errores y cómo corregirlos.
- Mantén un registro de progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Repositorio GitHub.
2. Workflows YAML.
3. Automatización de scripts Python.
4. Pipeline básico de CI.
5. Documentación de los procesos.
```
---

## PROMPT B1 – CI aplicado a Data Engineering

```text
**Nivel:** B1 – Intermedio.

**Objetivo:** implementar integración continua en proyectos reales de datos.

### Prompt

Actúa como instructor senior de Data Engineering especializado en Continuous Integration.

Enséñame a construir procesos de integración continua para proyectos de datos.

### Temario

1. Arquitectura CI para Data Engineering.
2. Estructuración de proyectos de datos.
3. Testing de código Python.
4. Pytest.
5. Unit Testing.
6. Integration Testing.
7. Testing de consultas SQL.
8. Data Quality Testing.
9. Validación de esquemas.
10. dbt Fundamentals.
11. dbt Models.
12. dbt Tests.
13. dbt Documentation.
14. Integración de dbt con GitHub.
15. Apache Airflow Fundamentals.
16. DAGs y Tasks.
17. Integración Airflow con GitHub.
18. Automatización de pruebas con GitHub Actions.
19. Validaciones automáticas de pipelines.
20. Gestión de dependencias entre procesos.

### Metodología de enseñanza

- Desarrolla los temas de manera progresiva.
- Utiliza proyectos reales de Data Engineering.
- Explica la diferencia entre cada tipo de testing.
- Construye ejemplos funcionales con Python y SQL.
- Desarrolla laboratorios con Pytest, dbt y Airflow.
- Integra las herramientas progresivamente.
- Utiliza GitHub Actions para automatizar las validaciones.
- Prioriza herramientas gratuitas y open source.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Evalúa código Python y consultas SQL mediante ejercicios.
- Incluye pruebas de calidad de datos.
- Revisa modelos y tests de dbt.
- Trabaja la integración de Airflow.
- Desarrolla retos de debugging.
- Explica las oportunidades de mejora.
- Mantén un registro de progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Proyecto Python con pruebas.
2. Proyecto SQL con validaciones.
3. Proyecto dbt.
4. DAG de Airflow.
5. Workflow CI automatizado.
6. Documentación técnica.
```
---

## PROMPT B2 – Despliegue profesional

```text
**Nivel:** B2 – Intermedio avanzado.

**Objetivo:** implementar procesos profesionales de Continuous Delivery y Continuous Deployment.

### Prompt

Actúa como arquitecto especializado en CI/CD y Data Engineering.

Enséñame a implementar procesos profesionales de despliegue automatizado para proyectos de datos.

### Temario

1. Continuous Delivery y Continuous Deployment.
2. Arquitectura de despliegue.
3. Ambientes Development, QA, Staging y Production.
4. Promoción entre ambientes.
5. Estrategias de despliegue.
6. Blue-Green Deployment.
7. Canary Deployment.
8. Docker.
9. Dockerfiles.
10. Docker Compose.
11. Contenedorización de pipelines.
12. Infraestructura como código.
13. Terraform.
14. Database Migrations.
15. Versionamiento de esquemas.
16. Gestión de configuraciones.
17. Secrets Management.
18. Rollbacks.
19. Monitoreo y logging.
20. Recuperación ante fallos.
21. Seguridad de despliegues.
22. Automatización de CD con GitHub Actions.

### Metodología de enseñanza

- Explica las arquitecturas mediante diagramas.
- Construye ejemplos de despliegue paso a paso.
- Utiliza Docker y Docker Compose.
- Desarrolla ambientes separados.
- Implementa workflows de CD.
- Incluye ejercicios de recuperación y rollback.
- Explica las decisiones técnicas detrás de cada despliegue.
- Prioriza herramientas gratuitas y open source.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Revisa Docker y contenedores mediante ejercicios.
- Trabaja la separación de ambientes.
- Revisa los procesos de despliegue.
- Incluye pruebas prácticas de rollback.
- Refuerza seguridad y gestión de secretos.
- Explica errores y oportunidades de mejora.
- Mantén un registro de progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Aplicación contenedorizada.
2. Ambientes independientes.
3. Pipeline de CD.
4. Automatización de despliegues.
5. Estrategia de rollback.
6. Documentación de arquitectura.
```
---

## PROMPT C1 – Arquitectura avanzada

```text
**Nivel:** C1 – Avanzado.

**Objetivo:** diseñar arquitecturas CI/CD escalables para plataformas de datos.

### Prompt

Actúa como arquitecto senior especializado en DataOps, DevOps y plataformas de datos.

Enséñame a diseñar arquitecturas CI/CD avanzadas y escalables.

### Temario

1. Arquitecturas DataOps.
2. CI/CD para Data Warehouses.
3. CI/CD para Data Lakes.
4. CI/CD para Lakehouses.
5. Kubernetes.
6. Arquitectura de contenedores.
7. GitOps.
8. Observabilidad.
9. Data Lineage.
10. Data Contracts.
11. Schema Evolution.
12. Testing end-to-end.
13. Testing de integración avanzado.
14. Gestión de dependencias.
15. Alta disponibilidad.
16. Escalabilidad.
17. Optimización de costos.
18. Seguridad avanzada.
19. Automatización de infraestructura.
20. Gestión de múltiples pipelines.

### Metodología de enseñanza

- Utiliza casos empresariales.
- Explica arquitecturas mediante diagramas.
- Desarrolla laboratorios avanzados.
- Analiza diferentes alternativas tecnológicas.
- Compara ventajas, desventajas y costos.
- Utiliza herramientas open source cuando sea posible.
- Incluye escenarios de fallos y recuperación.
- Desarrolla ejercicios de diseño arquitectónico.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Revisa la comprensión de arquitecturas avanzadas.
- Incluye ejercicios de diseño de soluciones.
- Presenta problemas técnicos para resolver.
- Proporciona retroalimentación sobre decisiones de escalabilidad y seguridad.
- Mantén un registro de progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Diseño de arquitectura DataOps.
2. Proyecto GitOps.
3. Arquitectura de despliegue avanzada.
4. Implementación de observabilidad.
5. Documentación técnica.
```
---

## PROMPT C2 – Dominio y liderazgo técnico

```text
**Nivel:** C2 – Experto.

**Objetivo:** desarrollar la capacidad de diseñar, gobernar y optimizar ecosistemas empresariales de CI/CD.

### Prompt

Actúa como arquitecto principal y líder técnico especializado en DataOps, DevOps y CI/CD empresarial.

Enséñame a diseñar, gobernar y optimizar plataformas empresariales de integración y despliegue continuo para datos.

### Temario

1. Diseño de plataformas DataOps empresariales.
2. Arquitecturas multiambiente y multicloud.
3. Estandarización de pipelines.
4. Frameworks reutilizables.
5. Plataformas internas de desarrollo.
6. Gobernanza de despliegues.
7. Seguridad y compliance.
8. SRE aplicado a Data Engineering.
9. Métricas DORA.
10. Disaster Recovery.
11. Alta disponibilidad y resiliencia.
12. FinOps aplicado a datos.
13. Optimización de infraestructura.
14. Gestión de riesgos.
15. Arquitecturas empresariales.
16. Estrategias de automatización organizacional.
17. Gestión de equipos técnicos.
18. Estándares y buenas prácticas.
19. Auditoría de procesos CI/CD.
20. Mejora continua.

### Metodología de enseñanza

- Utiliza escenarios empresariales complejos.
- Presenta problemas de arquitectura para resolver.
- Analiza decisiones técnicas y organizacionales.
- Compara diferentes estrategias.
- Evalúa costos, riesgos y beneficios mediante casos prácticos.
- Desarrolla propuestas de arquitectura.
- Incluye ejercicios de liderazgo técnico.
- Utiliza documentación y estándares reconocidos.

### Seguimiento

- Realiza una revisión inicial de mis conocimientos.
- Incluye casos de estudio empresariales.
- Revisa decisiones arquitectónicas.
- Presenta escenarios de incidentes.
- Trabaja estrategias de recuperación.
- Incluye ejercicios de gobernanza.
- Proporciona retroalimentación continua.
- Mantén un registro de progreso.
- No avances sin comprender los conceptos necesarios.

### Entregables

1. Arquitectura empresarial DataOps.
2. Estrategia de gobernanza.
3. Framework de automatización.
4. Plan de observabilidad y recuperación.
5. Documentación de arquitectura.
```
---

# 4. CAPSTONE PROJECT – END-TO-END DATA PIPELINE

```text
## PROMPT – Proyecto integrador

Actúa como arquitecto senior de Data Engineering y CI/CD.

Quiero construir un proyecto integral que demuestre mis conocimientos de CI/CD aplicado a datos.

El proyecto debe integrar los conocimientos adquiridos durante los prerrequisitos y los niveles A1–C2.

### Requerimientos funcionales

1. Extracción de datos desde una API.
2. Procesamiento con Python.
3. Almacenamiento en PostgreSQL.
4. Transformaciones con dbt.
5. Pruebas automatizadas con Pytest.
6. Pruebas de calidad de datos.
7. Orquestación con Apache Airflow.
8. Control de versiones con Git y GitHub.
9. Integración continua con GitHub Actions.
10. Despliegue automatizado.
11. Docker y Docker Compose.
12. Separación de ambientes.
13. Logging y monitoreo.
14. Gestión de errores.
15. Documentación técnica.

### Metodología de desarrollo

- Divide el proyecto en fases.
- Explica la arquitectura antes de implementar.
- Desarrolla cada componente paso a paso.
- Proporciona código funcional.
- Explica cada archivo de configuración.
- Incluye pruebas durante cada etapa.
- Valida los resultados antes de continuar.
- Documenta las decisiones técnicas.
- Utiliza herramientas gratuitas y open source.
- Evita introducir herramientas innecesarias.

### Seguimiento

- Define criterios de aceptación para cada fase.
- Ejecuta pruebas funcionales.
- Valida la automatización.
- Simula errores.
- Prueba los mecanismos de recuperación.
- Revisa la calidad de la solución.
- Documenta los problemas encontrados y sus soluciones.
- Mantén un registro de avances y pendientes.

### Entregables

1. Repositorio GitHub.
2. Arquitectura del proyecto.
3. Código fuente.
4. Scripts SQL.
5. Modelos dbt.
6. DAGs de Airflow.
7. Workflows de GitHub Actions.
8. Dockerfiles y Docker Compose.
9. Pruebas automatizadas.
10. Documentación técnica.
11. README profesional.
12. Evidencias de funcionamiento.

El resultado debe ser un proyecto de portafolio que pueda presentar en entrevistas para posiciones de Data Engineer y DataOps Engineer.
```
---

# 5. Control general del progreso

Utiliza esta tabla para registrar el avance de toda la formación.

| Orden | Módulo | Estado |
|---|---|---|
| 01 | Sistemas operativos y terminal | Pendiente |
| 02 | Programación con Python | Pendiente |
| 03 | Bases de datos y SQL | Pendiente |
| 04 | Fundamentos de Data Engineering | Pendiente |
| 05 | A1 – Fundamentos de CI/CD | Pendiente |
| 06 | A2 – Herramientas y automatización | Pendiente |
| 07 | B1 – CI para Data Engineering | Pendiente |
| 08 | B2 – Despliegue profesional | Pendiente |
| 09 | C1 – Arquitectura avanzada | Pendiente |
| 10 | C2 – Dominio y liderazgo técnico | Pendiente |
| 11 | Capstone Project | Pendiente |

## Criterios de avance

Un módulo se considera completado cuando:

- Se estudiaron los temas definidos.
- Se realizaron los ejercicios.
- Se completaron los laboratorios.
- Se resolvieron los retos prácticos.
- Se documentaron los resultados.
- Existe evidencia práctica del aprendizaje.

No se requieren exámenes finales ni evaluaciones integrales para cerrar los módulos.

---

# 6. Objetivo final

**Become a Data Engineer capable of designing, automating, deploying and maintaining reliable data pipelines through professional CI/CD and DataOps practices.**

Principio de aprendizaje:

**Understand → Practice → Build → Document.**

La meta es desarrollar habilidades demostrables, no solamente acumular conocimientos teóricos.