# Banking Lakehouse Pipeline

A metadata-driven data pipeline that ingests data from a simulated core banking
system into a lakehouse (bronze → silver → gold) using PySpark and Delta Lake,
orchestrated with Airflow.

> 🚧 Work in progress — currently in Phase 1 (source system setup).

## Planned architecture

- **Source:** PostgreSQL in Docker, simulating a core banking system
  (customers, accounts, transactions)
- **Ingestion:** a config-driven PySpark engine with full and incremental loads (MERGE)
- **Storage:** Delta Lake tables in bronze, silver and gold layers
- **Modelling:** star schema with an SCD Type 2 customer dimension
- **Quality:** data quality checks and source-to-target reconciliation
- **Orchestration:** Airflow DAGs generated from metadata
- **CI:** GitHub Actions running Ruff and pytest

## Tech stack

Python 3.12 · uv · PostgreSQL 16 · Docker Compose · PySpark · Delta Lake · Airflow · pytest · Ruff

## Local setup

Prerequisites: Docker, uv, and WSL2/Linux.

```bash
cp .env.example .env          # then fill in your own values
docker compose up -d          # start the Postgres source database
uv sync                       # install Python dependencies
```

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| 1 | Source system: Postgres + banking data generator | In progress |
| 2 | Metadata-driven ingestion engine (bronze → silver) | Planned |
| 3 | Gold layer modelling (SCD2, facts, marts) | Planned |
| 4 | Orchestration (Airflow) + data quality | Planned |
| 5 | Testing, CI, Databricks deployment | Planned |
