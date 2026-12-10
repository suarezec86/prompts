# CI/CD for Data Engineering

**Learning Roadmap | From Fundamentals to Advanced DataOps**

## 1. Overview

Este proyecto tiene como objetivo desarrollar conocimientos y habilidades prácticas en **Continuous Integration (CI), Continuous Delivery (CD) y Continuous Deployment**, aplicados al ecosistema de Data Engineering.

La formación está organizada utilizando el marco CEFR (A1–C2) como referencia de progresión del aprendizaje. Este marco se adapta aquí con fines educativos para establecer niveles de dominio técnico, no como una certificación oficial.

El enfoque combina fundamentos teóricos, herramientas profesionales, ejercicios prácticos, laboratorios y proyectos integradores.

## 2. Learning Objectives

Al finalizar esta ruta de aprendizaje se espera poder:

- Comprender los principios de DevOps, DataOps y CI/CD.
- Gestionar proyectos de datos mediante Git y GitHub.
- Automatizar pruebas y validaciones de código y datos.
- Construir pipelines de integración continua.
- Implementar procesos automatizados de despliegue.
- Gestionar diferentes ambientes de desarrollo y producción.
- Utilizar contenedores e infraestructura como código.
- Implementar monitoreo, logging y observabilidad.
- Diseñar arquitecturas CI/CD escalables para plataformas de datos.
- Aplicar buenas prácticas de seguridad, calidad y gobernanza.

## 3. Learning Path

La ruta está dividida en dos grandes etapas: prerrequisitos y especialización CI/CD.

### Phase 0 – Prerequisites

Antes de comenzar la especialización, se deben adquirir o validar los siguientes conocimientos.

| Module | Topics |
|---|---|
| 0.1 Systems & Terminal | Sistemas operativos, archivos, terminal, PowerShell, Bash, variables de entorno, permisos y procesos. |
| 0.2 Python Programming | Funciones, módulos, excepciones, archivos, entornos virtuales, dependencias y logging. |
| 0.3 Databases & SQL | Bases de datos relacionales, SQL, joins, CTE, transacciones, conexiones y migraciones. |
| 0.4 Data Engineering Fundamentals | ETL/ELT, Data Pipelines, APIs, formatos de datos, Data Warehouses, calidad y orquestación. |

**Goal:** contar con las bases técnicas necesarias para comprender y desarrollar procesos automatizados de datos.

### Phase 1 – CI/CD Specialization

La especialización está organizada en seis niveles progresivos.

| Level | Focus | Main Topics |
|---|---|---|
| A1 – Foundations | CI/CD Fundamentals | DevOps, DataOps, CI, CD, Git, GitHub y YAML. |
| A2 – Basic Automation | Tools & Automation | Git avanzado, GitHub Actions, Workflows, Secrets y automatización. |
| B1 – Intermediate | CI for Data Engineering | Pytest, SQL Testing, Data Quality, dbt, Airflow y pipelines de CI. |
| B2 – Upper Intermediate | Professional Deployment | Docker, ambientes, CD, Terraform, migrations, Rollbacks y monitoreo. |
| C1 – Advanced | Advanced Architecture | Kubernetes, GitOps, Data Contracts, Observability, Lakehouse y escalabilidad. |
| C2 – Expert | Enterprise DataOps | Arquitecturas empresariales, gobernanza, SRE, FinOps, seguridad y resiliencia. |

**Goal:** desarrollar la capacidad de diseñar, implementar, automatizar y mantener soluciones CI/CD para proyectos y plataformas de datos.

## 4. Tools & Technologies

La formación prioriza herramientas gratuitas y de código abierto.

| Category | Tools |
|---|---|
| Version Control | Git, GitHub |
| Automation | GitHub Actions |
| Programming | Python |
| Testing | Pytest |
| Databases | SQLite, PostgreSQL |
| Data Transformation | dbt |
| Orchestration | Apache Airflow |
| Containers | Docker, Docker Compose |
| Infrastructure as Code | Terraform |
| Configuration | YAML, JSON |
| Advanced Deployment | Kubernetes, GitOps |
| Monitoring | Logging, Observability tools |

La incorporación de herramientas se realizará de forma progresiva, según los objetivos de cada nivel.

## 5. Learning Methodology

El aprendizaje estará basado en la práctica y en la construcción progresiva de proyectos.

Cada módulo seguirá esta estructura:

1. **Theory:** explicación de conceptos y fundamentos.
2. **Demonstration:** ejemplos guiados.
3. **Hands-on Labs:** ejercicios prácticos.
4. **Challenges:** retos para resolver de forma independiente.
5. **Assessment:** evaluación de conocimientos.
6. **Project:** aplicación de los conceptos en un proyecto real.

### Learning Principles

- Aprendizaje progresivo.
- Project-Based Learning.
- Uso de herramientas open source.
- Ejemplos aplicados a Data Engineering.
- Evaluación continua.
- Documentación de cada ejercicio.
- Validación de conocimientos antes de avanzar.

## 6. Capstone Project – End-to-End Data Pipeline

El proyecto integrador permitirá aplicar los conocimientos adquiridos durante toda la formación.

### Proposed Architecture

```text
          DATA SOURCE
           API / CSV
               |
               v
       PYTHON EXTRACTION
               |
               v
          POSTGRESQL
               |
               v
          DBT TRANSFORM
               |
               v
       DATA QUALITY TESTS
               |
               v
        APACHE AIRFLOW
               |
               v
         DATA PIPELINE
               |
               v
       GITHUB REPOSITORY
               |
               v
       GITHUB ACTIONS
               |
               v
       AUTOMATED TESTING
               |
               v
        DOCKER DEPLOYMENT
               |
               v
        PRODUCTION ENV
```

### Project Requirements

- Extracción de datos desde APIs o archivos.
- Procesamiento con Python.
- Almacenamiento en PostgreSQL.
- Transformaciones con dbt.
- Pruebas automatizadas con Pytest.
- Validaciones de calidad de datos.
- Orquestación con Apache Airflow.
- Control de versiones con Git.
- Automatización CI/CD con GitHub Actions.
- Despliegue mediante Docker.
- Separación de ambientes.
- Logging, monitoreo y documentación.

## 7. Expected Outcomes

Al completar la formación se espera contar con:

- Conocimientos sólidos de CI/CD aplicado a Data Engineering.
- Experiencia práctica con herramientas profesionales.
- Capacidad para automatizar procesos de integración y despliegue.
- Un proyecto integral documentado.
- Un repositorio público de GitHub como evidencia de aprendizaje.
- Conocimientos para participar en proyectos profesionales de Data Engineering y DataOps.

## 8. Progress Tracking

El avance se documentará por módulos y niveles.

| Phase | Status |
|---|---|
| 0.1 – Systems & Terminal | Pending |
| 0.2 – Python Programming | Pending |
| 0.3 – Databases & SQL | Pending |
| 0.4 – Data Engineering Fundamentals | Pending |
| A1 – CI/CD Foundations | Pending |
| A2 – Tools & Automation | Pending |
| B1 – CI for Data Engineering | Pending |
| B2 – Professional Deployment | Pending |
| C1 – Advanced Architecture | Pending |
| C2 – Enterprise DataOps | Pending |
| Capstone Project | Pending |

Cada nivel deberá contar con ejercicios completados, evaluaciones aprobadas y evidencias prácticas.

## 9. Final Goal

**Become a Data Engineer capable of designing, automating, deploying and maintaining reliable data pipelines through professional CI/CD and DataOps practices.**

La meta no es solamente aprender herramientas, sino comprender cómo construir soluciones de datos confiables, automatizadas, escalables y preparadas para producción.