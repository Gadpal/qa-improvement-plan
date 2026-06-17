# QA Improvement Plan Tracker — v3

Personal tracker for the AMIT Lemida QA improvement plan, Jun 16 – Jul 16, 2026.
Revised per CTO feedback to emphasise ownership, measurable outcomes, and release-readiness.

## What changed in v3 (CTO revision)
- KPIs now measure **outcomes and evidence**, not activity completion
- Every task has a named **reviewer/acceptor**
- Each KPI has an **acceptance criterion** (italic line below the checkbox)
- **Ongoing responsibilities** are separated from improvement activities
- Python/PyTest removed — automation direction is **Playwright + TypeScript only**
- Automation is **discovery only** in Phase 1; full strategy is Phase 2
- **Weekly checkpoint cards** added — written progress rating + responses, reviewed by Sarah / Menachem
- Release-readiness format adoption added as a concrete KPI (Week 3)
- Phase 2 placeholder updated with full technical scope

## Structure
| Phase | Period | Focus |
|-------|--------|-------|
| Phase 1 | Jun 16 – Jul 16 | Alignment, project understanding, team integration, risk analysis, QA ownership, automation discovery |
| Phase 2 | TBD | Automation strategy & implementation — Playwright + TypeScript, requires full stakeholder kickoff |

## Features
- Outcome-driven KPIs with acceptance criteria shown per item
- Named reviewer per task
- Note field + completion date stamp per KPI
- Weekly checkpoint cards with progress rating (on track / needs work / behind)
- Export / Print for the Week 4 improvement report
- All state saved in localStorage

## Live site
`https://<your-username>.github.io/qa-improvement-plan`

## Local preview
Open `index.html` in any browser — no build step required.
