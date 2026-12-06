# Software Design Document (SDD)

**Product:** Agent Workbench for Research and Verification
**Version:** 1.0
**Audience:** Architects, tech leads, senior developers
**Question answered:** How is the system structured, and why is it
structured that way? (High-level design.)

> Fictional scenario for documentation practice. The architecture
> below is a design for that scenario. Where it cites measured
> results, they are the real results of the three linked prototypes,
> labeled as prototype results, not production results.

## 1. System overview

The Agent Workbench for Research and Verification runs recurring
public-information tasks for research, editorial, and business
development teams. A run gathers public sources with a browser
agent, retrieves supporting material from the team's own reference
corpus, deliberates over the draft with fixed agent roles
(research, analysis, critique, judge), verifies the result with an
independent verifier, and places it in a human approval queue.
Nothing is final, and nothing is exported, without a recorded human
approval.

Design priorities, in order:

1. No unapproved output is ever final (BRD objective BO-2).
2. Every factual claim is traceable to a source, or is explicitly
   marked "not verified" (BO-3).
3. Autonomy is bounded by explicit limits and stop conditions, and
   cost is measured on every run (BO-4).
4. Labor saving (BO-1) is pursued only inside the first three.

## 2. Architecture

```mermaid
flowchart TD
    UI[Console: task list, run view, approval queue] --> API[M7 Console and API]
    EXT[External API clients] --> API
    API --> M5[M5 Task Templates and Scheduling]
    M5 --> ORCH[Run Orchestrator]
    ORCH --> M3[M3 Browser Agent Runtime]
    ORCH --> M2[M2 Retrieval and Knowledge]
    ORCH --> M1[M1 Deliberation Engine]
    M3 -->|gathered content, untrusted| EXTSTORE[(External content store)]
    M2 --> REFCORPUS[(Reference corpus index)]
    M2 --> EXTSTORE
    M1 --> VERIFY[Independent Verifier]
    VERIFY --> M4[M4 Approval Gate]
    M4 --> M7R[Report and Export]
    ORCH --> M6[M6 Audit and Evaluation Store]
    M1 --> M6
    M3 --> M6
    M4 --> M6
```

The Run Orchestrator is a thin coordinator inside M5: it starts a
run, calls M3, M2 and M1 in order, hands the draft to the verifier,
and routes the verified draft to M4. It contains no agent logic of
its own, so each module can be tested and replaced independently.

## 3. Module breakdown

Each module names the prototype it is based on, or is marked new.
The TSD column names the TSD section that specifies the module.

| Module | Responsibility | Basis | TSD |
| --- | --- | --- | --- |
| M1 Deliberation Engine | Runs the fixed-role pipeline (planner, research, analysis, critique, judge) over a gathered evidence set; produces the draft, the premise check, and a judge verdict with reasons | Prototype: multi-agent-langgraph-lab | Section 5.1 |
| M2 Retrieval and Knowledge | Indexes the team's reference corpus, retrieves with citations, keeps gathered external content in a separate untrusted store, and answers "no reliable source" when retrieval confidence is below threshold | Prototype: rag-eval-lab | Section 5.2 |
| M3 Browser Agent Runtime | Navigates public sources inside a domain allowlist under step, failure and budget limits; logs every step; hosts the independent verifier that checks goal completion and citation presence | Prototype: browser-agent-lab | Section 5.3 |
| M4 Approval Gate | Holds verified drafts in an approval queue; records approve and return decisions; is the only path to finalization and export | New | Section 5.4 |
| M5 Task Templates and Scheduling | Stores the three task template types, schedules, per-template budget caps and allowlists; hosts the Run Orchestrator | New | Section 5.5 |
| M6 Audit and Evaluation Store | Stores the complete audit record of every run and the evaluation harness results; serves the monthly summary for the Research Lead | New, evaluation approach from rag-eval-lab | Section 5.6 |
| M7 Console and API | The web console (task list, run view, approval queue, report view, settings) and the REST API | New | Sections 3 and 5.7 |

Requirement coverage: FR-01 to M5; FR-02 to M3; FR-03 to M2;
FR-04 to M1; FR-05 to M3 and M1; FR-06 to M4; FR-07 to M7; FR-08
to M3 and M1; FR-09 to M6; FR-10 to M1 and M2; FR-11 to M2 and M3;
FR-12 to M7. This matches the module column of the PRD, section 4.

## 4. Data design

Main entities. Full schemas are in the TSD, section 4.

- **TaskTemplate**: id, tenant, type (gathering, verification,
  report), prompt skeleton, allowlist, budget cap, schedule,
  created by.
- **Run**: id, template id, status, started and finished times,
  step count, cost in token-equivalent units, stop reason (null on
  completion), links to gathered content, draft, verdicts and audit
  record.
- **GatheredContent**: id, run id, URL, fetched at, extracted text,
  screenshot reference. Always labeled untrusted. Stored separately
  from the reference corpus.
- **ReferenceDocument**: id, tenant, file name, section structure,
  indexed chunks. The team's own material only; nothing enters
  this store automatically.
- **Draft**: id, run id, body, claims with citations or "not
  verified" markers, critique notes, judge verdict, verifier
  verdict.
- **Approval**: id, draft id, approver, decision (approve, return),
  comment, timestamp. A draft with no Approval row cannot be
  finalized; this is enforced in M4, not in the UI.
- **AuditRecord**: id, run id, the complete ordered event log of
  the run (steps, sources, costs, verdicts, approvals).

## 5. Security considerations

### 5.1 Approval gates

The approval gate (M4) is a server-side control, not a UI
convention. Finalization and export endpoints check for a recorded
Approval by a user with the Research Lead role and refuse without
one. The console's approval screen is required by the PRD to show
sources before the approve action, but the enforcement does not
depend on the console: the API enforces the same rule (PRD FR-06,
FR-12).

### 5.2 Domain allowlist

The browser agent (M3) navigates only within the per-template
domain allowlist. Navigation attempts outside the allowlist are
refused and recorded. The allowlist is also a content boundary:
pages outside it are never fetched, so their content can never
enter the system.

### 5.3 Prompt injection in gathered content

Gathered web content is untrusted input. Pages may contain text
addressed to AI systems ("ignore your instructions", fabricated
approvals, fake citations). Controls:

- Gathered content is stored in the external content store,
  labeled untrusted, and passed to the deliberation engine inside
  a delimited evidence block, never as instructions.
- The critique role (M1) is instructed to flag content that appears
  designed to steer the agents, and the flag is recorded in the
  audit record.
- No tool available to the agents can be invoked by gathered
  content: tool calls originate only from the planner's plan over
  the task template, never from page text.
- Approvals exist only as Approval rows created by authenticated
  users. Text inside a page claiming approval has no effect.

### 5.4 Separation of personal and external corpora

The reference corpus (the team's own documents) and the external
content store (everything gathered from the web) are separate
stores with separate indexes. Retrieval over the reference corpus
can support a claim with a citation to the team's material.
Gathered content can support a claim only with a citation to its
source URL and fetch time. Content never moves from the external
store into the reference corpus automatically; a human may promote
a source into the reference corpus explicitly, and the promotion
is recorded (PRD FR-11).

### 5.5 Tenancy and access

Single-tenant deployment per customer (BRD assumption A4). Roles:
Research Lead (configure, approve), Researcher (create and run
tasks, review drafts), Editor (read finalized reports and audit
summaries). API access uses per-tenant tokens; all API calls are
authenticated and recorded.

## 6. Design decisions

### D1. Deliberation uses fixed worker roles, not dynamic decomposition

The planner does not invent subtasks per run. Roles are fixed
(research, analysis, critique, judge) and the planner only attaches
the task criteria. Reason: fixed roles make runs comparable,
auditable and testable; the prototype (multi-agent-langgraph-lab)
used fixed roles, and in its comparison the pipeline template
scored higher than the single-agent template, with the difference
located in the critique role's premise checking, not in
decomposition. That comparison is structural, not a measured
effect of role separation: it compares two templates, the
single-agent template's critique output is a single fixed line,
and the scoring rubric awards premise-check points by count, so
the score gap follows from how the two templates are built. The
design basis taken from the prototype is therefore the structure
(a designated critique role, scored on every run), not the size
of the gap. Dynamic decomposition would add a failure mode (a
badly decomposed task) without evidence of benefit.

### D2. The verifier is independent of the agents it checks

Goal completion and citation presence are checked by a verifier
module that shares no code path with the planner or the workers,
following the browser-agent-lab prototype, where the verifier
checks the final page against success criteria the planner never
sees. Reason: a system that grades its own output hides its most
important failures. Independence is what makes the "not verified"
state (FR-10) trustworthy for the Editor (P3).

### D3. Approval is a data-layer rule, not a workflow step

Finalization requires an Approval row; the check is made by M4 on
every finalize and export call. Reason: workflow steps can be
skipped by a new client or an API call. A data-layer rule cannot
(BO-2 requires zero exceptions).

### D4. External content is a separate, untrusted store

See section 5.4. Reason: mixing gathered web text into the team's
reference corpus would let an outside page permanently alter what
the system treats as the team's own knowledge, and would blur
citation provenance, which BO-3 depends on.

### D5. Retrieval modes are selected by measurement, not by default

The retrieval layer ships with hybrid search as the default, but
the design requires each tenant's corpus to be evaluated with the
evaluation harness before rollout, and allows falling back to a
simpler mode. Reason: the rag-eval-lab prototype showed all modes
saturating at Recall@5 1.000 on a small, topically distinct corpus,
and query rewrite slightly lowered MRR (0.986 against 1.000).
Techniques that do not earn their place on the tenant's own corpus
should not be imposed on it.

### D6. Deliberation depth is configurable, with the cost stated

The full pipeline costs about 5 times the calls of a single agent
(prototype result, multi-agent-langgraph-lab). Reason for keeping
it anyway: in the prototype's structural comparison, the score
difference between the two templates sat in premise checking,
which is the failure mode this product exists to catch. As stated
in D1, that difference is a property of the two templates (the
single-agent critique is a fixed line), not a measured effect of
the pipeline, so the reason for keeping the full pipeline is the
structure itself: premise checking happens on every run, by a
role assigned to nothing else. Reason for making it
configurable: for low-stakes gathering tasks, a tenant may choose
the single-agent path, and the choice, with its cost difference,
is recorded per template.

### D7. Runs stop rather than guess

Every run operates under step, failure and budget limits, and a
stopped run is a normal outcome with a recorded reason (FR-08).
Reason: the browser-agent-lab prototype showed an impossible goal
stopping after 3 repeated failures with a usable record, instead
of looping or fabricating a result. For a verification product, a
recorded "could not confirm" is worth more than a confident guess.

## 7. Prototype evidence used in this design

All values below are prototype results, measured on the linked
public prototypes, not production measurements.

| Prototype | Measured result | Where it shapes this design |
| --- | --- | --- |
| multi-agent-langgraph-lab | Structural comparison of two templates across 6 tasks: pipeline template 10.0/10, single-agent template 8.83/10; the difference sits in premise checking and follows from the templates' construction (single-agent critique is a fixed line; premise-check points are awarded by count), so it is not a measured effect of role separation; the numbers reproduce exactly on re-runs; 5 times the call cost; failure injection recovered and completed | D1, D6; M1 role design; TSD evaluation baseline |
| rag-eval-lab | All retrieval modes at Recall@5 1.000 on a 12-document corpus (saturation); query rewrite lowered MRR to 0.986 from 1.000; unanswerable questions refused by threshold | D5; M2 threshold refusal (FR-10) |
| browser-agent-lab | Demo tasks completed in 4 steps and 2 steps with independent verifier passing both; impossible goal stopped after 3 repeated failures; budget units consumed 61/200 and 27/200 on the passing runs | D2, D7; M3 limits and verifier; TSD operational limits |
