# Agent Workbench for Research and Verification: Documentation Set

> **Migrated (2026-12-06).** This standalone documentation set is no
> longer maintained as a separate product. Each agent project now
> generates its own documentation set automatically, from its own
> code, configuration and measured results, on every run: see
> `docs/generated/` (BRD, PRD, SDD, TSD and a traceability matrix) in
> [rag-eval-lab](https://github.com/daikijaaf/rag-eval-lab),
> [multi-agent-langgraph-lab](https://github.com/daikijaaf/multi-agent-langgraph-lab),
> [browser-agent-lab](https://github.com/daikijaaf/browser-agent-lab) and
> [autonomous-baseline-agent](https://github.com/daikijaaf/autonomous-baseline-agent),
> each regenerable with `python generate_docs.py` in that project.
> This repository is kept, archived, as the original worked example.

> This is a fictional scenario written for documentation practice. The
> company, customers and market figures are illustrative. The three
> prototype components and their measured results are real and linked.

This repository holds a complete software documentation set for a
fictional product, the **Agent Workbench for Research and
Verification**: a system that helps research, editorial, and business
development teams run AI agents for recurring public-information work:
gathering company and market information from public sources,
verifying published facts (figures, dates, opening hours, event
details) against primary sources, and producing cited short reports
with human approval gates.

## The documents

Documentation flows in one direction. Each document answers a
different question for a different audience, and each is written to
be read on its own.

| Document | Purpose | Audience |
| --- | --- | --- |
| [BRD](docs/BRD.md), Business Requirements Document | What problem the team has, and why solving it is worth money. The WHAT and WHY. | Clients, product managers, CTO |
| [PRD](docs/PRD.md), Product Requirements Document | What the product must do for its users, in testable terms. HOW IT WORKS from the user's side. | Product team, managers, architects |
| [SDD](docs/SDD.md), Software Design Document | How the system is structured, and why it is structured that way. High-level design. | Architects, tech leads, senior developers |
| [TSD](docs/TSD.md), Technical Specification Document | The exact stack, interfaces, schemas and limits an implementer builds against. IMPLEMENTATION. | Developers, QA engineers |

## The prototypes behind the design

The design is not drawn from nothing. Three working prototypes by the
same author exist as public repositories, and the SDD and TSD cite
their measured results as prototype evidence (not production results):

- [multi-agent-langgraph-lab](https://github.com/daikijaaf/multi-agent-langgraph-lab):
  a LangGraph deliberation pipeline (planner, research / analysis /
  critique workers, judge). Across 6 research tasks, its structural
  comparison of two templates scored the pipeline template 10.0/10
  against the single-agent template's 8.83/10. The difference sits
  in premise checking and follows from the templates' construction
  (the single-agent critique is a single fixed line, and
  premise-check points are awarded by count), so it is not a
  measured effect of role separation. The pipeline costs 5 times
  the calls of the single-agent template.
- [rag-eval-lab](https://github.com/daikijaaf/rag-eval-lab):
  a retrieval evaluation lab. On a 12-document corpus, all retrieval
  modes saturated at Recall@5 1.000, and query rewrite slightly
  lowered MRR (0.986 against 1.000).
- [browser-agent-lab](https://github.com/daikijaaf/browser-agent-lab):
  a Playwright browser agent with stopping conditions, safety gates
  and an independent verifier. Two demo tasks completed (4 steps and
  2 steps); an impossible goal stopped after 3 repeated failures
  instead of looping.

## How the set was kept consistent

- One product name, one persona set (P1 to P3), one set of
  illustrative figures, used unchanged in all four documents.
- Business objectives in the BRD are numbered BO-1 to BO-4. The PRD
  carries a traceability table that accounts for every functional
  requirement (FR-01 to FR-12): each maps to a business objective,
  except FR-12, which the table lists with its derivation from BRD
  scope and the non-functional requirements instead.
- Each PRD requirement names the SDD module (M1 to M7) that realizes
  it. Each SDD module names the TSD section that specifies it.
- Metrics quoted in the SDD and TSD are the prototypes' measured
  results, labeled as prototype results in both places.
- Before publication, all four documents were cross-checked for
  names, IDs, figures and metric values; mismatches were fixed in
  the source document rather than annotated.

## Repository note

This documentation set is published as the GitHub repository
`research-verification-workbench`. The local working folder name
predates that title and has no meaning for the content.

## License

MIT. See [LICENSE](LICENSE).
