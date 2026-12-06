# Technical Specification Document (TSD)

**Product:** Agent Workbench for Research and Verification
**Version:** 1.0
**Audience:** Developers, QA engineers
**Question answered:** What exactly is built, against which
interfaces, schemas and limits? (IMPLEMENTATION.)

> Fictional scenario for documentation practice. Stack versions
> marked "prototype" are the real versions pinned by the linked
> prototypes. Measured values cited in section 6 are prototype
> results, not production results.

## 1. Technology stack

| Layer | Choice | Notes |
| --- | --- | --- |
| Language | Python 3.12 | All three prototypes run on Python 3.12 |
| Deliberation graph | LangGraph 1.2.25, langgraph-checkpoint-sqlite 3.1.3 | Pinned by multi-agent-langgraph-lab; state checkpointed to SQLite |
| Browser automation | Playwright (Chromium, headless) | Pinned by browser-agent-lab (playwright >= 1.40); one screenshot per step |
| Retrieval | BM25 plus TF-IDF hybrid, optional query rewrite and rerank | rag-eval-lab is standard-library only; production adds a neural embedding provider behind the same interface (SDD D5) |
| API | REST, JSON, token authentication | Section 3 |
| Console | Server-rendered web application served by the same process | Console plus API first (PRD section 6) |
| Storage | SQLite for run state and checkpoints; file store for gathered content, screenshots and exports; separate index files for reference corpus and external content | Corpus separation is physical, not a flag (SDD section 5.4) |
| Scheduling | In-process scheduler with persisted schedules | M5 |

## 2. Conventions

- All timestamps are ISO 8601 UTC.
- All IDs are UUIDs.
- Costs are recorded in token-equivalent units (TEU), the same
  unit the browser-agent-lab prototype budgets in: one observe and
  act cycle costs 10 TEU plus 1 TEU per interactive element on the
  page.
- Errors return a JSON body: `{"error": {"code": "...", "message": "..."}}`.

## 3. API specification

Base path: `/api/v1`. All endpoints require a tenant API token
(`Authorization: Bearer <token>`). Requests without a valid token
return 401 (PRD FR-12 acceptance criterion).

### 3.1 Create a task run

`POST /api/v1/runs`

Request:

```json
{
  "template_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "input": {
    "facts": [
      {"claim": "The venue opens at 9:00", "source_hint": "official venue page"},
      {"claim": "The event is held on 2027-03-14", "source_hint": "organizer announcement"}
    ]
  }
}
```

Response (201):

```json
{
  "run_id": "1b9d6bcd-bbfd-4b2d-9b5d-ab8dfbbd4bed",
  "status": "queued",
  "template_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "budget_cap_teu": 200
}
```

### 3.2 Read run status

`GET /api/v1/runs/{run_id}`

Response (200):

```json
{
  "run_id": "1b9d6bcd-bbfd-4b2d-9b5d-ab8dfbbd4bed",
  "status": "awaiting_approval",
  "steps": 6,
  "cost_teu": 84,
  "budget_cap_teu": 200,
  "stop_reason": null,
  "verifier_verdict": "pass",
  "judge_verdict": "pass",
  "draft_id": "9e107d9d-3725-4a1e-9c3d-3f6c2f0e8a41"
}
```

Status values: `queued`, `running`, `stopped`, `awaiting_approval`,
`finalized`, `returned`.

### 3.3 Approve or return a draft

`POST /api/v1/drafts/{draft_id}/approval`

Request:

```json
{ "decision": "approve", "comment": "Citations checked." }
```

Response (200): the updated draft, including `finalized: true` when
the decision is `approve`. The endpoint refuses with 403 when the
caller lacks the Research Lead role, and finalize and export
endpoints refuse with 409 when no approval row exists (SDD D3).

### 3.4 Retrieve a finalized report

`GET /api/v1/reports/{report_id}?format=markdown` (or `html`)

Returns the report body in which every factual claim carries its
citation, and unverified facts are marked "not verified"
(PRD FR-07, FR-10).

### 3.5 Retrieve an audit record

`GET /api/v1/runs/{run_id}/audit`

Response (200, excerpt):

```json
{
  "run_id": "1b9d6bcd-bbfd-4b2d-9b5d-ab8dfbbd4bed",
  "events": [
    {"t": "2027-01-05T01:00:03Z", "type": "step", "detail": "Opened official venue page", "url": "https://example-venue.jp/info"},
    {"t": "2027-01-05T01:00:11Z", "type": "verdict", "detail": "Verifier: goal met, citations present"},
    {"t": "2027-01-05T01:02:40Z", "type": "approval", "detail": "Approved by research lead", "user": "p1-user-id"}
  ],
  "cost_teu": 84,
  "stop_reason": null
}
```

### 3.6 Templates

`GET /api/v1/templates`, `POST /api/v1/templates`,
`PATCH /api/v1/templates/{id}` for template, allowlist, budget cap
and schedule management (Research Lead role only).

## 4. Data schema

SQLite tables. The reference corpus index and the external content
index are separate files; there is no shared table between them
(SDD section 5.4).

```sql
CREATE TABLE task_templates (
  id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('gathering','verification','report')),
  prompt_skeleton TEXT NOT NULL,
  allowlist TEXT NOT NULL,              -- JSON array of domains
  budget_cap_teu INTEGER NOT NULL DEFAULT 200,
  schedule TEXT,                        -- cron expression or NULL
  created_by TEXT NOT NULL
);

CREATE TABLE runs (
  id TEXT PRIMARY KEY,
  template_id TEXT NOT NULL REFERENCES task_templates(id),
  status TEXT NOT NULL,
  started_at TEXT, finished_at TEXT,
  steps INTEGER NOT NULL DEFAULT 0,
  cost_teu INTEGER NOT NULL DEFAULT 0,
  stop_reason TEXT,                     -- NULL on completion
  created_by TEXT NOT NULL
);

CREATE TABLE gathered_content (          -- external store, untrusted
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(id),
  url TEXT NOT NULL,
  fetched_at TEXT NOT NULL,
  extracted_text TEXT NOT NULL,
  screenshot_path TEXT
);

CREATE TABLE reference_documents (       -- tenant corpus only
  id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  file_name TEXT NOT NULL,
  section TEXT,
  chunk_text TEXT NOT NULL,
  promoted_from TEXT                     -- gathered_content id if a human promoted it, else NULL
);

CREATE TABLE drafts (
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(id),
  body TEXT NOT NULL,
  claims TEXT NOT NULL,                  -- JSON: [{text, citation or "not verified"}]
  critique_notes TEXT,
  judge_verdict TEXT,
  verifier_verdict TEXT,
  finalized INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE approvals (
  id TEXT PRIMARY KEY,
  draft_id TEXT NOT NULL REFERENCES drafts(id),
  approver TEXT NOT NULL,
  decision TEXT NOT NULL CHECK (decision IN ('approve','return')),
  comment TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE audit_records (
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(id),
  event_log TEXT NOT NULL,               -- ordered JSON events
  retained_until TEXT NOT NULL           -- default 24 months (NFR-7)
);
```

## 5. Module specifications

### 5.1 M1 Deliberation Engine

LangGraph StateGraph. Nodes: planner, research, analysis, critique,
judge, finalize. Workers run in parallel after the planner; the
judge may return one worker for exactly one retry, with the failed
rubric lines as the reason. State is checkpointed to SQLite, with a
fresh thread id per run (the prototype merged runs when a thread id
was reused; the fix is part of this specification). Worker internals
are replaceable functions: the prototype workers are deterministic
local functions, and an LLM-backed worker implements the same
interface without changing the graph.

### 5.2 M2 Retrieval and Knowledge

Chunking: heading-aware; sections up to about 800 tokens are kept
whole; longer sections are split into windows of about 700 tokens
with 100 tokens of overlap (prototype parameters, rag-eval-lab).
Tokenizer: English words plus Japanese character bigrams.
Retrieval modes: BM25, TF-IDF, hybrid, hybrid with query rewrite,
hybrid with rewrite and rerank. Mode is a per-tenant configuration
chosen by evaluation (SDD D5). Refusal: when the best hybrid score
is below the tenant threshold (prototype default 0.10), retrieval
returns "no reliable source", which the draft renders as
"not verified" for the affected claim.

### 5.3 M3 Browser Agent Runtime

Loop: observe (visible text and interactive elements with labels),
plan (one action with a recorded reason), safety check, act, verify.
The verifier is a separate module: it checks the final page against
the goal's success criteria (URL pattern plus required text) and
never shares the planner's scoring. Safety gates refuse elements
whose labels match purchase, payment, order submission, sending, or
credential entry, and refuse navigation outside the allowlist.
Every step writes a log line and a screenshot.

### 5.4 M4 Approval Gate

A draft becomes final only when an approvals row with decision
`approve` exists for it, created by a user with the Research Lead
role. The check is performed inside the finalize and export code
paths, not in the console. Return decisions require a comment and
send the draft back to the Researcher with the comment attached to
the audit record.

### 5.5 M5 Task Templates and Scheduling

Stores templates, schedules, allowlists and budget caps, and hosts
the Run Orchestrator. The orchestrator calls M3, M2, M1 in that
order, then the verifier, then M4. It contains no agent logic.

### 5.6 M6 Audit and Evaluation Store

Writes the audit record for every run (section 4) and runs the
evaluation harness of section 6 on a schedule the Research Lead
configures. Serves the monthly summary: hours of agent work
completed, cost against caps, stopped runs by reason, verifier
failures.

### 5.7 M7 Console and API

Implements the API of section 3 and the console screens of PRD
section 6. The approval screen renders the draft's source list
before the approve and return actions, and unverified facts are
visually distinct and never styled as errors.

## 6. Testing strategy

### 6.1 Unit tests

Per module: chunking boundaries and overlap (M2), allowlist and
safety gate matching (M3), judge rubric scoring and single-retry
rule (M1), approval enforcement with and without an approval row
(M4), refusal threshold behavior (M2).

### 6.2 Evaluation harness

A labeled evaluation set per tenant corpus, built like the
rag-eval-lab prototype: labeled questions with known source
documents, plus unanswerable questions whose correct result is a
refusal. Metrics: Recall@5, MRR, refusal accuracy on unanswerable
questions. A retrieval mode change ships only if the harness shows
it does not lower Recall@5 or refusal accuracy on the tenant set.

### 6.3 Failure injection

Following the multi-agent-langgraph-lab prototype: each worker can
be forced to fail once, and to fail always. Expected behavior,
asserted by tests: fail once, the worker is retried and the run
completes with a full judge verdict; fail always, the worker runs
in degraded mode, the judge marks the output degraded with the
missing piece named, and the run still completes.

### 6.4 Browser task verification

A fixed suite of browser tasks against a local test site, verified
by the independent verifier (never by the agent): the two passing
prototype tasks and one impossible task. A release must reproduce:
both passing tasks pass, and the impossible task stops with the
repeat-failure stop reason.

### 6.5 Prototype baselines

These measured prototype results are the baseline the production
implementation is compared against. They are prototype results,
measured on small corpora and demo sites, not production targets.

| Area | Prototype baseline |
| --- | --- |
| Deliberation quality | 10.0/10 against single-agent 8.83/10 across 6 tasks; structural comparison of two templates (the single-agent critique is a fixed line and premise-check points are awarded by count), so the difference reflects template construction, not a measured effect of role separation |
| Deliberation cost | About 5 times the call equivalents of single-agent (30 against 6 across the 6 tasks) |
| Retrieval | Recall@5 1.000 for all modes on a 12-document corpus (saturated; not a production expectation); query rewrite MRR 0.986 against 1.000 |
| Browser tasks | Passing tasks completed in 4 steps (61/200 TEU) and 2 steps (27/200 TEU); impossible goal stopped after 3 repeated failures (42/200 TEU) |
| Failure recovery | Injected single failure recovered by retry (judge 9/9); persistent failure completed in degraded mode (judge 7/9, degradation recorded) |

### 6.6 Acceptance testing

The PRD section 8 criteria are the acceptance suite. Each criterion
maps to an automated test where the table says the behavior is
system-enforced (FR-02, FR-05, FR-06, FR-08, FR-10, FR-11, FR-12),
and to a scripted manual check where it involves the console
(FR-01, FR-03, FR-04, FR-07, FR-09).

## 7. Deployment overview

- Single-tenant private deployment: one deployment per customer
  team, on infrastructure the customer controls or a dedicated
  tenant environment operated for that customer only.
- Local-first data handling: reference corpus, gathered content,
  drafts and audit records are stored inside the tenant deployment.
  The only outbound traffic during a run is the browser agent's
  page fetches to allowlisted domains and, where an LLM-backed
  worker is configured, calls to the configured model provider.
- Configuration is per tenant: allowlists, budget caps, retrieval
  mode, retention period (default 24 months).
- Upgrades are applied per tenant after the section 6 suites pass
  on the staging deployment.

## 8. Operational limits

These limits are enforced at runtime (PRD FR-08). Defaults come
from the browser-agent-lab prototype and are configurable per
template by the Research Lead.

| Limit | Default | Behavior at the limit |
| --- | --- | --- |
| Maximum steps per run | 20 | Run stops, stop reason `max_steps` |
| Repeated identical failures | 3 | Run stops, stop reason `same_failure_3_times` |
| Budget per run | 200 TEU | Run stops, stop reason `budget_exceeded` |
| Page load failure | 1 attempt per URL per run | Step recorded as failed; counts toward the failure limit |
| Judge retries per run | 1 worker, 1 retry | After the retry, the judge verdict is final for that run |
| Deliberation calls per task | Recorded, not capped by default | Cost shown per run; tenant may set a cap under FR-08 |
| Approval wait | No timeout | A draft waits in the approval queue; it is never auto-approved |
