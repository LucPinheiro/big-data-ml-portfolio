
# 📊 Data Engineering, Big Data & Machine Learning Portfolio

Portafolio de proyectos end-to-end especializados en **Ingeniería de Datos, Arquitecturas Big Data, procesos ETL/ELT, Inteligencia Artificial y Machine Learning**.

El objetivo de este repositorio es desarrollar soluciones escalables orientadas a casos de uso empresariales, integrando la extracción, limpieza, transformación, almacenamiento, procesamiento y análisis de grandes volúmenes de información.

Los proyectos combinan arquitecturas modernas de datos, procesamiento distribuido, automatización de pipelines, modelado predictivo y buenas prácticas de ingeniería de software.

> 🚧 Portafolio en desarrollo continuo. Los proyectos y tecnologías descritos forman parte de la hoja de ruta de implementación.

---

## 🎯 Áreas de Especialización

- **Data Engineering:** diseño e implementación de pipelines ETL/ELT.
- **Data Architecture:** Data Lake, Data Warehouse, Lakehouse y arquitectura Medallion.
- **Big Data:** procesamiento paralelo y distribuido de grandes volúmenes de información.
- **Data Quality:** limpieza, normalización, validación, enriquecimiento y deduplicación de datos.
- **Data Integration:** integración de APIs, sistemas ERP, bases de datos y fuentes externas.
- **Workflow Orchestration:** planificación, automatización y monitorización de procesos.
- **Real-Time Processing:** ingesta y procesamiento de eventos en tiempo real.
- **Machine Learning:** regresión, clasificación, clustering y sistemas de recomendación.
- **Deep Learning:** redes neuronales y modelos predictivos avanzados.
- **MLOps & DataOps:** automatización, versionado, monitorización y reproducibilidad.

---

## 🛠️ Stack Tecnológico

Tecnologías previstas para el conjunto de proyectos:

| Categoría | Tecnologías |
| :--- | :--- |
| **Lenguajes** | Python, SQL, Bash |
| **Procesamiento de Datos** | Pandas, NumPy, Polars, DuckDB |
| **Big Data** | Apache Spark, PySpark |
| **Streaming & Event Processing** | Apache Kafka |
| **ETL / ELT** | Python, PySpark, dbt |
| **Orquestación** | Apache Airflow |
| **Data Quality** | Great Expectations |
| **Bases de Datos** | PostgreSQL, DuckDB |
| **Data Lake & Lakehouse** | MinIO, Parquet, Delta Lake |
| **Machine Learning** | Scikit-learn, XGBoost, LightGBM |
| **Deep Learning** | PyTorch |
| **MLOps** | MLflow |
| **Backend & APIs** | FastAPI, Pydantic |
| **Visualización** | Matplotlib, Seaborn, Plotly, Streamlit |
| **Testing** | Pytest |
| **DevOps & CI/CD** | Docker, Docker Compose, GitHub Actions |
| **Control de Versiones** | Git, GitHub |

---

## 🚀 Proyectos Destacados

| Proyecto | Descripción | Tecnologías Clave | Enlace |
| :--- | :--- | :--- | :--- |
| **01. Predicción de Demanda y Churn en ERP** | Procesamiento de transacciones comerciales mediante pipelines ETL, predicción de demanda, abandono de clientes y optimización de inventario. | `PySpark` `XGBoost` `Parquet` `PostgreSQL` | [Ver proyecto](./01-erp-demand-churn-prediction/) |
| **02. Detección de Anomalías en Telemetría IoT** | Ingesta y procesamiento de flujos de datos en tiempo real desde sensores, monitorización y detección automatizada de anomalías mediante aprendizaje no supervisado. | `Kafka` `PySpark` `Isolation Forest` `Docker` | [Ver proyecto](./02-iot-telemetry-anomaly-detection/) |
| **03. Motor de Recomendación Musical** | Sistema híbrido de recomendación musical basado en características de audio, metadatos y técnicas de aprendizaje automático aplicadas a grandes datasets. | `Polars` `PyTorch` `Implicit` | [Ver proyecto](./03-music-recommendation-engine/) |
| **04. Scouting Deportivo y Valoración** | Segmentación de perfiles deportivos, análisis estadístico, clustering y predicción del rendimiento y valoración de jugadores. | `DuckDB` `Scikit-learn` `SHAP` | [Ver proyecto](./04-sports-scouting-clustering/) |
| **05. Enterprise Data Engineering & ETL Platform** | Plataforma de ingeniería de datos empresariales con pipelines ETL automatizados, procesamiento distribuido de millones de registros, orquestación de procesos, arquitectura Medallion, Data Lake, Data Warehouse y control de calidad de datos. | `Airflow` `PySpark` `PostgreSQL` `MinIO` `Parquet` `dbt` `Great Expectations` `Docker` | [Ver proyecto](./05-enterprise-etl-data-pipeline/) |

---

## 🏗️ Arquitectura de Datos de Referencia

Arquitectura propuesta para los proyectos de ingeniería de datos incluidos en este portafolio.

```mermaid
flowchart TD
    A["Data Sources: APIs, ERP, CSV, JSON, IoT"]
    B["Data Ingestion"]
    C["Bronze Layer - Raw Data"]
    D["Silver Layer - Clean and Validated Data"]
    E["Gold Layer - Business Data"]
    F["Data Warehouse - PostgreSQL"]
    G["Machine Learning and AI"]
    H["FastAPI and Analytics Dashboards"]
    I["Apache Airflow - Workflow Orchestration"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    F --> H
    G --> H
    I -.-> B
    I -.-> D
    I -.-> E
```

### 🔄 Flujo de Procesamiento

1. **Extract:** extracción de información desde diferentes fuentes.
2. **Ingest:** ingesta de datos mediante procesos batch o streaming.
3. **Transform:** limpieza, normalización, transformación y enriquecimiento.
4. **Validate:** control de calidad, integridad y consistencia.
5. **Load:** carga en Data Lake y Data Warehouse.
6. **Analyze:** análisis exploratorio y procesamiento analítico.
7. **Predict:** entrenamiento y evaluación de modelos predictivos.
8. **Serve:** exposición de resultados mediante APIs y dashboards.
9. **Monitor:** monitorización, trazabilidad y gestión de errores.

---

## 🥉 Arquitectura Medallion

| Capa | Descripción |
| :--- | :--- |
| **Bronze** | Almacenamiento de datos originales procedentes de múltiples fuentes. |
| **Silver** | Datos depurados, normalizados, validados y enriquecidos. |
| **Gold** | Datos agregados y optimizados para analítica empresarial, reporting y Machine Learning. |

---

## ⚙️ Buenas Prácticas de Ingeniería

Los proyectos se desarrollarán siguiendo principios de ingeniería de software y arquitectura de datos:

- Arquitecturas modulares y escalables.
- Separación de responsabilidades.
- Procesamiento batch y streaming.
- Pipelines incrementales e idempotentes.
- Gestión de errores y mecanismos de reintento.
- Optimización de consultas y almacenamiento.
- Particionamiento de grandes datasets.
- Validación automatizada de calidad de datos.
- Benchmarking de rendimiento.
- Testing unitario y de integración.
- Logging y observabilidad.
- Seguridad y protección de datos.
- Entornos reproducibles mediante Docker.
- Integración continua mediante GitHub Actions.
- Documentación técnica y decisiones de arquitectura.

---

## 📂 Estructura del Repositorio

```text
big-data-ml-portfolio/
├── 01-erp-demand-churn-prediction/
├── 02-iot-telemetry-anomaly-detection/
├── 03-music-recommendation-engine/
├── 04-sports-scouting-clustering/
├── 05-enterprise-etl-data-pipeline/
└── README.md
```

### Estructura de Referencia por Proyecto

```text
project/
├── src/
├── pipelines/
├── dags/
├── data/
├── notebooks/
├── models/
├── tests/
├── configs/
├── docs/
│   ├── specs/
│   └── adr/
├── .github/workflows/
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

Cada proyecto adaptará esta estructura a sus necesidades y tecnologías.

---

## 📚 Documentación Técnica

Cada proyecto incluirá, según corresponda:

- Descripción del problema y objetivos.
- Arquitectura y diagramas de componentes.
- Especificaciones técnicas (SPEC).
- Architecture Decision Records (ADR).
- Descripción y procedencia de los datasets.
- Documentación de pipelines ETL/ELT.
- Configuración e instalación.
- Métricas de rendimiento.
- Evaluación de modelos predictivos.
- Pruebas automatizadas.
- Resultados, limitaciones y mejoras futuras.

---

## 🔐 Privacidad y Calidad de los Datos

Los proyectos utilizarán datasets públicos o datos sintéticos, evitando la exposición de información personal o confidencial de empresas.

Se priorizarán la trazabilidad, integridad, reproducibilidad y calidad de los datos durante todo su ciclo de vida.

---

## 📖 Cómo Navegar por el Repositorio

Cada proyecto está concebido como un módulo independiente.

1. Accede a la carpeta del proyecto cuando esté disponible.
2. Consulta su archivo `README.md`.
3. Revisa la arquitectura y documentación técnica.
4. Configura las variables de entorno.
5. Ejecuta los servicios mediante Docker Compose o instala las dependencias de Python.
6. Ejecuta los pipelines y las pruebas correspondientes.

---

## 👩‍💻 Sobre la Autora

**Luciana Pinheiro**

Desarrolladora Full Stack y consultora tecnológica con casi cinco años de experiencia profesional en desarrollo de software, sistemas ERP, integración de APIs, automatización de procesos empresariales y gestión de bases de datos.

Especialización en Python, Inteligencia Artificial, Machine Learning, análisis de datos e ingeniería de datos.

---

## 📫 Contacto

- **GitHub:** [@LucPinheiro](https://github.com/LucPinheiro)
- **Portfolio:** [lucpinheiro.github.io](https://lucpinheiro.github.io/)
- **LinkedIn:** [Luciana Pinheiro](https://www.linkedin.com/in/lupinheiroofficial/)

---

**Developed by Luciana Pinheiro | Data Engineering · Big Data · Artificial Intelligence · Machine Learning**
