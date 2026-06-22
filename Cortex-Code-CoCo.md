# Snowflake CoCo: The Complete Field Guide for Data Engineers
## Every Feature, Tip & Trick — Anchored to a PMI Medical Claims Dataset

> **Based on:** Snowflake CoCo GA (formerly Cortex Code, rebranded June 2026 at Snowflake Summit)
> **Surfaces covered:** Snowsight · CoCo CLI · CoCo Desktop · VS Code Extension · Claude Code Plugin
> **Stack:** 100% Snowflake-native — Snowpark Python · Stored Procedures · Task DAGs · Dynamic Tables
> **Use case anchor:** `INSURANCE.PMI.CLAIMS` — a private medical insurance claims table in Snowflake

---

## What CoCo Actually Is (Read This First)

Most AI coding tools are **human-in-the-loop**: the agent *suggests*, you *execute*, one completion at a time. CoCo is architecturally different.

CoCo is **human-on-the-loop**: it runs a four-step execution cycle autonomously — **Interpret → Plan → Review → Execute** — while you supervise. It doesn't just autocomplete SQL. It plans and executes full multi-step workflows, reads your actual Snowflake catalog, respects your live RBAC policies, and understands lineage before generating a single line of code.

The critical distinction that makes CoCo fundamentally different from GitHub Copilot:

| | GitHub Copilot | Snowflake CoCo |
|---|---|---|
| Context source | Open editor files | Live Snowflake catalog, lineage, RBAC |
| Execution model | Suggests → you run | Plans → you approve → it executes |
| Schema awareness | What you paste into comments | Native — reads your real tables |
| Governance | None | RBAC-enforced, every action |
| Target user | Software developer | Data engineer, analyst, AI builder |
| Lives inside | Your IDE | Your Snowflake account |

---

## Reference Schema

Every example in this guide targets this table:

```sql
-- INSURANCE.PMI.CLAIMS
CREATE OR REPLACE TABLE INSURANCE.PMI.CLAIMS (
    claim_id          VARCHAR(20)    NOT NULL,   -- CLM-2024-001234
    member_id         VARCHAR(15)    NOT NULL,
    provider_id       VARCHAR(15)    NOT NULL,
    plan_id           VARCHAR(10)    NOT NULL,   -- GOLD-01 / SILVER-02 / BRONZE-03
    admission_date    DATE,
    discharge_date    DATE,
    claim_date        DATE           NOT NULL,
    diagnosis_code    VARCHAR(10)    NOT NULL,   -- ICD-10
    procedure_code    VARCHAR(10),               -- CPT
    claimed_amount    NUMBER(12,2)   NOT NULL,
    paid_amount       NUMBER(12,2),              -- NULL for PENDING claims
    claim_status      VARCHAR(20),               -- APPROVED / DENIED / PENDING / APPEALED
    claim_type        VARCHAR(30),               -- INPATIENT / OUTPATIENT / DAY_CASE / EMERGENCY
    icd10_category    VARCHAR(100),
    metadata          VARIANT,                   -- JSON: auth_code, flags[], notes
    created_at        TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

---

## SECTION 1 — Setup & Surfaces

### 1.1 The Four Surfaces — Where You Can Use CoCo

CoCo ships across four GA surfaces and several integrations:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         COCO SURFACES (2026)                           │
├─────────────────┬───────────────────────────────────────────────────────┤
│ Snowsight       │ Browser-based. Best for ad-hoc SQL, notebooks,       │
│                 │ quick pipeline builds, analyst users.                 │
├─────────────────┼───────────────────────────────────────────────────────┤
│ CoCo Desktop    │ Native IDE app (macOS / Windows). Best for full      │
│                 │ agentic development, MCP integrations, Automations.  │
│                 │ Holds project context across sessions.               │
├─────────────────┼───────────────────────────────────────────────────────┤
│ CoCo CLI        │ Terminal-native. Best for CI/CD pipelines, Snowpark  │
│                 │ projects, Git-based workflows, automation scripts.   │
├─────────────────┼───────────────────────────────────────────────────────┤
│ VS Code Ext.    │ IDE-native. Best for engineers who build Snowpark    │
│                 │ Python alongside their Snowflake SQL work.           │
└─────────────────┴───────────────────────────────────────────────────────┘

Integrations: Claude Code plugin · Microsoft Excel Extension · Slack (coming soon)
              Mobile App (coming soon) · CoCo Agent SDK · MCP server
```

### 1.2 Getting Started in Each Surface

**Snowsight**
Navigate to your Snowflake account → click the CoCo icon in the left rail. Your schemas are already loaded — no configuration needed.

**CoCo Desktop**
Download from `snowflake.com/coco` → sign in with your Snowflake SSO. On first launch, CoCo indexes your account's Horizon Catalog, RBAC policies, and query history. This takes 2–5 minutes and only happens once per connection.

**CoCo CLI**
```bash
# Install
pip install snowflake-coco

# Authenticate (uses your existing SnowSQL / Snowflake CLI config)
coco auth login

# Start an interactive session
coco chat

# Or run a one-shot command
coco run "Show me the top 10 claimants by paid_amount in INSURANCE.PMI.CLAIMS for 2024"
```

**VS Code Extension**
Install "Snowflake CoCo" from the VS Code Marketplace → sign in → use `Ctrl+Shift+C` to open the CoCo panel. The extension reads your open `.sql` and `.py` files as additional context.

**Claude Code Plugin**
```bash
# Inside an existing Claude Code session
/install snowflake-coco

# CoCo becomes available as a slash command
/coco "Build a Snowpark Python silver transformation for INSURANCE.PMI.CLAIMS
       with a Task DAG and data quality stored procedures"
```

### 1.3 Understanding the Execution Loop

Before using CoCo, internalise what happens when you send a prompt:

```
Your Prompt
    │
    ▼
[1] INTERPRET
    CoCo reads your prompt against:
    • Horizon Catalog (schema, descriptions, tags)
    • RBAC policies (what you can access)
    • Column lineage (upstream/downstream objects)
    • Your query history (Cortex Sense memory)
    │
    ▼
[2] PLAN
    CoCo routes to the right internal tool:
    • Cortex Analyst    → structured SQL generation
    • Cortex Search     → semantic object discovery
    • Semantic Views    → business metric definitions
    • Snowpark / Tasks  → pipeline scaffolding & orchestration
    │
    ▼
[3] SHOW PLAN (human review checkpoint)
    "Here's what I'm going to do:
     1. Query CLAIMS filtered to 2024 APPROVED
     2. Join to MEMBERS for demographic data
     3. Calculate loss ratio per plan_id
     Shall I proceed?"
    │
    ▼  [You approve]
[4] EXECUTE
    CoCo runs the code inside your Snowflake account.
    All actions are tagged with your identity for audit trails.
```

**The golden rule:** For any DDL, DML, or Task resumption, always add *"show me the plan before executing anything"* to your prompt. Catching a mistake at step 3 is far cheaper than rolling back an executed migration.

---

## SECTION 2 — Core Capabilities

### 2.1 Natural Language to SQL

CoCo's baseline — and far more accurate than GitHub Copilot because it reads your real catalog rather than relying on what you paste into comments.

---

#### Capability 1 — Simple Query Generation

**Prompt:**
```
Show me all APPROVED claims from 2024 with a claimed_amount over £10,000,
ordered by paid_amount descending. Include claim_id, member_id,
provider_id, diagnosis_code, claimed_amount, paid_amount.
```

**CoCo generates and executes:**
```sql
SELECT
    claim_id,
    member_id,
    provider_id,
    diagnosis_code,
    claimed_amount,
    paid_amount
FROM INSURANCE.PMI.CLAIMS
WHERE claim_status     = 'APPROVED'
  AND YEAR(claim_date) = 2024
  AND claimed_amount   > 10000
ORDER BY paid_amount DESC;
```

Note what CoCo does here that GitHub Copilot cannot: it uses the exact column names without you specifying them, because it already read your live catalog.

---

#### Capability 2 — Complex Analytical Queries

**Prompt:**
```
Calculate the monthly loss ratio for each plan_id in 2024.
Loss ratio = total paid_amount / total claimed_amount.
Include the count of APPROVED and DENIED claims separately per month.
Handle NULL paid_amounts for PENDING claims. Use CTEs.
```

**CoCo generates:**
```sql
WITH base AS (
    -- Filter to 2024; coalesce NULL paid_amounts for PENDING claims
    SELECT
        plan_id,
        TO_CHAR(claim_date, 'YYYY-MM')          AS claim_month,
        claimed_amount,
        COALESCE(paid_amount, 0)                AS paid_amount_safe,
        claim_status
    FROM INSURANCE.PMI.CLAIMS
    WHERE YEAR(claim_date) = 2024
),

monthly_summary AS (
    SELECT
        plan_id,
        claim_month,
        COUNT(*)                                                    AS total_claims,
        SUM(CASE WHEN claim_status = 'APPROVED' THEN 1 ELSE 0 END) AS approved_count,
        SUM(CASE WHEN claim_status = 'DENIED'   THEN 1 ELSE 0 END) AS denied_count,
        SUM(claimed_amount)                                         AS total_claimed,
        SUM(paid_amount_safe)                                       AS total_paid
    FROM base
    GROUP BY plan_id, claim_month
)

SELECT
    plan_id,
    claim_month,
    total_claims,
    approved_count,
    denied_count,
    total_claimed,
    total_paid,
    ROUND(
        total_paid / NULLIF(total_claimed, 0) * 100, 2
    )                                                               AS loss_ratio_pct
FROM monthly_summary
ORDER BY plan_id, claim_month;
```

---

#### Capability 3 — Window Functions & Cohort Analysis

**Prompt:**
```
Identify members who had 3 or more claims in any rolling 12-month window.
Show their member_id, the window start date, claim count in that window,
and total paid in that window. APPROVED claims only.
```

**CoCo generates:**
```sql
WITH claim_windows AS (
    SELECT
        member_id,
        claim_date,
        claim_id,
        paid_amount,
        COUNT(claim_id) OVER (
            PARTITION BY member_id
            ORDER BY claim_date
            RANGE BETWEEN INTERVAL '365 DAYS' PRECEDING AND CURRENT ROW
        )                                                           AS rolling_claim_count,
        SUM(COALESCE(paid_amount, 0)) OVER (
            PARTITION BY member_id
            ORDER BY claim_date
            RANGE BETWEEN INTERVAL '365 DAYS' PRECEDING AND CURRENT ROW
        )                                                           AS rolling_paid_total,
        DATEADD('day', -365, claim_date)                           AS window_start_date
    FROM INSURANCE.PMI.CLAIMS
    WHERE claim_status = 'APPROVED'
)

SELECT DISTINCT
    member_id,
    window_start_date,
    rolling_claim_count    AS claims_in_window,
    rolling_paid_total     AS paid_in_window
FROM claim_windows
WHERE rolling_claim_count >= 3
ORDER BY rolling_paid_total DESC;
```

---

### 2.2 Natural Language to Snowflake-Native Transformations

CoCo generates complete, production-ready Snowflake transformation logic — Stored Procedures, Dynamic Tables, and Snowpark Python — grounded in your real catalog, not generic templates.

---

#### Capability 4 — Silver Layer Snowpark Stored Procedure

**CLI prompt:**
```bash
coco run "Build a Snowflake stored procedure called TRANSFORM_PMI_CLAIMS_SILVER
that reads INSURANCE.PMI.CLAIMS, applies cleaning and enrichment logic,
and writes to INSURANCE.PMI.CLAIMS_SILVER. It should:
- Cast all columns to correct types
- Derive icd10_category_derived using ICD-10 clinical ranges
- Exclude DENIED claims
- Extract auth_code and notes from the metadata VARIANT column using GET_PATH
- Derive length_of_stay_days and unrecovered_amount
- Write a data quality log to INSURANCE.PMI.DQ_LOG after each run
Use Snowpark Python with full error handling. Show the plan first."
```

**CoCo first creates the supporting tables, then the procedure:**

```sql
-- ── Supporting tables (run once) ─────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS INSURANCE.PMI.CLAIMS_SILVER (
    claim_id                VARCHAR(20)    NOT NULL,
    member_id               VARCHAR(15)    NOT NULL,
    provider_id             VARCHAR(15)    NOT NULL,
    plan_id                 VARCHAR(10)    NOT NULL,
    admission_date          DATE,
    discharge_date          DATE,
    claim_date              DATE           NOT NULL,
    diagnosis_code          VARCHAR(10)    NOT NULL,
    procedure_code          VARCHAR(12),
    claimed_amount          NUMBER(12,2)   NOT NULL,
    paid_amount             NUMBER(12,2)   NOT NULL,  -- never NULL here; coalesced
    claim_status            VARCHAR(20)    NOT NULL,
    claim_type              VARCHAR(30)    NOT NULL,
    icd10_category_derived  VARCHAR(100)   NOT NULL,
    auth_code               VARCHAR(50),
    claim_notes             VARCHAR(2000),
    claim_flags             VARIANT,
    length_of_stay_days     INT,
    unrecovered_amount      NUMBER(12,2),
    silver_loaded_at        TIMESTAMP_NTZ  DEFAULT CURRENT_TIMESTAMP()
);

CREATE TABLE IF NOT EXISTS INSURANCE.PMI.DQ_LOG (
    run_id          VARCHAR(36)   DEFAULT UUID_STRING(),
    procedure_name  VARCHAR(100),
    check_name      VARCHAR(100),
    failure_count   INT,
    sample_ids      VARCHAR(2000),
    run_at          TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

```python
-- ── Snowpark Python Stored Procedure ─────────────────────────────────────────
CREATE OR REPLACE PROCEDURE INSURANCE.PMI.TRANSFORM_PMI_CLAIMS_SILVER()
RETURNS VARCHAR
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
PACKAGES = ('snowflake-snowpark-python')
HANDLER = 'run'
AS
$$
from snowflake.snowpark import Session
from snowflake.snowpark import functions as F
from snowflake.snowpark.types import StringType, IntegerType, DecimalType
import uuid

def run(session: Session) -> str:
    run_id  = str(uuid.uuid4())
    proc    = 'TRANSFORM_PMI_CLAIMS_SILVER'
    issues  = []

    try:
        # ── 1. Read source; exclude DENIED ────────────────────────────────────
        source = session.table('INSURANCE.PMI.CLAIMS').filter(
            F.upper(F.col('CLAIM_STATUS')) != 'DENIED'
        )

        # ── 2. Clean, cast, and enrich ────────────────────────────────────────
        silver = source.select(
            F.col('CLAIM_ID').cast(StringType())             .alias('CLAIM_ID'),
            F.col('MEMBER_ID').cast(StringType())            .alias('MEMBER_ID'),
            F.col('PROVIDER_ID').cast(StringType())          .alias('PROVIDER_ID'),
            F.col('PLAN_ID').cast(StringType())              .alias('PLAN_ID'),
            F.col('ADMISSION_DATE').cast('DATE')             .alias('ADMISSION_DATE'),
            F.col('DISCHARGE_DATE').cast('DATE')             .alias('DISCHARGE_DATE'),
            F.col('CLAIM_DATE').cast('DATE')                 .alias('CLAIM_DATE'),
            F.upper(F.col('DIAGNOSIS_CODE'))                 .alias('DIAGNOSIS_CODE'),
            F.upper(F.col('PROCEDURE_CODE'))                 .alias('PROCEDURE_CODE'),
            F.col('CLAIMED_AMOUNT').cast(DecimalType(12,2))  .alias('CLAIMED_AMOUNT'),
            F.coalesce(F.col('PAID_AMOUNT'), F.lit(0))
             .cast(DecimalType(12,2))                        .alias('PAID_AMOUNT'),
            F.upper(F.col('CLAIM_STATUS'))                   .alias('CLAIM_STATUS'),
            F.upper(F.col('CLAIM_TYPE'))                     .alias('CLAIM_TYPE'),

            # ── ICD-10 clinical category (string-safe comparisons) ────────────
            F.when(F.substring('DIAGNOSIS_CODE',1,1) == 'I',               'Cardiovascular')
             .when(F.substring('DIAGNOSIS_CODE',1,3).between('C00','D49'), 'Oncology')
             .when(F.substring('DIAGNOSIS_CODE',1,1) == 'M',               'Musculoskeletal')
             .when(F.substring('DIAGNOSIS_CODE',1,1) == 'F',               'Mental Health')
             .when(F.substring('DIAGNOSIS_CODE',1,1) == 'J',               'Respiratory')
             .when(F.substring('DIAGNOSIS_CODE',1,1) == 'K',               'Digestive')
             .when(F.substring('DIAGNOSIS_CODE',1,1) == 'G',               'Neurological')
             .when(F.substring('DIAGNOSIS_CODE',1,3).between('E10','E14'), 'Diabetes')
             .when(F.substring('DIAGNOSIS_CODE',1,1).isin(['S','T']),      'Orthopaedic / Trauma')
             .otherwise('Other')
                                                             .alias('ICD10_CATEGORY_DERIVED'),

            # ── VARIANT metadata extraction via GET_PATH ──────────────────────
            F.get_path(F.col('METADATA'), F.lit('auth_code'))
             .cast(StringType())                             .alias('AUTH_CODE'),
            F.get_path(F.col('METADATA'), F.lit('notes'))
             .cast(StringType())                             .alias('CLAIM_NOTES'),
            F.get_path(F.col('METADATA'), F.lit('flags'))   .alias('CLAIM_FLAGS'),

            # ── Derived metrics ───────────────────────────────────────────────
            F.datediff('day', F.col('ADMISSION_DATE'), F.col('DISCHARGE_DATE'))
                                                             .alias('LENGTH_OF_STAY_DAYS'),
            (F.col('CLAIMED_AMOUNT') - F.coalesce(F.col('PAID_AMOUNT'), F.lit(0)))
                                                             .alias('UNRECOVERED_AMOUNT'),
            F.col('CREATED_AT'),
        )

        # ── 3. Truncate and reload silver ─────────────────────────────────────
        session.sql('TRUNCATE TABLE INSURANCE.PMI.CLAIMS_SILVER').collect()
        silver.write.mode('append').save_as_table('INSURANCE.PMI.CLAIMS_SILVER')
        rows_loaded = silver.count()

        # ── 4. Data quality checks ────────────────────────────────────────────
        checks = [
            ('NULL_CLAIM_IDS',
              silver.filter(F.col('CLAIM_ID').isNull()).count()),
            ('PAID_EXCEEDS_CLAIMED',
              silver.filter(F.col('PAID_AMOUNT') > F.col('CLAIMED_AMOUNT')).count()),
            ('NULL_ICD10_CATEGORY',
              silver.filter(F.col('ICD10_CATEGORY_DERIVED').isNull()).count()),
            ('INVALID_CLAIM_STATUS',
              silver.filter(
                  ~F.col('CLAIM_STATUS').isin(['APPROVED','PENDING','APPEALED'])
              ).count()),
        ]

        log_rows = []
        for check_name, fail_count in checks:
            log_rows.append((run_id, proc, check_name, fail_count, None))
            if fail_count > 0:
                issues.append(f'{check_name}: {fail_count}')

        session.create_dataframe(
            log_rows,
            schema=['RUN_ID','PROCEDURE_NAME','CHECK_NAME','FAILURE_COUNT','SAMPLE_IDS']
        ).write.mode('append').save_as_table('INSURANCE.PMI.DQ_LOG')

        if issues:
            return f'COMPLETED WITH DQ WARNINGS — {rows_loaded} rows. Issues: {"; ".join(issues)}'
        return f'SUCCESS — {rows_loaded} rows loaded to CLAIMS_SILVER. All DQ checks passed.'

    except Exception as e:
        return f'FAILED — {str(e)}'
$$;

-- Run it
CALL INSURANCE.PMI.TRANSFORM_PMI_CLAIMS_SILVER();

-- Inspect DQ log
SELECT * FROM INSURANCE.PMI.DQ_LOG ORDER BY run_at DESC LIMIT 20;
```

**Then immediately follow up in CoCo:**
```
Read the latest DQ_LOG entries for TRANSFORM_PMI_CLAIMS_SILVER.
If there are any failures, explain the root cause and generate
a patch to the stored procedure to fix them.
```

CoCo reads `DQ_LOG` directly, interprets the failures, and proposes a targeted fix — all without leaving the interface.

---

#### Capability 5 — Dynamic Table for Continuous Aggregation

For metrics that need to stay fresh without a scheduled Task, Dynamic Tables are the Snowflake-native answer.

**Prompt:**
```
Create a Dynamic Table called INSURANCE.PMI.CLAIMS_MONTHLY_SUMMARY
that continuously aggregates CLAIMS_SILVER by plan_id and claim_month.
Include: total_claims, approved_count, denied_count, total_claimed,
total_paid, and loss_ratio_pct. Refresh lag of 1 hour.
```

**CoCo generates:**
```sql
CREATE OR REPLACE DYNAMIC TABLE INSURANCE.PMI.CLAIMS_MONTHLY_SUMMARY
    TARGET_LAG = '1 hour'
    WAREHOUSE  = COMPUTE_WH
    COMMENT    = 'Continuously refreshed monthly summary from CLAIMS_SILVER'
AS
WITH base AS (
    SELECT
        plan_id,
        TO_CHAR(claim_date, 'YYYY-MM')          AS claim_month,
        claimed_amount,
        paid_amount,
        claim_status
    FROM INSURANCE.PMI.CLAIMS_SILVER
)
SELECT
    plan_id,
    claim_month,
    COUNT(*)                                                    AS total_claims,
    SUM(CASE WHEN claim_status = 'APPROVED' THEN 1 ELSE 0 END) AS approved_count,
    SUM(CASE WHEN claim_status = 'DENIED'   THEN 1 ELSE 0 END) AS denied_count,
    SUM(claimed_amount)                                         AS total_claimed,
    SUM(paid_amount)                                            AS total_paid,
    ROUND(
        SUM(paid_amount) / NULLIF(SUM(claimed_amount), 0) * 100, 2
    )                                                           AS loss_ratio_pct
FROM base
GROUP BY plan_id, claim_month;

-- Monitor refresh status
SELECT *
FROM INFORMATION_SCHEMA.DYNAMIC_TABLES
WHERE TABLE_NAME = 'CLAIMS_MONTHLY_SUMMARY'
  AND TABLE_SCHEMA = 'PMI';
```

---

### 2.3 Natural Language to Snowflake Task DAGs

Since your stack is fully Snowflake-native, Task DAGs replace any external scheduler entirely. CoCo builds them wired to your real Snowflake objects, with proper predecessor/return-value chaining.

**Prompt:**
```
Build a Snowflake Task DAG called PMI_CLAIMS_DAILY_REFRESH that:
1. Runs daily at 06:00 UTC on COMPUTE_WH
2. Truncates and reloads INSURANCE.PMI.CLAIMS from INSURANCE.RAW.CLAIMS_LANDING
3. Calls TRANSFORM_PMI_CLAIMS_SILVER to build the silver layer
4. Reads the procedure return value — if it contains FAILED or DQ WARNINGS,
   call NOTIFY_SLACK to alert the #data-quality channel
Use SYSTEM$GET_PREDECESSOR_RETURN_VALUE for chaining.
Show me the plan before executing.
```

**CoCo generates:**

```sql
-- ── Task audit log (run once) ────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS INSURANCE.PMI.TASK_RUN_LOG (
    task_name   VARCHAR(100),
    run_status  VARCHAR(20),
    return_val  VARCHAR(500),
    notes       VARCHAR(1000),
    logged_at   TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);


-- ── Root Task: Reload raw claims ────────────────────────────────────────────
CREATE OR REPLACE TASK INSURANCE.PMI.TASK_RELOAD_RAW_CLAIMS
    WAREHOUSE = COMPUTE_WH
    SCHEDULE  = 'USING CRON 0 6 * * * UTC'
    COMMENT   = 'Root: truncate and reload PMI claims from landing zone'
AS
BEGIN
    TRUNCATE TABLE INSURANCE.PMI.CLAIMS;

    INSERT INTO INSURANCE.PMI.CLAIMS (
        claim_id, member_id, provider_id, plan_id,
        admission_date, discharge_date, claim_date,
        diagnosis_code, procedure_code,
        claimed_amount, paid_amount,
        claim_status, claim_type, icd10_category,
        metadata, created_at
    )
    SELECT
        claim_id, member_id, provider_id, plan_id,
        admission_date, discharge_date, claim_date,
        diagnosis_code, procedure_code,
        claimed_amount, paid_amount,
        claim_status, claim_type, icd10_category,
        PARSE_JSON(metadata_raw),
        CURRENT_TIMESTAMP()
    FROM INSURANCE.RAW.CLAIMS_LANDING
    WHERE loaded_date = CURRENT_DATE() - 1;

    INSERT INTO INSURANCE.PMI.TASK_RUN_LOG (task_name, run_status, return_val)
    VALUES ('TASK_RELOAD_RAW_CLAIMS', 'COMPLETE', SQLROWCOUNT::VARCHAR || ' rows loaded');

    RETURN SQLROWCOUNT::VARCHAR;
END;


-- ── Child Task 1: Build silver layer ────────────────────────────────────────
CREATE OR REPLACE TASK INSURANCE.PMI.TASK_TRANSFORM_SILVER
    WAREHOUSE = COMPUTE_WH
    AFTER     INSURANCE.PMI.TASK_RELOAD_RAW_CLAIMS
    COMMENT   = 'Child 1: invoke silver transformation stored procedure'
AS
BEGIN
    LET raw_rows VARCHAR := (
        SELECT SYSTEM$GET_PREDECESSOR_RETURN_VALUE('TASK_RELOAD_RAW_CLAIMS')
    );

    IF (raw_rows::INT > 0) THEN
        LET result VARCHAR;
        CALL INSURANCE.PMI.TRANSFORM_PMI_CLAIMS_SILVER() INTO result;

        INSERT INTO INSURANCE.PMI.TASK_RUN_LOG (task_name, run_status, return_val)
        VALUES ('TASK_TRANSFORM_SILVER', 'COMPLETE', result);

        RETURN result;
    ELSE
        INSERT INTO INSURANCE.PMI.TASK_RUN_LOG
            (task_name, run_status, notes)
        VALUES ('TASK_TRANSFORM_SILVER', 'SKIPPED',
                'Predecessor loaded 0 rows — nothing to transform');
        RETURN 'SKIPPED';
    END IF;
END;


-- ── Child Task 2: Alert gate ─────────────────────────────────────────────────
CREATE OR REPLACE TASK INSURANCE.PMI.TASK_ALERT_GATE
    WAREHOUSE = COMPUTE_WH
    AFTER     INSURANCE.PMI.TASK_TRANSFORM_SILVER
    COMMENT   = 'Child 2: alert Slack if silver run failed or has DQ warnings'
AS
BEGIN
    LET silver_result VARCHAR := (
        SELECT SYSTEM$GET_PREDECESSOR_RETURN_VALUE('TASK_TRANSFORM_SILVER')
    );

    IF (silver_result ILIKE '%FAILED%' OR silver_result ILIKE '%WARNING%') THEN
        CALL INSURANCE.PMI.NOTIFY_SLACK(
            '#data-quality',
            ':red_circle: *PMI Claims Refresh Issue* — ' || silver_result ||
            ' | Root task: ' ||
            SYSTEM$TASK_RUNTIME_INFO('CURRENT_ROOT_TASK_NAME')
        );
    END IF;

    RETURN silver_result;
END;


-- ── Activate DAG (children first, root last) ─────────────────────────────────
ALTER TASK INSURANCE.PMI.TASK_ALERT_GATE       RESUME;
ALTER TASK INSURANCE.PMI.TASK_TRANSFORM_SILVER RESUME;
ALTER TASK INSURANCE.PMI.TASK_RELOAD_RAW_CLAIMS RESUME;  -- root last


-- ── Monitor DAG execution ────────────────────────────────────────────────────
SELECT
    name,
    state,
    return_value,
    error_message,
    scheduled_time,
    completed_time,
    DATEDIFF('second', scheduled_time, completed_time) AS duration_secs
FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(
    SCHEDULED_TIME_RANGE_START => DATEADD('day', -7, CURRENT_TIMESTAMP()),
    ROOT_TASK_NAME             => 'TASK_RELOAD_RAW_CLAIMS'
))
ORDER BY scheduled_time DESC;
```

---

### 2.4 Snowpark ML Pipeline Generation

**Prompt:**
```
Build a Snowpark Python ML pipeline inside a Snowflake Notebook that:
1. Reads APPROVED claims from INSURANCE.PMI.CLAIMS_SILVER
2. Engineers features: length_of_stay_days, claimed_amount,
   icd10_category_derived (one-hot), claim_type (one-hot)
3. Trains an XGBoost model to predict whether paid_amount > 5000
4. Evaluates accuracy on a held-out test set
5. Registers the model in Snowflake Model Registry
6. Creates a UDF called PREDICT_HIGH_VALUE_CLAIM for batch inference
```

**CoCo generates a complete Snowflake Notebook:**

```python
# ── Cell 1: Session & data load ───────────────────────────────────────────────
from snowflake.snowpark.session import Session
from snowflake.snowpark import functions as F
from snowflake.ml.modeling.xgboost import XGBClassifier
from snowflake.ml.modeling.preprocessing import OneHotEncoder
from snowflake.ml.modeling.pipeline import Pipeline
from snowflake.ml.modeling.metrics import accuracy_score
from snowflake.ml.registry import Registry

session = Session.builder.getOrCreate()

df = session.table('INSURANCE.PMI.CLAIMS_SILVER').select(
    'CLAIM_ID', 'CLAIMED_AMOUNT', 'ICD10_CATEGORY_DERIVED',
    'CLAIM_TYPE', 'LENGTH_OF_STAY_DAYS', 'PAID_AMOUNT'
).fillna({'LENGTH_OF_STAY_DAYS': 0})

# ── Cell 2: Create binary label ───────────────────────────────────────────────
df = df.with_column(
    'HIGH_VALUE_LABEL',
    F.when(F.col('PAID_AMOUNT') > 5000, F.lit(1)).otherwise(F.lit(0))
)

# ── Cell 3: Train/test split ─────────────────────────────────────────────────
train_df, test_df = df.random_split([0.8, 0.2], seed=42)

# ── Cell 4: Build pipeline ────────────────────────────────────────────────────
FEATURE_COLS  = ['CLAIMED_AMOUNT', 'LENGTH_OF_STAY_DAYS',
                 'ICD10_CATEGORY_DERIVED', 'CLAIM_TYPE']
LABEL_COL     = ['HIGH_VALUE_LABEL']

pipeline = Pipeline(steps=[
    ('encoder', OneHotEncoder(
        input_cols  = ['ICD10_CATEGORY_DERIVED', 'CLAIM_TYPE'],
        output_cols = ['ICD10_OHE', 'CLAIM_TYPE_OHE'],
        drop_input_cols = True
    )),
    ('classifier', XGBClassifier(
        input_cols  = ['CLAIMED_AMOUNT', 'LENGTH_OF_STAY_DAYS',
                       'ICD10_OHE', 'CLAIM_TYPE_OHE'],
        label_cols  = LABEL_COL,
        output_cols = ['PREDICTED_HIGH_VALUE'],
        n_estimators  = 100,
        max_depth     = 5,
        learning_rate = 0.1
    ))
])

pipeline.fit(train_df)

# ── Cell 5: Evaluate ─────────────────────────────────────────────────────────
predictions = pipeline.predict(test_df)
acc = accuracy_score(
    df              = predictions,
    y_true_col_names= ['HIGH_VALUE_LABEL'],
    y_pred_col_names= ['PREDICTED_HIGH_VALUE']
)
print(f'Test accuracy: {acc:.4f}')

# ── Cell 6: Register model ────────────────────────────────────────────────────
registry = Registry(
    session       = session,
    database_name = 'INSURANCE',
    schema_name   = 'PMI'
)
model_ver = registry.log_model(
    model        = pipeline,
    model_name   = 'PMI_HIGH_VALUE_CLAIM_PREDICTOR',
    version_name = 'V1_0',
    comment      = 'XGBoost — predicts whether a claim will exceed £5,000 paid',
    metrics      = {'test_accuracy': acc}
)
print(f'Registered: {model_ver.fully_qualified_model_name}')

# ── Cell 7: Deploy as UDF for batch inference ─────────────────────────────────
model_ver.create_service(
    service_name  = 'PREDICT_HIGH_VALUE_CLAIM',
    service_type  = 'FUNCTION',
    input_cols    = ['CLAIMED_AMOUNT', 'LENGTH_OF_STAY_DAYS',
                     'ICD10_CATEGORY_DERIVED', 'CLAIM_TYPE'],
    output_col    = 'HIGH_VALUE_PREDICTION'
)
```

```sql
-- Score all pending claims using the deployed UDF
SELECT
    claim_id,
    member_id,
    claimed_amount,
    icd10_category_derived,
    PREDICT_HIGH_VALUE_CLAIM(
        claimed_amount, length_of_stay_days,
        icd10_category_derived, claim_type
    ) AS high_value_prediction
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE claim_status = 'PENDING'
ORDER BY claimed_amount DESC;
```

---

### 2.5 Cortex Agent Building

**Prompt:**
```
Build a Cortex Agent called PMI_CLAIMS_ANALYST that lets a business
user ask natural language questions about INSURANCE.PMI.CLAIMS_SILVER.
It should use Cortex Analyst for structured SQL queries and
Cortex Search for looking up provider and ICD-10 information.
Deploy it to Snowflake Intelligence (CoWork).
```

**CoCo scaffolds:**

```sql
-- Step 1: Semantic View for the metric layer
CREATE OR REPLACE SEMANTIC VIEW INSURANCE.PMI.CLAIMS_SEMANTIC AS
SELECT
    claim_id, member_id, provider_id, plan_id, claim_date,
    diagnosis_code, icd10_category_derived, claim_type,
    claimed_amount, paid_amount, claim_status,
    length_of_stay_days, unrecovered_amount
FROM INSURANCE.PMI.CLAIMS_SILVER;

COMMENT ON COLUMN INSURANCE.PMI.CLAIMS_SEMANTIC.paid_amount IS
    'Amount the insurer paid to the provider. Coalesced — 0 for PENDING.';

COMMENT ON COLUMN INSURANCE.PMI.CLAIMS_SEMANTIC.icd10_category_derived IS
    'Clinical group derived from ICD-10 code: Cardiovascular, Oncology, ' ||
    'Musculoskeletal, Mental Health, Respiratory, Digestive, ' ||
    'Neurological, Diabetes, Orthopaedic / Trauma, Other.';
```

```python
# Step 2: Agent definition
agent_config = {
    "name": "PMI_CLAIMS_ANALYST",
    "description": "Answers natural language questions about PMI medical insurance claims.",
    "tools": [
        {
            "type": "cortex_analyst",
            "semantic_model": "INSURANCE.PMI.CLAIMS_SEMANTIC",
            "description": "Query structured claims: loss ratios, top claimants, trends"
        },
        {
            "type": "cortex_search",
            "service": "INSURANCE.PMI.PROVIDER_SEARCH",
            "description": "Look up provider details and ICD-10 code descriptions"
        }
    ],
    "model": "claude-sonnet-4-6",
    "guardrails": {
        "rbac_enforced": True,
        "pii_masking": True,
        "max_rows_returned": 1000
    }
}
```

---

## SECTION 3 — The Skills System

Skills are structured workflow definitions (SKILL.md files) that teach CoCo your domain-specific patterns, coding standards, and best practices. Once loaded, CoCo applies them automatically — you stop re-explaining the same rules on every prompt.

### 3.1 Built-in Skills (50+ Bundled)

Browse and invoke them from any surface:

```
/skill              # Open the skill browser
/skill list         # List all loaded skills
/skill search tasks # Find Task-related skills
$$                  # Show active skills for this session
```

**Key built-in skills for your stack:**

```
snowpark-python         — Snowpark Python patterns and best practices
snowflake-tasks         — Task DAG design, monitoring, error handling
snowflake-rbac          — Design RBAC hierarchies for governed data
cortex-agents           — Build and deploy Cortex Agents
data-quality            — DQ frameworks, assertions, monitoring patterns
mlops-on-snowflake      — Model training, registry, and inference deployment
```

### 3.2 Installing Community Skills

```bash
# Install the full Snowflake-Labs community skill collection
coco skill install https://github.com/Snowflake-Labs/coco-skills

# Or a specific skill
coco skill install https://github.com/Snowflake-Labs/coco-skills/tree/main/skills/snowflake-tasks

# Invoke with $
$snowflake-tasks "Design a Task DAG for the PMI claims pipeline with
                  retry logic and Slack alerting on failure"
```

### 3.3 Writing Your Own PMI Claims Skill

This is the highest-leverage thing you can build — it encodes your team's standards permanently so every CoCo session starts pre-loaded with them.

Create `skills/pmi-claims-patterns/SKILL.md` in your repo:

```markdown
# PMI Claims Engineering Patterns

## Purpose
Teaches CoCo the exact standards for working with INSURANCE.PMI.CLAIMS.

## Stack
- Snowflake-native only: Stored Procedures, Task DAGs, Dynamic Tables, Snowpark Python
- No external orchestration (no Airflow, no dbt)
- CI/CD via Azure DevOps with SnowSQL deployments

## Primary Objects
- INSURANCE.PMI.CLAIMS          — raw source table
- INSURANCE.PMI.CLAIMS_SILVER   — cleaned silver layer
- INSURANCE.PMI.DQ_LOG          — data quality audit log
- INSURANCE.PMI.TASK_RUN_LOG    — task execution audit log

## Business Rules
- loss_ratio = SUM(paid_amount) / SUM(claimed_amount)
- paid_amount is NULL for PENDING claims — always COALESCE(paid_amount, 0)
- DENIED claims are excluded from all silver transformations
- VARIANT metadata access: always GET_PATH() or colon notation (metadata:auth_code::STRING)
- High value claim threshold: paid_amount > 5000

## Coding Standards
1. Always use CTEs, never subqueries
2. Always COALESCE(paid_amount, 0) in aggregations
3. Always filter claim_date before any JOIN (micro-partition pruning)
4. ICD-10 ranges: always LEFT(diagnosis_code, 3) with STRING literals — never cast to INT
5. Use QUALIFY instead of ROW_NUMBER() subquery wrappers
6. Use SYSTEM$GET_PREDECESSOR_RETURN_VALUE for Task inter-task communication
7. Never SELECT * — always enumerate columns explicitly
8. Use NULLIF(denominator, 0) on all division operations

## ICD-10 Clinical Categories (validated)
Cardiovascular:       LEFT(diagnosis_code, 1) = 'I'
Oncology:             LEFT(diagnosis_code, 3) BETWEEN 'C00' AND 'D49'
Musculoskeletal:      LEFT(diagnosis_code, 1) = 'M'
Mental Health:        LEFT(diagnosis_code, 1) = 'F'
Respiratory:          LEFT(diagnosis_code, 1) = 'J'
Digestive:            LEFT(diagnosis_code, 1) = 'K'
Neurological:         LEFT(diagnosis_code, 1) = 'G'
Diabetes:             LEFT(diagnosis_code, 3) BETWEEN 'E10' AND 'E14'
Orthopaedic / Trauma: LEFT(diagnosis_code, 1) IN ('S', 'T')

## Standard Loss Ratio Template
ROUND(SUM(COALESCE(paid_amount, 0)) / NULLIF(SUM(claimed_amount), 0) * 100, 2)

## Data Quality Assertions (always include in stored procedures)
- claim_id: unique, not_null
- diagnosis_code: REGEXP_LIKE('^[A-Z][0-9]{2}(\.[0-9A-Z]{1,4})?$')
- procedure_code: REGEXP_LIKE('^[0-9]{5}$') where not null
- paid_amount <= claimed_amount always
- claim_status IN ('APPROVED', 'PENDING', 'APPEALED') in silver layer
```

**Install and invoke:**
```bash
coco skill install ./skills/pmi-claims-patterns

# Now invoke with $ prefix
$pmi-claims-patterns "Calculate loss ratio by icd10_category_derived
                       for 2024 using our standard template"
```

CoCo now applies your exact formula, COALESCE pattern, and ICD-10 mapping automatically.

### 3.4 Publishing to the Team Skill Catalog

```bash
# Publish to the org-wide Skill Catalog in Snowsight
/skill-catalog publish ./skills/pmi-claims-patterns

# Team members can browse and install
/skill-catalog
/skill-catalog search pmi
```

---

## SECTION 4 — CoCo Automations

Automations move CoCo from a productivity tool to a **production runtime agent**. Instead of manually prompting CoCo for recurring tasks, you schedule them to run autonomously on your behalf.

### 4.1 What Automations Can Do

- Run a morning data quality check and Slack-alert on failures
- Monitor the CLAIMS table for anomalous claim volumes
- Trigger event-driven workflows when new files land in a stage
- Execute pipeline refreshes on a cron schedule

Every Automation runs under your Snowflake RBAC and generates a full audit trail.

### 4.2 Morning DQ Health Check Automation

**In CoCo Desktop — Automations panel:**

```
Create an Automation called "PMI Claims Morning DQ Check"

Schedule: Daily at 07:00 UTC

Task:
Run the following checks on INSURANCE.PMI.CLAIMS_SILVER
for records loaded in the last 24 hours:

1. NULL claim_ids (expect 0)
2. paid_amount > claimed_amount (expect 0)
3. Invalid ICD-10 format — not matching ^[A-Z][0-9]{2} (expect 0)
4. Duplicate claim_ids (expect 0)
5. Total records loaded — alert if < 100 (possible pipeline failure)
6. Loss ratio — alert if > 95% (unusual — may indicate fraud or data error)

Post a formatted Slack summary to #data-quality for any failure.
Include check name, failure count, and up to 5 sample claim_ids.
```

**CoCo creates, schedules, and executes this each morning:**

```sql
WITH recent AS (
    SELECT * FROM INSURANCE.PMI.CLAIMS_SILVER
    WHERE silver_loaded_at >= DATEADD('day', -1, CURRENT_TIMESTAMP())
),

chk_null_ids AS (
    SELECT 'NULL_CLAIM_IDS' AS check_name, COUNT(*) AS failures, NULL AS samples
    FROM recent WHERE claim_id IS NULL
),

chk_paid_exceeds AS (
    SELECT 'PAID_EXCEEDS_CLAIMED' AS check_name, COUNT(*) AS failures,
           LISTAGG(claim_id, ', ') WITHIN GROUP (ORDER BY claim_id) AS samples
    FROM recent WHERE paid_amount > claimed_amount
),

chk_icd10 AS (
    SELECT 'INVALID_ICD10' AS check_name, COUNT(*) AS failures,
           LISTAGG(claim_id, ', ') WITHIN GROUP (ORDER BY claim_id) AS samples
    FROM recent
    WHERE NOT REGEXP_LIKE(diagnosis_code, '^[A-Z][0-9]{2}(\.[0-9A-Z]{1,4})?$')
),

chk_dupes AS (
    SELECT 'DUPLICATE_CLAIM_IDS' AS check_name,
           COUNT(*) - COUNT(DISTINCT claim_id) AS failures, NULL AS samples
    FROM recent
),

chk_volume AS (
    SELECT 'LOW_CLAIM_VOLUME' AS check_name,
           CASE WHEN COUNT(*) < 100 THEN 1 ELSE 0 END AS failures,
           COUNT(*)::VARCHAR AS samples
    FROM recent
),

chk_loss AS (
    SELECT 'HIGH_LOSS_RATIO' AS check_name,
           CASE WHEN ROUND(SUM(paid_amount) / NULLIF(SUM(claimed_amount),0)*100,2) > 95
                THEN 1 ELSE 0 END AS failures,
           ROUND(SUM(paid_amount)/NULLIF(SUM(claimed_amount),0)*100,2)::VARCHAR AS samples
    FROM recent
)

SELECT * FROM chk_null_ids
UNION ALL SELECT * FROM chk_paid_exceeds
UNION ALL SELECT * FROM chk_icd10
UNION ALL SELECT * FROM chk_dupes
UNION ALL SELECT * FROM chk_volume
UNION ALL SELECT * FROM chk_loss
ORDER BY failures DESC;
```

### 4.3 Event-Driven Automation (New File in Stage)

```
Create an Automation triggered when new files land in
@INSURANCE.STAGING.CLAIMS_LANDING_STAGE.

On trigger:
1. Run COPY INTO INSURANCE.RAW.CLAIMS_LANDING from the new file
2. Call TRANSFORM_PMI_CLAIMS_SILVER
3. If the procedure returns SUCCESS: update INSURANCE.PMI.LOAD_AUDIT
4. If it returns FAILED or WARNING: quarantine the file to
   @CLAIMS_QUARANTINE_STAGE and alert #data-engineering in Slack
```

---

## SECTION 5 — Cloud Agents

Cloud Agents let CoCo run long async tasks inside Snowflake's cloud without your machine staying open. You launch the task, close your laptop, and CoCo keeps running.

### 5.1 When to Use Cloud Agents vs Interactive

| Use Interactive CoCo | Use a Cloud Agent |
|---|---|
| Quick queries, exploratory work | Long-running migrations |
| Reviewing and iterating | Full schema rebuilds |
| Pair programming sessions | Nightly pipeline orchestration |
| Ad-hoc analysis | CI/CD triggered tasks |

### 5.2 Launching a Cloud Agent from Snowsight

```
[Snowsight → CoCo → New Cloud Agent]

Task: Migrate INSURANCE.PMI.LEGACY_CLAIMS (50M rows) to the new
INSURANCE.PMI.CLAIMS schema.

Steps:
1. Compare schemas and list all column mapping differences
2. Write and show me the migration script before running anything
3. Validate on a 1% sample first — stop and report if DQ fails
4. Load in batches of 500,000 rows to avoid warehouse timeouts
5. Write a checkpoint to INSURANCE.PMI.MIGRATION_LOG after each batch
6. Send a completion summary to Slack when done

Run this as a Cloud Agent — I'll be offline.
```

CoCo shows the plan, waits for your approval, then runs entirely in Snowflake's cloud. You get a Slack notification on completion.

### 5.3 Cloud Agent SDK — Triggering from Azure DevOps

```python
# trigger_coco_agent.py — called from your ADO pipeline
import snowflake.coco as coco

agent = coco.CloudAgent(
    connection = "snowflake_default",
    task = """
    Post-deployment task after tonight's ADO pipeline run:
    1. Rebuild INSURANCE.PMI.CLAIMS_SILVER via TRANSFORM_PMI_CLAIMS_SILVER
    2. Refresh the CLAIMS_MONTHLY_SUMMARY Dynamic Table manually
    3. Run all DQ checks — read INSURANCE.PMI.DQ_LOG for results
    4. If all DQ checks pass: swap the GOLD mart view alias to the new version
    5. If any DQ check fails: roll back and alert #data-engineering
    """,
    on_complete = "notify_slack:#data-engineering",
    rbac_role   = "DATA_ENGINEER"
)

agent_id = agent.launch()
print(f"Cloud Agent launched: {agent_id}")

# Optional: poll (or just wait for Slack notification)
status = coco.get_agent_status(agent_id)
print(status)
```

---

## SECTION 6 — Cortex Sense (Enterprise Memory)

Cortex Sense is CoCo's automatic context engine. It reads your query history, Horizon Catalog metadata, and usage signals to learn how your organisation defines its data — so every CoCo session starts contextually grounded.

### 6.1 What Cortex Sense Learns

After 1–2 weeks of query history across your account, Cortex Sense automatically infers:

- **"loss ratio"** means `SUM(paid_amount) / SUM(claimed_amount)` in your account
- **"active members"** means members with a claim in the last 12 months
- **"high value claim"** means `paid_amount > 5000` based on your query patterns
- **"the claims table"** means `INSURANCE.PMI.CLAIMS` not any other claims table
- **Your fiscal calendar** — if you consistently filter from `'2024-04-01'` (UK tax year), Cortex Sense learns your financial year definition

### 6.2 Accelerating Cortex Sense with Seed Queries

Run these once deliberately to anchor Cortex Sense to your domain vocabulary faster:

```sql
-- 1. Loss ratio (teaches the formula)
SELECT plan_id,
       ROUND(SUM(COALESCE(paid_amount,0)) / NULLIF(SUM(claimed_amount),0)*100, 2) AS loss_ratio
FROM INSURANCE.PMI.CLAIMS WHERE YEAR(claim_date) = 2024 GROUP BY plan_id;

-- 2. Active members (teaches your "active" definition)
SELECT COUNT(DISTINCT member_id) AS active_members
FROM INSURANCE.PMI.CLAIMS
WHERE claim_date >= DATEADD('year', -1, CURRENT_DATE());

-- 3. High value threshold (teaches £5,000)
SELECT claim_id, member_id, paid_amount
FROM INSURANCE.PMI.CLAIMS WHERE paid_amount > 5000;

-- 4. Fiscal year (teaches April start)
SELECT * FROM INSURANCE.PMI.CLAIMS
WHERE claim_date BETWEEN '2024-04-01' AND '2025-03-31';
```

After running these, your prompts can be much more concise:

```
Before: "Calculate loss ratio — paid / claimed, COALESCE NULLs, NULLIF zero division — for 2024."
After:  "Show me loss ratio by plan for the current fiscal year."
```

---

## SECTION 7 — Governance, RBAC & Security

This is CoCo's critical advantage in regulated PMI/healthcare environments.

### 7.1 How RBAC Works Inside CoCo

CoCo reads your live RBAC policies before generating code. If your role doesn't have access to a table, CoCo:

1. **Will not generate code** referencing that table
2. **Tells you** the table exists but is outside your role's scope
3. **Suggests** contacting your platform team to request access

This eliminates a whole class of errors where GitHub Copilot confidently generates code referencing tables the developer can't actually query.

### 7.2 The Three-Tier Approval System for Destructive Operations

For DROP, TRUNCATE, DELETE, or ALTER:

```
Tier 1: CoCo shows the plan and asks for confirmation
Tier 2: CoCo shows the exact SQL and asks again
Tier 3: For production tables tagged PHI_PRODUCTION,
        Multi-Party Approval (MPA) requires a named second approver
```

**Tag your PMI production tables:**
```sql
-- Tag CLAIMS as requiring MPA for destructive operations
ALTER TABLE INSURANCE.PMI.CLAIMS
    SET TAG INSURANCE.GOVERNANCE.SENSITIVITY = 'PHI_PRODUCTION';
```

### 7.3 VARIANT Column Prompt Injection Defense

The `metadata` VARIANT column contains free-text provider notes. A malicious provider could theoretically inject instructions via the notes field when CoCo reads it for summarisation. CoCo has built-in guardrails, but also sanitise on the way out:

```sql
SELECT claim_id,
       REGEXP_REPLACE(
           metadata:notes::STRING,
           '[<>{}\\[\\]]', ''
       ) AS safe_notes
FROM INSURANCE.PMI.CLAIMS
WHERE metadata:notes IS NOT NULL;
```

---

## SECTION 8 — MCP Integrations

CoCo supports Model Context Protocol (MCP), letting it connect to external tools and pull context from systems outside Snowflake.

### 8.1 Available MCP Connectors (GA)

```
GitHub            — Read issues, PRs, and branch status
Azure DevOps      — Read/create work items, pipeline status (your stack)
Jira              — Read/create tickets
Slack             — Send messages, read channel history
Google Workspace  — Read Docs, Sheets, Drive files
SAP               — SAP Business Data Cloud connector
```

### 8.2 Azure DevOps + CoCo (Your Stack)

Since you use Azure DevOps for CI/CD and project management:

```
Connect CoCo to our Azure DevOps project PMI-DATA-PLATFORM.

When I say "implement the story", I want CoCo to:
1. Read the ADO work item I specify
2. Understand the acceptance criteria in the description
3. Build the Snowflake objects described (stored procedures, tasks, or queries)
4. Run data quality checks in the CoCo sandbox
5. Generate a SnowSQL deployment script for the ADO pipeline to execute
6. Update the ADO work item to "In Review" with a comment summarising
   what was built and any DQ results
```

**After approving the plan:**
- CoCo reads the work item via ADO MCP
- Builds the Snowflake objects
- Runs DQ checks
- Produces a deployment script your existing ADO pipeline can consume
- Updates the work item automatically

### 8.3 GitHub MCP for Code Review

```
Read the open PR #87 in snowflake-labs/pmi-data-platform.
Review the Snowpark stored procedure changes against our
pmi-claims-patterns skill standards.
Flag any violations: missing COALESCE on paid_amount, SELECT *,
incorrect VARIANT access syntax, or missing NULLIF on denominators.
Post your review findings as a PR comment.
```

---

## SECTION 9 — Advanced Tips & Tricks

### Tip 1 — Snap & Ask (Visual Context)

In CoCo Desktop, screenshot a dashboard or query plan and ask CoCo to investigate:

```
[Screenshot: Snowsight dashboard showing claims by region with a Q3 spike]

"The Q3 spike is suspicious. Write a SQL query against
INSURANCE.PMI.CLAIMS_SILVER that drills into which diagnosis_codes,
providers, or plan_ids are driving the unusual Q3 paid_amount increase.
Compare Q3 2024 vs Q3 2023 for the same segments."
```

CoCo reads the screenshot, identifies the anomaly, and writes targeted investigative SQL.

### Tip 2 — Data Diffing for Schema Migration

```
Compare the schema of INSURANCE.PMI.CLAIMS (current production)
to INSURANCE.PMI.CLAIMS_V2 (proposed new schema).
Show: new columns, removed columns, changed data types.
Generate a migration stored procedure with backward-compatibility
considerations. Show the plan before generating any DDL.
```

**CoCo output:**
```sql
-- Schema diff result:
-- Added:   risk_score NUMBER(5,2), last_updated TIMESTAMP_NTZ
-- Removed: icd10_category (moved to silver layer only)
-- Changed: procedure_code VARCHAR(10) → VARCHAR(12)

CREATE OR REPLACE PROCEDURE INSURANCE.PMI.MIGRATE_CLAIMS_V2()
RETURNS VARCHAR
LANGUAGE SQL
AS
$$
BEGIN
    ALTER TABLE INSURANCE.PMI.CLAIMS
        ADD COLUMN risk_score    NUMBER(5,2),
        ADD COLUMN last_updated  TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP();

    ALTER TABLE INSURANCE.PMI.CLAIMS
        MODIFY COLUMN procedure_code VARCHAR(12);

    -- Backward compat view for any consumers still referencing icd10_category
    CREATE OR REPLACE VIEW INSURANCE.PMI.CLAIMS_COMPAT AS
    SELECT c.*, s.icd10_category_derived AS icd10_category
    FROM INSURANCE.PMI.CLAIMS c
    LEFT JOIN INSURANCE.PMI.CLAIMS_SILVER s USING (claim_id);

    RETURN 'Migration complete';
END;
$$;
```

### Tip 3 — Multi-Prompt Chaining

CoCo holds full session context. Chain complex investigations step by step:

```
Step 1: "Identify the top 5 ICD-10 categories by total paid_amount in 2024"
[CoCo: Cardiovascular £2.1M, Oncology £1.8M, ...]

Step 2: "Drill into Cardiovascular. Show the top 10 providers,
         their average paid per claim, and whether their
         paid/claimed ratio is above or below the Cardiovascular average."
[CoCo uses the Cardiovascular context from Step 1]

Step 3: "For the 3 providers with the highest ratio, build a Snowpark
         anomaly detection stored procedure that flags month-over-month
         cost spikes greater than 20%."
[CoCo builds on the provider list from Step 2]
```

### Tip 4 — FinOps / Credit Analysis

```
Analyse Snowflake credit consumption for the INSURANCE database
over the last 30 days. Which queries, users, and warehouses are
the most expensive? Is there a correlation between high-credit
queries and missing clustering on INSURANCE.PMI.CLAIMS?
Suggest specific optimisations with estimated credit savings.
```

CoCo queries `ACCOUNT_USAGE.QUERY_HISTORY` and `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY`, identifies expensive patterns, and generates specific ALTER TABLE / clustering recommendations.

### Tip 5 — Legacy Migration (Any ETL Tool → Snowflake-Native)

```
I'm uploading the XML export from a legacy ETL job that loads claims data.
Parse the job logic and rewrite it as:
1. A Snowpipe configuration for continuous ingestion from the source stage
2. A Snowpark Python stored procedure for the transformation logic
3. A Snowflake Task DAG that orchestrates both steps
Maintain the same business logic. Flag any source functions
that have no direct Snowflake equivalent.
```

CoCo loads the XML via VARIANT parsing, reverse-engineers the ETL logic, and produces the fully Snowflake-native equivalent.

---

## SECTION 10 — Pitfalls & How to Avoid Them

### Pitfall 1 — CoCo Skipping the Plan Step

**Problem:** Phrasing a prompt as a direct command can cause CoCo to skip the plan review.

```
# Risky — may execute immediately
"Truncate INSURANCE.PMI.CLAIMS and reload from landing."

# Safe — forces plan review
"Plan the steps to truncate INSURANCE.PMI.CLAIMS and reload from landing.
Show me the full plan and exact SQL before executing anything."
```

### Pitfall 2 — Cortex Sense Learning Ambiguous Definitions

If the team runs inconsistent queries (e.g. sometimes `paid_amount`, sometimes `settled_amount` for the same metric), Cortex Sense learns ambiguous definitions. Fix by running the canonical seed queries in Section 6.2 and avoiding inconsistent column aliasing in shared dashboards.

### Pitfall 3 — Skills Conflicts

If multiple skills define conflicting standards, CoCo produces inconsistent code.

```bash
# Check what's active
/skill list

# Deactivate a conflicting skill
coco skill deactivate legacy-sql-patterns

# Your custom skill should always win — invoke it explicitly
$pmi-claims-patterns "Build the loss ratio query"
```

### Pitfall 4 — Automation Cost Runaway

Automations scan tables on a warehouse and consume credits. A poorly designed hourly Automation doing a full CLAIMS scan will burn credits fast.

**Rules:**
- Always filter to `claim_date >= DATEADD('day', -1, CURRENT_DATE())` — never full scans
- Use `COMPUTE_WH_XS` for DQ checks; larger sizes only for actual transformations
- Review the query profile after the first 3 Automation runs

```sql
-- Monitor Automation credit usage
SELECT query_text, total_elapsed_time, credits_used_cloud_services
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE query_tag LIKE '%coco_automation%'
ORDER BY start_time DESC
LIMIT 20;
```

### Pitfall 5 — Cloud Agent Timeout on Large Migrations

Cloud Agents default to a 4-hour execution window. A 50M-row migration may exceed this.

**Fix — always structure large jobs with checkpoints:**
```
"Process the migration in batches of 500,000 rows.
After each batch, write a checkpoint to INSURANCE.PMI.MIGRATION_LOG
with the last processed claim_id. If the agent times out,
resume from the last successful checkpoint on next run."
```

### Pitfall 6 — VARIANT Access Hallucinations

CoCo occasionally generates PostgreSQL-style JSON access syntax for Snowflake VARIANT columns.

| CoCo Hallucination | Correct Snowflake |
|---|---|
| `JSON_EXTRACT(metadata, '$.auth_code')` | `metadata:auth_code::STRING` |
| `metadata->>'auth_code'` | `GET_PATH(metadata, 'auth_code')::STRING` |
| `JSON_VALUE(metadata, '$.flags[0]')` | `metadata:flags[0]::STRING` |

**Fix — add this to your custom skill and to every prompt involving VARIANT:**
```
VARIANT access: always use Snowflake colon notation (metadata:auth_code::STRING)
or GET_PATH(). Never JSON_EXTRACT, ->>, or JSON_VALUE.
```

### Pitfall 7 — Task DAG Resume Order

CoCo occasionally generates the `RESUME` statements in the wrong order. In Snowflake, you **must** resume child tasks before the root task. If you resume root first, child tasks won't execute.

```sql
-- WRONG ORDER — root first (CoCo sometimes generates this)
ALTER TASK TASK_RELOAD_RAW_CLAIMS RESUME;    -- root — wrong
ALTER TASK TASK_TRANSFORM_SILVER  RESUME;

-- CORRECT ORDER — children first, root last
ALTER TASK TASK_TRANSFORM_SILVER  RESUME;    -- child first
ALTER TASK TASK_ALERT_GATE        RESUME;    -- child first
ALTER TASK TASK_RELOAD_RAW_CLAIMS RESUME;    -- root last ✅
```

**Add to your skill:** `"Always resume child tasks before the root task."`

---

## Quick Reference — CoCo Command Cheatsheet

```
┌─────────────────────────────────────────────────────────────────────┐
│                    COCO COMMAND QUICK REFERENCE                     │
├────────────────────────┬────────────────────────────────────────────┤
│ SKILLS                 │                                            │
│ /skill                 │ Open skill browser                         │
│ /skill list            │ Show loaded skills                         │
│ /skill-catalog         │ Browse org-wide catalog                    │
│ $<skill-name> "prompt" │ Invoke a specific skill                    │
│ $$                     │ Show active skills this session            │
├────────────────────────┼────────────────────────────────────────────┤
│ AUTOMATIONS            │                                            │
│ /automation new        │ Create a new automation                    │
│ /automation list       │ View scheduled automations                 │
│ /automation pause <id> │ Pause a running automation                 │
├────────────────────────┼────────────────────────────────────────────┤
│ CLOUD AGENTS           │                                            │
│ /agent new             │ Launch a new cloud agent                   │
│ /agent status <id>     │ Check agent status                         │
│ /agent logs <id>       │ View agent execution logs                  │
├────────────────────────┼────────────────────────────────────────────┤
│ CONTEXT & GOVERNANCE   │                                            │
│ /rbac check <table>    │ Who can access this table and how?         │
│ /lineage <table>       │ Show upstream/downstream lineage           │
│ /diff <t1> <t2>        │ Schema diff between two tables             │
│ /cost last 7d          │ Credit consumption analysis                │
├────────────────────────┼────────────────────────────────────────────┤
│ SAFETY PROMPTS         │                                            │
│ "show plan first"      │ Force plan review before any execution     │
│ "use CTEs"             │ Enforce CTE style                          │
│ "Snowflake dialect"    │ Suppress non-Snowflake syntax              │
│ "batch in 500k rows"   │ Force chunked processing on large tables   │
│ "children first"       │ Remind CoCo of Task resume order           │
└────────────────────────┴────────────────────────────────────────────┘
```

---

## CoCo vs GitHub Copilot — When to Use Which

| Task | Use CoCo | Use GitHub Copilot |
|---|---|---|
| Write SQL against real Snowflake objects | ✅ Native schema context | ❌ Needs manual context injection |
| Build Snowpark stored procedures + silver layer | ✅ Catalog-aware generation | ⚠️ Generic Snowpark templates |
| Design and deploy Snowflake Task DAGs | ✅ Knows your real objects | ⚠️ No task dependency awareness |
| Build Cortex Agents / CoWork agents | ✅ Only tool for this | ❌ No knowledge of Cortex |
| Automate nightly pipelines + DQ checks | ✅ Automations feature | ❌ No execution capability |
| FinOps / credit analysis | ✅ Reads ACCOUNT_USAGE natively | ❌ |
| ADO work item → Snowflake deployment | ✅ MCP ADO integration | ❌ |
| Write Python outside Snowflake | ⚠️ Snowpark-centric | ✅ Full Python ecosystem |
| Debug Terraform / infrastructure code | ❌ | ✅ General purpose |
| Inline autocomplete in VS Code | ⚠️ Via extension | ✅ Seamless |

**The practical answer for your stack:** Use CoCo for everything inside the Snowflake perimeter — SQL, Snowpark, Task DAGs, Stored Procedures, Cortex Agents, FinOps, and governance. Use GitHub Copilot for Python application code, Azure DevOps pipeline YAML, infrastructure files, and anything that lives outside Snowflake. Use the Claude Code + CoCo plugin when you need both in the same session.
