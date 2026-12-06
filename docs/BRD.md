# Business Requirements Document (BRD)

**Product:** Agent Workbench for Research and Verification
**Version:** 1.0
**Audience:** Clients, product managers, CTO
**Question answered:** What problem does the team have, and why is
solving it worth money? (The WHAT and WHY.)

> Fictional scenario for documentation practice. The company,
> customers and market figures in this document are illustrative. The
> prototype components referenced by the companion SDD and TSD are
> real, and their measured results are real.

## 1. Executive summary

Research, editorial, and business development teams live on public
information: company announcements, official statistics, published
event details, market reporting. A large share of their week goes to
recurring work of the same shape: gather what public sources say,
verify the facts that matter (a figure, a date, an opening hour, an
event detail) against the primary source, and write a short report
whose claims carry citations.

This work is repetitive and deadline-driven, its quality varies with
who did it and how much time they had, and its errors are usually
found after publication, when they are most expensive to fix. The
Agent Workbench for Research and Verification delegates the gathering
and first-pass verification to AI agents that collect, cross-check
and draft with citations, while a human approves every report before
it is treated as final. The team buys back researcher hours, gets a
consistent citation standard, and gains an audit record for work
that today leaves almost none.

## 2. Business problem

All figures in this section are **illustrative**, stated so the
problem can be sized and the objectives in section 3 can be checked
against a baseline. They describe a representative team, not a
measured team.

- A representative team has 5 researchers and editors. Recurring
  public-source gathering and verification consumes an estimated
  100 hours per month across the team (about 20 hours per person).
- At an illustrative loaded cost of JPY 3,500 per hour, that work
  costs about JPY 350,000 per month, or about JPY 4.2 million per
  year, per team.
- Quality is inconsistent. Citation practice depends on the person:
  some reports cite the primary source for every figure, others cite
  a secondary article that itself cites nothing. Reviewers cannot
  tell the difference without redoing the search.
- Errors are found late. In the illustrative baseline, about 4
  percent of published items need a correction for a factual error
  (a wrong figure, a stale date, opening hours copied from an
  outdated page), and most of those errors are found by readers
  after publication rather than by the team before it.
- The work leaves almost no record. When a published figure is
  questioned a month later, the team usually cannot show which
  source it came from, when it was checked, or who approved it.
- The load peaks at the worst times. Announcements, earnings
  seasons and event calendars multiply the verification load at
  exactly the moments deadlines are shortest.

The problem is not a lack of diligence. It is that careful
verification against primary sources does not scale with headcount,
and its quality is invisible until an error is published.

## 3. Business objectives

| ID | Objective | Baseline (illustrative) | Target |
| --- | --- | --- | --- |
| BO-1 | Reduce hours spent on recurring public-source gathering and verification | 100 hours per month per team | 40 percent reduction (to about 60 hours per month) within 6 months of adoption |
| BO-2 | Ensure no report is finalized without human approval | Approval is informal and unrecorded | 100 percent of finalized reports pass a recorded human approval gate; zero unapproved finalizations |
| BO-3 | Make every verified fact traceable to its primary source | Citation practice varies by person; audit evidence rarely available | 100 percent of verification results carry primary-source citations and a stored audit record |
| BO-4 | Keep agent running cost predictable and capped | No equivalent cost exists today | Cost per completed task is measured for 100 percent of runs and stays within a per-task budget cap set by the team |

## 4. Scope

### 4.1 In scope

- Recurring public-information tasks of three kinds: company and
  market information gathering from public sources, fact
  verification against primary sources (figures, dates, opening
  hours, event details), and production of cited short reports.
- Task templates that a team can schedule or run on demand.
- AI agent execution with deliberation (more than one agent role
  checking the work, including a role whose job is to attack the
  premises of the draft) and retrieval over the team's own reference
  documents.
- Human approval gates before any report is marked final or
  exported for publication.
- A complete audit record for every run: sources consulted, steps,
  cost, stop reason, and approvals.
- A web console for research and editorial staff, and an API for
  integration with the team's existing tools.

### 4.2 Out of scope

- Publishing itself. The system produces approved drafts and
  exports; it does not post, send, or publish anything to any
  external system.
- Original reporting that requires interviews, attendance, or
  non-public sources. The system works on public sources only.
- Access to paywalled or access-controlled sources beyond what the
  team is already entitled to open in a browser. The system does
  not bypass access controls.
- Long-form writing. Reports are short and citation-led by design;
  essays and features remain human work.
- Legal, medical, or financial advice verification, where the cost
  of an error is regulated rather than editorial.

## 5. Stakeholders

| Stakeholder | Interest in the product |
| --- | --- |
| Research Lead (customer, persona P1) | Owns the team's hours, citation standard and correction rate; approves reports; accountable for BO-1 to BO-3 |
| Researcher (customer, persona P2) | Performs gathering and verification today; will run agent tasks and review drafts instead |
| Editor (customer, persona P3) | Final reader before publication; needs citations she can check quickly, and a clear "not verified" state instead of a guess |
| IT Lead (customer) | Owns security review, allowed domains, budgets and deployment; accountable for BO-4 |
| Product Manager (vendor) | Owns the requirement set and the traceability from BO-1 to BO-4 into the PRD |
| CTO (vendor) | Owns the architecture commitments in the SDD, in particular the approval gate and verifier separation |

Personas P1 to P3 are defined in the PRD, section 2.

## 6. Assumptions and risks

### 6.1 Assumptions

- A1. The primary sources for the facts the team verifies are
  public web pages the team is entitled to access (official
  announcements, official statistics, organizer and venue pages).
- A2. Researchers will shift from gathering to reviewing. The 40
  percent target in BO-1 assumes reviewing a cited draft takes
  materially less time than gathering from scratch, which the
  pilot in section 7 must confirm.
- A3. The team can provide its reference documents (style guides,
  past reports, source lists) as files for retrieval.
- A4. One tenant per deployment. No team data is pooled across
  customers, which the SDD treats as a hard design constraint.

### 6.2 Risks

- R1. Source sites change layout or block automated access,
  raising the failed-run rate. Mitigation: runs stop with a
  recorded reason instead of guessing, and failed runs are a
  reported metric, not a hidden one.
- R2. A draft is fluent but wrong, and a reviewer approves it
  without checking the citations. Mitigation: every claim in a
  draft carries its citation, a separate verifier checks that
  citations exist and the goal was met, and the approval screen
  shows sources before the approve action (PRD, FR-06).
- R3. "Not verified" results are treated as failures and pressure
  builds to make the system guess. Mitigation: BO-3 defines a
  properly cited "not verified" as a successful outcome, and the
  PRD (FR-10) makes refusal a requirement, not an error state.
- R4. Cost grows with task volume and deliberation depth.
  Mitigation: per-task budget caps with hard stops (BO-4).
- R5. Scope creep toward automated publishing, which would void
  BO-2. Mitigation: the out-of-scope list in section 4.2 is a
  contractual reference, not a guideline.

## 7. Business-level success measures

Measured over the first 6 months of a team's production use,
against the illustrative baseline method of section 2 (each team
measures its own real baseline during onboarding):

- BO-1: researcher and editor hours on recurring gathering and
  verification, sampled monthly by the Research Lead.
- BO-2: count of reports finalized without a recorded approval.
  The only acceptable value is zero.
- BO-3: share of verification results with primary-source
  citations and a full audit record. Target 100 percent; the
  system is designed so a result cannot be finalized without one.
- BO-4: share of runs with a recorded cost, and share of runs
  that stayed within the configured per-task cap. Targets 100
  percent measured, at least 95 percent within cap.
- Correction rate: published corrections attributable to factual
  errors in verified items, tracked by the Editor (P3) against
  the illustrative 4 percent baseline. Reported, not targeted,
  in the first 6 months, because the baseline itself is
  illustrative.
- Pilot gate: before production rollout, a 4-week pilot on one
  task type must show a review-time reduction consistent with
  assumption A2, or BO-1 is renegotiated before further rollout.
