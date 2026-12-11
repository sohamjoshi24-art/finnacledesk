# Requirements: Module 4 `decide_claim()`

## Goal
Implement `decide_claim()` in `claim_rules.py` to approve, refuse, or send expense claims to manager review using three financial rules enforced in code, not AI. This ensures that decision logic cannot be manipulated by text on receipts.

## Functional Requirements

### FR-1: Apply FIN-001 meal limit by employee grade
Check that the claim amount is at or below the meal limit for the employee's grade (grade 1: ₹1500, grade 2: ₹2000, grade 3: ₹2500). If the grade is not in the rules, or the amount exceeds the limit, the claim goes to manager review.

**Test:** Claims at the exact limit pass; one rupee over goes to manager review. Unknown grades go to manager review.

### FR-2: Apply FIN-003 deadline (30 days)
Refuse claims where the expense date is more than 30 days old. Calculate age as `(today - expense_date).days`. An expense exactly 30 days old passes; 31 days old is refused with decided_by "FIN-003".

**Test:** Expense on 2026-11-09 with today 2026-12-09 (30 days) passes. Expense on 2026-11-08 (31 days) is refused.

### FR-3: Apply FIN-008 duplicate detection
Refuse claims that duplicate an earlier claim from the same employee: same vendor (ignoring case and extra spaces) and same expense date. Build a set of normalized (vendor, date) pairs once from `earlier_claims` for fast lookup.

**Test:** "Cafe  Aroma " on 2026-12-07 matches "CAFE AROMA" on 2026-12-07. Same vendor on a different date is not a duplicate.

### FR-4: Return structured decision with all checks
Return a dict with `decision` ("approved", "refused", or "manager_review"), `decided_by` (the rule ID or "AUTO-001" or ""), and `checks` (a list of three dicts, one per rule, each with `rule_id`, `name`, `checked` describing what was compared, and `passed` boolean).

**Test:** All three checks appear in the result, with descriptive "checked" strings.

## Guardrails

**G-1: Pure function with no side effects**
`decide_claim()` has no AI call, no file access, no database query, and no clock. Everything it needs arrives as arguments. This makes the logic testable, predictable, and impossible to bypass.

**How enforced:** Function signature requires all inputs as parameters. Tests run without network, files, or database.

**G-2: Conservative approval**
Only claims that clearly pass all three rules are approved. Anything ambiguous or failing any rule goes to manager review or refusal. Unknown grades never reach approval.

**How enforced:** Code checks for grade in `rules["meal_limit"]` before approving. Any missing data or failed check prevents "approved" decision.

**G-3: Refuse priority: duplicates before deadlines**
If multiple rules fail, refuse with this priority: FIN-008 (duplicate) first, then FIN-003 (deadline), never FIN-001 (which goes to manager review, not refusal).

**How enforced:** Decision logic checks duplicate first, then deadline, returning "refused" immediately on either. FIN-001 failure only sets decision to "manager_review".

## Testing Approach
- Unit tests in `tests/test_module4.py` (locked) verify each rule, edge cases, priority, and return structure
- Integration test via `ask.py` with receipt RC-14 confirms end-to-end approval flow
- `uv run check.py` validates code style and type hints
