# Finance Intelligence Platform — Technical Architecture

An AI-assisted platform that automates the ingestion, validation, analysis, and reporting of financial data — built as a self-directed practice project against a simulated client brief.

| | |
|---|---|
| **Simulated Client** | "Horizon Capital Partners" — a fictional persona used to give this build a realistic business brief. Not a real company or a paid engagement. |
| **Document** | Technical Architecture Reference |
| **Primary Source** | `docs/architecture.md` |
| **Prepared** | 2026 |
| **Test Suite** | 65 automated tests passing (`pytest`) |

`Python 3.11` `FastAPI` `OpenAI LLM` `n8n Workflow` `Airtable` `65 Tests Passing`

> **How to read this document:** every capability described here is marked either *Implemented*, *Partially implemented*, or *Design only*. Proposed/future architecture is never presented as already built — see [Section 2](#section-2--component-responsibilities) for the authoritative status of each stage.

## Contents

1. [System Architecture](#section-1--system-architecture)
2. [Component Responsibilities](#section-2--component-responsibilities)
3. [Data Flow](#section-3--data-flow)
4. [Technology Choices](#section-4--technology-choices)
5. [Error Handling](#section-5--error-handling)
6. [Testing Approach](#section-6--testing-approach)
7. [Scalability Considerations](#section-7--scalability-considerations)
8. [Related Documentation](#section-8--related-documentation)
9. [Resources](#resources)

## Section 1 · System Architecture

The Finance Intelligence Platform automates the financial reporting workflow described in the brief: it ingests spreadsheet data, validates and cleans it, calculates key financial metrics, uses AI to generate executive insights and flag anomalies, then stores the results and distributes reports while maintaining an audit trail.

The system is a single linear pipeline fronted by one HTTP API (FastAPI) and orchestrated end-to-end by one workflow tool (n8n). Each stage is independently testable and reviewable, so a human can verify or override any step without re-deriving the whole pipeline.

**Pipeline Overview**

```
CSV / Excel Upload → Validation & Cleaning        (src/ingestion/)
        ↓
KPI Engine — deterministic, no AI                 (src/analytics/kpi_engine.py)
        ↓
AI Analysis — LLM-based                           (src/ai/)
        ↓
Production API (FastAPI)                          (src/api/main.py)
        ↓
Workflow Orchestration (n8n)                       (n8n/Finance-Intelligence-Pipeline.json)
        ↓
Data Storage (Airtable)  +  Notifications (Slack/Email)
```

*Not shown: a human approval gate before distribution, role-based access control, and batch processing — none of these exist yet (see Section 2).*

**Workflow Implementation (n8n)**

The diagram above is implemented concretely as an importable n8n workflow. The screenshot below is the actual workflow graph: a `Webhook` trigger calls the FastAPI backend, a `Switch` node branches on severity, and each branch writes to Airtable and/or notifies Slack/Email; a separate failure branch archives and audits processing errors instead of silently dropping them.

![n8n workflow](assets/n8n-workflow.png)
*Fig. 1 — Imported n8n workflow (`n8n/Finance-Intelligence-Pipeline.json`), as rendered in the n8n editor.*

## Section 2 · Component Responsibilities

Every stage in the pipeline maps to a concrete module. The table below states, for each stage, exactly what it owns and its current implementation status — distinguishing what is built today from what remains a design proposal.

`DONE` implemented in production code · `PARTIAL` implemented in part · `NOT BUILT` not yet built

| Stage | Owns | Status |
|---|---|---|
| Ingestion (CSV) | `src/ingestion/reader.py` — `csv.DictReader` | DONE |
| Ingestion (Excel) | `src/ingestion/reader.py` (openpyxl) — implemented but `/analyze` only accepts .csv today | PARTIAL |
| Validation | `src/ingestion/validator.py` — required fields, date/amount/category format, duplicate transaction ID | DONE |
| Cleaning | `src/ingestion/cleaner.py` — whitespace trim, currency uppercasing | DONE |
| Deduplication | `src/ingestion/deduplicator.py` | DONE |
| KPI calculation | `src/analytics/kpi_engine.py` — deterministic, unit-tested | DONE |
| Anomaly detection | `src/ai/anomaly_detector.py` — LLM-based; no separate statistical rule exists (see callout below) | DONE |
| Executive summary generation | `src/ai/prompt_builder.py` + `anomaly_detector.py` | DONE |
| HTTP API | `src/api/main.py` — `GET /health`, `POST /analyze` | DONE |
| Structured error handling | `src/api/errors.py` — no raw tracebacks returned to callers | DONE |
| Retries / backoff (OpenAI) | `src/ai/openai_client.py` — exponential backoff on transient failures | DONE |
| Logging | `src/logging_config.py` — console + rotating file (`logs/app.log`) | DONE |
| Workflow orchestration | `n8n/Finance-Intelligence-Pipeline.json` | DONE |
| Data storage (Airtable) | Per-severity Archive Report / Update Audit Trail nodes in the n8n workflow | DONE (n8n) |
| Notifications (Slack / Email) | Per-severity Slack/Email nodes in the n8n workflow | DONE (n8n) |
| Approval workflow before distribution | Design specified in `role-based-access-design.md` | NOT BUILT |
| Role-based access control | Design specified in `role-based-access-design.md`; no auth in `src/api/` today | NOT BUILT |
| Batch processing (multi-file uploads) | Design in `batch-processing.md`; one file per request today | NOT BUILT |
| Enterprise throughput (10k+ records/day) | Roadmap in `scalability-10k-records-per-day.md`; not load-tested | NOT BUILT |
| Centralized monitoring / observability | File + console logs exist; no dashboard — see `monitoring-metrics.md` | PARTIAL |

> **Anomaly detection is entirely LLM-based.** There is no separate deterministic/statistical anomaly rule (e.g. a threshold or rolling-average check) sitting in front of the AI layer today. This is a known, documented trade-off — `design_review.md` recommends splitting detection into a deterministic check inside the KPI Engine feeding an LLM explanation step, but that recommendation has not been implemented. The KPI Engine itself remains deterministic-math-only; all anomaly judgment currently happens inside the AI layer.

**Module Ownership Boundaries**

- `src/ingestion/` — read, validate, clean, dedupe raw uploads
- `src/analytics/` — all financial calculation; deterministic, no AI
- `src/ai/` — prompt construction, LLM invocation, response validation; never recalculates a KPI
- `src/api/` — HTTP orchestration only; no business logic of its own
- `src/models/` — shared `Transaction` / `Client` data contracts
- `src/config.py` / `logging_config.py` — cross-cutting runtime concerns
- `n8n/` — orchestration, storage routing, notifications

## Section 3 · Data Flow

End-to-end, a single upload moves through the system as follows:

1. A user uploads a financial CSV to `POST /analyze` (or triggers the n8n `Webhook`, which calls the same endpoint).
2. Ingestion reads the file and validation ensures it matches the expected schema (`data_schema.md`, `validation_rules.md`).
3. Cleaning and deduplication standardize and prepare the surviving rows.
4. The KPI Engine calculates financial metrics from the validated transactions.
5. The AI layer builds a prompt from those KPIs, sends it to OpenAI, and parses the response into a structured Anomaly Report (executive summary + severity-ranked anomalies).
6. The API returns that report as JSON. When run through n8n, the Switch node routes it by severity to the Airtable archive/audit-trail nodes and the Slack/Email notification nodes; a separate failure branch handles pipeline errors instead of silently dropping them.
7. Every step logs to `logs/app.log` (API layer) and to the n8n execution history (workflow layer).

**Request/Response Shape**

```
CSV → FastAPI → Pipeline → KPI Engine → Prompt Builder → OpenAI LLM Client → OpenAI → Anomaly Detector → JSON Response
```

**Severity Routing**

Once an Anomaly Report is returned, the n8n `Switch` node inspects the highest severity present and routes to one of four branches — **low**, **medium**, **high**, or **critical** — each with its own Airtable archive node, audit trail update, and (where configured) Slack/Email notification. A separate failure branch (`Archive Report: Processing Failures`, `Update Audit Trail: Fail`) handles pipeline errors so they are recorded rather than dropped.

## Section 4 · Technology Choices

| Component | Technology | Why |
|---|---|---|
| Backend API | FastAPI | Typed, fast to develop, built-in OpenAPI docs for the `/analyze` contract |
| Workflow orchestration | n8n | Visual workflows, built-in retries, self-hostable (ADR-001) |
| AI analysis | OpenAI (`gpt-4o-mini` default) | Natural-language summaries and anomaly explanations from structured KPI data |
| Data storage | Airtable | Simple relational storage for the MVP; not intended as the long-term store at scale |
| Notifications | Slack / Email (Gmail) | Stakeholder communication, routed by anomaly severity |
| Source data | CSV (live), Excel (library-ready) | Universal spreadsheet compatibility; `.xlsx` parsing via `openpyxl` handles formulas, merged cells, and hidden sheets |

**Why n8n (ADR-001)** — n8n was selected over hand-rolled Python microservices or a SaaS tool such as Zapier/Make. Rationale: visual workflows are easy to review non-technically, built-in integrations reduce development time, it supports retries/error handling natively, and it is open-source and self-hostable — avoiding vendor lock-in as workflow complexity grows. The accepted trade-off is that very large workflows can become visually unwieldy; this is a documented, known cost, not an oversight.

**Why OpenAI, and Where It Stops** — OpenAI is used specifically for the narrative half of the AI step — turning structured KPI data into a readable executive summary and anomaly explanation. All arithmetic (totals, revenue by client, expense breakdown, monthly totals) is computed deterministically in `src/analytics/kpi_engine.py` *before* the model ever sees the data; the prompt explicitly instructs the model never to recompute or invent figures. This keeps the numbers the AI reasons over auditable, even though the anomaly *judgment* itself is LLM-based.

**Why Airtable (for now)** — Airtable is an intentional MVP-scale choice: fast to stand up, no schema migrations needed to iterate, and sufficient for validated current volume. It is explicitly **not** treated as the long-term store — per-base row caps and API rate limits make it the platform's most direct constraint on reaching enterprise throughput (see Section 7).

## Section 5 · Error Handling

**API Layer** — `src/api/errors.py` catches every failure mode and returns a structured `{"error": "<Type>", "message": "<detail>"}` response with an appropriate HTTP status code. Unhandled exceptions are logged with their full traceback server-side but never expose that traceback or the original exception text to the caller.

| Situation | Exception Raised | HTTP Status |
|---|---|---|
| Upload isn't `.csv` | `InvalidFileError` | 400 |
| Pipeline can't read the file (e.g. bad encoding) | `CSVProcessingError` | 400 |
| Every row fails validation | `ValidationFailedError` | 422 |
| LLM response isn't valid / schema-matching JSON | `AnomalyGenerationError` | 502 |
| OpenAI request fails after retries exhausted | `OpenAIServiceError` | 502 |
| OpenAI request times out on every attempt | `OpenAITimeoutServiceError` | 504 |
| Missing `OPENAI_API_KEY` | `ConfigurationError` | 500 |
| Anything else unhandled | generic handler | 500 |

**OpenAI Client Resilience** — `src/ai/openai_client.py` retries only genuinely transient failures — connection errors, timeouts, rate limits, and 5xx responses — with exponential backoff (1s, 2s, 4s, ..., scaled by `Settings.openai_retry_count`). Non-retryable errors (bad request, auth failure, malformed/empty response) raise immediately, since retrying them cannot succeed. All four custom exceptions (`OpenAITimeoutError`, `OpenAIRequestError`, `OpenAIResponseError`, `OpenAIConfigurationError`) subclass a common `OpenAIClientError`, so callers can catch one type when only "did the integration fail" matters.

**Workflow-Level Handling (n8n)** — A dedicated failure branch in the n8n workflow archives and audits processing errors (`Archive Report: Processing Failures`, `Update Audit Trail: Fail`) rather than dropping them. Notifications are only triggered from the success and failure branches that already ran — there is no separate silent-drop path in the current workflow.

> **Design principle:** no failure mode in this system returns a raw Python traceback or unredacted exception text to a caller. Every error path is a typed, intentional response.

## Section 6 · Testing Approach

The automated suite covers every module in `src/` end to end — ingestion, KPI calculation, prompt building, AI response parsing, the OpenAI client's retry/backoff behavior, and the FastAPI endpoints — with **no test making a real network call**. LLM calls are faked (a `RecordingLLMClient` / `FakeLLMClient`) or mocked (`unittest.mock.patch` on the OpenAI SDK) throughout.

```
python -m pytest -q  →  65 passed
```

| Test File | Feature Covered | Tests |
|---|---|---|
| `test_ingestion.py` | CSV/XLSX reading, validation, cleaning, deduplication, hidden sheets, merged cells | 9 |
| `test_kpi_engine.py` | Revenue/expense/net-profit totals, per-client and per-category grouping, monthly totals, largest transactions | 6 |
| `test_prompt_builder.py` | Prompt section structure, JSON schema documentation, ledger truncation, currency formatting | 12 |
| `test_anomaly_detector.py` | LLM response parsing/validation, malformed JSON handling, severity normalization, timezone-aware timestamps | 18 |
| `test_openai_client.py` | Retry/backoff, exhausted retries, non-retryable errors, empty/malformed responses, exception hierarchy | 11 |
| `test_api.py` | HTTP endpoints, error-to-status-code mapping, scrubbed 500 responses | 9 |

**Manual & End-to-End Scenarios** — Beyond the automated suite, `docs/test-scenarios.md` records manual scenarios exercised through the FastAPI Swagger UI and the full imported n8n workflow: CSV upload, XLSX rejection (API currently accepts CSV only), duplicate transactions, missing required values, currency/whitespace normalization, an OpenAI timeout retrying three times before routing to the failure workflow, the health endpoint, and empty/malformed CSV handling. All ten recorded scenarios pass.

**Testing Principles Applied**

- **No network calls in the automated suite** — every OpenAI interaction is faked or mocked, so the suite runs deterministically and offline.
- **Behavior over text-pinning** — prompt-builder tests assert on section headings, labels, and counts, not the full rendered prompt string, so cosmetic copy changes don't break tests.
- **Real fixtures for real edge cases** — XLSX tests build actual workbooks in-memory (hidden sheets, merged cells) with `openpyxl` rather than hand-crafted mocks.
- **Error paths are first-class** — malformed JSON, missing fields, invalid severities, exhausted retries, and unhandled exceptions are all explicitly tested, not just the happy path.

## Section 7 · Scalability Considerations

The current architecture is a single FastAPI instance, a synchronous pipeline, and one n8n workflow processing one file at a time. This is the right foundation to validate correctness first — it has **not** been load-tested against, or proven capable of, an enterprise-scale volume (10,000+ records/day). The recommendations below are a migration path that extends the existing pipeline; none require a rewrite.

**Current Constraints**

- Synchronous request handling — `/analyze` blocks for the full pipeline duration, including the OpenAI round-trip
- Single upload per request — no batch endpoint; N files require N sequential requests
- No distributed workers or documented multi-instance deployment
- Airtable serves as both report store and audit trail, sharing one rate-limit budget for both
- One OpenAI request per upload — no batching across files
- Entire file held in memory during ingestion — unproven beyond sample-data row counts
- No caching layer — every upload is fully reprocessed, even if identical to a prior one
- No concurrency/backpressure handling for simultaneous uploads

**Enterprise Scalability Roadmap** *(proposed — not implemented)*

| Layer | Recommendation |
|---|---|
| Compute | Horizontal FastAPI scaling behind a load balancer; convert `/analyze` to `async def` and move blocking I/O off the request thread |
| Processing model | Queue-based architecture (e.g. Celery/RQ or n8n queue mode) decoupling "file received" from "file processed"; dedicated worker pools, with AI workers scaled independently since OpenAI is the slowest step |
| Data storage | Migrate off Airtable to a transactional store (e.g. PostgreSQL) with real concurrency guarantees and no per-base rate ceiling; add indexing and partitioning by client/date |
| Caching | Redis (or equivalent) for OpenAI response caching keyed by prompt hash, and KPI result caching for repeated uploads |
| Infrastructure | Containerization, orchestration (Kubernetes/Docker Swarm), autoscaling, cloud object storage for raw file archival |
| AI cost/latency | Request queuing for OpenAI calls, response caching, prompt-size minimization beyond the current 200-row ledger cap, token-usage monitoring |
| Observability | Aggregate metrics (requests/min, queue depth, OpenAI latency, Airtable error rate, throughput vs. the 10k/day target) into a real dashboard, replacing today's per-request log lines |

> **Framing:** every item above is additive to the existing `Read → Validate → Clean → Dedupe → KPI Engine → AI → Store → Notify` pipeline. Reaching enterprise-scale throughput means changing *how much of the pipeline runs concurrently and where its data lives*, not changing what the pipeline does.

## Section 8 · Related Documentation

This document summarizes `docs/architecture.md` for a technical audience. For full detail, see the source documents in the project repository:

| Document | Covers |
|---|---|
| `docs/architecture.md` | Primary source for this document — full pipeline, component status, data flow, error handling, security |
| `docs/decisions.md` | Architecture Decision Records (ADR-001: n8n as orchestration platform) |
| `docs/data_schema.md` / `validation_rules.md` | The ingestion contract — column definitions and validation rules |
| `docs/role-based-access-design.md` | RBAC and approval-workflow design (not implemented) |
| `docs/batch-processing.md` | Batch-upload design (not implemented) |
| `docs/scalability-10k-records-per-day.md` | Full scaling roadmap and gap analysis |
| `docs/performance-optimization.md` | Implemented optimizations vs. enterprise-scale recommendations |
| `docs/monitoring-metrics.md` | Current logging vs. proposed centralized observability |
| `docs/design_review.md` | Pre-build architecture review — open risks and recommendations |
| `docs/automated-test-coverage.md` / `test-scenarios.md` | Per-test breakdown and manual end-to-end scenarios |

Generated from `docs/architecture.md` and the current state of the `src/`, `tests/`, and `n8n/` directories. Where this document and the Markdown source diverge in the future, `docs/architecture.md` remains authoritative.

## Resources

Want to verify or explore this further? Here you go.

| | |
|---|---|
| **GitHub repository** — full source, commit history, 65 passing tests | [github.com/Terrytd0/Finance-Intelligence-Platform](https://github.com/Terrytd0/Finance-Intelligence-Platform) |
| **README** — setup, architecture overview, full feature list | [README.md](https://github.com/Terrytd0/Finance-Intelligence-Platform/blob/main/README.md) |
| **Video walkthrough** — live demo of the pipeline end to end | [Watch on Google Drive](https://drive.google.com/file/d/1UpfjaNU0RA04sAGkG8iZx2dRtsSEJ5Tg/view?usp=sharing) |
| **n8n workflow file** — the importable orchestration workflow | [n8n/Finance-Intelligence-Pipeline.json](https://github.com/Terrytd0/Finance-Intelligence-Platform/blob/main/n8n/Finance-Intelligence-Pipeline.json) |
| **Case Study** — the companion document to this architecture reference | [case-study.md](case-study.md) |
| **Full docs folder** — architecture, ADRs, scalability & RBAC design notes | [docs/](https://github.com/Terrytd0/Finance-Intelligence-Platform/tree/main/docs) |

---
*Finance Intelligence Platform · Technical Architecture · Self-directed portfolio project*
