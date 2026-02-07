# Retail Analytics Data Platform

A production-grade retail analytics data platform built on Google BigQuery with dbt for transformations and Apache Airflow for orchestration. This project demonstrates modern data engineering practices including ELT architecture, data quality testing, CI/CD automation, and comprehensive documentation.

## Overview

This platform transforms raw e-commerce data from Google's public theLook dataset into analytics-ready dimensional models following a medallion architecture (Bronze → Silver → Gold). The implementation showcases industry best practices for building scalable, maintainable, and reliable data pipelines.

## Architecture

**Medallion Architecture:**
- **Bronze Layer**: Raw data from source systems (BigQuery public dataset)
- **Silver Layer**: Cleaned, typed, and tested staging models
- **Gold Layer**: Business-ready dimensional models (star schema)

**Technology Stack:**
- **Data Warehouse**: Google BigQuery
- **Transformation**: dbt (Data Build Tool)
- **Orchestration**: Apache Airflow
- **CI/CD**: GitHub Actions
- **Version Control**: Git

For detailed architecture documentation, see [docs/01-architecture.md](docs/01-architecture.md).

## Project Structure

```
retail-analytics-data-platform/
├── airflow/
│   └── dags/                    # Airflow DAG definitions
├── dbt/
│   └── retail_analytics_dbt/    # dbt project
│       ├── models/
│       │   ├── staging/         # Silver layer models
│       │   └── marts/           # Gold layer models (dims & facts)
│       ├── tests/               # Custom data tests
│       ├── macros/              # Reusable SQL macros
│       └── dbt_project.yml      # dbt configuration
├── docs/                        # Project documentation
│   ├── 00-project-overview.md
│   ├── 01-architecture.md
│   ├── 02-data-model.md
│   ├── 03-ingestion.md
│   ├── 04-transformations-dbt.md
│   ├── 05-orchestration-airflow.md
│   ├── 06-data-quality.md
│   ├── 07-ci-cd.md
│   ├── 08-operational-runbook.md
│   └── decisions/               # Architecture Decision Records (ADRs)
├── scripts/                     # Setup and utility scripts
└── logs/                        # Application logs
```

## Data Model

### Source Data

The platform uses Google's **theLook eCommerce** public dataset, which includes:
- Orders and order items
- Customer information
- Product catalog
- User events and behavior

### Target Schema (Gold Layer)

**Dimensional Model (Star Schema):**

**Facts:**
- `fact_orders`: Order-level metrics and aggregations
- `fact_order_items`: Line item-level transactions

**Dimensions:**
- `dim_customer`: Customer attributes and demographics
- `dim_product`: Product catalog and categorization
- `dim_date`: Date dimension for time-based analysis

For detailed data model documentation, see [docs/02-data-model.md](docs/02-data-model.md).

## Getting Started

### Prerequisites

- Google Cloud Platform account with BigQuery enabled
- Python 3.9 or higher
- dbt installed (`pip install dbt-bigquery`)
- Git
- (Optional) Docker for Airflow

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd retail-analytics-data-platform
   ```

2. **Set up Python environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure GCP credentials**
   ```bash
   gcloud auth application-default login
   # Or set GOOGLE_APPLICATION_CREDENTIALS environment variable
   ```

4. **Create BigQuery datasets**
   ```bash
   bq --location=US mk -d <your-project>:radp_bronze_us
   bq --location=US mk -d <your-project>:radp_silver_us
   bq --location=US mk -d <your-project>:radp_gold_us
   bq --location=US mk -d <your-project>:radp_dev_us
   ```

5. **Configure dbt profile**
   
   Create or update `~/.dbt/profiles.yml`:
   ```yaml
   retail_analytics_dbt:
     target: dev
     outputs:
       dev:
         type: bigquery
         method: oauth
         project: <your-gcp-project-id>
         dataset: radp_silver_us
         threads: 4
         timeout_seconds: 300
   ```

6. **Test dbt connection**
   ```bash
   cd dbt/retail_analytics_dbt
   dbt debug
   ```

### Running dbt Models

```bash
cd dbt/retail_analytics_dbt

# Run all models
dbt run

# Run staging models only
dbt run --select staging

# Run with tests
dbt build

# Generate documentation
dbt docs generate
dbt docs serve
```

## Development Workflow

### Adding a New Model

1. Create SQL model file in appropriate directory
2. Document model in `schema.yml` with description and tests
3. Run and test locally:
   ```bash
   dbt run --select <model_name>
   dbt test --select <model_name>
   ```
4. Review compiled SQL in `target/compiled/`
5. Commit changes with descriptive message
6. Open pull request for review

### Running Tests

```bash
# Run all tests
dbt test

# Run tests for specific model
dbt test --select stg_orders

# Check source freshness
dbt source freshness
```

## Project Milestones

- **v0.1**: BigQuery datasets + dbt initialized - COMPLETE
- **v0.2**: Staging models + tests - COMPLETE
- **v0.3**: Marts (dimensions + facts) - IN PROGRESS
- **v0.4**: Airflow orchestration + backfill - PLANNED
- **v1.0**: Production-ready (docs + CI + runbook) - PLANNED

Current progress: Phase 2 complete, Phase 3 in development.

## Documentation

Comprehensive documentation is available in the `docs/` directory:

- **[Project Overview](docs/00-project-overview.md)**: Goals, deliverables, and milestones
- **[Architecture](docs/01-architecture.md)**: System architecture and design decisions
- **[Data Model](docs/02-data-model.md)**: ERD and schema documentation
- **[Ingestion](docs/03-ingestion.md)**: Data ingestion processes and datasets
- **[Transformations](docs/04-transformations-dbt.md)**: dbt models and transformation logic
- **[Orchestration](docs/05-orchestration-airflow.md)**: Airflow DAGs and scheduling
- **[Data Quality](docs/06-data-quality.md)**: Testing strategy and quality checks
- **[CI/CD](docs/07-ci-cd.md)**: Continuous integration and deployment
- **[Operational Runbook](docs/08-operational-runbook.md)**: Operations and troubleshooting

## Testing Strategy

The platform implements comprehensive data quality testing:

- **Schema Tests**: Not null, unique, relationships, accepted values
- **Source Freshness**: Monitoring data staleness
- **Custom Tests**: Business rule validation
- **Integration Tests**: End-to-end pipeline validation

See [docs/06-data-quality.md](docs/06-data-quality.md) for details.

## CI/CD Pipeline

Automated workflows using GitHub Actions:

- Lint and validate dbt models
- Run dbt tests on pull requests
- Deploy to production on merge to main
- Generate and publish dbt documentation

See [docs/07-ci-cd.md](docs/07-ci-cd.md) for details.

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Code style and standards
- Submitting pull requests
- Reporting issues
- Development workflow

## Architecture Decision Records

Key architectural decisions are documented in [docs/decisions/](docs/decisions/):

- [ADR-0001: Platform Stack](docs/decisions/ADR-0001-platform-stack.md)

## License

[Specify your license here]

## Contact

**Project Maintainer**: Prajeesh Chavan

For questions or support, please reach out to me.

--- 
**Current Version**: v0.2  
**Status**: Active Development
