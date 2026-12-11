# Requirements Verification Questions: Module 4

## Question 1: Vendor normalization for duplicate detection
When comparing vendors to detect duplicates, how should we normalize vendor names?

**Options:**
- **A. Convert to uppercase and collapse multiple spaces to single spaces (recommended)**
  - Reason: Handles both case differences and extra spaces as the docstring describes, making "Cafe  Aroma" match "CAFE AROMA"
- B. Convert to lowercase and trim leading/trailing spaces only
- C. Remove all spaces and punctuation completely
- D. Other (please describe)

**Recommended:** A
**Why:** The docstring example shows "Cafe  Aroma" matching "CAFE AROMA", which means we need to handle both case and internal spaces.

[Answer]: A

---

## Question 2: Age calculation for the 30-day rule
When checking if an expense is within 30 days, should we count the expense date itself?

**Options:**
- **A. The expense date counts as day 0, so 30 days old means (today - expense_date) ≤ 30 days (recommended)**
  - Reason: The test shows expense on 2026-11-09 passes on 2026-12-09, which is exactly 30 days, so we use days difference
- B. Count calendar days inclusively where both dates count
- C. Use business days only, excluding weekends
- D. Other (please describe)

**Recommended:** A
**Why:** The tests show that 30 days old passes, 31 days old fails, using simple calendar math.

[Answer]: A

---

## Question 3: Return structure when multiple rules fail
If more than one rule fails (for example, both over the limit AND past the deadline), which takes priority?

**Options:**
- **A. Check all three rules always, but refuse using the priority FIN-008 > FIN-003 > FIN-001 (recommended)**
  - Reason: The docstring says "refused" with decided_by "FIN-008" if duplicate, else "FIN-003" if past deadline, implying this priority order
- B. Stop at the first failing rule and refuse with that rule's ID
- C. Return all failing rules and let the caller decide
- D. Other (please describe)

**Recommended:** A
**Why:** The docstring's wording "if duplicate, else if deadline" and the test that checks duplicate wins over deadline confirm this priority.

[Answer]: A

---

## Question 4: Meal limit when grade is not in the rules
If an employee's grade is not found in the meal_limit dictionary (for example, grade "4" or empty string ""), what should happen?

**Options:**
- **A. Send to manager_review with the FIN-001 check marked as failed (recommended)**
  - Reason: The docstring says "anything not clearly fine goes to a person, never to approval" and the test confirms empty grade goes to manager
- B. Refuse the claim with FIN-001
- C. Assume a default limit of zero
- D. Other (please describe)

**Recommended:** A
**Why:** Unknown situations go to manager review, not to automatic approval or refusal.

[Answer]: A

---

## Question 5: Exact format of the "checked" field in each check result
What should the "checked" field contain for each rule?

**Options:**
- **A. A human-readable description comparing the actual value to the rule (recommended)**
  - Reason: The test says "each check says what was compared" and checks that "checked" exists and is truthy
- B. Just the rule parameter value (e.g., "2500")
- C. A boolean or simple keyword
- D. Other (please describe)

**Recommended:** A
**Why:** The test requires that the "checked" field be truthy and descriptive, like "₹2600 against limit of ₹2500 for grade 3".

[Answer]: A

---

## Assumptions

1. **Date parsing:** The expense_date in the claim dict arrives as a string in "YYYY-MM-DD" format, and we parse it to datetime.date for comparison with the today parameter.

2. **Earlier claims format:** Each item in earlier_claims has at least "vendor" and "expense_date" keys, with expense_date as a string in "YYYY-MM-DD" format.

3. **Rules structure:** The rules dict always has the keys "meal_limit" (a dict mapping grade strings to float amounts) and "max_age_days" (an integer).

4. **Empty vendor handling:** A vendor that is None or empty string after normalization is treated as any other string (so two claims with empty vendors on the same date would be duplicates).

5. **Return structure completeness:** We always return all three checks in the checks list, even if an earlier check fails, so that the caller can show all results to the user.
