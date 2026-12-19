# Process Design Document (PDD) — DocuGate Commercial Settlement & Document Clearing Automation

**Document Version:** `1.1`  
**Status:** Baseline Architecture Specification  
**Domain:** Enterprise Financial & Commercial Document Settlement Operations  
**Automation Stack:** DocuGate Control Plane (Django/React) · UiPath Solution v1.0.0 · n8n · Selenium QA (Allure)  
**Native Microsoft Visio Sources (`.vsdx`):** [`DocuGate_As_Is_Process.vsdx`](diagrams/DocuGate_As_Is_Process.vsdx) · [`DocuGate_To_Be_Process.vsdx`](diagrams/DocuGate_To_Be_Process.vsdx) · [`DocuGate_All_Processes.vsdx`](diagrams/DocuGate_All_Processes.vsdx)

---

## 1. Executive Summary & Business Objectives

Organizations handling high-volume commercial invoices, letters of credit, and cross-border settlements manually reconcile multiple spreadsheets, PDF rate circulars, core ledger systems, UI-only regulatory portals, and document archives.

### Target KPIs
- **Processing Time (AHT) Reduction:** 82% (from **10.0 min/case** manual As-Is baseline to **1.8 min/case** automated To-Be target).
- **Calculation & Data-Entry Error Rate:** Target **0%** deterministic calculation defects (enforced by automated unit & mocked tests in UiPath Test Explorer).
- **Segregation of Duties (SoD) Compliance:** **100%** server-enforced Four-Eyes (`Maker ≠ Checker`) approval with immutable field-level diff audit trails.
- **Recovery Time Objective (RTO) for Partial Failures:** **< 2 minutes** via atomic Saga step-checkpointing (zero double-settlements).

---

## 2. As-Is Process (Current Manual Baseline)

### 2.1 As-Is Operational Profile

| Operational Metric | Current Manual Baseline (As-Is) |
|---|---|
| Operating Schedule | Business Days, 09:00–17:00 |
| Average Daily Volume | 150–200 cases/day (Peak: 260/day) |
| Average Handling Time (AHT) | 10.0 minutes / case |
| Staffing Effort | 5 FTEs |
| Reference Rule Maintenance | 5–10 local Excel workbooks (high drift & unlicensed Excel risk) |
| Approval & Diff Mechanism | Emailed Excel Calculation Sheets via Outlook (zero field-level audit trail) |
| Partial-Failure Recovery | Manual reconciliation & local `Downloads` retry folders (25–45 min/incident) |

### 2.2 As-Is Cross-Functional Swimlane Diagram (Visio Format)

![DocuGate As-Is Process Swimlane](diagrams/01_DocuGate_As_Is_Process.png)

### 2.3 As-Is Step-by-Step Manual Procedure

| Step | Actor / Swimlane | Manual Action | Identified Pain Point / Risk |
|---|---|---|---|
| **A1** | Operations Maker | Logs into Intake & MIS portals and downloads 4 separate Excel exports. | Repetitive UI navigation; frequent portal session timeouts. |
| **A2** | Local Excel & PDFs | Opens 5+ local master workbooks (Fee Schedule, Duty Slabs, Special Instructions) and daily FX PDF. | Column-letter drift across versions; unlicensed Excel file-corruption risk. |
| **A3** | Local Excel & PDFs | Runs manual `VLOOKUP` joins across datasets, constructs Calculation Sheet, and enters yellow manual inputs. | High manual formula error rate; no automated unit verification. |
| **A4** | Operations Maker | Emails the Excel Calculation Sheet to Checker via Outlook. | No immutable Bot-vs-Maker diff trail; multiple conflicting spreadsheet versions. |
| **A5** | Operations Checker | Manually reviews Excel figures; if issues exist, emails workbook back for rework. | Slow turnaround; weak Segregation of Duties enforcement. |
| **A6** | CoreLedger Portal | Manually re-keys bill liquidation and financing payoff across multiple legacy UI screens. | Slow horizontal/vertical scrolling; blind override acceptance. |
| **A7** | CoreLedger / Local FS | If a partial failure or timeout occurs mid-entry, manually reconciles state and dumps failed files into local retry folders. | Risk of double-liquidation or double-booking on retry; unmasked local dumps. |
| **A8** | RegClear & DMS Portals | Manually submits regulatory filing and uploads/indexes supporting PDFs into DMS. | Fragile portal lockouts; manual metadata typing errors. |
| **A9** | Operations Checker | Performs final manual verification and emails end-of-day summary log. | Fragmented operational telemetry; reactive compliance reporting. |

---

## 3. To-Be Process (Automated DocuGate Architecture)

### 3.1 To-Be Target Operational Profile

| Operational Metric | Automated DocuGate Target (To-Be) |
|---|---|
| Operating Schedule | Continuous Headless Intake + Scheduled SLA & Batch Flushes |
| Throughput Capacity | Scales linearly via UiPath Orchestrator Queues (`DG_Settlements_Primary`) |
| Average Handling Time (AHT) | 1.5–2.0 minutes / case (**82% reduction**) |
| Staffing Effort | ~1.0 FTE (focused strictly on exception triage & Four-Eyes approval) |
| Reference Rule Maintenance | Versioned, Four-Eyes-governed PostgreSQL `MasterRuleSet` synced to VaultDMS |
| Approval & Diff Mechanism | Minimalist React Split-Pane Workbench with immutable Bot-vs-Maker Diff & `403 FOUR_EYES_VIOLATION` guard |
| Partial-Failure Recovery | Atomic 4-Step Saga Checkpointer with one-click **Idempotent Resume** (< 2 min RTO) |

### 3.2 To-Be Cross-Functional Swimlane Diagram — Part 1 of 2 (Intake, C# LINQ Engine, Maker-Checker & Dispatch)

![DocuGate To-Be Process Part 1](diagrams/02_DocuGate_To_Be_Process_Part1.png)

### 3.3 To-Be Cross-Functional Swimlane Diagram — Part 2 of 2 (Atomic 4-Step Saga, AI CV, Recovery & QA)

![DocuGate To-Be Process Part 2](diagrams/03_DocuGate_To_Be_Process_Part2.png)

### 3.4 To-Be Step-by-Step Automated Procedure

| Step | Layer / Actor | Automated / Governed Action | Key Security & Engineering Control |
|---|---|---|---|
| **T1** | UiPath App / Schedule | Operator triggers `DG_Dispatcher_WebDriver` (choosing run mode & uploading ad-hoc FX PDF to Storage Bucket) or runs on schedule. | Eliminates raw Studio input popups; secrets pulled from Orchestrator Credential Assets. |
| **T2** | UiPath Dispatcher (WebDriver) | Scrapes `/sandbox/intake` silently via **Headless W3C WebDriver** (no browser extensions) and parses FX PDF (with **AI Computer Vision** fallback if rasterized). | Low CV confidence (`< 0.90`) routes automatically to `NEEDS_EXTRACTION_REVIEW`. |
| **T3** | UiPath Coded C# + LINQ | `DatasetReconciliationService.cs` joins 4 tables in milliseconds; `SettlementCalculationEngine.cs` evaluates Fees, Multi-Year Duty Slabs, Code `99` VAT, and Splits; posts via `X-API-Key`. | Scoped SHA-256 hashed API key (`cases:ingest`); exact C# `decimal` math verified in **UiPath Test Explorer**. |
| **T4** | DocuGate Control Plane | Persists `SettlementCase` (UUID `correlation_id`) + 4 `PENDING` `SagaExecutionStep` records under tenant-scoped **PostgreSQL RLS**. | Zero BOLA/IDOR; single authoritative state machine. |
| **T5** | Maker (React Workbench) | Uploads supporting PDFs (**magic-byte verified**), fills yellow enrichment fields (FX/SWIFT/Splits), and submits; Django writes immutable `CaseFieldOverride` diffs. | Disguised scripts renamed to `.pdf` rejected (`400`); XSS inputs stripped; `HttpOnly` cookie auth. |
| **T6** | Checker (React Workbench) | Reviews highlighted Bot-vs-Maker Diff Table and approves. Django verifies **`Checker != Maker`** unconditionally (`403 FOUR_EYES_VIOLATION` if violated). | True Four-Eyes Segregation of Duties + optional TOTP MFA gate. |
| **T7** | Django → n8n Dispatch | Django emits one-way **HMAC-SHA256 signed** webhook (`SSRF`-checked); n8n validates schema (Set-IIFE → `400`), authenticates via OAuth2, and enqueues `CASE-{correlation_id}` (`retryOnFail: 3`). | Zero webhook ping-pong; anti-replay 300s timestamp window; global Error Workflow attached. |
| **T8** | UiPath Performer (Steps 1–2) | REFramework Performer reads Saga checkpoints (skipping `DONE` steps), executes **Step 1 CoreLedger SOAP** via `CoreLedgerXmlBuilder.cs` (auto-reopening `CL-CLOSED-97`), then **Step 2 Financing + AI Computer Vision** click on `/sandbox/legacy-terminal` HTML5 `<canvas>`. | Scrubbed XML logged as `[REDACTED]`; XXE blocked; `PROFIT_SHARING` strips `<OINT>/<PINT>`. |
| **T9** | UiPath Performer (Steps 3–4) | Executes **Step 3 RegClear Portal** (`YY04` zero-padding, `PaidAmount == 0` guard, **0-retry lockout policy**) and **Step 4 VaultDMS REST API** archival (composite uniqueness). | Zero double-filing; pluggable vendor-neutral DMS adapter. |
| **T10** | Recovery, Notify & QA | On any `PARTIAL_FAILURE`, supervisor clicks **Resume from Failed Step** (skipping committed steps). n8n flushes crash-safe 5-item settlement batches; **Selenium POM + Allure Report** verifies all portals & security gates in CI. | < 2-minute idempotent recovery; 0 CVEs (`pip-audit` / `npm audit`). |

---

## 4. Target Application Landscape (100% Synthetic Sandbox)

| Application | Integration Pattern | Purpose |
|---|---|---|
| **DocuGate Control Plane** (`/app/*`) | REST API (HTTPS + HMAC + HttpOnly JWT) | Single source of truth: State Machine, Four-Eyes Workbench, Master Rules, Saga Console, Masked XML Archive |
| **Synthetic Intake Portal** (`/sandbox/intake`) | **UiPath WebDriver Protocol (Headless)** | Pending commercial order queue, CSV exports, and synthetic PDFs (including scanned FX circulars) |
| **CoreLedger SOAP/XML Gateway** (`/api/v1/sandbox/core-ledger/soap/`) | **SOAP/XML API + LINQ-to-XML** | `QueryContract`, `ReopenContract` (auto-reopen on `CL-CLOSED-97`), `LiquidateContract`, `CreateFinancing` |
| **Legacy Visual Terminal** (`/sandbox/legacy-terminal`) | **UiPath AI Computer Vision (CV)** | Non-DOM HTML5 `<canvas>` screen simulating legacy override/confirmation terminal where selectors cannot attach |
| **RegClear Portal** (`/sandbox/regclear`) | **UiPath Modern UI (Object Repository)** | UI-only regulatory filing portal with `YY04` reference padding, duplicate check, and **0-retry lockout policy** |
| **VaultDMS Pluggable Adapter** (`/sandbox/vault-dms` & REST API) | **Vendor-Neutral REST API** | Document archival, major/minor versioning, composite metadata uniqueness, OCR status, and Master Table sync |

---

## 5. Core Business Rules & Calculation Engine

1. **Multi-Dataset Reconciliation (C# LINQ):** Join `ScrutinyQueue` ⋈ `PayablesLedger` ⋈ `ShipmentSchedule` ⋈ `FundingAccounts`. Aggregate committed amount per `(ClientCode, GroupId)` and compare against available balance to classify `"FUND_AVAILABLE"` vs. `"INSUFFICIENT_FUND"`.
2. **Tiered Duty Slab & Multi-Year Rule (Lambda Evaluator):**
   - `<= 100,000` → `0` | `100,001–500,000` → `150` | `500,001–1,000,000` → `500` | `1,000,001–10,000,000` → `3,000` | `10,000,001–50,000,000` → `15,000` | `> 50,000,000` → `40,000`.
   - If the linked facility originated in a **prior calendar year**, compute `Slab(PriorYearClosingDue) + Slab(CurrentOutstanding)`.
3. **Standard Processing & Discrepancy Fees:**
   - Collection Fee: `MAX(0.15% × Principal, 500.00)` (local currency equivalent).
   - Fixed Handling Fee: `100.00`; Withholding Tax: `0.50% × NetProceeds`.
   - Cross-Border Tier: `<= \$10,000` → `\$25`; `> \$10,000` → `\$50`. Domestic Tier: `< \$5,000` → `\$15`; `\$5,000–\$10,000` → `\$25`; `> \$10,000` → `\$50`.
4. **Tax Waiver Code Check (Zero Ambiguity):** Inspect Instrument Reference (`16-char`: positions `9–10`; `12-char`: positions `5–6`). Code `"99"` → `TaxWaiverEligible = true` (explicitly verified in UiPath Test Explorer).
5. **Quarterly Capitalization Scheduler:** Compute exact calendar quarter-ends (`Mar 31`, `Jun 30`, `Sep 30`, `Dec 31`) strictly between `SettlementDate` and `MaturityDate` for `STANDARD` financing; skip for `PROFIT_SHARING` mode.
6. **4-Way Split Settlement (`S01`–`S04`):** Distribute net proceeds across up to 4 accounts with `SplitPct = ROUND((SplitAmount / TotalAmount) * 100, 3)`.
7. **Regulatory Reference Padding:** Locate `YY04` marker in Source Reference; if followed by 4 digits, zero-pad to 5 digits (`YY040NNNN`); if 5 digits, keep as-is.

---

## 6. Exception Matrix (Known Business & System Exceptions)

| Category | Code / Trigger | Automated Action | Retry Policy |
|---|---|---|---|
| **Business** | `BRE_ALREADY_SETTLED` (`CoreLedger` status = `SETTLED`) | Skip liquidation; mark Business Exception; notify Maker | **0 retries** |
| **Business** | `BRE_CLOSED_CONTRACT` (`CL-CLOSED-97`) | Trigger `ReopenContract` SOAP call, verify active status, retry Modify/Liquidate once | **1 controlled reopen** |
| **Business** | `BRE_DUPLICATE_REG_FILING` (`PaidAmount != 0` in RegClear) | Log in Already-Filed register; skip submission; preserve idempotency | **0 retries** |
| **Business** | `BRE_FOUR_EYES_VIOLATION` | Server blocks Maker from approving own case (`HTTP 403`) | **0 retries** |
| **Business** | `BRE_LOW_CV_CONFIDENCE` (`< 0.90` on scanned FX PDF) | Pause straight-through flow; route case to `NEEDS_EXTRACTION_REVIEW` | **0 retries** |
| **System** | `SYS_PORTAL_AUTH_LOCKOUT` (RegClear login fail) | **Halt immediately (0 retries)** to avoid 20-minute regulatory account lockout; alert Admin | **0 retries (by design)** |
| **System** | `SYS_LEDGER_TIMEOUT` (HTTP 502/504 / transient network) | Bounded exponential retry (`maxTries = 3`); verify state before re-submitting | **Up to 3 retries** |
| **System** | `SYS_PARTIAL_SAGA_COMMIT` (Step 1 succeeded; Step 2/3/4 failed) | Persist `PARTIAL_FAILURE` checkpoint in Django; allow Supervisor to **Resume from Failed Step** | **Manual/Idempotent Resume** |
