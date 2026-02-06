# ADR-0001: Platform Stack

## Context
We need a modern analytics platform using a public dataset and production-style workflow (ELT, tests, docs, orchestration).

## Decision
- Warehouse: BigQuery
- Transformations: dbt (dbt-bigquery)
- Orchestration: Airflow
- CI: GitHub Actions

## Consequences
Pros:
- Public dataset available directly in BigQuery
- Scales well; easy partitioning and incremental models
- dbt enables testing + docs + lineage

Cons:
- Requires GCP credentials and cost awareness
- Need careful separation of dev/prod datasets
