# Ruta de aprendizaje: MLOps

## Programa progresivo con prompts independientes para ChatGPT

**Nivel de referencia:** A1--C2, adaptado como escala técnica de
aprendizaje. No representa una certificación oficial ni equivale a los
niveles CEFR de idiomas.

**Enfoque:** aprender a llevar modelos de machine learning desde el
desarrollo hasta su despliegue, seguimiento y mantenimiento, usando
proyectos reales y herramientas gratuitas o de código abierto siempre
que sea posible.

------------------------------------------------------------------------

# 1. Descripción general del programa

MLOps (Machine Learning Operations) reúne prácticas de ingeniería,
automatización y operación para desarrollar, desplegar, supervisar y
mantener sistemas basados en modelos de machine learning.

La ruta cubre el ciclo de vida completo:

1.  Preparar datos y código de forma reproducible.
2.  Entrenar y registrar experimentos.
3.  Versionar datos, modelos y configuraciones.
4.  Automatizar pruebas y flujos de entrenamiento.
5.  Empaquetar y desplegar modelos.
6.  Supervisar servicios, modelos y calidad de datos.
7.  Gestionar cambios, reentrenamientos y versiones.
8.  Diseñar una solución MLOps completa.

## Suposiciones de partida

La ruta asume que el estudiante tiene conocimientos intermedios de
Python, manejo básico de SQL, experiencia inicial con Git y conceptos de
análisis de datos. Se repasan los fundamentos que sean necesarios, sin
convertir el programa en un curso completo de programación o
estadística.

Se priorizan herramientas que se pueden usar localmente o con planes
gratuitos. Los servicios cloud se presentan como alternativas, no como
requisito. Para los laboratorios principales se recomienda un computador
con Windows, macOS o Linux; en Windows, Docker Desktop y WSL 2 pueden
facilitar el entorno.

## Duración orientativa

  Etapa                              Dedicación estimada
  -------------------------------- ---------------------
  Phase 0 -- Prerrequisitos                 15--25 horas
  Phase 1 -- Especialización               90--130 horas
  Phase 2 -- Proyecto integrador            25--40 horas
  **Total**                           **130--195 horas**

El tiempo real dependerá de cuánto domines ya y de la profundidad de los
proyectos.

------------------------------------------------------------------------

# 2. Objetivos de aprendizaje

Al terminar la ruta podrás:

-   Explicar el ciclo de vida de un modelo de machine learning en
    producción.
-   Organizar proyectos de ML con código, datos y configuraciones
    reproducibles.
-   Registrar experimentos, métricas, parámetros y artefactos.
-   Crear pipelines de preparación de datos y entrenamiento.
-   Automatizar pruebas y procesos mediante integración y entrega
    continuas (CI/CD).
-   Empaquetar modelos y exponerlos mediante una API.
-   Desplegar una solución reproducible en un entorno local o de prueba.
-   Supervisar disponibilidad, latencia, errores, calidad de datos y
    cambios en el comportamiento del modelo.
-   Diseñar procesos de versionado, aprobación, despliegue y reversión.
-   Documentar una arquitectura MLOps y presentar el trabajo como
    proyecto de portafolio.

## Qué significa cada nivel en esta ruta

  -----------------------------------------------------------------------
  Nivel                               Alcance práctico
  ----------------------------------- -----------------------------------
  A1 -- Fundamentos                   Comprender el ciclo de vida de ML y
                                      el propósito de MLOps.

  A2 -- Herramientas básicas          Preparar un proyecto reproducible y
                                      registrar experimentos.

  B1 -- Aplicación intermedia         Crear pipelines y automatizar
                                      tareas de ML.

  B2 -- Implementación profesional    Probar, empaquetar, desplegar y
                                      servir modelos.

  C1 -- Arquitectura avanzada         Supervisar, gobernar y diseñar
                                      sistemas confiables.

  C2 -- Dominio experto               Tomar decisiones de arquitectura,
                                      operación y liderazgo técnico.
  -----------------------------------------------------------------------

Los niveles son acumulativos, pero no es necesario estudiar una
herramienta por el simple hecho de incluirla. La prioridad es comprender
el problema que resuelve.

------------------------------------------------------------------------

# 3. Herramientas y tecnologías

## Stack principal recomendado

  -----------------------------------------------------------------------
  Área                    Herramienta             Uso
  ----------------------- ----------------------- -----------------------
  Lenguaje                Python                  Preparación,
                                                  entrenamiento y
                                                  servicios.

  Datos                   pandas, NumPy,          Manipulación de datos y
                          scikit-learn            modelos clásicos.

  Control de versiones    Git y GitHub            Historial del código y
                                                  colaboración.

  Entornos                venv y pip              Dependencias aisladas.

  Experimentos y registro MLflow                  Parámetros, métricas,
                                                  artefactos y modelos.

  Versionado de datos     DVC                     Seguimiento de datos y
                                                  pipelines.

  Contenedores            Docker                  Empaquetar aplicaciones
                                                  y modelos.

  API                     FastAPI                 Publicar predicciones
                                                  mediante HTTP.

  Pruebas                 pytest                  Validar código, datos y
                                                  servicios.

  Automatización          GitHub Actions          Ejecutar pruebas y
                                                  flujos automáticos.

  Orquestación            Prefect                 Coordinar tareas y
                                                  pipelines.

  Monitoreo               Evidently y             Revisar calidad,
                          Prometheus/Grafana      cambios y métricas
                                                  operativas.

  Persistencia            SQLite y archivos       Laboratorios sencillos
                          locales                 y reproducibles.
  -----------------------------------------------------------------------

## Herramientas opcionales para conocer después

-   Kubernetes: orquestación de contenedores a escala. No es necesario
    para comenzar.
-   Kubeflow: plataformas y pipelines de ML sobre Kubernetes.
-   BentoML: empaquetado y servicio de modelos.
-   Airflow: orquestación de flujos de datos y ML.
-   Terraform: infraestructura como código.
-   Servicios administrados de AWS, Azure o Google Cloud: útiles en
    empresas, pero no necesarios para completar esta ruta.

**Regla:** primero resolver el problema con una solución pequeña y
funcional; después estudiar herramientas más complejas cuando exista una
necesidad concreta.

------------------------------------------------------------------------

# 4. Prerrequisitos -- Phase 0

Antes de entrar en la especialización, revisa estos módulos. Si ya
dominas un tema, solicita un diagnóstico corto y avanza sin repetirlo.

## P0.1 -- Python para proyectos de ML

-   Funciones, módulos y manejo de errores.
-   Lectura y escritura de CSV, JSON y Parquet.
-   pandas y NumPy.
-   Entornos virtuales y dependencias.
-   Organización de un proyecto Python.
-   Logging básico.
-   Uso de notebooks frente a scripts.

**Criterio práctico:** poder convertir un notebook sencillo en un
pequeño proyecto Python organizado.

## P0.2 -- Fundamentos de machine learning

-   Diferencia entre aprendizaje supervisado y no supervisado.
-   Clasificación y regresión.
-   Separación de entrenamiento, validación y prueba.
-   Sobreajuste y subajuste.
-   Métricas básicas: accuracy, precision, recall, F1, MAE y RMSE.
-   Preprocesamiento y pipelines de scikit-learn.
-   Guardado y carga de modelos.

**Criterio práctico:** entrenar un modelo sencillo, medirlo y generar
predicciones con datos nuevos.

## P0.3 -- Git y estructura de proyectos

-   Repositorios, commits, ramas y merges.
-   `.gitignore`.
-   README y documentación.
-   Uso de GitHub.
-   Diferencia entre código, datos, modelos y archivos generados.
-   Buenas prácticas para no subir secretos ni archivos pesados.

**Criterio práctico:** crear un repositorio reproducible y explicar cómo
otra persona puede ejecutarlo.

## P0.4 -- Entornos, terminal y HTTP

-   Terminal y comandos básicos.
-   Instalación de paquetes.
-   Variables de entorno.
-   Conceptos básicos de procesos y puertos.
-   HTTP, métodos GET/POST, códigos de estado y JSON.
-   Conceptos básicos de APIs.

**Criterio práctico:** ejecutar un programa desde terminal y consumir
una API sencilla.

------------------------------------------------------------------------

# 5. Prompts independientes por nivel

Cada bloque siguiente es un prompt autónomo. Copia el bloque completo en
una conversación nueva. No necesita información de otros chats.

## A1 -- Fundamentos de MLOps

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt A1 -- Fundamentos de MLOps
```{=html}
</summary>
```
``` text
# A1 – Fundamentos de MLOps

## Objetivo
Quiero comprender qué es MLOps, qué problemas resuelve y cómo se conecta con el ciclo de vida de machine learning. Al terminar podré explicar el flujo desde los datos hasta un modelo desplegado y supervisado.

## Rol
Actúa como instructor senior de Machine Learning Engineering y MLOps, con experiencia en equipos de datos y despliegue de modelos. Enseña a una persona con conocimientos de Python, SQL, análisis de datos y Git, pero que está comenzando en MLOps.

## Temario
1. Qué es MLOps y por qué existe.
2. Diferencias entre Data Science, ML Engineering, Data Engineering y MLOps.
3. Ciclo de vida de un modelo: datos, entrenamiento, evaluación, despliegue y monitoreo.
4. Problemas de trabajar solo con notebooks.
5. Reproducibilidad, automatización, colaboración y trazabilidad.
6. Conceptos de experimento, artefacto, modelo, pipeline y entorno.
7. Diferencias entre desarrollo, pruebas y producción.
8. Flujo manual frente a flujo automatizado.
9. Introducción a CI/CD aplicado a machine learning.
10. Ejemplos de MLOps en banca, marketing, comercio y detección de fraude.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Comienza con un diagnóstico breve de conocimientos previos. Haz preguntas de una en una. Ajusta la profundidad según mis respuestas. Después de cada módulo, registra:
- Temas vistos.
- Conceptos que ya puedo explicar.
- Dificultades detectadas.
- Prácticas completadas.
- Temas pendientes.

No incluyas exámenes finales ni evaluaciones integrales de cierre. Puedes usar preguntas de comprobación y ejercicios durante el aprendizaje.

## Proyecto práctico
Guíame para dibujar y documentar el ciclo de vida de un modelo de predicción de abandono de clientes. No es necesario entrenar todavía un modelo complejo. Identifica entradas, procesos, salidas, responsables, riesgos y puntos de control.

## Entregables
1. Glosario de MLOps.
2. Diagrama del ciclo de vida de ML.
3. Tabla comparativa entre desarrollo tradicional de ML y MLOps.
4. Mapa de problemas y soluciones.
5. README breve del caso práctico.
6. Lista de documentación oficial y recursos gratuitos.

Empieza por el diagnóstico. No desarrolles todo el temario en una sola respuesta; enséñame paso a paso.
```

```{=html}
</details>
```
## A2 -- Entornos, experimentos y versionado

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt A2 -- Herramientas básicas de MLOps
```{=html}
</summary>
```
``` text
# A2 – Herramientas básicas de MLOps

## Objetivo
Quiero construir un proyecto de machine learning organizado y reproducible. Aprenderé a gestionar dependencias, registrar experimentos y controlar versiones de código, datos y artefactos.

## Rol
Actúa como instructor práctico de MLOps y ML Engineering, especializado en Python, Git, MLflow y DVC. Asume que conozco los fundamentos de machine learning y quiero aprender a trabajar como parte de un equipo profesional.

## Temario
1. Estructura de un proyecto de ML.
2. Separación entre notebooks, código fuente, datos, modelos y configuración.
3. Entornos virtuales con venv.
4. Gestión de dependencias y archivos requirements.
5. Configuración mediante archivos y variables de entorno.
6. Git aplicado a proyectos de ML.
7. Problemas de versionar datasets y modelos con Git tradicional.
8. Introducción a DVC: seguimiento de datos y artefactos.
9. Introducción a MLflow Tracking.
10. Registro de parámetros, métricas y artefactos.
11. Comparación de experimentos.
12. Reproducibilidad: semillas, versiones y configuración.
13. Registro local y estructura de evidencias.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Haz un diagnóstico breve de Python, Git y machine learning. No supongas que conozco MLflow o DVC. Divide el trabajo en laboratorios pequeños. Revisa los resultados y errores que comparta. Mantén un registro de temas, prácticas, dificultades y pendientes.

No incluyas examen final ni evaluación integral de cierre. Usa validaciones durante cada laboratorio.

## Proyecto práctico
Construye un proyecto de clasificación con un dataset público y pequeño. Organiza el repositorio, registra experimentos con MLflow y versiona los datos o sus referencias con DVC. Debe ser posible repetir el entrenamiento siguiendo instrucciones documentadas.

## Entregables
1. Repositorio organizado.
2. `requirements.txt` o archivo equivalente.
3. README con instrucciones de instalación y ejecución.
4. Experimentos registrados en MLflow.
5. Configuración de DVC.
6. Comparación de al menos dos experimentos.
7. Evidencia de una ejecución reproducible.
8. Diagrama sencillo de los archivos y componentes.

Usa almacenamiento local para comenzar. Explica cualquier alternativa remota sin exigir una cuenta paga. Empieza con el diagnóstico y guía un laboratorio a la vez.
```

```{=html}
</details>
```
## B1 -- Pipelines y automatización de ML

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt B1 -- Pipelines de machine learning
```{=html}
</summary>
```
``` text
# B1 – Aplicación intermedia: pipelines y automatización de ML

## Objetivo
Quiero transformar un flujo de machine learning en un pipeline repetible, con etapas independientes, dependencias claras y resultados verificables.

## Rol
Actúa como ML Engineer senior e instructor de automatización de pipelines. Tienes experiencia con Python, scikit-learn, DVC, MLflow y Prefect.

## Temario
1. Qué es un pipeline de ML.
2. Diferencia entre pipeline de datos y pipeline de entrenamiento.
3. Separación de etapas: carga, validación, transformación, entrenamiento y evaluación.
4. Funciones reutilizables y módulos Python.
5. Configuración de parámetros.
6. Ejecución por etapas.
7. Dependencias entre tareas.
8. Manejo de errores, logs y reintentos.
9. Introducción a Prefect para orquestación.
10. Pipelines reproducibles con DVC.
11. Integración con MLflow.
12. Ejecución local programada o bajo demanda.
13. Validación de entradas y salidas.
14. Cómo evitar ejecutar etapas innecesarias.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Diagnostica primero mi experiencia con Python modular, MLflow y DVC. Enseña una etapa del pipeline a la vez. Después de cada práctica, revisa código, resultados, errores y reproducibilidad. Mantén una lista de avances y pendientes.

No incluyas exámenes finales ni evaluaciones integrales de cierre. Incluye pruebas técnicas pequeñas dentro de los laboratorios.

## Proyecto práctico
Crea un pipeline de predicción de demanda o abandono de clientes. Debe poder ejecutarse desde una instrucción clara y separar:
- Ingesta de datos.
- Validación de datos.
- Preparación de variables.
- Entrenamiento.
- Evaluación.
- Registro del modelo y métricas.

Incorpora Prefect solo después de tener una versión funcional con Python. Integra MLflow para registrar experimentos.

## Entregables
1. Código modular.
2. Pipeline ejecutable.
3. Configuración de parámetros.
4. Logs de ejecución.
5. Registro de experimentos.
6. Validaciones de entrada y salida.
7. Diagrama del flujo.
8. README con pasos para reproducirlo.

Trabaja primero en local. No introduzcas Kubernetes ni servicios cloud en esta etapa. Comienza con el diagnóstico y avanza laboratorio por laboratorio.
```

```{=html}
</details>
```
## B2 -- CI/CD, pruebas, contenedores y despliegue

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt B2 -- Implementación profesional de MLOps
```{=html}
</summary>
```
``` text
# B2 – Implementación profesional de MLOps

## Objetivo
Quiero automatizar la validación, empaquetado y despliegue de un modelo de machine learning. Aprenderé a crear un flujo de CI/CD y a servir predicciones mediante una API reproducible.

## Rol
Actúa como instructor senior de ML Engineering, DevOps y MLOps. Dominas GitHub Actions, pytest, Docker, FastAPI, MLflow y buenas prácticas de despliegue.

## Temario
1. Conceptos de integración continua y entrega continua.
2. Diferencias entre CI, continuous delivery y continuous deployment.
3. Pruebas unitarias para código de ML.
4. Pruebas de datos y validación de esquemas.
5. Pruebas de integración para pipelines.
6. GitHub Actions: workflows, jobs, steps y triggers.
7. Gestión segura de variables y secretos.
8. Guardado y carga de modelos.
9. Introducción a FastAPI.
10. Diseño de endpoints para predicción y health check.
11. Validación de entradas y respuestas.
12. Docker: imágenes, contenedores, Dockerfile y volúmenes.
13. Empaquetado del modelo y sus dependencias.
14. Despliegue local y pruebas de API.
15. Versionado de modelos y estrategia de reversión.
16. Diferencias entre despliegue de código y despliegue de modelos.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Identifica primero mi experiencia con terminal, Git, Python, APIs y Docker. Si Docker es nuevo para mí, enseña sus fundamentos antes de usarlo. Construye el flujo por partes y revisa los archivos y resultados que comparta.

Mantén un registro de módulos, pruebas implementadas, errores encontrados y tareas pendientes. No incluyas examen final ni evaluación integral de cierre.

## Proyecto práctico
Toma un modelo entrenado y registrado en un proyecto anterior o prepara uno pequeño. Crea una API con FastAPI y empaquétala en Docker. Configura GitHub Actions para ejecutar pruebas automáticamente al enviar cambios al repositorio.

El flujo debe incluir:
- Instalación de dependencias.
- Pruebas de código y datos.
- Validación de que el modelo se puede cargar.
- Pruebas del endpoint.
- Construcción de la imagen Docker.
- Instrucciones de ejecución local.

No publiques servicios ni incurras en costos. El despliegue local es suficiente para el laboratorio.

## Entregables
1. API funcional con FastAPI.
2. Dockerfile y, si aporta valor, Docker Compose.
3. Pruebas con pytest.
4. Workflow de GitHub Actions.
5. Endpoint de predicción.
6. Endpoint de salud.
7. README con instalación, pruebas y despliegue.
8. Diagrama CI/CD.
9. Evidencias de ejecución y pruebas.

Explica cada archivo y comando. Empieza por el diagnóstico y no avances si la API básica aún no funciona.
```

```{=html}
</details>
```
## C1 -- Monitoreo, confiabilidad y arquitectura avanzada

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt C1 -- Monitoreo y arquitectura avanzada de MLOps
```{=html}
</summary>
```
``` text
# C1 – Arquitectura avanzada: monitoreo y confiabilidad de MLOps

## Objetivo
Quiero diseñar sistemas MLOps que se puedan operar de forma confiable. Aprenderé a supervisar servicios, datos y modelos, detectar cambios y definir acciones ante problemas.

## Rol
Actúa como arquitecto senior de MLOps y Site Reliability Engineer especializado en sistemas de machine learning en producción. Explica decisiones técnicas y sus consecuencias operativas.

## Temario
1. Diferencias entre monitoreo de infraestructura, aplicación, datos y modelo.
2. Métricas operativas: disponibilidad, latencia, throughput y errores.
3. Métricas del modelo y calidad de predicciones.
4. Data drift y concept drift.
5. Detección de cambios en distribuciones.
6. Calidad de datos y validaciones continuas.
7. Monitoreo con Evidently.
8. Métricas y tableros con Prometheus y Grafana: conceptos y laboratorio básico.
9. Logging, trazabilidad y alertas.
10. Umbrales, incidentes y respuesta operativa.
11. Reentrenamiento: cuándo, por qué y con qué controles.
12. Registro y promoción de modelos.
13. Aprobación, canary deployment y blue-green deployment: conceptos y casos de uso.
14. Rollback y recuperación.
15. Seguridad: secretos, permisos, datos sensibles y dependencias.
16. Gobierno de modelos, auditoría y documentación.
17. Diseño para costos, escalabilidad y mantenibilidad.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Haz un diagnóstico de mi experiencia con APIs, Docker, métricas, pipelines y despliegue. Separa conceptos de implementación real. Para cada práctica, explica qué señal se mide, qué problema detecta y qué acción debería tomar un equipo.

Registra avances, decisiones, dificultades y pendientes. No incluyas examen final ni evaluación integral de cierre.

## Proyecto práctico
Diseña un entorno local de monitoreo para un modelo de predicción. Simula cambios en los datos de entrada y observa cómo cambian las distribuciones y las métricas. Registra métricas operativas de la API y crea un tablero básico.

Incluye un escenario de incidente: el modelo empieza a recibir datos con una distribución diferente. Define cómo detectarlo, investigarlo, comunicarlo y decidir si se debe detener o reentrenar el modelo.

## Entregables
1. Diseño de monitoreo por capas.
2. Reporte de calidad y drift.
3. Métricas operativas de la API.
4. Tablero básico.
5. Reglas de alerta documentadas.
6. Procedimiento de respuesta a incidentes.
7. Política sencilla de versionado y rollback.
8. Documento de arquitectura y decisiones técnicas.

No introduzcas Kubernetes como requisito. Si lo mencionas, explica primero qué necesidad resuelve y cuándo vale la pena. Comienza con el diagnóstico y guía la implementación paso a paso.
```

```{=html}
</details>
```
## C2 -- Diseño experto y liderazgo técnico

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt C2 -- Diseño experto de plataformas MLOps
```{=html}
</summary>
```
``` text
# C2 – Dominio experto: diseño de plataformas MLOps y liderazgo técnico

## Objetivo
Quiero desarrollar criterio para diseñar, evaluar y liderar soluciones MLOps. Debo poder comparar arquitecturas, identificar riesgos, justificar decisiones y definir estándares técnicos para equipos de datos y ML.

## Rol
Actúa como Principal MLOps Engineer, arquitecto de plataformas ML y mentor técnico. Tienes experiencia diseñando plataformas para organizaciones con varios equipos, modelos, fuentes de datos y requisitos de seguridad y disponibilidad.

## Temario
1. Arquitectura de referencia de una plataforma MLOps.
2. Plataformas centralizadas frente a soluciones por equipo.
3. Componentes compartidos: experiment tracking, registry, pipelines, feature store y serving.
4. Feature stores: propósito, beneficios, riesgos y cuándo no se necesitan.
5. Entrenamiento batch frente a online.
6. Arquitecturas de inferencia síncrona, asíncrona y por lotes.
7. Escalabilidad, concurrencia, disponibilidad y tolerancia a fallos.
8. Gestión de múltiples modelos y equipos.
9. Multi-entorno: desarrollo, staging y producción.
10. Gobierno, linaje, auditoría y control de acceso.
11. Seguridad de la cadena de suministro de software y modelos.
12. Costos y capacidad: uso de recursos y optimización.
13. Kubernetes y plataformas administradas: cuándo justificarlos.
14. Comparación de herramientas y criterios de selección.
15. Estándares, plantillas y golden paths para equipos.
16. Gestión de incidentes y deuda técnica.
17. Estrategia de adopción MLOps en una organización.
18. Comunicación de decisiones técnicas a perfiles no técnicos.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Seguimiento
Empieza identificando qué componentes puedo diseñar y cuáles solo conozco de forma conceptual. Presenta escenarios con restricciones reales: presupuesto limitado, equipo pequeño, datos sensibles, baja latencia o muchos modelos.

Pídeme justificar las decisiones con ventajas, costos, riesgos y alternativas. Da retroalimentación como mentor técnico. Mantén un registro de competencias y temas pendientes.

No incluyas exámenes finales ni evaluaciones integrales de cierre. Utiliza ejercicios de diseño y revisión durante cada módulo.

## Proyecto práctico
Diseña una propuesta de plataforma MLOps para una empresa mediana que desarrolla varios modelos de predicción. Debe contemplar:
- Flujo de experimentación y entrenamiento.
- Versionado de código, datos y modelos.
- Automatización CI/CD.
- Registro y promoción de modelos.
- Servicio de inferencia.
- Monitoreo y alertas.
- Seguridad, permisos y auditoría.
- Costos y operación.
- Plan de adopción por etapas.

Compara una arquitectura mínima local/open source con una alternativa cloud o basada en contenedores. No elijas tecnologías por moda: justifica cada componente según los requisitos.

## Entregables
1. Diagrama de arquitectura.
2. Documento de decisiones de arquitectura (ADR).
3. Matriz de alternativas tecnológicas.
4. Estimación cualitativa de costos y complejidad.
5. Estándares de repositorios y pipelines.
6. Guía de operación y respuesta a incidentes.
7. Plan de adopción por fases.
8. Resumen ejecutivo para líderes.
9. Recomendaciones para escalar sin añadir complejidad prematura.

Comienza con el diagnóstico. Trabaja cada decisión como un caso real de arquitectura y no avances hasta que sus fundamentos estén claros.
```

```{=html}
</details>
```

------------------------------------------------------------------------

# 6. Prompt del proyecto integrador -- Phase 2

Este proyecto reúne las habilidades de la ruta en un caso que puede
publicarse en GitHub como portafolio.

```{=html}
<details>
```
```{=html}
<summary>
```
Prompt -- Proyecto integrador MLOps end-to-end
```{=html}
</summary>
```
``` text
# Proyecto integrador – Plataforma MLOps end-to-end

## Objetivo
Quiero construir una solución MLOps completa, reproducible y documentada, que demuestre cómo llevar un modelo de machine learning desde los datos hasta un servicio desplegado y monitoreado.

El proyecto debe servir como evidencia de portafolio profesional para roles de MLOps Engineer, ML Engineer o Data Engineer con enfoque en ML.

## Rol
Actúa como arquitecto MLOps, ML Engineer senior, DevOps Engineer y mentor de proyectos. Guíame como si estuviéramos desarrollando una solución para una empresa real. Revisa las decisiones y el código que comparta.

## Caso de negocio
Construiremos un sistema de predicción de abandono de clientes (churn) o, si el dataset elegido no es adecuado, un problema equivalente de clasificación con datos públicos. El modelo generará predicciones que una aplicación pueda consultar.

Antes de desarrollar, explica el problema, identifica el usuario de negocio y define cómo se medirá el valor de la solución.

## Requerimientos funcionales
1. Cargar un dataset público.
2. Validar estructura, tipos, valores faltantes y reglas básicas.
3. Preparar los datos.
4. Entrenar al menos un modelo base.
5. Comparar experimentos y registrar parámetros y métricas.
6. Versionar código y datos o referencias a ellos.
7. Guardar el modelo y sus metadatos.
8. Exponer predicciones mediante una API.
9. Empaquetar la aplicación con Docker.
10. Ejecutar pruebas automáticamente con CI.
11. Registrar logs y métricas operativas.
12. Analizar cambios en los datos de entrada.
13. Documentar cómo reproducir, ejecutar y mantener la solución.

## Arquitectura propuesta
Comienza con una arquitectura local sencilla:

- Python, pandas y scikit-learn para datos y modelo.
- Git y GitHub para el código.
- DVC para versionado de datos y pipeline cuando sea útil.
- MLflow para experimentos y registro del modelo.
- pytest para pruebas.
- FastAPI para inferencia.
- Docker para empaquetado.
- GitHub Actions para CI.
- Evidently para análisis de calidad y drift.
- SQLite o archivos locales cuando se necesite persistencia sencilla.

Representa la arquitectura con un diagrama. Explica el flujo de datos y artefactos entre componentes. Puedes proponer cambios si existe una razón técnica clara.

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
- Identifica mis conocimientos previos antes de iniciar.
- Evita repetir innecesariamente temas que ya domino.
- Proporciona retroalimentación sobre mis ejercicios.
- Lleva un registro de temas completados y pendientes.
- No avances a nuevos temas sin haber comprendido los fundamentos necesarios.

## Plan de desarrollo
Divide el proyecto en hitos:

### Hito 1 – Definición y datos
- Definir problema, objetivo y métrica de negocio.
- Elegir dataset y documentar su origen y licencia.
- Crear repositorio.
- Definir estructura inicial y entorno.
- Inspeccionar y validar datos.

### Hito 2 – Modelo reproducible
- Crear proceso de preparación.
- Entrenar un modelo base.
- Separar entrenamiento y evaluación.
- Registrar experimentos en MLflow.
- Guardar artefactos y resultados.
- Documentar cómo repetir el entrenamiento.

### Hito 3 – Versionado y pipeline
- Incorporar DVC si aporta valor.
- Separar etapas del pipeline.
- Configurar parámetros.
- Registrar logs y errores.
- Ejecutar el flujo desde una instrucción documentada.

### Hito 4 – Pruebas y API
- Crear pruebas unitarias y de datos.
- Guardar y cargar el modelo.
- Construir API con FastAPI.
- Añadir endpoint de predicción y health check.
- Validar entradas incorrectas y respuestas.

### Hito 5 – Contenedores y CI
- Crear Dockerfile.
- Ejecutar la API en contenedor.
- Crear workflow de GitHub Actions.
- Automatizar pruebas al enviar cambios.
- Documentar construcción y ejecución.

### Hito 6 – Monitoreo
- Registrar métricas de servicio.
- Crear un conjunto de datos de referencia.
- Simular cambios en datos entrantes.
- Generar reporte de drift o calidad.
- Definir alertas y acciones recomendadas.

### Hito 7 – Documentación y portafolio
- Completar README.
- Crear diagrama de arquitectura.
- Documentar decisiones técnicas.
- Añadir ejemplos de uso de la API.
- Incluir capturas o evidencias de ejecuciones.
- Explicar limitaciones y mejoras futuras.

## Pruebas durante el desarrollo
Incluye pruebas pequeñas en cada hito:
- Datos inválidos.
- Valores faltantes.
- Entrenamiento repetido.
- Carga de modelo inexistente.
- Predicción con esquema incorrecto.
- API fuera de servicio.
- Fallo de una prueba en CI.
- Cambio de distribución en datos.

No esperes al final para validar. Ayúdame a interpretar cada error y corregir su causa.

## Seguimiento
Antes de empezar, identifica mis conocimientos previos y comprueba qué herramientas tengo instaladas. No asumas que el entorno está configurado.

Mantén una tabla con:
- Hito.
- Actividades.
- Estado.
- Evidencia generada.
- Problemas pendientes.

No marques una actividad como terminada sin revisar la evidencia que comparta. No incluyas examen final ni evaluación integral de cierre.

## Entregables finales
1. Repositorio público o preparado para publicar en GitHub.
2. Código fuente organizado.
3. Dataset o instrucciones para obtenerlo.
4. Pipeline de entrenamiento.
5. Experimentos y métricas registrados.
6. Modelo versionado.
7. API funcional.
8. Dockerfile.
9. Pruebas automatizadas.
10. Workflow CI.
11. Reporte de monitoreo y drift.
12. Diagrama de arquitectura.
13. README completo.
14. Documento de decisiones técnicas.
15. Evidencias visuales y comandos de ejecución.
16. Sección de limitaciones y próximos pasos.

## Reglas de trabajo
- Trabaja paso a paso y espera mis resultados cuando una instrucción requiera ejecución local.
- No inventes resultados de comandos ni afirmes que algo funciona sin evidencia.
- Explica qué hace cada archivo y por qué existe.
- Prioriza soluciones gratuitas y simples.
- No introduzcas Kubernetes ni cloud como requisito.
- Si una herramienta falla, diagnostica antes de reemplazarla.
- Mantén el proyecto ejecutable y documentado en cada hito.

Empieza por definir el caso de negocio, comprobar mis conocimientos y revisar el entorno. Después desarrolla únicamente el primer hito.
```

```{=html}
</details>
```

------------------------------------------------------------------------

# 7. Ruta de ejecución

## Orden recomendado

  ------------------------------------------------------------------------
                         Orden Prompt                Resultado esperado
  ---------------------------- --------------------- ---------------------
                             1 P0.1 -- Python para   Proyecto Python
                               proyectos de ML       organizado.

                             2 P0.2 -- Fundamentos   Modelo sencillo
                               de ML                 entrenado y medido.

                             3 P0.3 -- Git y         Repositorio
                               proyectos             reproducible.

                             4 P0.4 -- Terminal,     Entorno listo para
                               entornos y HTTP       trabajar.

                             5 A1 -- Fundamentos     Comprensión del ciclo
                               MLOps                 de vida.

                             6 A2 -- Experimentos y  MLflow y DVC en un
                               versionado            proyecto.

                             7 B1 -- Pipelines       Flujo de
                                                     entrenamiento
                                                     automatizado.

                             8 B2 -- CI/CD y         API, Docker y pruebas
                               despliegue            automáticas.

                             9 C1 -- Monitoreo       Métricas, drift y
                                                     respuesta a
                                                     incidentes.

                            10 C2 -- Arquitectura    Decisiones y
                               experta               estándares de
                                                     plataforma.

                            11 Phase 2 -- Capstone   Proyecto integral
                                                     para portafolio.
  ------------------------------------------------------------------------

## Recomendación de estudio

-   Trabaja en sesiones de 60 a 90 minutos.
-   Dedica aproximadamente 30% del tiempo a conceptos y 70% a
    laboratorios.
-   Usa un solo proyecto que vaya evolucionando a lo largo de la ruta.
-   Guarda los comandos, errores y soluciones en el repositorio.
-   No agregues una herramienta nueva si la anterior todavía no resuelve
    el problema básico.
-   Publica avances pequeños y frecuentes en GitHub.

## Qué no estudiar al principio

No necesitas comenzar con Kubernetes, Kubeflow, feature stores,
Terraform ni una plataforma cloud. Son temas valiosos, pero primero
debes dominar versionado, experimentos, pipelines, pruebas, APIs,
contenedores y monitoreo básico.

------------------------------------------------------------------------

# 8. Control general del progreso

Utiliza esta tabla como registro maestro. Actualiza el estado cuando
termines una práctica y tengas evidencia.

  Código   Módulo                             Estado      Evidencia
  -------- ---------------------------------- ----------- -----------
  P0.1     Python para proyectos de ML        Pendiente   
  P0.2     Fundamentos de machine learning    Pendiente   
  P0.3     Git y estructura de proyectos      Pendiente   
  P0.4     Terminal, entornos y HTTP          Pendiente   
  A1       Fundamentos de MLOps               Pendiente   
  A2       Experimentos y versionado          Pendiente   
  B1       Pipelines y automatización         Pendiente   
  B2       CI/CD, Docker y despliegue         Pendiente   
  C1       Monitoreo y confiabilidad          Pendiente   
  C2       Arquitectura y liderazgo técnico   Pendiente   
  CAP      Proyecto integrador                Pendiente   

## Estados permitidos

-   **Pendiente:** todavía no se ha iniciado.
-   **En progreso:** se está estudiando o implementando.
-   **Practicado:** se completaron ejercicios, pero falta consolidar
    evidencia.
-   **Completado:** se entiende el tema y existe una evidencia práctica
    revisada.

## Evidencias recomendadas

-   Repositorios Git.
-   Código y notebooks.
-   Archivos de configuración.
-   Capturas de experimentos y métricas.
-   Ejecuciones de pipelines.
-   Resultados de pruebas.
-   Imágenes de tableros.
-   Diagramas de arquitectura.
-   README y documentación técnica.

## Documentación oficial para consultar

-   Python: https://docs.python.org/3/
-   scikit-learn: https://scikit-learn.org/stable/
-   Git: https://git-scm.com/doc
-   GitHub Actions: https://docs.github.com/actions
-   MLflow: https://mlflow.org/docs/latest/
-   DVC: https://dvc.org/doc
-   Docker: https://docs.docker.com/
-   FastAPI: https://fastapi.tiangolo.com/
-   pytest: https://docs.pytest.org/
-   Prefect: https://docs.prefect.io/
-   Evidently: https://docs.evidentlyai.com/
-   Prometheus: https://prometheus.io/docs/
-   Grafana: https://grafana.com/docs/

------------------------------------------------------------------------

**Resultado esperado de la ruta:** poder construir y explicar una
solución MLOps funcional, reproducible y monitoreada, justificar sus
decisiones técnicas y mostrar evidencias concretas de ese trabajo en un
portafolio profesional.
