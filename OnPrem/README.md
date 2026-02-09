# Enterprise Data Platform (Self-Hosted, $0 License Cost)

## The Concept

This project is a blueprint for building a serious data platform without the terrifying monthly bills of Snowflake and Fivetran.

For small businesses and startups, cloud data costs often scale faster than revenue. This architecture flips that model: run standard open-source tools on a single, powerful workstation (or bare-metal server) to get enterprise capabilities for a fixed infrastructure cost.

If you have a $5,000 budget for hardware, you can outperform cloud setups that cost that much every single month.

---

## Architecture Design

The core idea is simple: decouple the processing layers into Docker containers. It’s a standard **ELT (Extract, Load, Transform)** pattern, but you own the entire pipeline.

### 1. Source Layer (External Systems)
I connect to whatever operational tools the business is already using. The architecture handles pretty much anything, but standard connectors include:
* **Core Banking & ERP:** (e.g., NetSuite, SAP, Legacy SQL) for the financial ledgers.
* **CRM:** (e.g., Salesforce, Zendesk) for customer interaction history.
* **App DBs:** Replicas of production Postgres/MySQL databases.

### 2. The Data Platform (Docker Runtime)
This is the engine room. All components run as containers on the host machine.

* **Orchestration (Apache Airflow):**
  * *The Traffic Controller.* It schedules the jobs and manages dependencies (e.g., "Don't run dbt until Airbyte finishes successfully").
  * *Why:* It’s the industry standard and completely free if you self-host. No per-run fees.

* **Ingestion (Airbyte Open Source):**
  * *The Movers.* Connects to 300+ sources and replicates raw data into the warehouse.
  * *Why:* The open-source version eliminates volume-based pricing. Move as much data as you want.

* **Warehouse (PostgreSQL / Citus):**
  * *The Storage.* A unified layer for both raw data (landing zone) and clean data (marts).
  * *Why:* Running on local NVMe storage provides massive I/O performance without transfer fees.

* **Transformation (dbt Core):**
  * *The Logic.* Compiles SQL and Jinja code to clean, test, and model data inside the warehouse.
  * *Why:* We get software engineering best practices (version control, CI/CD) without needing a dbt Cloud seat.

### 3. DataOps & Version Control
* **Git (Self-Hosted GitLab / GitHub):**
  * The single source of truth. All Airflow DAGs and dbt models are version-controlled here. The platform automatically syncs the latest code, enforcing "Infrastructure as Code".

### 4. Consumption Layer
* **BI & Analytics (Metabase):**
  * *Why:* While you *can* use PowerBI or Tableau, Metabase is a fantastic open-source option for a truly zero-license stack.
  * *Role:* Direct JDBC connection to the warehouse for dashboards.

* **AI Context Service (Python / FastAPI):**
  * *Role:* A custom API I built to retrieve relevant context from the warehouse. This grounds LLM responses (RAG), letting employees "chat with their data" safely.

---

## Infrastructure Strategy: The "$5k Server" Hack

This architecture is explicitly designed to run on a **"Bare Metal" Docker Host**. By treating a high-end consumer workstation as a server, you bypass the cloud markup on compute and storage.

### The Recommended Rig (Approx. $5,000)
* **CPU:** Threadripper or high-core count Intel/AMD (32+ Cores) for parallel processing.
* **RAM:** 128GB+ DDR5 (Critical for in-memory processing in Airflow/Postgres).
* **Storage:** 4TB+ NVMe RAID (Ultra-fast I/O for database operations).
* **OS:** Linux (Ubuntu Server) running Docker Compose.

### Remote Access
* **Access:** Users connect secure via **VPN** (WireGuard) or SSH Tunnels.
* **Management:** Use **Portainer** to manage containers via a web UI. It lets non-technical admins restart services or check logs remotely.

---

## Key Design Decisions (ADR)

* **ELT over ETL:** I load raw data first and transform it later (using dbt). This means if logic changes, I can just re-run the transformations historically without re-extracting data from slow source systems.
* **Code-First:** I avoid "Drag-and-Drop" ETL tools. Defining pipelines in Python and SQL ensures the platform is testable, reviewable, and portable.
* **Docker Everything:** Everything is defined in `docker-compose.yaml`. Disaster recovery is effectively just spinning up the containers on a new machine and restoring the Postgres volume.
