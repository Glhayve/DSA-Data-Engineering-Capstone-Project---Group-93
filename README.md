# Online Retail Data Platform (Capstone Project)

An end-to-end **ELT (Extract, Load, Transform)** data pipeline built with **Python**, **PostgreSQL**, and **dbt Core** (100% free & local stack).

---

## Architecture

```text
Supabase PostgreSQL (shop schema)        <- Read-only transactional source (7 tables)
        │
        │  Extract & Load: Python (full + chunked incremental, retries, ON CONFLICT upserts)
        ▼
Local PostgreSQL: retail_dw.staging      <- Raw 1:1 copies + meta schema (watermarks & run logs)
        │
        │  Transform & Test: dbt Core (dbt_staging views -> analytics star schema)
        ▼
Local PostgreSQL: retail_dw.analytics    <- Star Schema (facts & dimensions)
        │
        ▼
SQL Analysis (sql/analysis_queries.sql)  <- 5 business questions
```

---

## Why Python?

Python (`pandas`, `SQLAlchemy`, `psycopg2-binary`) was chosen over Airbyte for Extract & Load to maintain full programmatic control over:
- **Chunked streaming** (`order_items` read in 1,000-row chunks) to keep memory bounded
- **Explicit watermark tracking** (`meta.pipeline_watermarks`) and **run auditing** (`meta.pipeline_runs`)
- **Idempotent upserts** (`INSERT ... ON CONFLICT DO UPDATE`) so re-runs never create duplicates
- **Automatic retry with exponential backoff** on transient connection failures

---

## Warehouse Star Schema (ERD)

- **Primary Fact Grain (`fact_order_items`):** One row per **order line item** (`order_item_id`), materialized as a dbt **incremental** model.
- **Secondary Fact Grain (`fact_payments`):** One row per **payment attempt** (`payment_id`), separated from line items so multiple payment attempts per order do not fan out revenue.
- **Design Details:** Full grain & denormalization notes are in [docs/warehouse_erd.md](docs/warehouse_erd.md).

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_ORDER_ITEMS : "order_date_sk"
    DIM_CUSTOMERS ||--o{ FACT_ORDER_ITEMS : "customer_sk"
    DIM_PRODUCTS ||--o{ FACT_ORDER_ITEMS : "product_sk"
    DIM_DATE ||--o{ FACT_PAYMENTS : "paid_date_sk"
    DIM_CUSTOMERS ||--o{ FACT_PAYMENTS : "customer_sk"

    DIM_DATE {
        int date_sk PK
        date full_date
        int year
        int quarter
        int month
        text month_name
        text year_month
        boolean is_weekend
    }

    DIM_CUSTOMERS {
        text customer_sk PK
        bigint customer_id UK
        text full_name
        text email
        text phone
        date signup_date
        boolean is_active
        text city
        text state
        text region
        text country
    }

    DIM_PRODUCTS {
        text product_sk PK
        bigint product_id UK
        text sku
        text product_name
        int category_id
        text category_name
        numeric unit_price
        numeric cost_price
        boolean is_active
    }

    FACT_ORDER_ITEMS {
        bigint order_item_id PK
        bigint order_id
        text customer_sk FK
        text product_sk FK
        int order_date_sk FK
        text order_status
        int quantity
        numeric unit_price
        numeric discount_pct
        numeric gross_amount
        numeric net_revenue
        numeric cost_amount
        numeric profit
        timestamptz updated_at
    }

    FACT_PAYMENTS {
        bigint payment_id PK
        bigint order_id
        text customer_sk FK
        int paid_date_sk FK
        text payment_method
        text payment_status
        numeric amount
        timestamptz paid_at
        timestamptz updated_at
    }
```

---

## Setup & Installation (Fresh Clone)

### Prerequisites
- Python 3.10+
- Local PostgreSQL 15+ (with a database named `retail_dw`)
- Git

### 1. Environment & Dependencies
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Edit .env with your Supabase read-only credentials and local PostgreSQL password
```

### 2. Initialize Local Warehouse Schemas & Tables
```powershell
psql -U postgres -c "CREATE DATABASE retail_dw;"
psql -U postgres -d retail_dw -f sql/warehouse_ddl.sql
```

### 3. Test Connections
```powershell
python -m src.test_connection
```

---

## Running the Pipeline

### Step 1: Extract & Load (Supabase → `retail_dw.staging`)
```powershell
python -m src.main
```
- **Full load:** `categories`, `products`
- **Incremental load (`updated_at` watermark):** `customers`, `addresses`, `orders`, `payments`, and `order_items` (chunked)

### Step 2: Transform & Test with dbt (`staging` → `analytics`)
```powershell
.\scripts\run_dbt.ps1 seed
.\scripts\run_dbt.ps1 run
.\scripts\run_dbt.ps1 test
.\scripts\run_dbt.ps1 docs generate
```
To view the interactive dbt lineage graph:
```powershell
.\scripts\run_dbt.ps1 docs serve
```

---

## Failure Handling & Recovery

- **Retries:** Database connection/operational failures automatically retry **3 times** with exponential backoff (`2s → 4s → 8s`).
- **Audit Trail:** Every run logs to both `logs/pipeline_YYYYMMDD.log` and `meta.pipeline_runs` (`status = 'running' | 'success' | 'failed'`, row counts, and exact `error_message`).
- **Safe Recovery:** `meta.pipeline_watermarks` is **only updated after a table load succeeds**. If a run fails (e.g., invalid password or dropped connection), fixing the issue and re-running `python -m src.main` safely resumes from the last successful watermark with **zero duplicate rows** thanks to `INSERT ... ON CONFLICT DO UPDATE`.

---

## Key Deliverables

- **Data Quality Report:** [docs/data_quality.md](docs/data_quality.md)
- **Warehouse ERD & Design Notes:** [docs/warehouse_erd.md](docs/warehouse_erd.md)
- **SQL Business Analysis (5 queries + insights):** [sql/analysis_queries.sql](sql/analysis_queries.sql)
- **dbt Lineage Graph:** [docs/dbt_lineage.png](docs/dbt_lineage.png)

![dbt Lineage Graph](docs/dbt_lineage.png)
