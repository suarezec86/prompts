# Ruta de aprendizaje: Microsoft PL-300 – Power BI Data Analyst (2026)

**Versión de referencia:** 10 de diciembre de 2026  
**Idioma de aprendizaje:** español, conservando los nombres técnicos en inglés cuando sean los usados por Microsoft.  
**Propósito:** desarrollar habilidades reales de analista de datos con Power BI y preparar el contenido técnico de la certificación **Microsoft Certified: Power BI Data Analyst Associate**.

> **Importante sobre la vigencia:** Microsoft actualizó la guía oficial de PL-300 con habilidades medidas desde el **20 de abril de 2026**. Esta ruta toma esa versión como referencia. Antes de reservar el examen, revisa de nuevo la guía oficial porque Microsoft puede cambiar el contenido.  
> Guía oficial: https://learn.microsoft.com/credentials/certifications/resources/study-guides/pl-300

---

# 1. Descripción general del programa

PL-300 valida que una persona pueda convertir datos en información útil mediante Power BI. El trabajo cubre cuatro áreas: preparar datos, modelarlos, visualizarlos y analizarlos, y administrar y proteger los recursos de Power BI.

La ruta utiliza los niveles A1–C2 como una **escala interna de avance técnico inspirada en CEFR**. No son niveles oficiales de Microsoft ni certificaciones independientes.

## 1.1 Distribución oficial del examen

| Área de conocimiento | Peso publicado por Microsoft |
|---|---:|
| Preparar los datos | 25–30 % |
| Modelar los datos | 25–30 % |
| Visualizar y analizar los datos | 25–30 % |
| Administrar y proteger Power BI | 15–20 % |

Los porcentajes son rangos y pueden variar dentro de los límites indicados por Microsoft. La guía oficial contiene las tareas detalladas que pueden aparecer en el examen.

## 1.2 Estructura de la ruta

| Etapa | Nivel | Enfoque | Resultado esperado |
|---|---|---|---|
| Phase 0 | Prerrequisitos | Diagnóstico, datos, relaciones y conceptos de BI | Identificar brechas sin repetir conocimientos dominados |
| Phase 1 | A1–A2 | Entorno Power BI, conexión, limpieza y transformación | Preparar datos confiables |
| Phase 1 | B1 | Modelo semántico, relaciones y esquema estrella | Crear modelos correctos y eficientes |
| Phase 1 | B2 | DAX, medidas y contexto de evaluación | Resolver preguntas de negocio con cálculos |
| Phase 1 | C1 | Visualización, análisis, interacción y narrativa | Crear informes claros y útiles |
| Phase 1 | C2 | Servicio, seguridad, distribución y mantenimiento | Publicar y administrar soluciones de Power BI |
| Phase 2 | Capstone | Proyecto integral de analítica | Crear una solución demostrable en un portafolio |

## 1.3 Suposiciones sobre el punto de partida

Esta ruta parte de un perfil con experiencia avanzada en Excel, conocimientos intermedios de Power BI, familiaridad con DAX, SQL y Python. Por eso:

- No dedica semanas a enseñar Excel desde cero.
- Incluye una revisión breve de conceptos de BI, relaciones y estadística para detectar vacíos.
- Profundiza en Power Query, modelado, DAX, visualización y administración, que son áreas centrales del PL-300.
- Si un tema ya está dominado, ChatGPT debe comprobarlo con una tarea corta y avanzar sin repetir teoría.
- Se priorizan herramientas gratuitas. Power BI Desktop es gratuito para crear informes localmente; algunas funciones de publicación, colaboración y distribución en el servicio pueden requerir licencias o capacidad de pago. La ruta debe explicar esta diferencia y no asumir que todo Power BI Service es gratuito.

---

# 2. Objetivos de aprendizaje

Al terminar la ruta, deberías poder:

1. Conectar Power BI a archivos, bases de datos y fuentes compatibles.
2. Revisar calidad, estructura y perfil de los datos.
3. Limpiar y transformar información con Power Query y lenguaje M.
4. Combinar consultas mediante merge y append, y controlar parámetros y carga.
5. Diseñar modelos dimensionales y esquemas estrella.
6. Configurar relaciones, cardinalidad, dirección de filtro y tablas de fechas.
7. Crear medidas DAX explícitas y comprender contexto de filtro y contexto de fila.
8. Aplicar `CALCULATE`, funciones de inteligencia de tiempo y funciones estadísticas.
9. Diseñar informes con visuales adecuados, filtros, segmentadores, tooltips, bookmarks y navegación.
10. Analizar tendencias, variaciones, contribuciones y patrones.
11. Mejorar accesibilidad, usabilidad y narrativa de los informes.
12. Publicar y organizar contenido en workspaces cuando se disponga de acceso.
13. Comprender roles, permisos, Row-Level Security (RLS), actualización y distribución.
14. Diagnosticar problemas comunes de rendimiento y confiabilidad.
15. Explicar decisiones técnicas y hallazgos a personas de negocio.
16. Prepararse con práctica técnica alineada a las habilidades oficiales del PL-300, sin confundir esa preparación con una garantía de aprobación.

---

# 3. Herramientas y tecnologías

| Herramienta | Uso | Costo / nota |
|---|---|---|
| Power BI Desktop | Preparación, modelado, DAX e informes | Descarga gratuita para Windows |
| Power Query | Limpieza y transformación | Incluido en Power BI Desktop |
| DAX | Medidas y cálculos del modelo | Incluido en Power BI |
| Power BI Service | Workspaces, publicación, actualización y seguridad | Algunas funciones requieren licencia o capacidad |
| Excel / CSV | Fuentes de datos y validación | CSV y herramientas disponibles sin licencia |
| SQLite | Base de datos local para prácticas | Gratuito y open source |
| SQL | Consulta y validación de datos | Usar SQLite o PostgreSQL local |
| DAX Studio | Diagnóstico y análisis de consultas DAX | Gratuito |
| Tabular Editor 2 | Inspección y edición de modelos tabulares | Versión 2 gratuita; revisar compatibilidad |
| Git | Control de versiones de archivos y documentación | Gratuito |
| diagrams.net | Diagramas de modelo y arquitectura | Gratuito |
| Microsoft Learn | Documentación y aprendizaje oficial | Gratuito |

## 3.1 Datos de práctica recomendados

Usa datos públicos o sintéticos. Algunas opciones:

- **Microsoft Learn sample datasets:** ejemplos para aprender Power BI.
- **AdventureWorks:** ventas, productos, clientes y operaciones.
- **Contoso:** escenarios de ventas y análisis comercial.
- **Datos sintéticos:** crea tablas de ventas, clientes, productos, fechas y regiones con datos ficticios.

No uses datos personales, confidenciales o de clientes reales en ejercicios públicos.

## 3.2 Instalación y preparación

1. Instala Power BI Desktop desde Microsoft Store o el sitio oficial.
2. Crea una carpeta de trabajo con subcarpetas `data`, `pbix`, `exports`, `docs` y `evidence`.
3. Descarga un conjunto de datos de práctica.
4. Guarda una copia original de los datos sin modificar.
5. Registra la versión de Power BI Desktop usada en cada proyecto.
6. Si no tienes acceso a Power BI Service, realiza localmente todo lo posible y documenta qué actividades requieren una cuenta o licencia.

Descarga oficial: https://www.microsoft.com/power-platform/products/power-bi/desktop

---

# 4. Prerrequisitos – Phase 0

No necesitas completar todos los prerrequisitos desde cero. Primero solicita a ChatGPT un diagnóstico práctico. Los módulos siguientes deben activarse solo cuando se identifique una brecha.

## 4.1 Módulos de prerrequisitos

| Código | Módulo | Contenido | Cuándo realizarlo |
|---|---|---|---|
| P0.1 | Diagnóstico de conocimientos | BI, Power BI, Excel, SQL, DAX, estadística y modelo de datos | Siempre |
| P0.2 | Fundamentos de análisis de datos | Tipos de datos, granularidad, métricas, dimensiones, calidad y preguntas de negocio | Si hay vacíos conceptuales |
| P0.3 | Fundamentos de bases de datos | Tablas, claves, relaciones, joins, SQL básico y granularidad | Si el modelado o las relaciones no están claros |
| P0.4 | Estadística práctica para analistas | Promedio, mediana, percentiles, variación, distribución y correlación | Si se necesitan reforzar conceptos de análisis |

## 4.2 Prompt P0.1 – Diagnóstico y plan de nivelación

Copia el siguiente prompt en una conversación nueva:

```text
# P0.1 – Diagnóstico de conocimientos previos para PL-300

## Objetivo
Identificar mi nivel real de preparación para estudiar Microsoft PL-300 – Power BI Data Analyst. Necesito detectar fortalezas y vacíos en análisis de datos, Power BI, Power Query, modelado, DAX, visualización y administración.

## Rol
Actúa como instructor senior de Power BI, analista de datos y diseñador instruccional. Conoces el examen PL-300 y la guía oficial de habilidades medidas desde el 20 de abril de 2026.

## Mi contexto inicial
Tengo experiencia avanzada en Excel, conocimientos intermedios de Power BI, familiaridad con DAX, SQL y Python. No asumas que domino todos los temas por haber usado las herramientas.

## Temario del diagnóstico
1. Conceptos de BI, métricas, dimensiones y granularidad.
2. Conexión a fuentes y tipos de datos.
3. Power Query: limpieza, transformación, merge, append y lenguaje M.
4. Modelo dimensional: esquema estrella, claves y relaciones.
5. DAX: medidas, CALCULATE, contexto de filtro, contexto de fila e inteligencia de tiempo.
6. Visualización, filtros, interacción y narrativa.
7. Power BI Service: workspaces, publicación, actualización y permisos.
8. Seguridad: roles y Row-Level Security.
9. Rendimiento, mantenimiento y solución de problemas.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Haz el diagnóstico por bloques cortos. Para cada bloque:
- Formula preguntas prácticas o presenta una pequeña tarea.
- Espera mi respuesta antes de continuar.
- Explica qué hice bien y qué debo corregir.
- Clasifica cada tema como Dominado, En desarrollo o Requiere nivelación.
- No conviertas el diagnóstico en un examen final ni en una evaluación integral de cierre.

## Entregables
1. Matriz de conocimientos por tema.
2. Lista de fortalezas y brechas.
3. Prerrequisitos que debo estudiar y cuáles puedo omitir.
4. Orden recomendado de módulos.
5. Registro inicial de progreso.
6. Plan de estudio ajustado a mis brechas.

Comienza explicando brevemente cómo haremos el diagnóstico y plantea la primera actividad. No presentes todas las preguntas de una sola vez.
```

## 4.3 Prompt P0.2 – Fundamentos de análisis de datos

```text
# P0.2 – Fundamentos de análisis de datos para Power BI

## Objetivo
Reforzar los conceptos de análisis de datos que necesito para diseñar soluciones confiables con Power BI y responder preguntas de negocio.

## Rol
Actúa como instructor de analítica de datos y consultor BI con experiencia en proyectos empresariales.

## Temario
1. Diferencia entre dato, información, indicador y KPI.
2. Métricas, dimensiones, atributos y jerarquías.
3. Granularidad: qué representa cada fila y por qué importa.
4. Datos estructurados, semiestructurados y no estructurados.
5. Calidad: valores nulos, duplicados, inconsistencias y datos fuera de rango.
6. Tipos de métricas: aditivas, semi-aditivas y no aditivas.
7. Definición de preguntas de negocio y criterios de éxito.
8. Diferencia entre correlación y causalidad.
9. Trazabilidad desde la fuente hasta el indicador.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Antes de cada módulo, identifica qué conozco. Usa ejercicios breves con tablas de ventas, clientes o productos. Revisa mis respuestas, señala errores y registra el avance como Dominado, En desarrollo o Pendiente. No uses exámenes finales ni evaluaciones integrales de cierre.

## Entregables
- Glosario práctico de analítica.
- Ejercicios de granularidad y definición de KPI.
- Ficha de requerimientos de negocio.
- Diccionario de métricas y dimensiones.
- Mini caso de análisis con conclusiones.

Comienza con un diagnóstico corto y adapta el ritmo a mis respuestas.
```

## 4.4 Prompt P0.3 – Bases de datos y modelo relacional

```text
# P0.3 – Bases de datos y modelo relacional para Power BI

## Objetivo
Asegurar que comprendo tablas, claves, relaciones y consultas necesarias para conectar y modelar datos en Power BI.

## Rol
Actúa como instructor de bases de datos y modelado dimensional, con experiencia en SQL y soluciones de Business Intelligence.

## Temario
1. Tablas, filas, columnas y tipos de datos.
2. Claves primarias y foráneas.
3. Relaciones uno a uno, uno a muchos y muchos a muchos.
4. Integridad referencial y valores huérfanos.
5. Joins: INNER, LEFT, RIGHT y FULL, según el motor.
6. Diferencia entre JOIN, UNION y UNION ALL.
7. Granularidad y duplicación de registros.
8. Normalización y desnormalización: cuándo se usan.
9. Introducción a modelo dimensional y esquema estrella.
10. SQL práctico con SQLite: SELECT, WHERE, GROUP BY, HAVING y JOIN.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Usa una base SQLite de ventas. Pídeme construir consultas y explicar el resultado. Revisa si los joins duplican filas y si las claves son correctas. Registra los temas completados y pendientes. No incluyas examen final ni evaluación integral de cierre.

## Entregables
- Base SQLite de práctica.
- Diagrama entidad-relación.
- Consultas SQL comentadas.
- Ejercicios de detección de duplicados y registros huérfanos.
- Modelo estrella inicial.

Comienza identificando mi nivel de SQL y relaciones. No enseñes desde cero lo que ya demuestre dominar.
```

## 4.5 Prompt P0.4 – Estadística práctica para analistas

```text
# P0.4 – Estadística práctica para analistas de Power BI

## Objetivo
Aplicar estadística descriptiva básica para interpretar datos, construir indicadores y evitar conclusiones incorrectas en informes.

## Rol
Actúa como instructor de estadística aplicada a negocios y analítica con Power BI.

## Temario
1. Población, muestra y observación.
2. Media, mediana, moda y percentiles.
3. Mínimo, máximo, rango y desviación estándar.
4. Distribuciones y valores atípicos.
5. Variación absoluta y porcentual.
6. Comparaciones entre periodos y grupos.
7. Correlación frente a causalidad.
8. Sesgos comunes y muestras no representativas.
9. Cómo comunicar incertidumbre y límites de los datos.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Trabaja con datos comerciales pequeños. Pídeme interpretar resultados y justificar qué medida estadística usaría. Corrige interpretaciones equivocadas y registra el progreso. No hagas un examen final ni una evaluación integral de cierre.

## Entregables
- Hoja de referencia de estadística descriptiva.
- Ejercicios resueltos y comentados.
- Informe breve con interpretación de métricas.
- Lista de errores de interpretación que debo evitar.

Comienza con un diagnóstico breve y enseña únicamente las brechas encontradas.
```

---

# 5. Prompts independientes de cada nivel – Phase 1

Cada prompt de esta sección funciona por separado. Puedes copiarlo en una conversación nueva sin depender de este documento ni de otro chat.

## 5.1 A1–A2 – Entorno Power BI y preparación de datos

**Meta:** manejar el flujo básico de Power BI y dominar la preparación de datos con Power Query. Este bloque cubre principalmente el dominio oficial *Prepare the data*.

```text
# A1–A2 – Power BI y preparación de datos con Power Query

## Objetivo
Aprender a conectar fuentes de datos, inspeccionar su calidad, limpiarlas, transformarlas y cargarlas correctamente en Power BI. Al finalizar podré preparar un conjunto de datos de negocio listo para modelar.

## Rol
Actúa como instructor senior de Power BI y especialista en Power Query. Enseña con enfoque práctico y conoce las habilidades oficiales del examen PL-300 vigentes desde el 20 de abril de 2026.

## Temario
### Módulo 1. Entorno de Power BI
- Power BI Desktop y sus vistas principales.
- Diferencias entre Power BI Desktop y Power BI Service.
- Flujo: obtener datos, transformar, modelar, visualizar y publicar.
- Archivos PBIX y fuentes de datos.

### Módulo 2. Conexión a datos
- Excel, CSV, texto, carpetas y bases de datos.
- Conexión a fuentes y configuración de credenciales.
- Niveles de privacidad y configuración de origen.
- Import, DirectQuery y Dual: propósito, diferencias y criterios de selección.
- Parámetros de Power Query y rutas de origen.
- Conexión a modelos semánticos compartidos cuando esté disponible.

### Módulo 3. Perfil y calidad
- Column quality, column distribution y column profile.
- Tipos de datos y detección de errores.
- Valores nulos, vacíos, duplicados y datos inconsistentes.
- Errores de importación y tratamiento de excepciones.
- Validación de conteos y totales.

### Módulo 4. Transformación
- Renombrar, quitar, dividir y combinar columnas.
- Reemplazar valores y manejar nulos.
- Pivot y unpivot.
- Agrupar y agregar.
- Merge queries y append queries.
- Reference frente a Duplicate.
- Columnas condicionales y personalizadas.
- Parámetros y funciones sencillas en lenguaje M.
- Configurar qué consultas se cargan al modelo.

### Módulo 5. Preparación para el modelo
- Identificar claves.
- Revisar granularidad.
- Detectar relaciones potenciales.
- Preparar nombres claros y consistentes.
- Validar resultados contra la fuente.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
1. Empieza con una actividad corta para identificar mi experiencia con Power Query.
2. Divide el contenido en sesiones pequeñas.
3. Después de cada demostración, dame un ejercicio para resolver.
4. Revisa mis pasos y el resultado, no solo la respuesta final.
5. Registra cada tema como Dominado, En desarrollo o Pendiente.
6. Si cometo un error, explica la causa y propón otro ejemplo.
7. No uses exámenes finales ni evaluaciones integrales de cierre.

## Entregables
- Archivo PBIX con consultas organizadas.
- Consultas Power Query documentadas.
- Ejercicios de merge, append, pivot y unpivot.
- Parámetros para cambiar la fuente de datos.
- Lista de controles de calidad.
- Diccionario de datos antes y después de la transformación.
- Notas de los problemas encontrados y cómo se resolvieron.

## Reglas de trabajo
Usa datos de ventas, clientes, productos y fechas. Prioriza Power BI Desktop y fuentes gratuitas. No supongas que tengo licencia de Power BI Service. Explica cuándo una función depende de una licencia o de una configuración del entorno.

Comienza con un diagnóstico práctico y luego plantea el primer laboratorio. No avances hasta que comprenda los pasos esenciales.
```

## 5.2 B1 – Modelado de datos y modelo semántico

**Meta:** diseñar un modelo confiable, con relaciones correctas y estructura dimensional. Corresponde al dominio oficial *Model the data*.

```text
# B1 – Modelado de datos y modelos semánticos en Power BI

## Objetivo
Diseñar e implementar modelos semánticos de Power BI que representen correctamente procesos de negocio, permitan análisis consistentes y eviten errores de relaciones o duplicación.

## Rol
Actúa como arquitecto BI e instructor experto en modelado dimensional, Power BI y modelos tabulares.

## Temario
### Módulo 1. Diseño dimensional
- Modelo transaccional frente a modelo analítico.
- Hechos y dimensiones.
- Granularidad de tablas de hechos.
- Esquema estrella y sus beneficios.
- Dimensiones conformadas y dimensiones degeneradas.
- Claves naturales y sustitutas.
- Tablas de hechos de transacciones, snapshots y acumulativas.

### Módulo 2. Relaciones
- Relaciones uno a muchos, uno a uno y muchos a muchos.
- Cardinalidad.
- Dirección de filtro simple y bidireccional.
- Relaciones activas e inactivas.
- Role-playing dimensions.
- Ambigüedad y rutas de filtro.
- Manejo de claves duplicadas y registros huérfanos.

### Módulo 3. Tablas y propiedades
- Tabla calendario y marcado como tabla de fechas.
- Jerarquías.
- Ordenar por columna.
- Formatos, categorías de datos y descripciones.
- Ocultar columnas técnicas.
- Organización de medidas y carpetas de visualización.
- Formato y convenciones de nombres.

### Módulo 4. Diseño del modelo
- Separación de hechos y dimensiones.
- Relaciones entre varias tablas.
- Tablas puente cuando sean necesarias.
- Modelos con varias tablas de hechos.
- Granularidad consistente.
- Uso responsable de relaciones bidireccionales.
- Diseño para rendimiento y facilidad de uso.

### Módulo 5. Validación
- Reconciliar totales con la fuente.
- Comprobar cardinalidad y filtros.
- Detectar doble conteo.
- Revisar medidas de control.
- Documentar decisiones del modelo.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Utiliza un caso de ventas con clientes, productos, territorios, fechas y transacciones. Pídeme definir granularidad y dibujar el modelo antes de construirlo. Revisa relaciones y resultados conmigo. Registra avances por tema. No incluyas examen final ni evaluación integral de cierre.

## Entregables
- Diagrama del modelo dimensional.
- Archivo PBIX con esquema estrella.
- Tabla calendario.
- Relaciones documentadas.
- Diccionario de datos.
- Consultas o medidas de control para detectar inconsistencias.
- Justificación de cardinalidad y dirección de filtro.

## Reglas de trabajo
No aceptes un modelo solo porque los visuales muestran números. Exige que pueda explicar la granularidad, las relaciones y el origen de cada cifra. Usa ejemplos concretos y explica los errores típicos.

Comienza identificando mi nivel en modelado dimensional y propón el primer ejercicio.
```

## 5.3 B2 – DAX y cálculos del modelo

**Meta:** construir medidas robustas y entender cómo se evalúan. Este nivel profundiza en el dominio *Model the data*, especialmente cálculos DAX.

```text
# B2 – DAX aplicado y contexto de evaluación en Power BI

## Objetivo
Dominar la creación de medidas DAX para responder preguntas de negocio, comprender el contexto de evaluación y construir cálculos confiables que funcionen con filtros, segmentadores y diferentes niveles de detalle.

## Rol
Actúa como instructor senior de DAX y especialista en modelos tabulares de Power BI. Explica el razonamiento detrás de cada fórmula y no te limites a entregar código.

## Temario
### Módulo 1. Fundamentos de DAX
- Diferencia entre columna calculada, medida y tabla calculada.
- Medidas implícitas y explícitas.
- Sintaxis, variables y formato.
- Funciones de agregación y conteo.
- Funciones estadísticas básicas.
- BLANK y tratamiento de valores vacíos.

### Módulo 2. Contexto
- Contexto de fila.
- Contexto de filtro.
- Transición de contexto.
- Cómo interactúan filtros, relaciones y medidas.
- Uso de CALCULATE.
- Modificadores: REMOVEFILTERS, ALL, ALLEXCEPT, KEEPFILTERS y ALLSELECTED.
- Iteradores: SUMX, AVERAGEX y otros X functions.

### Módulo 3. Medidas de negocio
- Ventas, costos, utilidad y margen.
- Ticket promedio y unidades.
- Clientes activos y clientes nuevos.
- Participación porcentual.
- Ranking y contribución.
- Variación absoluta y porcentual.
- Medidas dinámicas y formatos.

### Módulo 4. Inteligencia de tiempo
- Tabla calendario bien configurada.
- TOTALYTD y funciones relacionadas.
- DATEADD y SAMEPERIODLASTYEAR.
- Comparación mes contra mes y año contra año.
- Periodos acumulados.
- Fechas incompletas y periodos sin datos.
- Límites y requisitos de las funciones de inteligencia de tiempo.

### Módulo 5. DAX intermedio y avanzado
- SWITCH y lógica condicional.
- SELECTEDVALUE.
- ISINSCOPE y HASONEVALUE.
- TREATAS y relaciones virtuales cuando sean pertinentes.
- USERELATIONSHIP.
- Medidas semi-aditivas.
- Manejo de múltiples escenarios.
- Variables para legibilidad y rendimiento.

### Módulo 6. Depuración y rendimiento
- Leer una medida paso a paso.
- Descomponer cálculos complejos.
- Evitar iteraciones innecesarias.
- Revisar cardinalidad y diseño del modelo.
- Introducción a DAX Studio para analizar consultas.
- Buenas prácticas de formato y documentación.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
En cada tema:
1. Presenta una pregunta de negocio.
2. Pídeme proponer la medida.
3. Revisa la fórmula y el contexto esperado.
4. Prueba el resultado con distintos filtros y granularidades.
5. Compara el resultado con un cálculo de control cuando sea posible.
6. Registra qué funciones y conceptos domino.
7. No uses exámenes finales ni evaluaciones integrales de cierre.

## Entregables
- Catálogo de medidas DAX organizadas por tema.
- Glosario de funciones y contexto.
- Archivo PBIX con medidas documentadas.
- Ejercicios de CALCULATE, iteradores e inteligencia de tiempo.
- Casos de depuración de medidas.
- Notas de rendimiento y buenas prácticas.

## Reglas de trabajo
No me des fórmulas sin explicar qué contexto resuelven. Si una medida falla, ayúdame a inspeccionar el modelo y los filtros antes de cambiar la fórmula. Usa nombres claros y ejemplos comerciales.

Comienza con una actividad para identificar qué conceptos DAX ya domino.
```

## 5.4 C1 – Visualización, análisis y narrativa

**Meta:** crear informes que faciliten decisiones. Cubre el dominio oficial *Visualize and analyze the data*.

```text
# C1 – Visualización, análisis y narrativa de datos en Power BI

## Objetivo
Diseñar informes profesionales, claros y útiles para tomar decisiones. Aprender a elegir visuales, crear interacciones y comunicar hallazgos sin confundir al usuario.

## Rol
Actúa como especialista en visualización de datos, UX para analítica y consultor Power BI con experiencia en informes ejecutivos y operativos.

## Temario
### Módulo 1. Principios de visualización
- Elegir el visual según la pregunta.
- Comparación, composición, distribución, relación y evolución.
- Barras, líneas, tablas, matrices, dispersión y mapas.
- Errores de escala, ejes y exceso de elementos.
- Color, contraste, jerarquía visual y consistencia.
- Accesibilidad y lectura.

### Módulo 2. Diseño de informes
- Estructura de páginas y jerarquía de información.
- Diseño para usuarios ejecutivos y operativos.
- KPIs y tarjetas.
- Matrices y formato condicional.
- Tooltips y páginas tooltip.
- Drill-down y drill-through.
- Segmentadores y filtros.
- Interacciones entre visuales.

### Módulo 3. Usabilidad y narrativa
- Bookmarks y botones.
- Navegación entre páginas.
- Títulos dinámicos.
- Mensajes y anotaciones.
- Diseño para móvil cuando corresponda.
- Accesibilidad: texto alternativo, contraste y navegación.
- Storytelling: contexto, hallazgo, impacto y acción.

### Módulo 4. Análisis de datos
- Análisis de tendencias y variaciones.
- Descomposición de indicadores.
- Influenciadores clave cuando aplique.
- Detección de anomalías y valores atípicos.
- Análisis de contribución y ranking.
- Drill-down para investigar causas.
- Diferenciar descripción, diagnóstico y recomendación.

### Módulo 5. Revisión profesional
- Validar cifras y filtros.
- Revisar consistencia entre páginas.
- Reducir ruido visual.
- Probar con usuarios.
- Documentar decisiones de diseño.
- Iterar con retroalimentación.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Usa un caso comercial y una audiencia definida. Pídeme explicar qué decisión debe tomar el usuario antes de diseñar cada página. Revisa visuales, legibilidad, interacción y exactitud. Propón mejoras concretas y registra los temas completados. No hagas examen final ni evaluación integral de cierre.

## Entregables
- Informe ejecutivo en PBIX.
- Versión operativa o de detalle.
- Wireframe de páginas.
- Guía de colores, tipografía y visuales.
- Lista de pruebas de interacción.
- Revisión de accesibilidad y usabilidad.
- Resumen de hallazgos y recomendaciones.

## Reglas de trabajo
No priorices la decoración sobre la claridad. Cada visual debe responder una pregunta. Evita gráficos que no aporten información y explica las limitaciones de cada visual. Comienza con un diagnóstico de mis conocimientos de visualización.
```

## 5.5 C2 – Administración, seguridad y mantenimiento

**Meta:** comprender el ciclo de vida de los activos Power BI y administrar soluciones de forma responsable. Cubre el dominio oficial *Manage and secure Power BI*.

```text
# C2 – Administración, seguridad y mantenimiento de Power BI

## Objetivo
Aprender a organizar, publicar, proteger y mantener contenido de Power BI, comprendiendo qué funciones dependen de licencias, roles o capacidades específicas.

## Rol
Actúa como administrador de Power BI e instructor de gobierno de datos, seguridad y operación de plataformas BI.

## Temario
### Módulo 1. Power BI Service
- Diferencias entre Desktop y Service.
- Workspaces y sus usos.
- Roles de workspace.
- Publicar informes y modelos semánticos.
- Aplicaciones de Power BI.
- Organización de contenido y convenciones de nombres.

### Módulo 2. Seguridad
- Roles y permisos.
- Row-Level Security (RLS).
- RLS estática y dinámica.
- USERPRINCIPALNAME y patrones de seguridad.
- Probar roles en Desktop y Service.
- Seguridad a nivel de objeto (OLS): propósito y límites.
- Principio de mínimo privilegio.
- Diferencia entre permisos de workspace, aplicación y modelo.

### Módulo 3. Actualización y conexiones
- Credenciales y configuración de origen.
- Scheduled refresh.
- Gateway: propósito y escenarios.
- Actualización incremental: concepto y requisitos.
- Errores de actualización y diagnóstico.
- Dependencias entre fuentes y modelos.

### Módulo 4. Distribución y ciclo de vida
- Publicar y compartir.
- Aplicaciones y audiencias.
- Modelos semánticos compartidos.
- Linaje y dependencias.
- Promoción y certificación cuando estén disponibles.
- Deployment pipelines: concepto, requisitos y disponibilidad.
- Control de versiones y documentación.

### Módulo 5. Gobierno y rendimiento
- Convenciones de nombres y propiedad.
- Clasificación y protección de datos.
- Auditoría y monitoreo según permisos disponibles.
- Gestión de cambios.
- Rendimiento del modelo y del informe.
- Buenas prácticas de mantenimiento.
- Gestión de incidentes y documentación operativa.

### Módulo 6. Licencias y límites
- Power BI Free, Pro, Premium por usuario y capacidades disponibles.
- Qué puede hacerse localmente sin publicar.
- Qué requiere licencia para compartir o colaborar.
- Diferencias entre características y disponibilidad según tenant.
- Cómo validar la documentación vigente antes de implementar.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Trabaja con un escenario de una empresa que necesita compartir ventas por región. Pídeme diseñar permisos y RLS, y explicar quién puede ver cada dato. Si no tengo acceso a Service, usa simulaciones locales y explica qué no se puede validar sin tenant o licencia. Registra avances por tema. No incluyas examen final ni evaluación integral de cierre.

## Entregables
- Diagrama de workspaces y flujo de publicación.
- Matriz de roles y permisos.
- Diseño de RLS con usuarios de prueba ficticios.
- Procedimiento de actualización y solución de errores.
- Checklist de publicación.
- Guía básica de gobierno y mantenimiento.
- Registro de funciones que requieren licencia o permisos especiales.

## Reglas de trabajo
Nunca recomiendes compartir datos sensibles sin revisar permisos. No afirmes que una función está disponible en todos los planes. Verifica la documentación oficial vigente y diferencia los ejercicios locales de las pruebas realizadas en Power BI Service.

Comienza identificando mi acceso actual y conocimientos de administración. Después plantea el primer laboratorio.
```

---

# 6. Prompt del proyecto integrador – Phase 2

## Proyecto: solución de analítica comercial de extremo a extremo

El proyecto debe demostrar que puedes trabajar como analista Power BI: entender una necesidad de negocio, preparar datos, construir un modelo, desarrollar medidas, diseñar informes y documentar cómo se administraría la solución.

```text
# CAPSTONE – Solución integral de analítica comercial con Power BI

## Objetivo del proyecto
Diseñar y construir una solución de Business Intelligence para una empresa ficticia que vende productos en varias regiones y canales. La solución debe permitir analizar ventas, rentabilidad, clientes, productos y evolución en el tiempo.

El resultado debe demostrar habilidades relacionadas con Microsoft PL-300 y servir como evidencia de portafolio profesional.

## Rol
Actúa como arquitecto BI, líder técnico de Power BI, analista de negocio y mentor de proyectos. Guíame como si estuviéramos desarrollando una solución para un cliente real.

## Escenario de negocio
Una empresa comercial necesita entender:
- Cómo evolucionan sus ventas.
- Qué productos y categorías generan más ingresos y utilidad.
- Qué regiones y canales tienen mejor desempeño.
- Cuáles son sus clientes más importantes.
- Cómo cambian los resultados frente a periodos anteriores.
- Qué oportunidades requieren atención.

Usa datos sintéticos o públicos. No utilices datos confidenciales.

## Requerimientos funcionales
1. Importar datos de ventas, productos, clientes, regiones, canales y calendario.
2. Revisar calidad, tipos, duplicados, nulos y consistencia.
3. Transformar datos con Power Query.
4. Diseñar un modelo estrella.
5. Crear relaciones correctas y una tabla calendario.
6. Crear medidas DAX para ventas, costos, utilidad, margen, unidades, ticket promedio y variaciones temporales.
7. Diseñar un informe ejecutivo y uno de análisis detallado.
8. Incorporar filtros, segmentadores, tooltips, drill-through y navegación cuando aporten valor.
9. Documentar seguridad y RLS para separar información por región.
10. Definir cómo se publicaría, actualizaría y mantendría la solución.
11. Validar que las cifras coincidan con los datos fuente.
12. Preparar documentación y evidencias para un portafolio.

## Arquitectura propuesta
- Fuentes: archivos CSV o Excel con datos ficticios.
- Preparación: Power Query en Power BI Desktop.
- Modelo: esquema estrella con tablas de hechos y dimensiones.
- Cálculos: medidas DAX explícitas.
- Visualización: informe PBIX con páginas por audiencia.
- Seguridad: diseño documentado de RLS; prueba en Service si hay acceso.
- Documentación: Markdown, diagramas y capturas propias.
- Control de versiones: Git para archivos de documentación, datos sintéticos y scripts. Evita subir información sensible o archivos innecesarios.

## Herramientas
- Power BI Desktop.
- Power Query y DAX.
- CSV / Excel.
- SQLite o SQL para validaciones opcionales.
- DAX Studio para diagnóstico opcional.
- diagrams.net para arquitectura.
- Git y Markdown para documentación.
- Power BI Service solo si tengo acceso. Explica qué licencia o permisos requiere cada paso.

## Desarrollo paso a paso
### Etapa 1. Descubrimiento
- Define el problema de negocio.
- Identifica usuarios y decisiones.
- Escribe preguntas analíticas.
- Define KPI, métricas y dimensiones.
- Establece criterios de aceptación.

### Etapa 2. Datos
- Diseña o selecciona los datos.
- Define granularidad de cada tabla.
- Documenta campos y tipos.
- Revisa calidad y consistencia.
- Conserva los archivos originales.

### Etapa 3. Power Query
- Conecta las fuentes.
- Perfila datos.
- Corrige errores, nulos y duplicados según reglas justificadas.
- Combina y transforma tablas.
- Define parámetros si son útiles.
- Documenta pasos de transformación.

### Etapa 4. Modelado
- Diseña el esquema estrella.
- Define hechos, dimensiones y claves.
- Crea relaciones y tabla calendario.
- Revisa cardinalidad y filtros.
- Valida totales y granularidad.

### Etapa 5. DAX
- Crea medidas base.
- Construye indicadores derivados.
- Implementa comparaciones de tiempo.
- Prueba filtros y contextos.
- Documenta cada medida con propósito y fórmula.

### Etapa 6. Visualización
- Diseña un wireframe.
- Construye página ejecutiva.
- Construye páginas de análisis por producto, región y cliente.
- Incorpora navegación e interacción.
- Revisa accesibilidad, legibilidad y consistencia.

### Etapa 7. Seguridad y operación
- Diseña roles de acceso.
- Implementa o documenta RLS.
- Define actualización y dependencias.
- Describe publicación y distribución.
- Identifica las funciones que requieren licencia o permisos.

### Etapa 8. Validación y mejora
- Compara indicadores contra cálculos independientes.
- Prueba filtros, relaciones y navegación.
- Busca errores de doble conteo.
- Revisa rendimiento y facilidad de uso.
- Aplica mejoras con base en hallazgos.

### Etapa 9. Documentación y portafolio
- Explica el problema, solución y arquitectura.
- Describe las decisiones de modelado.
- Documenta medidas clave.
- Incluye capturas propias del informe.
- Prepara una presentación corta del caso.
- Redacta una descripción para GitHub o LinkedIn sin publicar datos sensibles.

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
- Identifica mis conocimientos previos antes de enseñar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Trabaja por entregas pequeñas. Antes de cada etapa, explica el objetivo y los pasos. Después de cada entrega:
- Revisa los archivos, fórmulas, modelo o capturas que te comparta.
- Señala errores y mejoras concretas.
- Explica por qué una decisión es correcta o incorrecta.
- Registra tareas completadas, pendientes y bloqueadas.
- No marques una tarea como completada si no hay evidencia.
- No avances si hay un problema fundamental que compromete la etapa siguiente.
- No uses examen final ni evaluación integral de cierre.

## Entregables
1. Dataset sintético o público y diccionario de datos.
2. Archivos de preparación y consultas Power Query.
3. Archivo PBIX funcional.
4. Diagrama del modelo estrella.
5. Catálogo de medidas DAX.
6. Informe ejecutivo y páginas de detalle.
7. Matriz de seguridad y diseño de RLS.
8. Checklist de validación.
9. Manual técnico y manual breve de usuario.
10. Diagrama de arquitectura.
11. README del proyecto.
12. Capturas y evidencias del proceso.
13. Resumen de resultados y recomendaciones de negocio.
14. Descripción del proyecto lista para portafolio.

## Reglas
- No inventes resultados de pruebas que no se hayan ejecutado.
- Diferencia funciones disponibles en Desktop de las que requieren Power BI Service, licencias o permisos.
- Usa datos ficticios o públicos.
- Explica cada decisión importante.
- Mantén los archivos organizados y documentados.
- Prioriza una solución clara y mantenible sobre una solución innecesariamente compleja.

Comienza por la etapa de descubrimiento. Haz solo las preguntas indispensables y, cuando falte información, propone supuestos razonables claramente identificados.
```

---

# 7. Ruta de ejecución recomendada

## 7.1 Orden sugerido

| Orden | Prompt | Dedicación orientativa | Criterio práctico para avanzar |
|---:|---|---:|---|
| 1 | P0.1 Diagnóstico | 1–2 sesiones | Tener mapa de fortalezas y brechas |
| 2 | P0.2 Fundamentos de análisis | 0–3 días, según brecha | Explicar granularidad, KPI y dimensiones |
| 3 | P0.3 Bases de datos | 0–4 días, según brecha | Resolver relaciones y joins sin duplicar datos |
| 4 | P0.4 Estadística | 0–3 días, según brecha | Interpretar métricas sin conclusiones engañosas |
| 5 | A1–A2 Power Query | 1–2 semanas | Preparar y validar datos de varias fuentes |
| 6 | B1 Modelado | 1–2 semanas | Crear un modelo estrella y justificar relaciones |
| 7 | B2 DAX | 2–3 semanas | Crear y explicar medidas bajo distintos filtros |
| 8 | C1 Visualización | 1–2 semanas | Construir informes claros y probar interacciones |
| 9 | C2 Administración | 1 semana | Explicar publicación, permisos, RLS y actualización |
| 10 | Capstone | 2–3 semanas | Entregar solución y evidencias de portafolio |

**Duración orientativa:** entre 8 y 12 semanas, dependiendo de las horas disponibles, la profundidad deseada y las brechas encontradas. No es necesario dedicar el mismo tiempo a todos los módulos.

## 7.2 Rutina sugerida para cada sesión

1. **10 minutos:** repasar el objetivo y el último avance.
2. **20–30 minutos:** estudiar un concepto nuevo.
3. **30–45 minutos:** seguir una demostración paso a paso.
4. **45–60 minutos:** resolver un ejercicio sin copiar la solución.
5. **10 minutos:** recibir retroalimentación y registrar pendientes.

Adapta la duración a tu agenda. Es mejor practicar con constancia que consumir muchas horas de teoría sin construir nada.

## 7.3 Cómo usar los prompts

1. Abre una conversación nueva.
2. Copia un solo prompt completo.
3. Comparte los archivos de práctica cuando el instructor los solicite.
4. Resuelve los ejercicios y pide revisión de tus pasos.
5. Guarda los entregables en tu carpeta de estudio.
6. Actualiza el control general de progreso de este documento.
7. Cuando termines un nivel, abre el siguiente prompt en una conversación nueva.

Cada prompt contiene su propia metodología y contexto. No necesita el historial de otro chat.

---

# 8. Control general del progreso

Actualiza esta tabla manualmente o pide a ChatGPT que la convierta en un registro de seguimiento. Marca un tema como completado solo cuando puedas explicar y aplicar lo aprendido.

## 8.1 Seguimiento de módulos

| Código | Módulo | Estado | Evidencia / notas |
|---|---|---|---|
| P0.1 | Diagnóstico de conocimientos | Pendiente | |
| P0.2 | Fundamentos de análisis de datos | Pendiente / No requerido | |
| P0.3 | Bases de datos y modelo relacional | Pendiente / No requerido | |
| P0.4 | Estadística práctica | Pendiente / No requerido | |
| A1–A2 | Power BI y Power Query | Pendiente | |
| B1 | Modelado de datos | Pendiente | |
| B2 | DAX | Pendiente | |
| C1 | Visualización y narrativa | Pendiente | |
| C2 | Administración y seguridad | Pendiente | |
| Capstone | Proyecto integrador | Pendiente | |

## 8.2 Estados permitidos

- **Pendiente:** no se ha trabajado.
- **En desarrollo:** se está estudiando o practicando.
- **Dominado:** puedo explicarlo y aplicarlo sin seguir una guía paso a paso.
- **No requerido:** el diagnóstico mostró que no necesito nivelación en ese tema.
- **Bloqueado:** falta una herramienta, permiso, dato o conocimiento previo.

## 8.3 Registro de habilidades PL-300

| Dominio oficial | Habilidades que debo demostrar | Estado |
|---|---|---|
| Preparar los datos | Conectar, perfilar, limpiar, transformar y cargar | Pendiente |
| Modelar los datos | Diseñar modelo, relaciones, propiedades y cálculos DAX | Pendiente |
| Visualizar y analizar | Diseñar informes, analizar patrones, mejorar usabilidad y narrativa | Pendiente |
| Administrar y proteger | Workspaces, activos, permisos, seguridad, actualización y mantenimiento | Pendiente |

## 8.4 Registro de práctica

| Fecha | Tema | Ejercicio realizado | Dificultad encontrada | Próxima acción |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## 8.5 Indicadores personales de avance

No son calificaciones oficiales ni predicen el resultado del examen. Úsalos para orientar el estudio.

- Puedo explicar el concepto con mis propias palabras.
- Puedo resolver un caso nuevo sin copiar una solución.
- Puedo detectar y corregir errores.
- Puedo justificar por qué elegí una transformación, relación, medida o visual.
- Puedo explicar el resultado a una persona de negocio.
- Tengo un archivo o evidencia que demuestra la práctica.

---

# 9. Recursos oficiales y referencias

Consulta estos recursos durante el aprendizaje. La guía de habilidades medidas debe tener prioridad frente a cursos o materiales de terceros.

| Recurso | Para qué usarlo | Enlace |
|---|---|---|
| Guía oficial PL-300 | Habilidades medidas, porcentajes y cambios del examen | https://learn.microsoft.com/credentials/certifications/resources/study-guides/pl-300 |
| Certificación Power BI Data Analyst Associate | Requisitos y detalles de la certificación | https://learn.microsoft.com/credentials/certifications/data-analyst-associate/ |
| Examen PL-300 | Duración, idiomas y registro | https://learn.microsoft.com/credentials/certifications/exams/pl-300/ |
| Power BI documentation | Documentación general de Power BI | https://learn.microsoft.com/power-bi/ |
| Power Query documentation | Conexión y transformación de datos | https://learn.microsoft.com/power-query/ |
| DAX reference | Funciones y sintaxis DAX | https://learn.microsoft.com/dax/ |
| Power BI Desktop | Descarga oficial | https://www.microsoft.com/power-platform/products/power-bi/desktop |
| Microsoft Learn | Rutas oficiales de aprendizaje | https://learn.microsoft.com/training/powerplatform/power-bi/ |

## 9.1 Referencia de vigencia

La guía oficial consultada indica que las habilidades medidas aplican desde el **20 de abril de 2026** y distribuye el examen en cuatro dominios: preparación, modelado, visualización y análisis, y administración y seguridad. La certificación se clasifica como nivel intermedio. Consulta siempre la página oficial antes de programar el examen.

---

# 10. Recomendaciones finales

1. No estudies todos los temas con la misma profundidad: usa el diagnóstico para priorizar.
2. Dedica especial atención a Power Query, relaciones, contexto DAX y seguridad; son áreas donde entender el porqué evita errores frecuentes.
3. Mantén un PBIX de práctica que vaya creciendo y otro archivo separado para experimentar.
4. No confundas saber crear gráficos con saber construir una solución analítica confiable.
5. Practica con preguntas de negocio y datos imperfectos, no solo con ejemplos limpios.
6. Revisa la guía oficial de nuevo antes del examen: el contenido puede cambiar.
7. La preparación práctica de esta ruta no garantiza aprobar PL-300; sirve para organizar el aprendizaje y construir evidencia real de habilidades.

**Resultado esperado:** una base técnica sólida para trabajar con Power BI y una solución de analítica comercial documentada que puedas mostrar como parte de tu portafolio.
