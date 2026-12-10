# Module 3a: Requirement Verification Questions

## Questions

### 1. How should the tool handle an asker_id that doesn't exist in employees.csv?
**Recommended: C** — Return an empty list (no claims found).

This is the simplest behavior and matches the test `test_an_unknown_employee_gets_no_claims`.

**A)** Return an empty list (no claims found).  
**B)** Raise an error saying the employee ID is not recognized.  
**C)** Return all claims regardless of employee.  
**D)** Other (please describe):

[Answer]: C

---

### 2. Should the tool validate that the asker_id is in a specific format (like "E" followed by digits)?
**Recommended: B** — No validation needed; just filter the CSV by whatever string is provided.

This keeps the tool simple and the test shows it should work with any ID like "E999".

**A)** Yes, validate the format and reject invalid IDs.  
**B)** No validation needed; just filter the CSV by whatever string is provided.  
**C)** Validate only that the ID is not empty.  
**D)** Other (please describe):

[Answer]: B

---

### 3. What should the tool log to standard error?
**Recommended: A** — Log the asker_id and the number of claims found, like search_handbook does.

This helps with debugging and follows the existing pattern.

**A)** Log the asker_id and the number of claims found, like search_handbook does.  
**B)** Log nothing at all.  
**C)** Log only when an error occurs.  
**D)** Other (please describe):

[Answer]: A

---

### 4. For the "newest first" sorting, which date field should be used?
**Recommended: A** — Sort by submitted_on (when the claim was submitted).

The test checks claim order and submitted_on is the most logical date for sorting claims.

**A)** Sort by submitted_on (when the claim was submitted).  
**B)** Sort by expense_date (when the expense occurred).  
**C)** Sort by claim_id (assuming higher IDs are newer).  
**D)** Other (please describe):

[Answer]: D - The expense date, so 'my last claim' is the first one.

---

### 5. Should the amount field in the JSON output be a number or a string?
**Recommended: A** — Return as a number (integer) in rupees.

This makes the data easier for the AI model to work with in calculations.

**A)** Return as a number (integer) in rupees.  
**B)** Return as a string to preserve the original format from CSV.  
**C)** Return as a formatted string like "₹4,200".  
**D)** Other (please describe):

[Answer]: D - As whole numbers, as they are in the file, with no ₹ sign

---

### 6. Should empty fields (like decided_by for pending claims) be included in the output?
**Recommended: A** — Include all fields; use empty string for missing values.

This keeps the structure consistent and matches what the test expects.

**A)** Include all fields; use empty string for missing values.  
**B)** Omit fields that are empty.  
**C)** Use null for missing values.  
**D)** Other (please describe):

[Answer]: A

---

## Assumptions

1. **The CSV file exists and is readable**: The tool assumes `data/expense_claims.csv` is present at runtime. If it's missing, the tool will fail when trying to read it.

2. **CSV format is consistent**: The CSV has the header row and all expected columns (claim_id, employee_id, expense_date, vendor, category, amount, status, decided_by, submitted_on).

3. **Date formats in CSV are consistent**: All dates in the CSV are in YYYY-MM-DD format already.

4. **No concurrent modification**: The CSV file is not being written to while the tool reads it.

5. **File encoding**: The CSV is UTF-8 encoded (or ASCII-compatible).

6. **The tool runs in the project folder**: The relative path `data/expense_claims.csv` will work because the MCP server's working directory is set to the project folder in `mcp_runtime.py`.
