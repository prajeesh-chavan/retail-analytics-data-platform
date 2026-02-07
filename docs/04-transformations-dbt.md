# 04 - Data Transformations (dbt)

## Overview

This document describes the dbt (Data Build Tool) transformations implemented in the Retail Analytics Data Platform. dbt is used to transform raw data from the source system into clean, tested, and documented analytics-ready datasets.

## Table of Contents

- [dbt Project Structure](#dbt-project-structure)
- [Project Configuration](#project-configuration)
- [Source Data](#source-data)
- [Staging Models](#staging-models)
- [Data Quality & Testing](#data-quality--testing)
- [Model Materialization Strategy](#model-materialization-strategy)
- [Development Workflow](#development-workflow)
- [Running dbt](#running-dbt)
- [Best Practices](#best-practices)

## dbt Project Structure

```
dbt/retail_analytics_dbt/
├── dbt_project.yml          # Project configuration
├── models/
│   ├── sources.yml          # Source definitions
│   ├── staging/             # Staging layer models
│   │   ├── schema.yml       # Model documentation & tests
│   │   ├── stg_orders.sql
│   │   ├── stg_users.sql
│   │   ├── stg_products.sql
│   │   └── stg_order_items.sql
│   └── example/             # Example models (can be removed)
├── macros/                  # Custom macros and functions
├── tests/                   # Custom data tests
├── seeds/                   # CSV reference data
├── snapshots/               # Slowly changing dimensions
├── analyses/                # Ad-hoc analytical queries
└── target/                  # Compiled SQL and artifacts
```

## Project Configuration

### dbt_project.yml

The project is configured with the following key settings:

```yaml
name: 'retail_analytics_dbt'
version: '1.0.0'
profile: 'retail_analytics_dbt'
```

**Key Paths:**
- `model-paths`: ["models"]
- `test-paths`: ["tests"]
- `seed-paths`: ["seeds"]
- `macro-paths`: ["macros"]
- `snapshot-paths`: ["snapshots"]

**Model Configuration:**
- Example models are materialized as views (default)
- Staging models inherit project defaults
- Can be overridden per model using `{{ config() }}` macro

### Profile Configuration

The dbt profile (`~/.dbt/profiles.yml` or `dbt/profiles.yml`) defines connection settings to BigQuery:

```yaml
retail_analytics_dbt:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: oauth
      project: [your-gcp-project-id]
      dataset: retail_analytics_dev
      threads: 4
      timeout_seconds: 300
    
    prod:
      type: bigquery
      method: service-account
      project: [your-gcp-project-id]
      dataset: retail_analytics_prod
      keyfile: [path-to-service-account-key]
      threads: 8
      timeout_seconds: 300
```

## Source Data

### Source Definition

All source tables are defined in [models/sources.yml](../dbt/retail_analytics_dbt/models/sources.yml):

```yaml
sources:
  - name: thelook
    database: bigquery-public-data
    schema: thelook_ecommerce
    
    tables:
      - name: orders
      - name: order_items
      - name: users
      - name: products
      - name: events
```

### Data Freshness

Source freshness checks are configured for time-sensitive tables:

- **orders**, **order_items**, **users**, **events**: 
  - Warning after 24 hours
  - Error after 48 hours
  - Tracked via `created_at` timestamp

**Check freshness:**
```bash
dbt source freshness
```

## Staging Models

The staging layer (`models/staging/`) contains cleaned, typed, and renamed versions of source tables. These models serve as the foundation for downstream transformations.

### Design Principles

1. **One staging model per source table**
2. **Minimal transformations**: Type casting, renaming, basic cleaning
3. **No business logic**: Business rules belong in downstream models
4. **Consistent naming**: `stg_<entity>` pattern
5. **Explicit type casting**: All columns explicitly cast to target types

### stg_orders

**Purpose**: Clean and standardize order-level data from theLook ecommerce platform.

**Grain**: One row per order

**Key Transformations**:
```sql
- order_id: Cast to INT64, primary key
- user_id → customer_id: Renamed for consistency
- status → order_status: Clarified column purpose
- Timestamp columns: Cast to TIMESTAMP type
- num_of_item → items_count: Renamed for clarity
```

**Source**: `{{ source('thelook', 'orders') }}`

**Model File**: [stg_orders.sql](../dbt/retail_analytics_dbt/models/staging/stg_orders.sql)

### stg_users

**Purpose**: Clean and standardize customer/user data.

**Grain**: One row per customer

**Key Transformations**:
```sql
- id → customer_id: Renamed for consistency
- All string columns: Cast to STRING
- Numeric columns (age, lat/long): Cast to appropriate types
- created_at: Cast to TIMESTAMP
```

**Source**: `{{ source('thelook', 'users') }}`

**Model File**: [stg_users.sql](../dbt/retail_analytics_dbt/models/staging/stg_users.sql)

### stg_products

**Purpose**: Clean and standardize product catalog data.

**Grain**: One row per product

**Key Transformations**:
```sql
- id → product_id: Renamed for consistency
- cost, retail_price: Cast to NUMERIC
- Product attributes (name, brand, category): Prefixed for clarity
- All IDs: Cast to INT64
```

**Source**: `{{ source('thelook', 'products') }}`

**Model File**: [stg_products.sql](../dbt/retail_analytics_dbt/models/staging/stg_products.sql)

### stg_order_items

**Purpose**: Clean and standardize order line item data.

**Grain**: One row per order item

**Key Transformations**:
```sql
- id → order_item_id: Renamed for consistency
- user_id → customer_id: Renamed for consistency
- status → order_item_status: Clarified column purpose
- sale_price: Cast to NUMERIC
- Timestamps: Cast to TIMESTAMP
```

**Source**: `{{ source('thelook', 'order_items') }}`

**Model File**: [stg_order_items.sql](../dbt/retail_analytics_dbt/models/staging/stg_order_items.sql)

## Data Quality & Testing

### Testing Strategy

Data quality is enforced through dbt's built-in tests defined in [schema.yml](../dbt/retail_analytics_dbt/models/staging/schema.yml).

### Test Types

#### Generic Tests

**1. Not Null Tests**
- Ensures critical fields are always populated
- Applied to: All primary keys, foreign keys, required business fields

**2. Unique Tests**
- Validates uniqueness of primary keys
- Applied to: `order_id`, `customer_id`, `product_id`, `order_item_id`

**3. Relationship Tests**
- Validates referential integrity between tables
- Key relationships:
  ```yaml
  stg_orders.customer_id → stg_users.customer_id
  stg_order_items.order_id → stg_orders.order_id
  stg_order_items.product_id → stg_products.product_id
  stg_order_items.customer_id → stg_users.customer_id
  ```

### Test Coverage

| Model | Not Null | Unique | Relationships |
|-------|----------|--------|---------------|
| stg_orders | order_id, customer_id, order_status | order_id | customer_id → stg_users |
| stg_users | customer_id, email, created_at | customer_id | - |
| stg_products | product_id, retail_price | product_id | - |
| stg_order_items | order_item_id, sale_price, order_id, product_id, customer_id | order_item_id | order_id → stg_orders<br>product_id → stg_products<br>customer_id → stg_users |

### Running Tests

```bash
# Run all tests
dbt test

# Test specific model
dbt test --select stg_orders

# Test specific model and its dependencies
dbt test --select stg_orders+

# Test relationships only
dbt test --select test_type:relationships
```

### Test Results

Test results are stored in `target/run_results.json` and can be analyzed for:
- Test pass/fail status
- Execution time
- Row counts for failed tests
- Error messages

## Model Materialization Strategy

### Staging Layer

**Default Materialization**: View

**Rationale**:
- Staging models are thin wrappers around source tables
- Views minimize storage costs
- Changes propagate immediately to downstream models
- Suitable for relatively small datasets (<10M rows)

**Alternative for Large Datasets**:
```sql
{{ config(
    materialized='table',
    partition_by={
      "field": "created_at",
      "data_type": "timestamp",
      "granularity": "day"
    }
) }}
```

### Future Layers

**Intermediate Models**: Views or ephemeral
**Mart Models**: Tables (partitioned and clustered)
**Aggregations**: Incremental tables for large datasets

## Development Workflow

### 1. Local Development

```bash
# Navigate to dbt project
cd dbt/retail_analytics_dbt

# Install dependencies
dbt deps

# Compile models (check SQL syntax)
dbt compile

# Run models
dbt run

# Run tests
dbt test

# Generate and serve documentation
dbt docs generate
dbt docs serve
```

### 2. Model Development Process

1. **Define source** in `sources.yml`
2. **Create staging model** in `models/staging/`
3. **Document model** in `schema.yml`:
   - Add description
   - Define column-level documentation
   - Add tests
4. **Run and test**:
   ```bash
   dbt run --select stg_new_model
   dbt test --select stg_new_model
   ```
5. **Review compiled SQL** in `target/compiled/`
6. **Commit changes** to version control

### 3. Testing New Models

```bash
# Run specific model with dependencies
dbt run --select +stg_order_items

# Test specific model
dbt test --select stg_order_items

# Full build (run + test)
dbt build --select stg_order_items
```

### 4. Debugging

```bash
# Show compiled SQL
dbt show --select stg_orders

# Run with detailed logs
dbt run --select stg_orders --log-level debug

# Compile and inspect SQL
dbt compile --select stg_orders
# Then check: target/compiled/retail_analytics_dbt/models/staging/stg_orders.sql
```

## Running dbt

### Command Reference

#### Build Commands

```bash
# Run all models
dbt run

# Run specific model
dbt run --select stg_orders

# Run model and its descendants
dbt run --select stg_orders+

# Run model and its ancestors
dbt run --select +stg_orders

# Run by tag
dbt run --select tag:staging

# Full refresh (recreate tables)
dbt run --full-refresh
```

#### Test Commands

```bash
# Run all tests
dbt test

# Test specific model
dbt test --select stg_orders

# Test by type
dbt test --select test_type:generic
dbt test --select test_type:singular
```

#### Documentation

```bash
# Generate documentation
dbt docs generate

# Serve documentation locally
dbt docs serve --port 8080
```

#### Utility Commands

```bash
# Clean target directory
dbt clean

# Check source freshness
dbt source freshness

# List all models
dbt list

# Show DAG
dbt ls --select stg_orders+ --resource-type model
```

### Execution Modes

#### Development (Target: dev)

```bash
dbt run --target dev
```

- Uses personal dev dataset
- OAuth authentication
- 4 threads
- Full logging

#### Production (Target: prod)

```bash
dbt run --target prod
```

- Uses production dataset
- Service account authentication
- 8 threads
- Structured logging for monitoring

## Best Practices

### 1. SQL Style Guide

**Formatting**:
- Use lowercase for SQL keywords and functions
- Use 2-space indentation
- One column per line in SELECT statements
- Trailing commas for easier diffs

**Example**:
```sql
with source as (
  select * from {{ source('thelook', 'orders') }}
),

renamed as (
  select
    cast(order_id as int64) as order_id,
    cast(user_id as int64) as customer_id,
    cast(status as string) as order_status,
    cast(created_at as timestamp) as created_at
  from source
)

select * from renamed
```

### 2. Naming Conventions

**Models**:
- Staging: `stg_<entity>`
- Intermediate: `int_<descriptive_name>`
- Marts: `fct_<fact>`, `dim_<dimension>`

**Columns**:
- IDs: `<entity>_id` (e.g., `customer_id`, `order_id`)
- Timestamps: `<event>_at` (e.g., `created_at`, `updated_at`)
- Booleans: `is_<condition>` or `has_<condition>`
- Counts: `<entity>_count` or `num_<entities>`

### 3. CTE Pattern

Always use Common Table Expressions (CTEs) for readability:

```sql
with source as (
  -- Source reference
),

renamed as (
  -- Column renaming and type casting
),

final as (
  -- Business logic transformations
)

select * from final
```

### 4. Documentation Standards

Every model must have:
- Model-level description with grain definition
- Column-level descriptions for non-obvious fields
- At least one test on primary key
- Relationship tests for foreign keys

### 5. Testing Guidelines

**Required Tests**:
- Primary keys: `not_null`, `unique`
- Foreign keys: `not_null`, `relationships`
- Critical business fields: `not_null`

**Recommended Tests**:
- Accepted values for categorical columns
- Custom business rule tests in `tests/` directory

### 6. Version Control

**Commit practices**:
- Separate commits for model changes vs documentation
- Descriptive commit messages
- Review compiled SQL in `target/` before committing
- Don't commit `target/`, `dbt_packages/`, or `logs/` directories

### 7. Performance Optimization

**For large tables (>10M rows)**:
- Use table materialization with partitioning
- Add clustering keys for common filter columns
- Consider incremental models for fact tables
- Use `ref()` instead of direct table references

**Example optimized config**:
```sql
{{ config(
    materialized='table',
    partition_by={
      "field": "created_at",
      "data_type": "timestamp",
      "granularity": "day"
    },
    cluster_by=["customer_id", "order_status"]
) }}
```

### 8. Jinja Best Practices

- Use meaningful variable names
- Comment complex Jinja logic
- Extract reusable logic into macros
- Keep Jinja simple in model files

## Next Steps

1. **Expand Model Layers**:
   - Add intermediate models for complex business logic
   - Create mart models (facts and dimensions)
   - Implement aggregation tables

2. **Advanced Features**:
   - Implement incremental models for large fact tables
   - Add snapshots for slowly changing dimensions
   - Create custom macros for common transformations
   - Add custom data tests for business rules

3. **Integration**:
   - Schedule dbt runs via Airflow (see [05-orchestration-airflow.md](05-orchestration-airflow.md))
   - Integrate test results with CI/CD pipeline (see [07-ci-cd.md](07-ci-cd.md))
   - Set up data quality monitoring dashboards

4. **Documentation**:
   - Enhance model descriptions with business context
   - Add column-level documentation with examples
   - Include ERD diagrams in dbt docs
   - Document data lineage and dependencies

## References

- [dbt Documentation](https://docs.getdbt.com/)
- [dbt Best Practices](https://docs.getdbt.com/guides/best-practices)
- [dbt Style Guide](https://github.com/dbt-labs/corp/blob/main/dbt_style_guide.md)
- [BigQuery dbt Adapter](https://docs.getdbt.com/reference/warehouse-profiles/bigquery-profile)
- [dbt Testing](https://docs.getdbt.com/docs/build/tests)

---

**Last Updated**: February 7, 2026
**Version**: 1.0
**Owner**: Data Engineering Team
