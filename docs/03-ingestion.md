# Ingestion / Datasets

## BigQuery datasets
- radp_bronze: raw landing
- radp_silver: staging/cleaned
- radp_gold: marts/star schema
- radp_dev: development sandbox

## Commands
bq --location=US mk -d retail-analytics-data-platform:radp_bronze_us
bq --location=US mk -d retail-analytics-data-platform:radp_silver_us
bq --location=US mk -d retail-analytics-data-platform:radp_gold_us
bq --location=US mk -d retail-analytics-data-platform:radp_dev_us
