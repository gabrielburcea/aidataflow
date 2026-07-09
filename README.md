# AIDataFlow 🚀

> An open-source Databricks alternative built on a modern, cloud-agnostic data platform stack.

---

## Architecture Overview

```mermaid
graph TB
    subgraph UI["🖥️ Frontend UI"]
        React["React + TypeScript"]
        Monaco["Monaco Editor"]
        Jupyter["JupyterLab UI"]
        Xterm["Xterm.js (Terminal)"]
    end

    subgraph Auth["🔐 Auth & Multi-Tenancy"]
        Keycloak["Keycloak (OAuth2/OIDC)"]
        OPA["OPA (Policy Agent)"]
        Vault["HashiCorp Vault (Secrets)"]
    end

    subgraph Notebooks["💻 Notebook Server"]
        JupyterHub["JupyterHub"]
        Python["Python (IPython)"]
        R["R (IRkernel)"]
        SQL["SQL (SparkSQL/Trino)"]
        PySpark["PySpark"]
        Scala["Scala (Almond)"]
    end

    subgraph Compute["⚙️ Compute Engine"]
        Spark["Apache Spark"]
        K8s["Kubernetes (K8s)"]
        Docker["Docker"]
        Livy["Apache Livy (REST)"]
    end

    subgraph ETL["🔄 ETL / Orchestration"]
        Airflow["Apache Airflow"]
        dbt["dbt (SQL Transforms)"]
        Kafka["Apache Kafka (Streaming)"]
        Flink["Apache Flink"]
    end

    subgraph Storage["🗄️ Storage Layer"]
        DeltaLake["Delta Lake (ACID)"]
        Iceberg["Apache Iceberg"]
        ObjStorage["Object Storage\n(S3 / Blob / GCS)"]
        Hive["Apache Hive Metastore"]
        Postgres["PostgreSQL (Metadata)"]
    end

    subgraph Query["🔍 Query / Warehouse"]
        Trino["Trino / Presto"]
        HiveSQL["Apache Hive SQL"]
        DuckDB["DuckDB"]
    end

    subgraph ML["🤖 Machine Learning"]
        MLflow["MLflow (Experiments & Registry)"]
        Ray["Ray (Distributed Training)"]
        Kubeflow["Kubeflow Pipelines"]
        Feast["Feast (Feature Store)"]
    end

    subgraph Dashboards["📊 Dashboarding"]
        Superset["Apache Superset"]
        Grafana["Grafana (Metrics)"]
        Metabase["Metabase"]
    end

    subgraph Infra["☁️ Infrastructure"]
        Terraform["Terraform (IaC)"]
        Helm["Helm Charts"]
        Prometheus["Prometheus"]
        Nginx["Nginx / Traefik"]
    end

    %% Connections
    UI --> Auth
    UI --> Notebooks
    Auth --> Notebooks
    Auth --> Compute
    Notebooks --> Compute
    Notebooks --> Query
    Compute --> Storage
    ETL --> Compute
    ETL --> Storage
    Query --> Storage
    ML --> Compute
    ML --> Storage
    Dashboards --> Query
    Dashboards --> Storage
    Infra --> Compute
    Infra --> K8s
    K8s --> Compute
```

---

## 🏗️ Core Architecture Layers

### 1. Compute Engine
| Component | Purpose |
|-----------|---------|
| **Apache Spark** | Distributed data processing — the heart of the platform |
| **Kubernetes (K8s)** | Cluster orchestration and autoscaling |
| **Docker** | Containerisation of workloads |
| **Apache Livy** | REST interface to Spark clusters |

### 2. Storage Layer
| Component | Purpose |
|-----------|---------|
| **Delta Lake** | ACID transactions and versioning on object storage |
| **Apache Iceberg** | Alternative open table format |
| **Object Storage** | AWS S3 / Azure Blob / GCS — raw file storage |
| **Apache Hive Metastore** | Metadata catalog for tables and schemas |
| **PostgreSQL** | Metadata database |

### 3. Query / Warehouse Engine
| Component | Purpose |
|-----------|---------|
| **Trino / Presto** | Distributed SQL query engine |
| **Apache Hive** | SQL on Hadoop / object storage |
| **DuckDB** | Lightweight in-process SQL |

---

## 💻 Multi-Language Scripting

| Language | Kernel / Runtime |
|----------|-----------------|
| Python | IPython kernel |
| R | IRkernel |
| SQL | SparkSQL / Trino |
| PySpark | PySpark kernel |
| Scala/Spark | Almond kernel |

**Notebook Server:** JupyterHub — multi-user Jupyter environment (closest open source equivalent to Databricks notebooks)

---

## 📦 Package Management
- **pip + conda** — Python packages (PyPI)
- **renv / CRAN mirror** — R packages
- **Conda environments** — isolated per-user/cluster environments
- **Artifactory / Nexus** — private package registry (mirrors PyPI, CRAN, Maven)

---

## 🔄 ETL / ELT / Orchestration
- **Apache Airflow** — workflow orchestration (equivalent to Databricks Jobs)
- **dbt** — SQL-based transformations
- **Apache Kafka** — real-time streaming ingestion
- **Apache Flink** — stream processing alternative

---

## 🤖 Machine Learning
- **MLflow** — experiment tracking, model registry, deployment
- **Ray** — distributed ML training
- **Kubeflow** — ML pipelines on Kubernetes
- **Feast** — open source feature store

---

## 📊 Dashboarding
- **Apache Superset** — open source BI dashboards (Databricks SQL equivalent)
- **Grafana** — metrics and monitoring dashboards
- **Metabase** — simpler BI alternative

---

## 🖥️ Frontend UI
- **React + TypeScript** — application framework
- **Ant Design / Material UI** — component library
- **Monaco Editor** — code editor (same engine as VS Code and Databricks notebooks)
- **JupyterLab UI components** — notebook rendering
- **Xterm.js** — terminal emulation in browser

---

## 🔐 Auth & Multi-Tenancy
- **Keycloak** — identity provider, OAuth2/OIDC, RBAC
- **OPA (Open Policy Agent)** — fine-grained access control
- **HashiCorp Vault** — secrets management

---

## ☁️ Infrastructure
- **Terraform** — infrastructure as code
- **Kubernetes** — EKS / AKS / GKE or self-hosted
- **Helm Charts** — deploy all services to K8s
- **Prometheus + Grafana** — monitoring
- **Nginx / Traefik** — reverse proxy / load balancer

---

## 🚀 Recommended Open Source Stack to Start With

If you want to build this pragmatically, this gives you **~80% of Databricks in months, not years**:

| Layer | Tool |
|-------|------|
| Notebooks | JupyterHub |
| Compute | Apache Spark on Kubernetes |
| Storage Format | Delta Lake |
| ML Tracking | MLflow |
| Job Scheduling | Apache Airflow |
| Dashboards | Apache Superset |
| Auth | Keycloak |
| SQL Warehouse | Trino |
| Custom UI | React + Monaco Editor |

> 💡 This is essentially what **Astronomer**, **Hex**, and **Coiled** have built as Databricks alternatives.

---

## ⚠️ Reality Check

| Aspect | Detail |
|--------|--------|
| **Team size** | 50–200+ engineers at Databricks to build the full platform |
| **Timeline** | 2–5 years minimum for a production-grade platform |
| **Cost** | Millions in infrastructure + engineering |
| **Simpler alternative** | Use the recommended open source stack above — 80% of Databricks in months |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/gabrielburcea/aidataflow.git
cd aidataflow
```

---

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

---

## License

[MIT](LICENSE)
