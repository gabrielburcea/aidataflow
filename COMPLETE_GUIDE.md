# AIDataFlow — Complete Guide
> Everything you need to know: architecture, costs, services, automation, and how to start.

---

## Table of Contents

1. [The Full Architecture Stack](#1-the-full-architecture-stack)
2. [The Pyramid — Bottom to Top](#2-the-pyramid--bottom-to-top)
3. [What Each Layer Means](#3-what-each-layer-means)
4. [All Services — Free vs Paid](#4-all-services--free-vs-paid)
5. [Where You Pay — Cloud Compute](#5-where-you-pay--cloud-compute)
6. [Cheapest Server Providers](#6-cheapest-server-providers)
7. [Storage Options — S3 vs Blob vs MinIO](#7-storage-options--s3-vs-blob-vs-minio)
8. [MinIO on Hetzner Explained](#8-minio-on-hetzner-explained)
9. [Hetzner + AWS Hybrid — Why Both?](#9-hetzner--aws-hybrid--why-both)
10. [Migration Risks — MinIO to AWS S3 / Azure Blob](#10-migration-risks--minio-to-aws-s3--azure-blob)
11. [Using s3a:// with MinIO](#11-using-s3a-with-minio)
12. [Total Cost — Full Stack on Hetzner + MinIO](#12-total-cost--full-stack-on-hetzner--minio)
13. [Minimal Dev Setup](#13-minimal-dev-setup)
14. [Services to Skip in Dev](#14-services-to-skip-in-dev)
15. [What Is Keycloak?](#15-what-is-keycloak)
16. [What Is Grafana and Prometheus?](#16-what-is-grafana-and-prometheus)
17. [How Databricks Manages Compute](#17-how-databricks-manages-compute)
18. [Total Cost to Build From Scratch](#18-total-cost-to-build-from-scratch)
19. [The Best Starting Order](#19-the-best-starting-order)
20. [Automating Everything](#20-automating-everything)
21. [JupyterHub — Multi-Language Support](#21-jupyterhub--multi-language-support)
22. [Official Documentation — All 25+ Services](#22-official-documentation--all-25-services)

---

## 1. The Full Architecture Stack

### ⚙️ Compute Engine
| Component | Purpose |
|-----------|---------|
| **Apache Spark** | Distributed data processing — the heart of the platform |
| **Kubernetes (K8s)** | Cluster orchestration and autoscaling |
| **Docker** | Containerisation of workloads |
| **Apache Livy** | REST interface to Spark clusters |

### 🗄️ Storage Layer
| Component | Purpose |
|-----------|---------|
| **Delta Lake** | ACID transactions and versioning on object storage |
| **Apache Iceberg** | Alternative open table format |
| **Object Storage** | AWS S3 / Azure Blob / GCS / MinIO — raw file storage |
| **Apache Hive Metastore** | Metadata catalog for tables and schemas |
| **PostgreSQL** | Metadata database |

### 🔍 Query / Warehouse Engine
| Component | Purpose |
|-----------|---------|
| **Trino / Presto** | Distributed SQL query engine |
| **Apache Hive** | SQL on Hadoop / object storage |
| **DuckDB** | Lightweight in-process SQL |

### 💻 Multi-Language Notebooks
| Language | Kernel / Runtime |
|----------|-----------------|
| Python | IPython kernel |
| R | IRkernel |
| SQL | SparkSQL / Trino |
| PySpark | PySpark kernel |
| Scala/Spark | Almond kernel |

**Notebook Server:** JupyterHub — multi-user, language-agnostic notebook environment.

### 📦 Package Management
- **pip + conda** — Python packages (PyPI)
- **renv / CRAN mirror** — R packages
- **Conda environments** — isolated per-user/cluster environments
- **Artifactory / Nexus** — private package registry

### 🔄 ETL / ELT / Orchestration
- **Apache Airflow** — workflow orchestration (equivalent to Databricks Jobs)
- **dbt** — SQL-based transformations
- **Apache Kafka** — real-time streaming ingestion
- **Apache Flink** — stream processing alternative

### 🤖 Machine Learning
- **MLflow** — experiment tracking, model registry, deployment
- **Ray** — distributed ML training
- **Kubeflow** — ML pipelines on Kubernetes
- **Feast** — open source feature store

### 📊 Dashboarding
- **Apache Superset** — open source BI dashboards
- **Grafana** — metrics and monitoring dashboards
- **Metabase** — simpler BI alternative

### 🖥️ Frontend UI
- **React + TypeScript** — application framework
- **Ant Design / Material UI** — component library
- **Monaco Editor** — code editor (same engine as VS Code)
- **JupyterLab UI components** — notebook rendering
- **Xterm.js** — terminal emulation in browser

### 🔐 Auth & Multi-Tenancy
- **Keycloak** — identity provider, OAuth2/OIDC, RBAC, Single Sign-On
- **OPA (Open Policy Agent)** — fine-grained access control
- **HashiCorp Vault** — secrets management

### ☁️ Infrastructure
- **Terraform** — infrastructure as code
- **Kubernetes** — EKS / AKS / GKE or self-hosted
- **Helm Charts** — deploy all services to K8s
- **Prometheus + Grafana** — monitoring
- **Nginx / Traefik** — reverse proxy / load balancer

---

## 2. The Pyramid — Bottom to Top

```
                              ▲
                             /|\
                            / | \
                           /  |  \
                          /  USERS \
                         /──────────\
                        /  FRONTEND   \
                       / React ✅ Free  \
                      / Monaco ✅ Free   \
                     / JupyterLab ✅ Free \
                    /────────────────────────\
                   /      DASHBOARDS           \
                  /  Superset ✅  Grafana ✅    \
                 /  Metabase ✅  All Free        \
                /──────────────────────────────────\
               /        MACHINE LEARNING             \
              /  MLflow ✅  Ray ✅  Kubeflow ✅       \
             /  Feast ✅   All Free                   \
            /────────────────────────────────────────────\
           /         ETL / ORCHESTRATION                   \
          /  Airflow ✅  dbt Core ✅  Kafka ✅  Flink ✅   \
         /  All Free                                        \
        /──────────────────────────────────────────────────────\
       /             QUERY / WAREHOUSE                          \
      /       Trino ✅    DuckDB ✅    Hive SQL ✅              \
     /         All Free                                          \
    /────────────────────────────────────────────────────────────────\
   /                  NOTEBOOKS                                        \
  /    JupyterHub ✅  Python ✅  R ✅  SQL ✅  PySpark ✅  Scala ✅   \
 /     All Free                                                         \
/──────────────────────────────────────────────────────────────────────────\
/                      COMPUTE ENGINE                                        \
/       Spark ✅    Kubernetes ✅    Docker ✅    Livy ✅   All Free         \
/──────────────────────────────────────────────────────────────────────────────\
/                         STORAGE LAYER                                          \
/   Delta Lake ✅  Iceberg ✅  MinIO ✅  Hive Metastore ✅  PostgreSQL ✅       \
/   All Free                                                                      \
/────────────────────────────────────────────────────────────────────────────────────\
/                          SECURITY & AUTH                                             \
/            Keycloak ✅    OPA ✅    HashiCorp Vault ✅    All Free                  \
/────────────────────────────────────────────────────────────────────────────────────────\
/                             INFRASTRUCTURE                                               \
/       Terraform ✅   Helm ✅   Prometheus ✅   Nginx ✅   All Free                     \
/──────────────────────────────────────────────────────────────────────────────────────────────\
/                        PHYSICAL SERVERS (HETZNER)                                             \
/              Node 1 💰£28/mo    Node 2 💰£30/mo    Storage Box 💰£10/mo                     \
────────────────────────────────────────────────────────────────────────────────────────────────
```

---

## 3. What Each Layer Means

| # | Layer | What It Is | Analogy |
|---|-------|-----------|---------|
| 1 | **Physical Servers** | Hetzner VMs — raw CPU, RAM, disk you rent | The ground your building sits on |
| 2 | **Infrastructure** | Terraform, Helm, Nginx — automates and connects everything | The building's foundations and pipes |
| 3 | **Security & Auth** | Keycloak, OPA, Vault — who can access what | The doors, locks, and security system |
| 4 | **Storage Layer** | MinIO, Delta Lake, Postgres — where all data lives forever | The filing cabinets and warehouse |
| 5 | **Compute Engine** | Spark, K8s, Docker — where data gets processed | The factory floor and machines |
| 6 | **Notebooks** | JupyterHub — where humans write code and interact | The desks where people sit and work |
| 7 | **Query Engine** | Trino, DuckDB — ask questions of your data in SQL | The search engine for your warehouse |
| 8 | **ETL / Orchestration** | Airflow, dbt, Kafka — move and transform data automatically | The conveyor belts and assembly lines |
| 9 | **Machine Learning** | MLflow, Ray, Kubeflow — train and track models | The R&D lab |
| 10 | **Dashboards** | Superset, Grafana — visualise results for users | The display screens and reports |
| 11 | **Frontend** | React, Monaco Editor — the custom UI your users see | The reception and showroom |
| 12 | **Users** | The people using your platform | Your customers |

> **Golden Rule: You cannot build layer 5 without layer 4 working. Always build bottom → up. Never skip a layer.**

---

## 4. All Services — Free vs Paid

### The One-Line Summary
> **Every single piece of software = £0. The only thing you pay for = the Hetzner servers.**

| Layer | Software Cost | You Pay |
|-------|--------------|---------|
| Frontend (React, Monaco, JupyterLab) | ✅ Free | Your dev time |
| Dashboards (Superset, Grafana, Metabase) | ✅ Free | Your dev time |
| Machine Learning (MLflow, Ray, Kubeflow, Feast) | ✅ Free | Your dev time |
| ETL / Orchestration (Airflow, dbt, Kafka, Flink) | ✅ Free | Your dev time |
| Query Engine (Trino, DuckDB, Hive) | ✅ Free | Your dev time |
| Notebooks (JupyterHub + all kernels) | ✅ Free | Your dev time |
| Compute Engine (Spark, K8s, Docker, Livy) | ✅ Free | Your dev time |
| Storage Layer (Delta Lake, MinIO, Postgres) | ✅ Free | Your dev time |
| Security & Auth (Keycloak, OPA, Vault) | ✅ Free | Your dev time |
| Infrastructure (Terraform, Helm, Prometheus, Nginx) | ✅ Free | Your dev time |
| **Hetzner servers** | 💰 **£68/mo** | **Only real bill** |

### ⚠️ Watch Out For Paid Tiers (Use the Free Core Instead)
| Paid Version (avoid) | Free Version (use this) |
|----------------------|------------------------|
| dbt Cloud | **dbt Core** ✅ |
| Confluent Kafka | **Apache Kafka** ✅ |
| Astronomer | **Apache Airflow** ✅ |
| Databricks | **AIDataFlow** ✅ |

---

## 5. Where You Pay — Cloud Compute

You pay **one of these providers** directly for the servers:

### The Big 3 (More Expensive)
| Provider | Service | Notes |
|----------|---------|-------|
| **AWS** | EC2 + EKS | Most mature, most Spark tooling built for it |
| **Microsoft Azure** | Azure VMs + AKS | Best if already in Microsoft ecosystem |
| **Google Cloud (GCP)** | GCE + GKE | Best Kubernetes experience |

### Cheaper Alternatives (Best for Starting Out)
| Provider | Notes | Cost vs AWS |
|----------|-------|------------|
| **Hetzner** 🇩🇪 | Best price/performance, very reliable | 5–10× cheaper |
| **OVHcloud** 🇫🇷 | European, GDPR-friendly | 3–5× cheaper |
| **Contabo** 🇩🇪 | Very cheap VPS | 4–6× cheaper |
| **DigitalOcean** 🇺🇸 | Developer-friendly | 2–3× cheaper |

### How Billing Works
```
You → Sign up with Hetzner/AWS → They bill your credit card monthly
```
- Billed **per hour** for every VM running
- Set **spending alerts** so you never get a surprise bill
- Most offer **free credits** to start (AWS $300, GCP $300, Azure $200)

---

## 6. Cheapest Server Providers

### Same Spec Comparison — 8 CPU / 32GB RAM

| Provider | Monthly Cost |
|----------|-------------|
| **Hetzner** | **£25–35** ← Best value |
| **Contabo** | £30–40 |
| **OVHcloud** | £40–60 |
| **DigitalOcean** | £80–100 |
| **AWS EC2 (m5.2xlarge)** | £200–280 |

### Recommendation by Stage
| Stage | Provider | Why |
|-------|----------|-----|
| **Building / Dev** | **Hetzner** | Cheapest, reliable, good UI |
| **Beta / Early users** | **Hetzner or OVHcloud** | Scale cheaply |
| **Production at scale** | **AWS + Hetzner hybrid** | AWS for storage, Hetzner for compute |

---

## 7. Storage Options — S3 vs Blob vs MinIO

### What They All Are
AWS S3, Azure Blob Storage, and MinIO are all **object storage** — the same concept, different brands/providers. Delta Lake, Spark, Airflow, and dbt all work with all three.

### Price Comparison (per TB/month — Hot/Active tier)

| Storage | Tier | Cost per TB/month |
|---------|------|------------------|
| **MinIO on Hetzner** | Always available | **£3.49** ← Cheapest |
| **Azure Blob Cool** | Infrequent access | £8 |
| **AWS S3 Standard-IA** | Infrequent access | £11 |
| **Azure Blob Hot** | Frequent access | £16 |
| **AWS S3 Standard** | Frequent access | £19 |

### Azure Blob Archive vs AWS Glacier (Cold/Backup only)
| Storage | Cost per TB/month | Catch |
|---------|------------------|-------|
| **Azure Blob Archive** | ~£0.90 | 15–180 hours to read back — NOT for live data |
| **AWS S3 Glacier Deep Archive** | ~£3.20 | Same — archive only |

> ⚠️ **Archive tier cannot be queried directly by Spark.** For live Delta Lake tables you need Hot or Cool tier.

### Real Example — 10TB stored, 1TB egress/month
| | AWS S3 | Azure Blob | MinIO Hetzner |
|-|--------|-----------|--------------|
| Storage | £190 | £160 | £35 |
| Egress | £72 | £63 | £0 |
| **Total** | **£262** | **£223** | **£35** |

---

## 8. MinIO on Hetzner Explained

**MinIO** is free, open source software that turns any server's hard disk into an S3-compatible object storage system.

```
Your Hetzner Server (hard disk)
        +
MinIO software installed on it (free)
        =
Your own private S3 — same API, same behaviour, fraction of the cost
```

### The Lemonade Stand Analogy 🍋
| Option | What It Is | Cost |
|--------|-----------|------|
| **AWS S3** | Renting Amazon's fridge | £19/TB/month |
| **Azure Blob** | Renting Microsoft's fridge | £16/TB/month |
| **MinIO on Hetzner** | Buying a cheap fridge and running it yourself | £3.50/TB/month |

### Hetzner Storage Prices
| Product | Storage | Monthly Cost |
|---------|---------|-------------|
| Storage Box BX11 | 1 TB | £3.49 |
| Storage Box BX21 | 2 TB | £5.99 |
| Storage Box BX31 | 5 TB | £10.49 |
| Storage Box BX41 | 10 TB | £18.99 |

### Trade-off
| | AWS S3 | MinIO on Hetzner |
|-|--------|-----------------|
| **Cost** | £19/TB | £3.50/TB |
| **Setup** | Zero — just works | You install + manage it |
| **Reliability** | Amazon manages 24/7 | You are responsible |
| **Scaling** | Infinite, automatic | Add more disks manually |
| **Works with Spark/Delta Lake** | ✅ | ✅ |

---

## 9. Hetzner + AWS Hybrid — Why Both?

### The Lemonade Stand Analogy Again 🍋

| | Restaurant | AIDataFlow |
|-|------------|-----------|
| **Building & kitchen** | Landlord (you rent it) | AWS/Azure/GCP VMs (you rent them) |
| **Kitchen manager** | Head chef organising staff | Kubernetes |
| **Cooking equipment** | Ovens, pots | Docker containers |
| **Chef doing the work** | The actual cook | Apache Spark |
| **Waiter taking orders** | Waiter | Apache Livy (REST API) |

### Why Split?
```
❌ All AWS:    Amazing storage + expensive compute = HIGH BILL
❌ All Hetzner: Cheap compute + basic storage = RISK losing data
✅ Hybrid:     Cheap Hetzner compute + AWS S3 storage = CHEAP + SAFE
```

| Job | Who Does It | Why |
|-----|------------|-----|
| **Running Spark** (heavy CPU) | **Hetzner** | Any cheap server does this fine |
| **Storing your data forever** (S3) | **AWS** | AWS S3 has never lost a file in its history |
| **Your database** (Postgres/RDS) | **AWS** | Automatic backups, failover |

### The Money Saving
Running 10 Spark nodes for a month:
| Option | Cost |
|--------|------|
| All on AWS | £2,000–3,000/mo |
| Compute on Hetzner + S3/RDS on AWS | £400–600/mo |
| **Saving** | **~£1,500–2,500/mo** |

> **Compute = muscle = use the cheapest muscle (Hetzner)**
> **Storage/Database = your precious data = use the most reliable safe (AWS)**

---

## 10. Migration Risks — MinIO to AWS S3 / Azure Blob

### ✅ What's Easy
MinIO uses the same S3 API — changing providers is mostly just a config change:

```python
# MinIO today
spark.conf.set("fs.s3a.endpoint", "http://your-hetzner-ip:9000")

# AWS S3 tomorrow — only this line changes
spark.conf.set("fs.s3a.endpoint", "https://s3.amazonaws.com")
```

### ⚠️ Real Challenges

| Challenge | Detail |
|-----------|--------|
| **Data migration** | Moving TBs takes hours/days (Hetzner egress is free so no cost, but downtime risk) |
| **Credentials everywhere** | Must find and update every env var, K8s secret, Airflow connection |
| **Delta Lake table paths** | Metadata stores absolute MinIO paths — must rewrite or recreate tables |
| **Network latency** | Spark on Hetzner + S3 on AWS adds 10–50ms latency per request |
| **Sudden cost jump** | 50TB on MinIO = £175/mo → AWS S3 = £950/mo overnight |

### How to Avoid Problems (Do This From Day 1)
| Practice | Why |
|----------|-----|
| Never hardcode MinIO endpoint — use env variables | Swap to S3 by changing one env var |
| Use `s3a://` paths everywhere (not `minio://`) | Same path format as AWS S3 |
| Abstract storage config into Terraform | One place to update |
| Use bucket names that work on both (`aidataflow-prod`) | Works on MinIO and S3 |
| Test on AWS S3 occasionally | Catches issues early |

---

## 11. Using s3a:// with MinIO

**`s3a://` is not AWS-specific.** It is just a file system driver that speaks the S3 API language. MinIO also speaks the S3 API, so it works perfectly.

```python
# Spark config pointing at MinIO using s3a:// — works perfectly
spark.conf.set("fs.s3a.endpoint", "http://your-hetzner-ip:9000")
spark.conf.set("fs.s3a.access.key", "minioadmin")
spark.conf.set("fs.s3a.secret.key", "minioadmin")
spark.conf.set("fs.s3a.path.style.access", "true")

# Write Delta Lake table to MinIO
df.write.format("delta").save("s3a://my-bucket/tables/users")

# Read it back
df = spark.read.format("delta").load("s3a://my-bucket/tables/users")
```

When you migrate to AWS S3 later — **only the config changes, not the paths:**

```python
# Same paths, just different endpoint
spark.conf.set("fs.s3a.endpoint", "https://s3.amazonaws.com")  # ← only this changes
spark.conf.set("fs.s3a.access.key", "your-aws-key")
spark.conf.set("fs.s3a.secret.key", "your-aws-secret")

# Exact same path still works
df = spark.read.format("delta").load("s3a://my-bucket/tables/users")
```

> `s3a://` is like saying **"speak English"**. MinIO and AWS S3 both speak English.

---

## 12. Total Cost — Full Stack on Hetzner + MinIO

### Dev / Solo Developer

| Server | What Runs On It | Hetzner Plan | Monthly |
|--------|----------------|-------------|---------|
| Node 1 — Master | K8s + JupyterHub + Keycloak + Airflow + MLflow + Trino + Superset | CX42 (8CPU/32GB) | £28 |
| Node 2 — Spark | Spark + 1 worker + dbt + Ray | CCX23 (8CPU/32GB) | £30 |
| Node 3 — Storage | MinIO + PostgreSQL + Grafana + Prometheus | CX32 + 1TB Storage Box | £20 |
| **Total** | | | **£78/month** |

### Cost at Each Stage

| Stage | Users | Monthly | Annual |
|-------|-------|---------|--------|
| **Dev / Build** | Just you | **£60–80** | **£720–960** |
| **Beta** | 10–50 users | £250–350 | £3,000–4,200 |
| **Early Production** | 50–200 users | £800–2,000 | £9,600–24,000 |
| **Scale** | 200–1,000 users | £3,000–10,000 | £36,000–120,000 |

> As you scale, costs rise only because you add more Spark worker nodes (£30/node). The software never costs more.

---

## 13. Minimal Dev Setup

### The 7 Services You Actually Need to Start

```
Docker + Kubernetes (K3s)
        +
Apache Spark
        +
JupyterHub (Python, R, SQL, PySpark, Scala)
        +
Delta Lake + MinIO
        +
PostgreSQL
```

### Servers for Minimal Setup

| Server | What Runs On It | Monthly |
|--------|----------------|---------|
| Node 1 | K8s + JupyterHub + Postgres | £20 |
| Node 2 | Spark | £30 |
| Node 3 | MinIO storage | £10 |
| **Total** | | **~£60/month** |

---

## 14. Services to Skip in Dev

| Service | Skip in Dev? | When to Add |
|---------|-------------|------------|
| **Grafana + Prometheus** | ❌ Skip | When you have beta users |
| **Apache Kafka** | ❌ Skip | Only for real-time streaming |
| **Apache Flink** | ❌ Skip | Streaming only |
| **Ray** | ❌ Skip | Distributed ML at scale only |
| **Kubeflow** | ❌ Skip | Heavy ML pipelines — overkill |
| **Feast** | ❌ Skip | Feature store — ML scale only |
| **Metabase / Superset** | ❌ Skip | Add when users need dashboards |
| **Apache Iceberg** | ❌ Skip | Delta Lake is enough |
| **Apache Livy** | ❌ Skip | Only for external REST access to Spark |
| **OPA** | ❌ Skip | Fine-grained access control — overkill for dev |
| **HashiCorp Vault** | ❌ Skip | Use K8s secrets for now |
| **Keycloak** | ❌ Skip (solo) | Add when a second person needs access |
| **Trino** | Add Phase 2 | When you need fast SQL across large datasets |
| **Airflow** | Add Phase 2 | When you have scheduled jobs |
| **MLflow** | Add Phase 2 | When you start ML experiments |
| **dbt** | Add Phase 2 | When you have SQL transformation pipelines |

---

## 15. What Is Keycloak?

Keycloak is your **login and identity system** — the "Sign in with Google" button, but one you own.

### Without Keycloak
```
User → JupyterHub   → login again
User → Airflow      → login again
User → Superset     → login again
User → MLflow       → login again
```

### With Keycloak (Single Sign-On)
```
User logs in ONCE to Keycloak
        ↓
Automatically signed into everything ✅
```

### What It Does
| Feature | What It Means |
|---------|--------------|
| **Single Sign-On** | Log in once, access everything |
| **User management** | Create/delete users, reset passwords |
| **Roles** | User A is "admin", User B is "read only" |
| **Social login** | "Sign in with Google/GitHub" |
| **MFA** | Two-factor authentication |

### Analogy
> Keycloak is the **security desk at a hotel.** You check in once at the front desk and get a key card. That key card opens your room, the gym, the pool — everything. You don't check in separately at each door.

### Do You Need It in Dev?
| Situation | Need Keycloak? |
|-----------|---------------|
| Just you, solo dev | ❌ Each service has its own basic login |
| 2–3 team members | ✅ Worth setting up |
| Beta users onboarding | ✅ Essential |

---

## 16. What Is Grafana and Prometheus?

They work as a **pair** — Prometheus collects data, Grafana displays it.

### Prometheus — The Data Collector
Every 15 seconds it asks each server:
- How much CPU are you using?
- How much RAM is free?
- How many Spark jobs are running?
- Is JupyterHub responding?
- How full is MinIO?

Then stores all answers in a time-series database.

### Grafana — The Dashboard
Draws everything Prometheus collected as charts:
- CPU usage over time → Line chart
- RAM usage → Gauge
- Spark jobs running → Counter
- MinIO disk space left → Bar chart
- Services up/down → Green/Red status

### Analogy
| | Real World | AIDataFlow |
|-|-----------|-----------|
| **Prometheus** | Car dashboard sensors (speed, fuel, temp) | Collects CPU, RAM, disk metrics |
| **Grafana** | The actual dashboard display | Shows it all as pretty charts |

### Do You Need Them?
| Phase | Need? |
|-------|-------|
| Building / dev | ❌ Not really |
| Beta with real users | ✅ Yes |
| Production | ✅ Essential |

---

## 17. How Databricks Manages Compute

Databricks doesn't run its own hardware — **it runs on top of AWS/Azure/GCP.**

```
Your Code → Databricks Control Plane → AWS/Azure/GCP VMs → Spark
```

- **Control Plane** — Databricks owns this (their SaaS layer, notebooks, UI)
- **Data Plane** — runs **in YOUR cloud account** (VMs billed by AWS directly)
- Databricks charges a **DBU (Databricks Unit)** fee **on top** of your cloud VM cost

### The Key Insight
> Databricks charges you **~2–5× your raw cloud VM cost** in DBU fees on top of AWS/Azure bill.
>
> By building your own stack you **eliminate the DBU markup entirely** — but pay with engineering time instead.

### Techniques to Keep Costs Low (Used by Databricks, Available to You)
| Technique | Saving |
|-----------|--------|
| **Autoscaling** — K8s scales nodes up/down | 40–70% |
| **Spot/Preemptible instances** — same hardware, 60–90% cheaper | Huge |
| **Cluster sleep/termination** — shut down idle clusters | 30–50% |
| **Graviton/ARM nodes** — AWS Graviton 20–40% cheaper | Significant |
| **Reserved instances** — commit 1–3 years | 40–60% |

---

## 18. Total Cost to Build From Scratch

### Engineering Cost (The Biggest Cost)

| Phase | What Gets Built | Time | Cost (£600/day market rate) |
|-------|----------------|------|------------------------------|
| Phase 1 | JupyterHub + Spark + K8s | 2–3 months | £24,000–£54,000 |
| Phase 2 | Delta Lake + Trino + MLflow | 2–3 months | £48,000–£108,000 |
| Phase 3 | Airflow + Keycloak + Auth | 2–3 months | £48,000–£108,000 |
| Phase 4 | React UI + Monaco + Superset | 3–4 months | £72,000–£144,000 |
| Phase 5 | Security, monitoring, docs | 2–3 months | £48,000–£108,000 |

| Scenario | Cost |
|----------|------|
| **Solo developer (you)** | £0 in salary, **12–18 months** of your time |
| **Small team (3 engineers)** | £240,000–£520,000 |
| **Startup team (5–8 engineers)** | £500,000–£1,200,000 |

### Grand Total Year 1

| Scenario | Engineering | Infrastructure | **Total Year 1** |
|----------|-------------|---------------|-----------------|
| **Solo / bootstrapped** | £0 (your time) | £960 | **~£1,000** |
| **Small startup (3 devs)** | £400,000 | £7,200 | **~£407,000** |
| **Funded startup (6 devs)** | £900,000 | £24,000 | **~£924,000** |

### Reality Check
> Databricks raised **$3.5 billion** and had **hundreds of engineers** for 5+ years before it was production-grade.

### Smartest Path — Don't Build Everything
```
JupyterHub (exists) + Spark (exists) + Delta Lake (exists) + Airflow (exists)
        ↓
Build ONLY: thin React UI + Keycloak auth
        ↓
Cost: 2–3 months solo, ~£960–2,000 infrastructure year 1
```

---

## 19. The Best Starting Order

### Week-by-Week Plan

#### Week 1 — Rent Servers & Install Kubernetes
```
1. Create Hetzner account → hetzner.com
2. Rent 2 servers (Node 1 CX42 £28 + Node 2 CCX23 £30)
3. Install K3s (lightweight Kubernetes — easier than full K8s)
4. Install Helm (package manager for K8s)
```
✅ End of Week 1: **Running Kubernetes cluster**

#### Week 2 — Add Storage
```
5. Rent Hetzner Storage Box (£10)
6. Install MinIO on it
7. Install PostgreSQL on Node 1
8. Create your first Delta Lake bucket in MinIO
```
✅ End of Week 2: **Working storage layer**

#### Week 3 — Add Spark + Notebooks
```
9. Deploy Spark on K8s via Helm chart
10. Deploy JupyterHub on K8s via Helm chart (Zero to JupyterHub)
11. Connect JupyterHub → Spark
12. Write your first PySpark notebook reading from MinIO
```
✅ End of Week 3: **Working Databricks-like notebook experience**

### Phase Roadmap

| Phase | You Add | Duration |
|-------|---------|----------|
| **Phase 1** | K8s + JupyterHub + Spark | 4–6 weeks |
| **Phase 2** | Delta Lake + Trino + MLflow | 4–6 weeks |
| **Phase 3** | Airflow + Keycloak + dbt | 4–6 weeks |
| **Phase 4** | React UI + Monaco Editor | 6–10 weeks |
| **Phase 5** | Superset + Grafana + monitoring | 2–4 weeks |

> **Golden Rule: Don't configure service number 2 until service number 1 is working.**

---

## 20. Automating Everything

Use **Terraform + Helm + a deploy script** so you run one command and the entire platform spins up.

### The 3-Layer Automation Stack
```
Layer 1: Terraform     → creates the Hetzner servers
Layer 2: Ansible/Shell → installs K3s + tools on those servers
Layer 3: Helm          → deploys all services onto Kubernetes
```

### Project Folder Structure
```
aidataflow/
├── terraform/
│   ├── main.tf          # creates Hetzner servers
│   ├── variables.tf     # server sizes, region, names
│   └── outputs.tf       # server IPs
│
├── ansible/
│   ├── install-k3s.yml  # installs K3s on servers
│   └── install-helm.yml # installs Helm
│
├── helm/
│   ├── minio/
│   │   └── values.yaml  # MinIO config
│   ├── spark/
│   │   └── values.yaml  # Spark config
│   ├── jupyterhub/
│   │   └── values.yaml  # JupyterHub config
│   └── postgres/
│       └── values.yaml  # PostgreSQL config
│
└── scripts/
    └── deploy.sh        # runs everything in order
```

### The One Deploy Script
```bash
# scripts/deploy.sh

# Step 1 — Create servers on Hetzner
terraform -chdir=terraform apply -auto-approve

# Step 2 — Install K3s on those servers
ansible-playbook ansible/install-k3s.yml

# Step 3 — Deploy all services via Helm
helm install minio helm/minio -f helm/minio/values.yaml
helm install postgres helm/postgres -f helm/postgres/values.yaml
helm install spark helm/spark -f helm/spark/values.yaml
helm install jupyterhub helm/jupyterhub -f helm/jupyterhub/values.yaml
```

### To Destroy and Rebuild From Scratch
```bash
terraform destroy   # deletes all Hetzner servers
./scripts/deploy.sh # rebuilds everything fresh in ~15 minutes
```

### Tools Needed
| Tool | Purpose | Link |
|------|---------|------|
| **Terraform** | Creates Hetzner VMs | [developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform/install) |
| **Helm** | Deploys services to K8s | [helm.sh](https://helm.sh/docs/intro/install/) |
| **kubectl** | Talks to your K8s cluster | [kubernetes.io](https://kubernetes.io/docs/tasks/tools/) |
| **Ansible** (optional) | Configures servers | [docs.ansible.com](https://docs.ansible.com) |

> All free. All open source. Every config lives in your Git repo — broke something? `git revert` + redeploy.

---

## 21. JupyterHub — Multi-Language Support

JupyterHub is **not Python-only**. It supports all languages through **kernels**.

```
JupyterHub (the server)
        ↓
When you create a new notebook, you pick a kernel:
        ↓
┌─────────────────────────────────────┐
│  Select Kernel:                     │
│  ○ Python 3 (IPython)               │
│  ○ R (IRkernel)                     │
│  ○ PySpark                          │
│  ○ SQL (SparkSQL / Trino)           │
│  ○ Scala (Almond)                   │
└─────────────────────────────────────┘
```

### What You Install Per Kernel
| Language | Kernel Package | Install |
|----------|---------------|---------|
| **Python** | `ipykernel` | `pip install ipykernel` — default |
| **R** | `IRkernel` | `install.packages('IRkernel')` in R |
| **PySpark** | `pyspark` + `ipykernel` | `pip install pyspark` |
| **SQL** | `jupysql` | `pip install jupysql` |
| **Scala** | `almond` | Separate Almond installer |

> Python just happens to be the default. R, SQL, PySpark and Scala are all first-class citizens.

---

## 22. Official Documentation — All 25+ Services

### ⚙️ Compute Engine
| Service | Docs | GitHub |
|---------|------|--------|
| **Apache Spark** | [spark.apache.org/docs](https://spark.apache.org/docs/latest/) | [apache/spark](https://github.com/apache/spark) |
| **Kubernetes** | [kubernetes.io/docs](https://kubernetes.io/docs/home/) | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) |
| **Docker** | [docs.docker.com](https://docs.docker.com) | [docker/docker-ce](https://github.com/docker/docker-ce) |
| **Apache Livy** | [livy.apache.org](https://livy.apache.org/get-started/) | [apache/incubator-livy](https://github.com/apache/incubator-livy) |

### 🗄️ Storage Layer
| Service | Docs | GitHub |
|---------|------|--------|
| **Delta Lake** | [docs.delta.io](https://docs.delta.io/latest/index.html) | [delta-io/delta](https://github.com/delta-io/delta) |
| **Apache Iceberg** | [iceberg.apache.org/docs](https://iceberg.apache.org/docs/latest/) | [apache/iceberg](https://github.com/apache/iceberg) |
| **MinIO** | [min.io/docs](https://min.io/docs/minio/linux/index.html) | [minio/minio](https://github.com/minio/minio) |
| **Apache Hive** | [hive.apache.org](https://cwiki.apache.org/confluence/display/Hive) | [apache/hive](https://github.com/apache/hive) |
| **PostgreSQL** | [postgresql.org/docs](https://www.postgresql.org/docs/) | [postgres/postgres](https://github.com/postgres/postgres) |

### 🔍 Query Engine
| Service | Docs | GitHub |
|---------|------|--------|
| **Trino** | [trino.io/docs](https://trino.io/docs/current/) | [trinodb/trino](https://github.com/trinodb/trino) |
| **DuckDB** | [duckdb.org/docs](https://duckdb.org/docs/) | [duckdb/duckdb](https://github.com/duckdb/duckdb) |

### 💻 Notebooks
| Service | Docs | GitHub |
|---------|------|--------|
| **JupyterHub** | [jupyterhub.readthedocs.io](https://jupyterhub.readthedocs.io/en/stable/) | [jupyterhub/jupyterhub](https://github.com/jupyterhub/jupyterhub) |
| **JupyterHub on K8s** | [z2jh.jupyter.org](https://z2jh.jupyter.org/en/stable/) | [jupyterhub/zero-to-jupyterhub-k8s](https://github.com/jupyterhub/zero-to-jupyterhub-k8s) |

### 🔄 ETL / Orchestration
| Service | Docs | GitHub |
|---------|------|--------|
| **Apache Airflow** | [airflow.apache.org/docs](https://airflow.apache.org/docs/apache-airflow/stable/) | [apache/airflow](https://github.com/apache/airflow) |
| **dbt Core** | [docs.getdbt.com](https://docs.getdbt.com/docs/introduction) | [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) |
| **Apache Kafka** | [kafka.apache.org/documentation](https://kafka.apache.org/documentation/) | [apache/kafka](https://github.com/apache/kafka) |
| **Apache Flink** | [nightlies.apache.org/flink/flink-docs-stable](https://nightlies.apache.org/flink/flink-docs-stable/) | [apache/flink](https://github.com/apache/flink) |

### 🤖 Machine Learning
| Service | Docs | GitHub |
|---------|------|--------|
| **MLflow** | [mlflow.org/docs](https://mlflow.org/docs/latest/index.html) | [mlflow/mlflow](https://github.com/mlflow/mlflow) |
| **Ray** | [docs.ray.io](https://docs.ray.io/en/latest/) | [ray-project/ray](https://github.com/ray-project/ray) |
| **Kubeflow** | [kubeflow.org/docs](https://www.kubeflow.org/docs/) | [kubeflow/kubeflow](https://github.com/kubeflow/kubeflow) |
| **Feast** | [docs.feast.dev](https://docs.feast.dev) | [feast-dev/feast](https://github.com/feast-dev/feast) |

### 📊 Dashboarding
| Service | Docs | GitHub |
|---------|------|--------|
| **Apache Superset** | [superset.apache.org/docs](https://superset.apache.org/docs/intro) | [apache/superset](https://github.com/apache/superset) |
| **Grafana** | [grafana.com/docs](https://grafana.com/docs/grafana/latest/) | [grafana/grafana](https://github.com/grafana/grafana) |
| **Metabase** | [metabase.com/docs](https://www.metabase.com/docs/latest/) | [metabase/metabase](https://github.com/metabase/metabase) |

### 🔐 Auth & Security
| Service | Docs | GitHub |
|---------|------|--------|
| **Keycloak** | [keycloak.org/documentation](https://www.keycloak.org/documentation) | [keycloak/keycloak](https://github.com/keycloak/keycloak) |
| **OPA** | [openpolicyagent.org/docs](https://www.openpolicyagent.org/docs/latest/) | [open-policy-agent/opa](https://github.com/open-policy-agent/opa) |
| **HashiCorp Vault** | [developer.hashicorp.com/vault/docs](https://developer.hashicorp.com/vault/docs) | [hashicorp/vault](https://github.com/hashicorp/vault) |

### ☁️ Infrastructure
| Service | Docs | GitHub |
|---------|------|--------|
| **Terraform** | [developer.hashicorp.com/terraform/docs](https://developer.hashicorp.com/terraform/docs) | [hashicorp/terraform](https://github.com/hashicorp/terraform) |
| **Helm** | [helm.sh/docs](https://helm.sh/docs/) | [helm/helm](https://github.com/helm/helm) |
| **Prometheus** | [prometheus.io/docs](https://prometheus.io/docs/introduction/overview/) | [prometheus/prometheus](https://github.com/prometheus/prometheus) |
| **Nginx** | [nginx.org/en/docs](https://nginx.org/en/docs/) | [nginx/nginx](https://github.com/nginx/nginx) |

### 💡 Best Learning Resources
| Resource | What It's Good For |
|----------|--------------------|
| Official docs (links above) | Reference — how specific config options work |
| GitHub README of each repo | Quickstart — fastest way to get running |
| **Helm Hub** [artifacthub.io](https://artifacthub.io) | Pre-built Helm charts — deploy any service to K8s in minutes |
| **Awesome Data Engineering** [github.com/igorbarinov/awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering) | Curated list of all data tools |

---

*This document covers the complete AIDataFlow architecture conversation — from concepts and costs to implementation order and automation.*
