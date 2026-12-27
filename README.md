# 📊 Production-Grade Financial Anomaly Detection & Governance System

> **An automated, hybrid financial auditing and governance pipeline** that combines deterministic business rules, branch-level statistical modeling ($Z$-Score), and structured AI diagnostics—complete with **Human-in-the-Loop (HITL)** feedback via Telegram and automated DevOps error monitoring.

## 🎯 Executive Summary & Business Value

Manual auditing of daily multi-branch financial transactions is slow, reactive, and prone to human oversight. Critical revenue leaks—such as duplicate vendor invoices, abnormal branch sales drops, unauthorized expense spikes, or corrupted POS records—often go undetected until month-end closing.

This system transforms financial monitoring from a manual spreadsheet review into a **proactive, auditable, and zero-hallucination governance engine**:

- **Zero Financial Hallucination:** Separates mathematical computation (JavaScript) from executive reasoning (LLM).

- **Eliminates Alert Fatigue:** Triages anomalies by severity—sending instant interactive alerts for `Critical` threats and a single daily digest for `Warning` items.

- **Closed-Loop Governance:** Finance managers classify alerts directly from Telegram (`Confirmed` vs. `False Positive`), updating the audit log in real time to measure and tune system precision.

- **Enterprise-Ready Reliability:** Enforces strict idempotency (zero duplicate alerts), automated data quality validation, and a dedicated system error-monitoring workflow.

## 🚀 Engineering Upgrades: Prototype vs. Production-Grade

| Dimension | Basic Prototype | This Production-Grade Architecture | Business & Technical Impact |
| ----- | ----- | ----- | ----- |
| **Detection Logic** | Static percentage drop (e.g., `-20%`) | **Hybrid Engine:** Deterministic rules (duplicate invoices, expense caps) + **Branch-level $Z$-Score** | Adapts to each branch's historical baseline and variance; reduces false alarms. |
| **AI Responsibility** | LLM calculates numbers & writes text | **Separation of Concerns:** JS computes all metrics (100% accuracy); Gemini writes structured executive diagnostics | Completely eliminates LLM numerical hallucination in financial reporting. |
| **Alert Management** | Instant message for every issue | **Severity Routing + Idempotency:** Instant `Critical` alerts, aggregated `Warning` digest, `Alert_Log` deduplication | Prevents manager alert fatigue and guarantees zero duplicate notifications. |
| **Governance (HITL)** | One-way notifications | **Interactive Telegram Webhooks:** Inline buttons update `Alert_Log` (`Confirmed` / `False Positive`) with timestamps | Turns a simple notifier into a measurable, auditable financial governance loop. |
| **Observability** | Fails silently on bad data or API errors | **Data Validation Layer** + Dedicated `03_System_Error_Monitor` linked to all pipelines | Catches incomplete POS records and alerts engineers immediately on system faults. |

## 🏗️ System Architecture

The solution is decoupled into **three specialized n8n workflows** to ensure maintainability, fault isolation, and clean execution logs:

```mermaid
flowchart TD
    subgraph WF1 ["Workflow 01: 01_Financial_Anomaly_Detector"]
        A["Schedule Trigger: Daily 08:00"] --> B["Read_Transactions"]
        B --> C["Read_Rules: Execute Once"]
        C --> D["Read_Alerts: Execute Once + Always Output"]
        D --> E["Anomaly_Engine: JS Validation, Rules, Z-Score & Idempotency"]
        E --> F{"Check_Anomalies: has_anomalies == true?"}
        F -- False --> G["Stop Silently"]
        F -- True --> H["AI_Financial_Analyst: Gemini 3.5 Flash-Lite + JSON Parser"]
        H --> I["Merge_AI_Data: Combine Metrics + AI Insights"]
        I --> J[("Log_To_Alert_Log: Append Row Status = Open")]
        I --> K{"Route_By_Severity"}
        K -- Critical --> L["Telegram_Critical: Instant Alert + Inline Buttons"]
        K -- Warning --> M["Aggregate"] --> N["Telegram_Warning_Digest: Single Daily Summary"]
    end

    subgraph WF2 ["Workflow 02: 02_Telegram_Manager_Feedback"]
        L -. Manager Clicks Button .-> O["Telegram Trigger: callback_query"]
        O --> P["Parse_Decision: Extract Action, alert_id & Timestamp"]
        P --> Q["Answer_Button_Click: Stop Loader Immediately"]
        Q --> R[("Update_Alert_Log: Match alert_id & Update Status")]
        R --> S["Send_Confirmation: Audit Receipt to Manager"]
    end

    subgraph WF3 ["Workflow 03: 03_System_Error_Monitor"]
        T["Error Trigger"] -. Monitors WF 01 & WF 02 .-> U["Send_Error_Alert: Workflow, Node, Error & URL"]
    end
```

## 🗄️ Data Architecture (`Financial_Anomaly_DB`)

Designed as a relational, three-tab data layer in Google Sheets (modularly decoupled for seamless migration to PostgreSQL, MySQL, or ERP APIs):

### 1. `Transactions` (Daily Financial Ledger)

Stores multi-branch sales and expense records.

- **Schema:** `txn_id` | `date` | `branch` | `type` (`Sale` / `Expense`) | `vendor_or_category` | `amount` | `invoice_no`

### 2. `Rules_Config` (Dynamic Business Rules Engine)

Decouples financial thresholds from the codebase, allowing non-technical finance managers to tune sensitivity without modifying n8n workflows.

- **Schema:** `rule_name` | `threshold_value` | `severity` | `active`

- **Active Configuration:**
  - `z_score_limit` = `2.0` (`Critical`)
  - `max_expense` = `5000` (`Warning`)
  - `duplicate_window_hours` = `48` (`Critical`)

### 3. `Alert_Log` (Audit Trail & Idempotency Store)

Tracks every detected anomaly from creation through human review.

- **Schema:** `alert_id` | `txn_id` | `detected_at` | `anomaly_type` | `severity` | `ai_summary` | `status` | `reviewed_at`

## 🧮 Hybrid Detection Engine & AI Layer

### 1. Deterministic & Statistical Computation (`Anomaly_Engine`)

All mathematical and logical checks execute deterministically in JavaScript:

- **Data Quality Validation:** Flags any record with a missing branch, invalid date format, or non-positive/missing amount before statistical processing.

- **Duplicate Invoice Detection:** Matches expenses sharing the same vendor and exact amount within the configured `duplicate_window_hours` (48h) rolling window.

- **Expense Cap Enforcement:** Flags any expense exceeding `max_expense` (`5,000`) and computes the exact excess amount.

- **Branch-Level Statistical Anomaly ($Z$-Score):** Computes each branch's historical mean ($\mu$) and standard deviation ($\sigma$) over the trailing baseline period, then evaluates the latest day's sales ($X$):

  $$Z = \frac{X - \mu}{\sigma}$$
If $|Z|$ exceeds `z_score_limit`, the transaction is flagged with its exact $Z$-Score and percentage variance.


- **Idempotency Gate:** Cross-references all detected `txn_id` values against `Alert_Log` and filters out any previously alerted transactions.

### 2. Structured AI Diagnostics (`AI_Financial_Analyst`)

- **Model:** `models/gemini-3.5-flash-lite` via `Basic LLM Chain`.

- **Guardrail:** Explicitly instructed **never to recalculate figures**, relying strictly on the pre-computed JSON metrics from `Anomaly_Engine`.

- **Structured Output Parser:** Enforces a strict JSON schema in professional Arabic for executive readability:

  ```json
  {
    "executive_summary": "Concise 2-line financial summary citing exact pre-computed metrics.",
    "probable_causes": [
      "Primary operational or technical root cause",
      "Secondary control or process root cause"
    ],
    "recommended_action": "Immediate, actionable directive for the Finance Manager."
  }
  ```

## 🧪 End-to-End Validation & Test Results

The system was validated against a **30-day multi-branch dataset** (`74 transactions` from `2026-11-24` to `2026-12-23` across `Branch_Riyadh` [baseline $\approx 10,000$] and `Branch_Jeddah` [baseline $\approx 8,000$]) containing **4 planted edge cases** on the final day:

| Txn ID | Branch | Anomaly Type | Computed Metrics | Severity | Verified System Action |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `TXN-071` | `Branch_Riyadh` | **Statistical Sales Anomaly** | Actual: `5,200` vs. Mean: `10,013.10` ($\sigma = 199.22$, $Z = -24.16$, `-48.1%`) | **Critical** | Instant Telegram alert + HITL buttons + Logged (`Open`) |
| `TXN-072` | `Branch_Riyadh` | **Duplicate Expense Invoice** | Vendor: `Al-Madar Logistics`, Amount: `2,400`, `INV-EXP-108` (matched `TXN-069` within 24h) | **Critical** | Instant Telegram alert + HITL buttons + Logged (`Open`) |
| `TXN-073` | `Branch_Jeddah` | **Excessive Expense** | Vendor: `Gulf Equipment Supply`, Amount: `7,850` (exceeds `5,000` cap by `+2,850`) | **Warning** | Aggregated into single Daily Warning Digest + Logged (`Open`) |
| `TXN-074` | `Missing` | **Data Quality Issue** | `INV-POS-302` missing branch name & valid amount | **Warning** | Aggregated into single Daily Warning Digest + Logged (`Open`) |

### Verified Production Tests

- ✅ **Idempotency Test:** Re-running `01_Financial_Anomaly_Detector` immediately after the first run halted cleanly at `Check_Anomalies` with `0` duplicate messages and `0` duplicate rows.

- ✅ **Human-in-the-Loop Test:** Clicking `✅ تأكيد المشكلة` (`confirm_<alert_id>`) and `❌ إنذار كاذب` (`false_<alert_id>`) in Telegram immediately cleared the button loader, updated `status` and `reviewed_at` in `Alert_Log` (preserving `txn_id`), and returned a formatted confirmation receipt.

- ✅ **Error Monitoring Test:** Verified `03_System_Error_Monitor` dispatches formatted Telegram error alerts containing workflow name, failing node, error message, and direct execution URL.

## 📈 Measuring Governance & System Accuracy (KPI)

By capturing manager feedback in `Alert_Log`, finance and data teams continuously measure alert quality and calibrate thresholds in `Rules_Config`:

$$
\text{Alert Precision} = \frac{\text{Confirmed Alerts}}{\text{Confirmed Alerts} + \text{False Positives}} \times 100
$$

- **High Precision ($\ge 85\%$):** Indicates well-calibrated thresholds and high manager trust.

- **Rising False Positives:** Triggers a 5-second adjustment to `z_score_limit` or `max_expense` in `Rules_Config`—zero code deployment required.

## 🖼️ Visual Showcase

| Workflow 01: Hybrid Detection & Parallel Routing | Interactive Telegram Critical Alert & HITL Receipt |
| :---: | :---: |
| ![Workflow 01](./assets/01_workflow_detector.png) | ![Telegram Alert](./assets/02_telegram_hitl.png) |

| Real-Time Audit Trail (`Alert_Log`) | Workflow 03: DevOps Error Monitoring Alert |
| :---: | :---: |
| ![Alert Log](./assets/03_alert_log.png) | ![Error Monitor](./assets/04_error_monitor.png) |

## 🛠️ Setup & Deployment Guide

1. **Database Setup:** Create a Google Sheet named `Financial_Anomaly_DB` with three tabs (`Transactions`, `Rules_Config`, `Alert_Log`) matching the schema above.

2. **Credentials Configuration (n8n Cloud):**
   - `Google Sheets OAuth2 API` (ensure both Drive and Sheets scopes are granted).
   - `Telegram API` (Bot Token from `@BotFather` + target manager `Chat ID`).
   - `Google Gemini (PaLM) API` (API key from Google AI Studio).

3. **Import & Link Workflows:**
   - Import [`01_Financial_Anomaly_Detector.json`](./workflows/01_Financial_Anomaly_Detector.json), [`02_Telegram_Manager_Feedback.json`](./workflows/02_Telegram_Manager_Feedback.json), and [`03_System_Error_Monitor.json`](./workflows/03_System_Error_Monitor.json).
   - In **Settings** for Workflows `01` and `02`, assign `03_System_Error_Monitor` as the **Error Workflow** and set your local **Timezone**.

4. **Publish:** Activate (`Publish`) Workflows `01` and `02`.

## 🔒 Security, Cost Efficiency & Scalability

- **Security:** Zero hardcoded secrets—all API keys and OAuth tokens are managed via n8n's encrypted Credentials Vault.

- **Cost Efficiency:** Running once daily consumes ~30 workflow executions/month, and `Check_Anomalies` halts LLM calls on normal days, keeping API costs near zero.

- **Enterprise Scalability:** Because ingestion, computation, AI reasoning, and alerting are decoupled, replacing Google Sheets with **PostgreSQL, Snowflake, BigQuery, or an ERP REST API** requires swapping only the read/write nodes—leaving the anomaly engine, AI layer, and Telegram governance untouched.

## 👤 Author

**Abduljabbar Al-Adhemah** — *Automation & Data Analytics Specialist*

*Building production-grade AI workflows, financial auditing systems, and data-driven automation.*

- 💼 **LinkedIn:** [linkedin.com/in/abduljabbar-al-adhemah](https://www.linkedin.com/in/abduljabbar-al-adhemah)
- 📧 **Email:** [abduljabbaralazimah@gmail.com](mailto:abduljabbaralazimah@gmail.com)
