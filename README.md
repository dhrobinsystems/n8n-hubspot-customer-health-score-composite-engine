# n8n-hubspot-customer-health-score-composite-engine

A deterministic, rate-limit-safe n8n workflow engine that synthesizes weighted customer telemetry across **product usage**, **support ticket velocity**, **NPS**, **invoice payment timeliness**, and **executive sponsor engagement** into a single **0–100 Red / Yellow / Green** HubSpot health score with idempotent CRM updates and tier-downgrade Slack alerting.

```
+-----------------------+     +----------------------------+     +----------------------------------+
| Daily Cron / Manual   | --> | Config & Weight Guardrail  | --> | HubSpot Customer Company Search  |
+-----------------------+     +----------------------------+     +----------------------------------+
                                                                                    |
                                                                                    v
+-----------------------+     +----------------------------+     +----------------------------------+
| Rate-Limit Cool-Down  | <-- | Safety Gate: Live & Diff?  | <-- | Batch Iterator + Signal Joiner   |
+-----------------------+     +----------------------------+     | (Tickets 30d + Exec Sponsors)    |
        |                       |                        |       +----------------------------------+
        |                       v (True)                 v (False)
        |             +-------------------+    +-------------------+
        |             | HubSpot PATCH +   |    | Dry-Run / Hash    |
        |             | Slack Downgrade   |    | Skip Audit Log    |
        |             +-------------------+    +-------------------+
        +-----------------------+------------------------+
                                |
                                v
                  +---------------------------+
                  | Execution Audit Summary   |
                  +---------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Most CRM health scores fail in production because they rely on opaque black-box formulas, overwrite HubSpot properties every night even when nothing changed (polluting property history), or hammer HubSpot's Search API until `429 Too Many Requests` errors break the run.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Idempotency & History Hygiene** | Writing identical scores every 24 hours bloats HubSpot property history and triggers downstream workflows redundantly. | Computes a deterministic 16-char SHA-256 hash (`chs_last_payload_hash`) of `{compositeScore, healthTier, breakdown}` and skips `PATCH` calls unless state actually changed. |
| **Safe Staging & Rollout** | Importing a workflow immediately mutates live customer records and alerts Customer Success channels prematurely. | Enforces `HEALTH_ENGINE_DRY_RUN=true` by default and supports `HEALTH_ENGINE_TEST_PREFIX=zzz_TEST_` to isolate test records before production cutover. |
| **Configuration Integrity** | Misconfigured environment variables cause weights to sum to `>1.0` or inverted Red/Yellow/Green cutoffs. | Fails fast in **Guardrail - Validate Weights & Thresholds** if weights deviate from `1.00` by more than `0.001` or if `green_min <= yellow_min`. |
| **API Rate-Limit Protection** | Unbounded parallel HTTP requests exceed HubSpot's Search API burst limit (`4 requests/sec` per private app). | Processes accounts via **Rate-Limit Batch Iterator** (`HEALTH_ENGINE_BATCH_SIZE`) paired with configurable **Rate-Limit Cool-Down Delay** (`HEALTH_ENGINE_BATCH_DELAY_MS`) and exponential retry backoff. |
| **Signal Explainability** | A bare number (`42`) gives a Customer Success Manager zero context on *why* an account is slipping. | Stores a structured JSON pillar breakdown (`chs_pillar_breakdown_json`) alongside the score and embeds per-pillar sub-scores directly in Slack downgrade alerts. |
| **Alert Fatigue Prevention** | Alerting every day an account stays in `Red` trains teams to mute the Slack channel. | Triggers Slack notifications strictly on **tier downgrades** (`Green -> Yellow`, `Green -> Red`, `Yellow -> Red`), suppressing steady-state noise. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Daily Health Engine Schedule"] --> CFG["Load & Validate Runtime Config"]
    T2["Manual On-Demand Run"] --> CFG
    CFG --> VAL["Guardrail - Validate Weights & Thresholds"]
    VAL --> SEARCH["HubSpot - Search Active Customer Companies"]
    SEARCH --> SPLIT["Split Active Customer Records"]
    SPLIT --> BATCH["Rate-Limit Batch Iterator"]
    BATCH -- "Done" --> SUM["Generate Execution Audit Summary"]
    BATCH -- "Each Batch" --> TIX["HubSpot - Fetch 30d Support Tickets"]
    BATCH -- "Each Batch" --> EXEC["HubSpot - Fetch Executive Sponsors"]
    TIX --> MERGE["Merge Company Signals"]
    EXEC --> MERGE
    MERGE --> CALC["Compute Weighted Composite Health Score"]
    CALC --> GATE{"Safety Gate - Live Mode & State Changed?"}
    GATE -- "True" --> PATCH["HubSpot - Write Composite Health Score"]
    GATE -- "False" --> SKIP["Audit Log - Dry-Run / Unchanged Record"]
    PATCH --> DOWN{"Filter - Health Tier Downgrade Alert?"}
    DOWN -- "True" --> SLACK["Slack - Notify CS on Tier Downgrade"]
    DOWN -- "False" --> WAIT["Rate-Limit Cool-Down Delay"]
    SLACK --> WAIT
    SKIP --> WAIT
    WAIT --> BATCH
```

### Stage-by-Stage Node Reference

1. **Triggers (`Daily Health Engine Schedule`, `Manual On-Demand Run`)**
   - Runs daily at `06:00` instance time via cron (`0 6 * * *`) or on demand during sandbox validation.
2. **Configuration & Guardrails (`Load & Validate Runtime Config`, `Guardrail - Validate Weights & Thresholds`)**
   - Reads environment variables with safe fallbacks, coerces numeric weights/thresholds, and aborts execution before making any external API call if weights do not sum to `1.00` or if threshold boundaries overlap.
3. **Cohort Extraction (`HubSpot - Search Active Customer Companies`, `Split Active Customer Records`)**
   - Queries `/crm/v3/objects/companies/search` filtered to `lifecyclestage = customer` (and optionally `name CONTAINS_TOKEN zzz_TEST_*` when `HEALTH_ENGINE_TEST_PREFIX` is set).
   - Retrieves baseline company-level usage, NPS, billing, and prior health-score properties in a single read payload.
4. **Batched Signal Enrichment (`Rate-Limit Batch Iterator`, `HubSpot - Fetch 30d Support Tickets`, `HubSpot - Fetch Executive Sponsors`, `Merge Company Signals`)**
   - Iterates over companies in deterministic slices (`batch_size`, default `25`).
   - Fetches associated support tickets created within `LOOKBACK_SUPPORT_DAYS` (default `30`) and associated contacts tagged with `hs_buying_role` in `EXECUTIVE_SPONSOR`, `DECISION_MAKER`, or `CHAMPION`.
5. **Composite Scoring & Diff Engine (`Compute Weighted Composite Health Score`)**
   - Normalizes each of the 5 pillars onto an integer `0–100` scale, applies configured weights, assigns `Green` / `Yellow` / `Red`, evaluates downgrade transitions, and generates a 16-character SHA-256 fingerprint (`payload_hash`).
6. **Safety Gate, Mutation & Alerting (`Safety Gate - Live Mode & State Changed?`, `HubSpot - Write Composite Health Score`, `Filter - Health Tier Downgrade Alert?`, `Slack - Notify CS on Tier Downgrade`, `Audit Log - Dry-Run / Unchanged Record`)**
   - Writes updated properties to HubSpot only when `dry_run === false` AND `is_changed === true`.
   - Dispatches a formatted Slack Block Kit alert only when `is_tier_downgrade === true`.
7. **Throttling & Run Telemetry (`Rate-Limit Cool-Down Delay`, `Generate Execution Audit Summary`)**
   - Pauses `batch_delay_ms` between batches and emits a final JSON run summary containing tier distribution, downgrade counts, and total CRM mutations.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer (supports `scheduleTrigger` v1.2, `httpRequest` v4.2, `if` v2.2, and Node.js `crypto` module in Code nodes).
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled if your self-hosted n8n instance restricts built-in modules in Code nodes.

### HubSpot Private App Scopes
Create a dedicated HubSpot Private App (`YOUR_HUBSPOT_CREDENTIAL`) with the following minimum scopes:

| Scope | Access Type | Purpose |
| :--- | :--- | :--- |
| `crm.objects.companies.read` | Read | Search `customer` companies and read usage, billing, NPS, and prior health properties. |
| `crm.objects.companies.write` | Write | Update `chs_*` composite score, tier, breakdown JSON, timestamp, and hash properties. |
| `crm.objects.contacts.read` | Read | Query associated executive sponsors/decision makers and last engagement timestamps. |
| `crm.objects.tickets.read` | Read | Query associated support tickets created within the rolling 30-day lookback window. |

### Required Custom HubSpot Company Properties
Create these custom properties under **Settings -> Data Management -> Properties -> Company** before running in live mode:

| Internal Name | Label | Field Type | Notes |
| :--- | :--- | :--- | :--- |
| `chs_composite_score` | Composite Health Score | Number | Stores integer `0–100`. |
| `chs_health_tier` | Health Tier | Dropdown Select | Options: `Green`, `Yellow`, `Red`, `Unscored`. |
| `chs_previous_health_tier` | Previous Health Tier | Single-line text | Stores prior tier for transition auditing. |
| `chs_pillar_breakdown_json` | Health Pillar Breakdown (JSON) | Multi-line text | Stores serialized JSON of pillar scores and telemetry counts. |
| `chs_last_evaluated_at` | Health Last Evaluated At | Single-line text / Datetime | ISO-8601 UTC timestamp of last state mutation. |
| `chs_last_payload_hash` | Health Last Payload Hash | Single-line text | 16-char SHA-256 fingerprint for idempotency. |
| `chs_product_active_seats` | Product Active Seats | Number | Synced from product analytics / warehouse. |
| `chs_product_licensed_seats` | Product Licensed Seats | Number | Synced from subscription / billing system. |
| `chs_product_weekly_active_ratio` | Product Weekly Active Ratio | Number | Decimal `0.00–1.00` (e.g., `0.82` = 82% WAU/MAU). |
| `chs_nps_latest_score` | Latest NPS Score | Number | Integer `-100` to `100` (blank defaults to neutral `60/100`). |
| `chs_invoice_avg_days_past_due` | Invoice Avg Days Past Due | Number | Synced from accounting / ERP connector. |
| `chs_invoice_overdue_count` | Overdue Invoice Count | Number | Count of currently past-due open invoices. |

### Slack Bot Scopes (Optional Alerting)
If enabling tier-downgrade alerts (`YOUR_SLACK_CREDENTIAL`):
- `chat:write` — Post downgrade notifications to `YOUR_SLACK_CHANNEL_NAME`.
- `chat:write.public` — Required only if posting to public channels without inviting the bot first.

---

## Quick Start & Staged Go-Live Steps

Follow this 4-stage rollout protocol to prevent accidental CRM mutations or Slack noise.

### Stage 1: Import & Configure Environment
1. Copy `.env.example` to `.env` in your n8n host environment and keep `HEALTH_ENGINE_DRY_RUN=true`.
2. Import `workflow.json` into n8n via **Workflows -> Import from File**.
3. Bind `YOUR_HUBSPOT_CREDENTIAL` and `YOUR_SLACK_CREDENTIAL` inside the HTTP Request nodes.

### Stage 2: Seed Synthetic Test Companies (`zzz_TEST_`)
1. Set `HEALTH_ENGINE_TEST_PREFIX=zzz_TEST_` in your environment variables.
2. Create 3 synthetic Company records in HubSpot with `lifecyclestage = customer`:
   - `zzz_TEST_Acme_Green_Corp` (high seat utilization, 0 tickets, NPS `70`, `0` days past due)
   - `zzz_TEST_Beacon_Yellow_Inc` (moderate usage, 3 open tickets, NPS `10`, `8` days past due)
   - `zzz_TEST_Cobalt_Red_LLC` (low seat usage, 2 urgent tickets, NPS `-40`, `25` days past due)

### Stage 3: Execute Dry-Run Validation
1. Click **Test workflow** (triggers `Manual On-Demand Run`).
2. Inspect **Audit Log - Dry-Run / Unchanged Record** and **Generate Execution Audit Summary**:
   - Confirm `dry_run: true` and `records_mutated: 0`.
   - Verify expected scores (`Green`, `Yellow`, `Red`) match your business rules.

### Stage 4: Controlled Live Cutover
1. Set `HEALTH_ENGINE_DRY_RUN=false` while keeping `HEALTH_ENGINE_TEST_PREFIX=zzz_TEST_`.
2. Run once manually and inspect the 3 test companies in HubSpot to verify all `chs_*` properties populated cleanly.
3. Run a second time immediately without changing data—confirm **Safety Gate - Live Mode & State Changed?** routes all 3 records to **Audit Log - Dry-Run / Unchanged Record** (idempotency verified).
4. Clear `HEALTH_ENGINE_TEST_PREFIX=` (empty string), activate `Daily Health Engine Schedule`, and clean up the `zzz_TEST_` companies.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `HEALTH_ENGINE_DRY_RUN` | Boolean | `true` | When `true`, computes all scores and logs audit output without sending `PATCH` requests to HubSpot or Slack alerts. |
| `HEALTH_ENGINE_TEST_PREFIX` | String | `""` | Optional company name token filter (e.g., `zzz_TEST_`) to restrict execution to test records during staging. |
| `HEALTH_ENGINE_BATCH_SIZE` | Integer | `25` | Number of customer companies processed per batch loop. |
| `HEALTH_ENGINE_BATCH_DELAY_MS` | Integer | `1200` | Cool-down pause in milliseconds between batches to respect HubSpot Search API rate limits. |
| `WEIGHT_PRODUCT_USAGE` | Float | `0.30` | Weight applied to Product Usage pillar (`0.00–1.00`). |
| `WEIGHT_SUPPORT_VELOCITY` | Float | `0.20` | Weight applied to Support Ticket Velocity pillar (`0.00–1.00`). |
| `WEIGHT_NPS` | Float | `0.15` | Weight applied to NPS pillar (`0.00–1.00`). |
| `WEIGHT_INVOICE_TIMELINESS` | Float | `0.20` | Weight applied to Invoice Payment Timeliness pillar (`0.00–1.00`). |
| `WEIGHT_EXEC_ENGAGEMENT` | Float | `0.15` | Weight applied to Executive Sponsor Engagement pillar (`0.00–1.00`). |
| `THRESHOLD_GREEN_MIN` | Integer | `75` | Minimum composite score (`0–100`) required for `Green` classification. |
| `THRESHOLD_YELLOW_MIN` | Integer | `45` | Minimum composite score (`0–100`) required for `Yellow` classification; scores below this classify as `Red`. |
| `LOOKBACK_SUPPORT_DAYS` | Integer | `30` | Rolling window in days for querying associated HubSpot support tickets. |
| `LOOKBACK_EXEC_DAYS` | Integer | `45` | Rolling window in days for scoring executive sponsor email/meeting recency. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name or channel ID for tier-downgrade alerts. |

---

## Data / Payload / Field / Assertion Reference

### Pillar Scoring Formulas (`0–100` Normalized Scale)

1. **Product Usage (`weight: 0.30`)**
   $$\text{SeatUtilization} = \min\left(100, \frac{\text{ActiveSeats}}{\max(1, \text{LicensedSeats})} \times 100\right)$$
   $$\text{ProductScore} = \text{round}\left(0.5 \times \text{SeatUtilization} + 0.5 \times (\text{WeeklyActiveRatio} \times 100)\right)$$

2. **Support Ticket Velocity (`weight: 0.20`)**
   $$\text{SupportScore} = \max\left(0, 100 - (5 \times \text{Tickets}_{30d} + 12 \times \text{HighUrgentTickets}_{30d} + 8 \times \text{OpenTickets})\right)$$

3. **NPS (`weight: 0.15`)**
   - If `chs_nps_latest_score` is present (clamped to `[-100, 100]`):
     $$\text{NPSScore} = \text{round}\left(\frac{\text{RawNPS} + 100}{2}\right)$$
   - If no survey response exists (`null` / empty): defaults to neutral `60` so un-surveyed accounts are not artificially penalized into `Red`.

4. **Invoice Payment Timeliness (`weight: 0.20`)**
   $$\text{InvoiceScore} = \max\left(0, \text{round}\left(100 - (2.5 \times \text{AvgDaysPastDue} + 15 \times \text{OverdueInvoiceCount})\right)\right)$$

5. **Executive Sponsor Engagement (`weight: 0.15`)**
   - Evaluates associated contacts where `hs_buying_role` is `EXECUTIVE_SPONSOR`, `DECISION_MAKER`, or `CHAMPION`.
   - If zero executive contacts exist on the account: `20`.
   - If executive contacts exist with no recorded touchpoint: `25`.
   - Otherwise uses the most recent touchpoint ($\max(\text{hs\_sales\_email\_last\_replied}, \text{notes\_last\_contacted})$) across `LOOKBACK_EXEC_DAYS`:
     $$\text{ExecScore} = \text{round}\left(35 + 65 \times \max\left(0, 1 - \frac{\text{AgeMs}}{\text{LookbackMs}}\right)\right)$$

### Serialized `chs_pillar_breakdown_json` Schema

```json
{
  "product_usage": 84,
  "support_velocity": 75,
  "nps": 85,
  "invoice_timeliness": 100,
  "exec_engagement": 88,
  "telemetry": {
    "active_seats": 42,
    "licensed_seats": 50,
    "tickets_30d": 2,
    "high_priority_tickets_30d": 0,
    "open_tickets": 1,
    "avg_days_past_due": 0,
    "overdue_invoices": 0,
    "exec_sponsors_tracked": 2
  }
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **HubSpot `429` Rate Limits & Transient `5xx` Errors:**
  - Every HubSpot HTTP node is configured with `maxTries: 3` and `waitBetweenTries: 1500–2000ms`, complemented by **Rate-Limit Batch Iterator** (`batch_size: 25`) and **Rate-Limit Cool-Down Delay** (`1200ms`).
  - Note that each company batch issues 2 Search API requests (Tickets + Contacts). At `batch_size: 25`, keep `batch_delay_ms >= 1200` to stay safely beneath HubSpot's `4 requests/second` Search API ceiling.
- **Missing or Null Telemetry Fields:**
  - `licensed_seats = 0` or `null` is guarded via `Math.max(..., 1)` to prevent `NaN` / division-by-zero errors.
  - Missing `chs_nps_latest_score` falls back to `60` rather than `0` (which would falsely represent a `-100` detractor score).
  - Accounts with zero associated tickets or zero executive contacts return empty `results: []` arrays and are scored deterministically without throwing null-reference exceptions.
- **Zero Matching Customer Records:**
  - If **HubSpot - Search Active Customer Companies** returns `0` companies, **Split Active Customer Records** returns `[]` and cleanly terminates the execution without triggering downstream errors.
- **Idempotency & Rollback:**
  - Because `chs_previous_health_tier` and `chs_last_payload_hash` are stored on every write, re-running after fixing a bad input property automatically recomputes the hash and overwrites stale values on the next run.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Workflow fails immediately at **Guardrail - Validate Weights & Thresholds** | Environment weights do not sum to `1.00` (e.g., `0.30 + 0.25 + 0.15 + 0.20 + 0.15 = 1.05`). | Adjust `WEIGHT_*` variables in `.env` so their sum equals `1.00` (`±0.001`). |
| `429 Too Many Requests` on `/crm/v3/objects/tickets/search` | `HEALTH_ENGINE_BATCH_SIZE` is too large or `HEALTH_ENGINE_BATCH_DELAY_MS` is too short for HubSpot's Search API (`4 req/s`). | Lower `HEALTH_ENGINE_BATCH_SIZE` to `10` and increase `HEALTH_ENGINE_BATCH_DELAY_MS` to `2500`. |
| HubSpot `PATCH` returns `400 PROPERTY_DOESNT_EXIST` | One or more `chs_*` custom company properties have not been created in the target HubSpot portal. | Create all 6 output `chs_*` properties listed in [Prerequisites](#required-custom-hubspot-company-properties). |
| `Error: Cannot find module 'crypto'` in Code node | Self-hosted n8n restricts Node.js built-in modules inside the sandbox. | Set `NODE_FUNCTION_ALLOW_BUILTIN=crypto` in your n8n container environment and restart n8n. |
| All accounts score `20` on Executive Sponsor Engagement | Associated contacts do not have `hs_buying_role` set to `EXECUTIVE_SPONSOR`, `DECISION_MAKER`, or `CHAMPION`. | Populate HubSpot's native **Buying Role** property on key customer stakeholders or expand the `values` array in **HubSpot - Fetch Executive Sponsors**. |
| No Slack messages sent despite `Red` accounts | Account was already `Red` on the previous run (`is_tier_downgrade === false`) or `HEALTH_ENGINE_DRY_RUN=true`. | Expected behavior—alerts fire only on downward tier transitions in live mode. |

---

## Repository Layout

```text
n8n-hubspot-customer-health-score-composite-engine/
├── .env.example              # Safe environment variable template with default weights and thresholds
├── .gitignore                # Excludes .env secrets, local logs, and OS/editor artifacts
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Complete architectural guide, formulas, setup, and runbook
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized execution audit summary, breakdown JSON, and Slack alert payload
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-customer-health-score-composite-engine`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
