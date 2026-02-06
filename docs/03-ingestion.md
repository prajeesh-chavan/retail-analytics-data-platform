# Ingestion / Datasets

## BigQuery datasets
- radp_bronze: raw landing
- radp_silver: staging/cleaned
- radp_gold: marts/star schema
- radp_dev: development sandbox

## Commands
bq --location=asia-south1 mk -d retail-analytics-data-platform:radp_bronze
bq --location=asia-south1 mk -d retail-analytics-data-platform:radp_silver
bq --location=asia-south1 mk -d retail-analytics-data-platform:radp_gold
bq --location=asia-south1 mk -d retail-analytics-data-platform:radp_dev
