# Code Generation Plan: Module 4 `decide_claim()`

## File: `claim_rules.py`

### Step 1: Helper function to normalize vendor names
- [x] Create a helper function `_normalize_vendor(vendor: str) -> str` that converts to uppercase and collapses multiple spaces to single spaces using `" ".join(vendor.split())`
- **Why:** Vendor comparison must ignore case and extra spaces, so "Cafe  Aroma" matches "CAFE AROMA". Building this once as a helper keeps the main logic clean.

### Step 2: Build the duplicate detection set
- [x] At the start of `decide_claim()`, create a set of (normalized_vendor, date) tuples from `earlier_claims`
- [x] Parse each `earlier_claim["expense_date"]` string to `datetime.date` using `datetime.date.fromisoformat()`
- [x] Store as `earlier_set = {(_normalize_vendor(c["vendor"]), datetime.date.fromisoformat(c["expense_date"])) for c in earlier_claims}`
- **Why:** Building the set once makes each duplicate check O(1) lookup, not O(n) search through the list.

### Step 3: Parse claim date and normalize claim vendor
- [x] Parse `claim["expense_date"]` to a date object: `claim_date = datetime.date.fromisoformat(claim["expense_date"])`
- [x] Normalize the claim vendor: `normalized_vendor = _normalize_vendor(claim["vendor"])`
- **Why:** We need dates as date objects to compare them properly, and the normalized vendor for the duplicate check.

### Step 4: Check FIN-001 meal limit
- [x] Look up the grade in `rules["meal_limit"]`: `limit = rules["meal_limit"].get(claim["grade"])`
- [x] If limit exists and amount <= limit, the check passes; otherwise it fails
- [x] Create the check dict: `{"rule_id": "FIN-001", "name": "Meal limit for grade", "checked": f"₹{claim['amount']:,.2f} against limit of ₹{limit:,.2f} for grade {claim['grade']}" (or appropriate message if no limit), "passed": True/False}`
- **Why:** We use `.get()` to handle unknown grades gracefully (returns None). The "checked" field shows what we compared.

### Step 5: Check FIN-003 deadline
- [x] Calculate age in days: `age_days = (today - claim_date).days`
- [x] The check passes if `age_days <= rules["max_age_days"]`, else fails
- [x] Create the check dict: `{"rule_id": "FIN-003", "name": "Within 30-day deadline", "checked": f"{age_days} days old (expense date {claim['expense_date']}, deadline {rules['max_age_days']} days)", "passed": True/False}`
- **Why:** Using `.days` on the timedelta gives us the integer days difference. The "checked" field shows the calculation.

### Step 6: Check FIN-008 duplicate
- [x] Check if `(normalized_vendor, claim_date)` is in `earlier_set`
- [x] The check passes if NOT in the set (not a duplicate), fails if in the set (is a duplicate)
- [x] Create the check dict: `{"rule_id": "FIN-008", "name": "Not a duplicate", "checked": f"vendor '{claim['vendor']}' on {claim['expense_date']}" + (" matches earlier claim" if is_duplicate else " is unique"), "passed": True/False}`
- **Why:** Set lookup is fast and clear. The "checked" field shows what vendor and date we looked for.

### Step 7: Decide based on the three checks
- [x] If FIN-008 failed (duplicate): return `{"decision": "refused", "decided_by": "FIN-008", "checks": [check1, check2, check3]}`
- [x] Else if FIN-003 failed (past deadline): return `{"decision": "refused", "decided_by": "FIN-003", "checks": [...]}`
- [x] Else if FIN-001 failed (over limit or no limit known): return `{"decision": "manager_review", "decided_by": "", "checks": [...]}`
- [x] Else all passed: return `{"decision": "approved", "decided_by": "AUTO-001", "checks": [...]}`
- **Why:** This priority order matches the docstring: duplicate refuses first, then deadline, then limit goes to manager (not refusal), and only all-pass goes to approval.

### Step 8: Verify implementation
- [x] Remove the `raise NotImplementedError` line
- [x] Ensure the function signature and docstring remain unchanged
- [x] Check that all date operations use `datetime.date` objects, never string comparison
- [x] Confirm no external calls (no AI, no files, no database, no clock)
- **Why:** The function must stay pure for testing and security. The docstring is the contract.
