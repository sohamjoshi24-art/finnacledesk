# G.U.I.D.E. State: Module 4

**Current stage:** Finish
**Stages completed:** Start, Requirements, Execution Plan, Code Generation Plan, Code and Test Run

## Module 4: `decide_claim()` in plain Python

Building the three-rule decision function that approves, refuses or sends claims to manager review.

**Started:** 2026-12-10T16:04:13Z
**Completed:** 2026-12-10T16:42:54Z

### Summary
Implemented `decide_claim()` in `claim_rules.py` with three financial rules enforced in code:
- FIN-001: Meal limit by employee grade (₹1500/₹2000/₹2500)
- FIN-003: 30-day deadline (expenses older than 30 days are refused)
- FIN-008: Duplicate detection (same vendor and date)

The function is pure (no AI, files, database, or clock), uses date objects for comparisons, and builds a set for O(1) duplicate lookups. All 43 tests pass, including 11 new module 4 tests.
