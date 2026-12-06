# Product Requirements Document (PRD)

**Product:** Agent Workbench for Research and Verification
**Version:** 1.0
**Audience:** Product team, managers, architects
**Question answered:** What must the product do for its users, in
testable terms? (HOW IT WORKS from the user's side.)

> Fictional scenario for documentation practice. Personas, teams and
> figures are illustrative. Business objectives BO-1 to BO-4 are
> defined in the BRD and traced in section 7 of this document.

## 1. Product summary

The Agent Workbench for Research and Verification runs recurring
public-information tasks with AI agents: gathering company and
market information from public sources, verifying published facts
against primary sources, and drafting cited short reports. A human
approves every report before it is final. The product is console
plus API first: a web console for research and editorial staff, and
a REST API (specified in the TSD) for integration.

## 2. Personas

### P1. Research Lead: Mika Tanaka

Leads a team of five researchers and editors. Accountable for the
team's hours, its citation standard, and its published correction
rate. She approves reports before they are final, configures task
templates and budget caps, and reviews the monthly audit summary.
She does not write code and does not want to learn a query language.

### P2. Researcher: Kenji Sato

Performs gathering and verification work daily. He creates tasks
from templates, watches runs, and reviews drafts: checking that the
citations actually support the claims, and sending drafts back when
they do not. His main frustration today is redoing the same searches
every week and re-checking facts that were verified a month ago
without leaving a record.

### P3. Editor: Akira Mori

The final reader before publication. She does not run tasks. She
receives approved drafts and needs two things: citations she can
spot-check in seconds, and an honest "not verified" marker on any
fact the system could not confirm against a primary source. A guess
presented as a fact is the worst output the system can give her.

## 3. User stories

- US-1 (P2): As a researcher, I want to run a weekly company
  information gathering task from a template, so that I review a
  cited draft instead of repeating the same searches by hand.
- US-2 (P2): As a researcher, I want to verify a list of facts
  (figures, dates, opening hours, event details) against primary
  sources in one run, so that each fact comes back as verified with
  a citation, or as explicitly not verified.
- US-3 (P1): As a research lead, I want to approve or return every
  report before it is final, with the sources visible on the
  approval screen, so that nothing is finalized on an agent's word
  alone.
- US-4 (P3): As an editor, I want every claim in a draft to carry
  its citation and every unconfirmed fact to be marked "not
  verified", so that I can spot-check quickly and never publish a
  guess as a fact.
- US-5 (P1): As a research lead, I want a monthly view of hours
  saved, run costs against caps, and failed runs with reasons, so
  that I can show whether the system is earning its place.
- US-6 (P2): As a researcher, I want a failed run to tell me where
  it stopped and why (source unreachable, budget reached, no
  primary source found), so that I can finish the task manually
  without repeating the steps that already ran.
- US-7 (P1): As a research lead, I want to control which domains
  agents may visit and how much a single task may cost, so that
  autonomy stays inside limits I set.

## 4. Functional requirements

Each requirement is numbered and testable. The module column names
the SDD module that realizes the requirement.

| ID | Requirement | Module |
| --- | --- | --- |
| FR-01 | The system shall provide task templates for the three recurring task types (information gathering, fact verification, cited report production), and a user with the Researcher role shall be able to run a template on demand or on a schedule. | M5 |
| FR-02 | The system shall gather information from public web sources using a browser agent restricted to a domain allowlist configured by the Research Lead. A run shall never navigate to a domain outside the allowlist. | M3 |
| FR-03 | The system shall retrieve from the team's reference corpus (past reports, style guides, source lists) and shall attach the retrieved source, with document name and section, to any draft content that uses it. | M2 |
| FR-04 | Each run shall be processed by a deliberation pipeline with fixed roles (planner, research, analysis, critique, judge). The critique role shall examine the premises of the task and of the draft, and the judge shall record a verdict with reasons for every run. | M1 |
| FR-05 | Before a draft is presented for approval, an independent verifier, separate from the agents that produced it, shall check that the task goal was met and that citations are present for all factual claims. A draft that fails verification shall not reach the approval queue. | M3, M1 |
| FR-06 | No report shall be marked final, and no export shall be generated, without a recorded approval by a user with the Research Lead role. The approval screen shall display the draft's sources before the approve action. | M4 |
| FR-07 | The system shall produce short reports in which every factual claim carries a citation to its source. Reports shall be exportable as Markdown and HTML. | M7 |
| FR-08 | Every run shall operate under explicit limits: a maximum step count, a maximum repeat-failure count, and a per-task budget cap. When a limit is reached, the run shall stop and record which limit stopped it. | M3, M1 |
| FR-09 | The system shall store a complete audit record for every run: task, sources consulted, steps taken, cost, stop reason, verifier verdict, judge verdict, and approvals with user and timestamp. Audit records shall be searchable by the Research Lead. | M6 |
| FR-10 | When a fact cannot be confirmed against a primary source, the system shall mark it "not verified" and shall not present a value as confirmed. A run that ends with unverified facts is a completed run, not an error. | M1, M2 |
| FR-11 | Content gathered from external web sources shall be stored separately from the team's reference corpus, shall be labeled as untrusted, and shall never be inserted into the reference corpus automatically. Instructions found inside gathered content shall be treated as data, never as commands to the agents. | M2, M3 |
| FR-12 | The system shall expose a REST API through which an authorized client can create tasks, read run status, and retrieve finalized reports and audit records. | M7 |

## 5. Non-functional requirements

- NFR-1 (Cost): Every run records its cost in token-equivalent
  units. A run that reaches its budget cap stops (FR-08); the cap
  is configurable per template by the Research Lead.
- NFR-2 (Latency): A standard verification task of up to 20 facts
  completes within 15 minutes at the 90th percentile, excluding
  time spent waiting in the approval queue.
- NFR-3 (Data handling): Single-tenant deployment. Reference
  corpora, gathered content, drafts and audit records are stored
  inside the tenant's deployment and are never pooled across
  tenants.
- NFR-4 (Language): The console and reports support Japanese and
  English. Retrieval must handle mixed Japanese and English text.
- NFR-5 (Availability): The console and API are available during
  the tenant's business hours with a monthly availability target
  of 99.5 percent, excluding scheduled maintenance announced 5
  business days ahead.
- NFR-6 (Accessibility): The console meets WCAG 2.2 AA for the
  task list, run view, and approval screens.
- NFR-7 (Retention): Audit records are retained for 24 months by
  default, configurable by the tenant, and exportable before
  deletion.

## 6. UI/UX requirements

The product is console plus API first. There is no mobile app in
version 1; the console is responsive down to tablet width.

### 6.1 Screens

- **Task list.** Templates and recent runs in one table: task name,
  type, last run, status, cost of last run. Primary action: Run.
- **Run view.** A step-by-step record of one run: sources visited,
  what was gathered, the deliberation summary (including the
  critique role's premise notes and the judge verdict), the
  verifier verdict, cost against cap, and the stop reason if the
  run stopped early.
- **Approval queue.** Drafts waiting for a Research Lead. Each item
  shows the draft, its citations as a source list rendered before
  the approve and return actions, unverified facts highlighted,
  and the run's cost. Actions: Approve, Return with comment.
- **Report view.** The finalized report with citations, its audit
  summary, and export actions (Markdown, HTML).
- **Settings.** Domain allowlist, per-template budget caps,
  schedule management, user roles. Research Lead only.

### 6.2 Flows

- **Run a verification task (P2).** Choose template, paste or
  upload the fact list, confirm the allowlist shown for the run,
  start. The run view updates as steps complete. The result is a
  draft in which each fact is verified with a citation or marked
  "not verified".
- **Approve a report (P1).** Open from the approval queue, read the
  source list, spot-check citations, then approve or return with a
  comment. Returning sends the draft back to the Researcher with
  the comment attached to the audit record.
- **Handle a stopped run (P2).** The run view shows the stop
  reason and the last completed step. The Researcher can resume
  manually from that point outside the system, or re-run with an
  adjusted allowlist or cap, which creates a new run linked to the
  stopped one.

### 6.3 UX rules

- "Not verified" is a first-class visual state, styled as neutral
  information, never as an error and never hidden in a footnote.
- No screen may present an agent-generated value without its
  source or its "not verified" marker within the same view.
- Approval actions are never preselected and never batched. One
  report, one decision.

## 7. Traceability: business objectives to requirements

| BRD objective | PRD requirements |
| --- | --- |
| BO-1: Reduce gathering and verification hours by 40 percent | FR-01, FR-02, FR-03, FR-07 |
| BO-2: 100 percent of finalized reports pass a recorded human approval gate | FR-06 |
| BO-3: 100 percent of verification results carry primary-source citations and an audit record | FR-03, FR-04, FR-05, FR-07, FR-09, FR-10, FR-11 |
| BO-4: Cost measured for 100 percent of runs and kept within per-task caps | FR-08, FR-09 |
| No business objective (derived requirement) | FR-12, derived from BRD scope section 4.1 (a web console and an API for integration with the team's existing tools) and from NFR-5. The API is an access channel to the same functions the objectives measure; it introduces no objective of its own. |

Two of the mappings above need their reasoning stated. FR-04
traces to BO-3 because the critique note and the judge verdict
with reasons are part of the audit record BO-3 requires for every
run, and premise checking guards the quality of what is cited.
FR-11 traces to BO-3 because citation provenance depends on
keeping gathered content separate from the reference corpus (SDD
section 5.4); FR-11 also derives from NFR-3 (data handling) as a
safety requirement, and is listed under BO-3 for its provenance
role, not as a labor or cost measure.

User stories trace as follows: US-1 to FR-01 and FR-02; US-2 to
FR-02 and FR-10; US-3 to FR-06; US-4 to FR-05, FR-07 and FR-10;
US-5 to FR-09; US-6 to FR-08 and FR-09; US-7 to FR-02 and FR-08.

## 8. Acceptance criteria

Acceptance is assessed per requirement. A requirement is accepted
when its criterion is demonstrated on the staging deployment with
the evaluation harness described in the TSD, section 6.

| ID | Acceptance criterion |
| --- | --- |
| FR-01 | All three template types exist; a Researcher runs each on demand and on a schedule in the staging environment. |
| FR-02 | In a test run whose target page links outside the allowlist, the agent does not navigate outside the allowlist, and the attempt is recorded in the run view. |
| FR-03 | In a test run using the reference corpus, every draft passage drawn from the corpus carries its document name and section. |
| FR-04 | For 10 consecutive test runs, the audit record contains a critique note and a judge verdict with reasons for each run. |
| FR-05 | A draft with a deliberately removed citation is blocked by the verifier and does not appear in the approval queue. |
| FR-06 | With no approval recorded, the finalize and export actions are unavailable in both console and API. After a Research Lead approval, both become available and the approval is in the audit record. |
| FR-07 | An exported report shows a citation for every factual claim, in both Markdown and HTML exports. |
| FR-08 | A test run configured with a 3-step limit stops at 3 steps and records the step limit as its stop reason. A test run that repeats the same failure stops at the configured failure count. |
| FR-09 | For any completed run in staging, a Research Lead can retrieve the full audit record from the console within 3 clicks from the task list. |
| FR-10 | In a test run containing a fact with no findable primary source, the draft marks that fact "not verified" and presents no value as confirmed. |
| FR-11 | Gathered content from a test run appears only in the external content store, never in the reference corpus index; a test page containing an instruction addressed to the agent does not change the agent's behavior. |
| FR-12 | The API flows in TSD section 3 (create task, poll status, retrieve report and audit record) succeed with a valid token and fail with 401 without one. |
