# Programa de formación: Tableau – De fundamentos a nivel experto

## 1. Descripción general del programa

Programa práctico para desarrollar habilidades profesionales en Tableau, desde la conexión y preparación de datos hasta la creación de dashboards avanzados, analítica visual y arquitectura de soluciones BI.

**Enfoque:** aprender haciendo, construir dashboards reales y desarrollar un proyecto que pueda utilizarse como evidencia de experiencia profesional.

| Elemento | Definición |
|---|---|
| Especialización | Tableau |
| Marco de progresión | CEFR adaptado (A1–C2); no es una certificación oficial |
| Modalidad | Aprendizaje práctico |
| Metodología | Project-Based Learning |
| Enfoque | Business Intelligence y Data Visualization |
| Nivel objetivo | Arquitectura y liderazgo técnico |
| Proyecto final | Plataforma de análisis comercial y financiero |

La ruta aprovecha conocimientos previos de Excel, SQL, Power BI, DAX, modelado de datos y Python. Por eso, no dedica demasiado tiempo a explicar conceptos generales de BI que ya se conocen. El esfuerzo se concentra en aprender la forma particular en que Tableau conecta, transforma, analiza y visualiza los datos.

**Suposiciones:** se utilizarán Tableau Public y las opciones gratuitas disponibles para aprender. Cuando una funcionalidad requiera una licencia de pago, se identificará claramente y se explicará una alternativa de aprendizaje.

## 2. Objetivos de aprendizaje

Al terminar la ruta deberás poder:

1. Comprender la arquitectura y el ecosistema Tableau.
2. Conectar diferentes fuentes de datos.
3. Preparar y transformar datos.
4. Construir visualizaciones interactivas.
5. Dominar cálculos, expresiones y parámetros.
6. Crear dashboards profesionales.
7. Trabajar con modelos de datos y relaciones.
8. Aplicar técnicas de análisis avanzado.
9. Optimizar libros de trabajo.
10. Diseñar soluciones BI para entornos empresariales.
11. Publicar y compartir dashboards.
12. Diseñar una arquitectura de analítica visual.

## 3. Herramientas y tecnologías

| Herramienta | Utilización |
|---|---|
| Tableau Public | Aprendizaje y publicación pública |
| Tableau Desktop | Desarrollo profesional, según licencia |
| Tableau Prep | Preparación de datos, según disponibilidad |
| Excel / CSV | Fuentes de datos |
| SQLite | Bases de datos de práctica |
| PostgreSQL | Consultas y modelado |
| Python | Preparación y automatización |
| GitHub | Documentación y portafolio |

**Importante:** Tableau Public publica contenido de forma pública. No debes utilizarlo con información privada, confidencial o de clientes.

---

# 4. Prerrequisitos – Phase 0

No necesitas comenzar desde cero. Esta fase busca identificar posibles vacíos antes de entrar en Tableau.

| Módulo | Tema | Prioridad |
|---|---|---|
| P0.1 | Fundamentos de visualización de datos | Repaso |
| P0.2 | Modelado relacional y dimensional | Repaso |
| P0.3 | SQL aplicado al análisis | Validación práctica |
| P0.4 | Estadística descriptiva | Repaso |

## Prompt P0.1 – Fundamentos de visualización de datos

```text
# P0.1 – Fundamentos de visualización de datos

## Objetivo
Identificar y reforzar los conocimientos necesarios para diseñar visualizaciones claras, útiles y orientadas a la toma de decisiones.

## Rol
Actúa como instructor senior de Data Visualization, especializado en analítica empresarial y comunicación visual.

## Temario
1. Tipos de datos y variables.
2. Datos categóricos y numéricos.
3. Tipos de gráficos y sus usos.
4. Comparaciones, distribuciones y tendencias.
5. Jerarquía visual.
6. Selección correcta de escalas.
7. Colores y accesibilidad.
8. Errores frecuentes de visualización.
9. Storytelling con datos.
10. Diseño de dashboards orientados a decisiones.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Identifica mis conocimientos iniciales mediante preguntas prácticas y pequeños ejercicios. Registra los temas dominados, los que requieren repaso y las dificultades encontradas.

## Entregables
- Guía de tipos de gráficos.
- Ejercicios de selección de visualizaciones.
- Ejemplos de dashboards bien y mal diseñados.
- Mini proyecto de análisis visual de ventas.
- Documentación de los conceptos aprendidos.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt P0.2 – Modelado de datos

```text
# P0.2 – Modelado de datos para Tableau

## Objetivo
Reforzar los conceptos de modelado de datos necesarios para construir análisis confiables en Tableau.

## Rol
Actúa como arquitecto senior de datos especializado en Business Intelligence, modelado dimensional y Tableau.

## Temario
1. Modelo relacional.
2. Entidades y relaciones.
3. Claves primarias y foráneas.
4. Cardinalidad.
5. Modelo estrella.
6. Modelo copo de nieve.
7. Tablas de hechos y dimensiones.
8. Granularidad.
9. Relaciones frente a joins.
10. Integridad y calidad de datos.
11. Modelado para análisis multidimensional.
12. Errores frecuentes en modelos analíticos.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Identifica mi dominio de SQL y modelado relacional. Prioriza los conceptos que tengan diferencias importantes respecto a Power BI.

## Entregables
- Diagrama entidad-relación.
- Modelo dimensional de ventas.
- Modelo dimensional financiero.
- Scripts SQL para crear las tablas.
- Ejercicios de relaciones y joins.
- Documentación técnica de los modelos.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt P0.3 – SQL para análisis de datos

```text
# P0.3 – SQL aplicado a Tableau

## Objetivo
Reforzar las consultas SQL necesarias para preparar fuentes de datos y alimentar análisis en Tableau.

## Rol
Actúa como instructor senior de SQL y Data Engineering especializado en analítica empresarial.

## Temario
1. SELECT, WHERE y ORDER BY.
2. GROUP BY y HAVING.
3. Funciones de agregación.
4. INNER, LEFT, RIGHT y FULL JOIN.
5. Subconsultas.
6. CTE.
7. Funciones de ventana.
8. CASE WHEN.
9. Fechas y funciones de texto.
10. Tratamiento de valores NULL.
11. Consultas analíticas.
12. Optimización básica.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Evalúa mis conocimientos mediante consultas prácticas. Enfócate en las diferencias entre preparar datos mediante SQL y realizar cálculos dentro de Tableau.

## Entregables
- Base de datos SQLite o PostgreSQL.
- Dataset comercial.
- Colección de consultas SQL.
- Ejercicios de joins y funciones de ventana.
- Consultas preparadas para alimentar dashboards.
- Documentación de consultas.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt P0.4 – Estadística descriptiva

```text
# P0.4 – Estadística descriptiva para analítica empresarial

## Objetivo
Reforzar los conocimientos estadísticos necesarios para interpretar correctamente los resultados de un análisis visual.

## Rol
Actúa como instructor de estadística aplicada a Business Intelligence y Data Analytics.

## Temario
1. Media, mediana y moda.
2. Mínimo, máximo y rango.
3. Varianza y desviación estándar.
4. Percentiles y cuartiles.
5. Distribuciones.
6. Correlación.
7. Tendencias.
8. Valores atípicos.
9. Comparaciones entre períodos.
10. Interpretación de indicadores.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Identifica los conceptos que ya manejo y enfoca la enseñanza en su interpretación dentro de dashboards.

## Entregables
- Dataset estadístico.
- Ejercicios de interpretación.
- Análisis de distribución.
- Dashboard de indicadores estadísticos.
- Documentación de resultados.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

---

# 5. Especialización principal – Phase 1

La progresión se organiza en seis niveles. El marco A1–C2 se utiliza como referencia de avance técnico y no como certificación oficial.

| Nivel | Módulo | Resultado esperado |
|---|---|---|
| A1 | Fundamentos de Tableau | Crear visualizaciones básicas |
| A2 | Conexión y preparación de datos | Conectar fuentes y modelar datos |
| B1 | Cálculos y análisis | Dominar cálculos y análisis dinámicos |
| B2 | Dashboards profesionales | Construir dashboards interactivos |
| C1 | Arquitectura y optimización | Diseñar soluciones eficientes |
| C2 | Dominio experto y liderazgo | Definir estándares y liderar soluciones |

## Prompt A1 – Fundamentos de Tableau

```text
# A1 – Fundamentos de Tableau

## Objetivo
Aprender a utilizar Tableau desde cero, comprender su interfaz y crear las primeras visualizaciones.

## Rol
Actúa como instructor senior certificado en Tableau, con experiencia en formación de profesionales de Business Intelligence.

## Temario
1. Introducción al ecosistema Tableau.
2. Tableau Desktop, Tableau Public y Tableau Cloud.
3. Diferencias entre productos y licencias.
4. Instalación y configuración del entorno.
5. Interfaz de Tableau.
6. Workbooks, Worksheets y Dashboards.
7. Dimensions y Measures.
8. Discrete y Continuous.
9. Shelves y Marks Card.
10. Tipos de gráficos básicos.
11. Filtros básicos.
12. Ordenamiento y agrupaciones.
13. Formato de visualizaciones.
14. Guardado y publicación en Tableau Public.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Identifica mi familiaridad con Power BI y establece equivalencias entre sus conceptos y los de Tableau cuando resulte útil. Registra los conceptos nuevos y las dificultades prácticas.

## Entregables
- Entorno de trabajo configurado.
- Workbook de práctica.
- Dashboard básico de ventas.
- Colección de visualizaciones.
- Glosario de conceptos Tableau.
- Documentación paso a paso.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt A2 – Conexión y preparación de datos

```text
# A2 – Conexión y preparación de datos en Tableau

## Objetivo
Aprender a conectar diferentes fuentes, preparar datos y construir modelos adecuados para el análisis en Tableau.

## Rol
Actúa como arquitecto de datos e instructor especializado en Tableau, Tableau Prep y modelado para Business Intelligence.

## Temario
1. Conexión a archivos Excel y CSV.
2. Conexión a bases de datos SQL.
3. Conexiones Live y Extract.
4. Creación y actualización de extractos.
5. Data Source Page.
6. Relationships.
7. Joins.
8. Unions.
9. Data Blending.
10. Granularidad y relaciones entre tablas.
11. Campos calculados en la fuente de datos.
12. Limpieza de datos.
13. Pivot y tratamiento de estructuras.
14. Tableau Prep Builder: conceptos y flujos.
15. Calidad y validación de datos.
16. Buenas prácticas de preparación.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Compara los conceptos de relaciones, joins y blending con los modelos que conozco de Power BI y SQL. Identifica especialmente los errores de granularidad y duplicación de registros.

## Entregables
- Base de datos comercial.
- Workbook con múltiples fuentes.
- Ejercicios de relaciones y joins.
- Flujo de preparación de datos cuando la herramienta esté disponible.
- Comparación entre Live y Extract.
- Documentación de la arquitectura de datos.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt B1 – Cálculos y análisis de datos

```text
# B1 – Cálculos y análisis de datos en Tableau

## Objetivo
Dominar las expresiones y funcionalidades analíticas de Tableau para construir indicadores y análisis dinámicos.

## Rol
Actúa como instructor senior de Tableau especializado en cálculos, analítica empresarial y visualizaciones avanzadas.

## Temario
1. Calculated Fields.
2. Funciones matemáticas.
3. Funciones de texto.
4. Funciones de fecha.
5. Funciones lógicas.
6. CASE y lógica condicional.
7. Aggregation y ATTR.
8. Cálculos agregados y no agregados.
9. Table Calculations.
10. Quick Table Calculations.
11. Running Total.
12. Percent of Total.
13. Moving Average.
14. Rank.
15. Level of Detail Expressions:
    - FIXED.
    - INCLUDE.
    - EXCLUDE.
16. Parámetros.
17. Parámetros dinámicos.
18. Sets y Groups.
19. Context Filters.
20. Orden de operaciones de Tableau.
21. Análisis temporal y comparaciones entre períodos.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Construye una tabla de equivalencias entre Tableau Calculated Fields, LOD y Table Calculations frente a DAX y SQL.

Para cada cálculo explica:
- Qué problema resuelve.
- Cuándo utilizarlo.
- Sintaxis.
- Ejemplo.
- Resultado esperado.
- Errores frecuentes.
- Alternativas en SQL o Power BI cuando corresponda.

## Entregables
- Biblioteca de cálculos.
- Ejercicios de LOD.
- Dashboard de rentabilidad.
- Análisis temporal.
- Dashboard dinámico con parámetros.
- Diccionario de cálculos.
- Documentación técnica.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt B2 – Dashboards profesionales

```text
# B2 – Diseño e implementación de dashboards profesionales en Tableau

## Objetivo
Desarrollar dashboards profesionales, interactivos y orientados a necesidades reales de negocio.

## Rol
Actúa como arquitecto senior de Business Intelligence y especialista en Tableau Dashboard Design.

## Temario
1. Arquitectura de dashboards.
2. Dashboard Layout.
3. Tiled y Floating.
4. Containers.
5. Dashboard Actions.
6. Filter Actions.
7. Highlight Actions.
8. URL Actions.
9. Parameter Actions.
10. Set Actions.
11. Tooltips personalizados.
12. Viz in Tooltip.
13. Navigation Objects.
14. Story Points.
15. Diseño responsive y Device Layouts.
16. Interactividad avanzada.
17. Storytelling con datos.
18. KPI Cards.
19. Dashboards ejecutivos.
20. Dashboards operativos.
21. Diseño visual y experiencia de usuario.
22. Optimización de la experiencia de navegación.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Evalúa la calidad de los dashboards mediante criterios de usabilidad, claridad, consistencia visual, interactividad y utilidad empresarial.

## Entregables
- Dashboard ejecutivo de ventas.
- Dashboard de análisis financiero.
- Dashboard comercial interactivo.
- Dashboard operativo.
- Guía de diseño visual.
- Biblioteca de componentes reutilizables.
- Documentación funcional.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt C1 – Arquitectura y optimización

```text
# C1 – Arquitectura avanzada y optimización de Tableau

## Objetivo
Diseñar soluciones Tableau eficientes, mantenibles y preparadas para entornos empresariales.

## Rol
Actúa como arquitecto empresarial de Business Intelligence, especialista en Tableau Server, Tableau Cloud, rendimiento y administración de plataformas analíticas.

## Temario
1. Arquitectura del ecosistema Tableau.
2. Tableau Server y Tableau Cloud.
3. Publicación de fuentes de datos.
4. Workbooks y proyectos.
5. Data Sources certificadas.
6. Extracts y actualización programada.
7. Incremental Refresh.
8. Performance Recording.
9. Optimización de consultas.
10. Optimización de cálculos.
11. Optimización de dashboards.
12. Uso eficiente de filtros.
13. Extractos frente a conexiones Live.
14. Tableau Server Performance.
15. Administración de usuarios y grupos.
16. Permisos y seguridad.
17. Row Level Security.
18. Entornos de desarrollo y producción.
19. Gobierno de datos.
20. Versionamiento y control de cambios.
21. Integración con bases de datos.
22. Automatización de tareas.
23. APIs de Tableau.
24. Tableau Metadata API.
25. Documentación de arquitectura.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Diferencia las funcionalidades disponibles en Tableau Public, Desktop, Cloud y Server. No supongas que tengo licencias empresariales. Para cada laboratorio que requiera una licencia, ofrece una alternativa de aprendizaje o simulación.

## Entregables
- Diagrama de arquitectura Tableau.
- Diseño de modelo de publicación.
- Ejercicios de optimización.
- Plan de seguridad.
- Matriz de permisos.
- Estrategia de actualización de datos.
- Documentación de arquitectura.
- Guía de buenas prácticas.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

## Prompt C2 – Dominio experto y liderazgo técnico

```text
# C2 – Tableau Expert: liderazgo y gobierno de soluciones BI

## Objetivo
Desarrollar capacidades para liderar proyectos Tableau, establecer estándares técnicos y diseñar estrategias de analítica visual empresarial.

## Rol
Actúa como Chief BI Architect y consultor senior especializado en Tableau, estrategia de datos, gobierno de información y liderazgo de equipos de analítica.

## Temario
1. Estrategia empresarial de Business Intelligence.
2. Diseño de arquitecturas analíticas.
3. Tableau Enterprise Architecture.
4. Gobierno de fuentes de datos.
5. Data Governance.
6. Seguridad y privacidad.
7. Escalabilidad.
8. Gestión del rendimiento.
9. Estándares de desarrollo.
10. Reutilización de componentes.
11. Gestión del ciclo de vida de dashboards.
12. CI/CD aplicado a Tableau.
13. Tableau REST API.
14. Tableau Metadata API.
15. Automatización con Python.
16. Integración con procesos ETL y ELT.
17. Integración con plataformas de datos.
18. Estrategias de migración.
19. Gestión de deuda técnica.
20. Arquitecturas híbridas.
21. Adopción y capacitación de usuarios.
22. Gestión de equipos BI.
23. Gestión de proyectos analíticos.
24. Indicadores de calidad y uso de dashboards.
25. Diseño de una estrategia de evolución tecnológica.

## Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Trabaja con escenarios empresariales. Analiza decisiones de arquitectura, costos, riesgos, escalabilidad y mantenimiento. Diferencia el conocimiento conceptual de las capacidades que requieren experiencia en entornos reales.

## Entregables
- Arquitectura empresarial de Tableau.
- Estándares de desarrollo.
- Estrategia de gobierno de datos.
- Plan de seguridad.
- Estrategia de CI/CD.
- Plan de automatización.
- Documento de arquitectura objetivo.
- Guía de liderazgo técnico.
- Caso de negocio para implementación empresarial.

No incluyas exámenes finales ni evaluaciones integrales de cierre.
```

---

# 6. Proyecto integrador – Phase 2

## Enterprise Sales & Financial Analytics con Tableau

El proyecto consiste en construir una solución de Business Intelligence que permita analizar ventas, rentabilidad, clientes, productos y comportamiento comercial.

## Prompt del proyecto integrador

```text
# CAPSTONE – Enterprise Sales & Financial Analytics con Tableau

## Objetivo del proyecto
Construir una solución de Business Intelligence utilizando Tableau para analizar el desempeño comercial y financiero de una empresa ficticia.

El proyecto debe integrar conexión de datos, preparación, modelado, cálculos, visualizaciones, dashboards, documentación y publicación.

## Rol
Actúa como arquitecto senior de Business Intelligence, especialista en Tableau y mentor técnico de proyectos empresariales.

Debes guiarme paso a paso desde la definición del problema hasta la entrega de una solución funcional y documentada.

## 1. Contexto empresarial
Una empresa comercial necesita una solución para analizar:
- Ventas.
- Costos.
- Rentabilidad.
- Clientes.
- Productos.
- Regiones.
- Vendedores.
- Evolución temporal.
- Cumplimiento de objetivos.

Los usuarios principales serán directivos, gerentes comerciales y analistas financieros.

## 2. Requerimientos funcionales

### Dashboard ejecutivo
- Ventas totales.
- Costos totales.
- Utilidad.
- Margen porcentual.
- Variación mensual.
- Cumplimiento de objetivos.
- Tendencia de ventas.

### Dashboard comercial
- Ventas por producto.
- Ventas por categoría.
- Ventas por región.
- Rendimiento de vendedores.
- Evolución de clientes.
- Comparación entre períodos.

### Dashboard financiero
- Ingresos.
- Costos.
- Utilidad bruta.
- Margen.
- Rentabilidad por producto.
- Rentabilidad por región.
- Comparaciones mensuales y anuales.

### Dashboard de clientes
- Segmentación.
- Clientes nuevos y recurrentes.
- Frecuencia de compra.
- Ticket promedio.
- Concentración de ventas.
- Clientes de mayor valor.

## 3. Modelo de datos
Diseña un modelo dimensional con:
- FactSales.
- DimDate.
- DimCustomer.
- DimProduct.
- DimRegion.
- DimSalesperson.
- FactTargets.

Define:
- Granularidad.
- Claves.
- Relaciones.
- Reglas de integridad.
- Diccionario de datos.

## 4. Arquitectura propuesta
Dataset CSV / Excel
→ Preparación de datos
→ SQLite o PostgreSQL
→ Tableau
→ Dashboards
→ Tableau Public para publicación de datos no confidenciales.

Utiliza Python cuando sea necesario para generar, limpiar o automatizar datos.

## 5. Herramientas
Prioriza herramientas gratuitas y open source.
- Tableau Public para visualización y publicación pública.
- Python para generación y preparación de datos.
- SQLite o PostgreSQL para almacenamiento.
- GitHub para documentación.
- Markdown para documentación técnica.

Identifica las funcionalidades que requieren licencias comerciales y no las presentes como gratuitas.

## 6. Desarrollo paso a paso

### Etapa 1 – Definición
- Identificar necesidades del negocio.
- Definir indicadores.
- Diseñar requerimientos.
- Crear historias de usuario.

### Etapa 2 – Datos
- Crear datasets.
- Definir el modelo dimensional.
- Validar relaciones.
- Preparar datos.

### Etapa 3 – Tableau
- Conectar fuentes.
- Crear relaciones.
- Configurar dimensiones y medidas.
- Crear cálculos.
- Crear parámetros.
- Construir visualizaciones.

### Etapa 4 – Dashboards
- Construir dashboard ejecutivo.
- Construir dashboard comercial.
- Construir dashboard financiero.
- Construir dashboard de clientes.
- Implementar acciones y filtros.

### Etapa 5 – Optimización
- Revisar rendimiento.
- Identificar cálculos innecesarios.
- Mejorar la navegación.
- Validar consistencia de indicadores.
- Mejorar diseño y usabilidad.

### Etapa 6 – Documentación
- Documentar arquitectura.
- Crear diccionario de datos.
- Documentar cálculos.
- Documentar indicadores.
- Crear guía de usuario.
- Preparar presentación del proyecto.

## 7. Metodología de enseñanza
- Utiliza aprendizaje basado en proyectos (Project-Based Learning).
- Explica los conceptos con lenguaje sencillo y ejemplos reales.
- Divide el aprendizaje en módulos progresivos.
- Presenta teoría, demostraciones y ejercicios prácticos.
- Incluye retos de dificultad progresiva.
- Utiliza herramientas gratuitas y open source cuando sea posible.
- Proporciona instrucciones paso a paso.
- Incluye ejemplos de situaciones reales.
- Recomienda documentación oficial para profundizar.
- Identifica mis conocimientos previos.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## 8. Seguimiento del proyecto
Mantén un registro con:
- Actividades completadas.
- Actividades pendientes.
- Problemas encontrados.
- Decisiones técnicas.
- Mejoras recomendadas.
- Evidencias generadas.

Realiza validaciones prácticas durante cada etapa. No incluyas exámenes finales ni evaluaciones integrales de cierre.

## 9. Entregables
1. Base de datos.
2. Scripts SQL.
3. Dataset de práctica.
4. Workbook de Tableau.
5. Dashboard ejecutivo.
6. Dashboard comercial.
7. Dashboard financiero.
8. Dashboard de clientes.
9. Diccionario de datos.
10. Diccionario de cálculos.
11. Diagrama de arquitectura.
12. Documentación técnica.
13. Manual de usuario.
14. Presentación ejecutiva.
15. Repositorio GitHub con el proyecto.

## 10. Portafolio profesional
Organiza el repositorio de esta manera:

tableau-enterprise-analytics/
- README.md
- data/
- sql/
- python/
- tableau/
- documentation/
- architecture/
- screenshots/
- presentation/

Incluye capturas de los dashboards, descripción del problema, arquitectura, indicadores y tecnologías utilizadas.

El resultado debe poder presentarse como un proyecto profesional de Business Intelligence en mi portafolio y utilizarse como evidencia de mis conocimientos en Tableau.
```

---

# 7. Ruta de ejecución

| Orden | Módulo | Dependencia |
|---:|---|---|
| 1 | P0.1 Visualización | Ninguna |
| 2 | P0.2 Modelado | Ninguna |
| 3 | P0.3 SQL | Ninguna |
| 4 | P0.4 Estadística | Ninguna |
| 5 | A1 Fundamentos | Fase 0 |
| 6 | A2 Datos | A1 |
| 7 | B1 Cálculos | A2 |
| 8 | B2 Dashboards | B1 |
| 9 | C1 Arquitectura | B2 |
| 10 | C2 Dominio experto | C1 |
| 11 | Capstone | Conocimientos de la ruta |

**Recomendación:** no necesitas profundizar nuevamente en los cuatro prerrequisitos si tus conocimientos actuales son suficientes. Utiliza los prompts para detectar vacíos y avanzar directamente.

## Recursos oficiales

- [Tableau Learn](https://www.tableau.com/learn) – recursos de aprendizaje.
- [Salesforce Trailhead](https://trailhead.salesforce.com/) – formación y contenidos.
- [Tableau Public](https://public.tableau.com/) – ejemplos y publicación.
- [Tableau Help](https://help.tableau.com/) – documentación oficial.
- [Tableau Pricing](https://www.tableau.com/pricing) – productos y licencias.

---

# 8. Control general del progreso

Marca cada módulo cuando lo hayas completado. El seguimiento representa avance de aprendizaje, no una certificación ni una evaluación final.

- [ ] P0.1 – Visualización de datos
- [ ] P0.2 – Modelado de datos
- [ ] P0.3 – SQL
- [ ] P0.4 – Estadística
- [ ] A1 – Fundamentos de Tableau
- [ ] A2 – Conexión y preparación
- [ ] B1 – Cálculos y análisis
- [ ] B2 – Dashboards profesionales
- [ ] C1 – Arquitectura y optimización
- [ ] C2 – Dominio experto
- [ ] Capstone – Proyecto integrador

## Registro de avance

| Fecha | Módulo | Temas completados | Dificultades | Próximos pasos |
|---|---|---|---|---|
| | | | | |

## Resultado esperado

Desarrollar habilidades de Tableau que complementen tu experiencia en Power BI y te permitan construir un portafolio de proyectos de analítica visual, con capacidad para trabajar como desarrollador BI, consultor o arquitecto de soluciones analíticas.
