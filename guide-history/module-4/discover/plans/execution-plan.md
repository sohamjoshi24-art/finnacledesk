# Execution Plan: Module 4 `decide_claim()`

## Files to Change

### 1. `claim_rules.py`
**Current state:** Contains the empty `decide_claim()` function with a complete docstring.

**Changes:**
- Replace the `NotImplementedError` with the implementation of three rules: FIN-001 meal limit, FIN-003 deadline, FIN-008 duplicates
- Normalize vendor names (uppercase, collapse spaces) and build a set of (normalized_vendor, date) pairs from `earlier_claims`
- Parse the claim's `expense_date` string to `datetime.date` and compare with `today`
- Check the claim amount against the meal limit for the employee's grade from `rules["meal_limit"]`
- Return a dict with `decision`, `decided_by`, and a list of three `checks`

**Why this order:** This is the only file we're changing. The implementation follows the docstring contract exactly.

## Tests We Will Run

1. **`uv run pytest tests/test_module4.py`** - The locked unit tests that verify each rule, edge cases (exact limits, 30 vs 31 days), rule priority (duplicate beats deadline), and the return structure

2. **`uv run pytest`** - All tests including earlier modules, to ensure we haven't broken anything

3. **`uv run ask.py --receipt receipts/RC-14.png --as E012` then `uv run ask.py "Yes, file it" --as E012`** - End-to-end integration test that the claim is approved via AUTO-001

4. **`uv run check.py`** - Code style, type hints, and formatting checks

## What We Will Not Do

- **No changes to the given files:** `claim_decision.py`, `receipt_reader.py`, `receipt_flow.py`, `claims_store.py`, `handler.py`, or the locked test file `tests/test_module4.py` remain unchanged

- **No database or file access in `decide_claim()`:** The function stays pure, taking all inputs as parameters

- **No new user stories:** This module doesn't ask for them

- **No extra features:** We're building exactly what the three rules require, nothing more
