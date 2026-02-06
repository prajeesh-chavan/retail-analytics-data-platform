# Retail Analytics Data Platform

## Goal
Build a production-grade ELT + modern data warehouse on BigQuery using dbt + Airflow, with quality gates, documentation, and CI.

## Data Source
theLook eCommerce public dataset in BigQuery.

## Architecture (high level)
Bronze (raw) -> Silver (staging) -> Gold (marts / star schema)

## Deliverables
- Star schema: fact_orders, fact_order_items, dim_customer, dim_product, dim_date
- dbt tests + source freshness checks
- Airflow DAG to run daily
- CI pipeline for dbt build/tests

## Milestones
- v0.1: BigQuery datasets + dbt initialized
- v0.2: staging models + tests
- v0.3: marts (dimensions + facts)
- v0.4: Airflow orchestration + backfill
- v1.0: prod-ready (docs + CI + runbook)
