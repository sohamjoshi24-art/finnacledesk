# Module 3a Requirements: Personal Expense Claims Tool

## Goal

Add a tool `get_my_expense_claims` to the MCP server that returns an employee's own expense claims, sorted newest first. The tool enforces data privacy: an employee sees only their claims, never another person's data.

## Functional Requirements

### FR1: Tool returns only the asker's claims
The tool reads `data/expense_claims.csv` and filters to rows where `employee_id` matches the asker's ID from the request metadata. An unknown employee ID returns an empty list.

**Test:** `test_an_employee_sees_only_their_own_claims` and `test_an_unknown_employee_gets_no_claims` verify this.

### FR2: Claims are sorted newest first
The tool sorts results by `submitted_on` date in descending order, so the most recent claim appears first.

**Test:** `test_claims_come_newest_first` checks that E012's claims appear as EXP-0031 then EXP-0027.

### FR3: Tool returns JSON with all claim fields
Each claim includes: `claim_id`, `employee_id`, `expense_date`, `vendor`, `category`, `amount`, `status`, `decided_by`, `submitted_on`. Dates use YYYY-MM-DD format. Amount is an integer in rupees. Empty fields like `decided_by` for pending claims use empty string.

**Test:** `test_each_claim_has_the_described_fields` verifies all fields are present.

### FR4: Tool accepts no input parameters
The tool's input schema has no properties, so the AI model has no way to specify an employee ID.

**Test:** `test_the_tool_takes_no_inputs` checks the input schema is empty.

### FR5: Asker identity comes from request metadata
The tool reads `asker_id` from `ctx.request_context.meta` using `getattr()`. If `asker_id` is missing, the tool raises an error stating the asker is missing.

**Test:** `test_a_call_with_no_asker_is_refused` verifies the error message.

## Guardrails

**G1: AI model cannot choose whose claims to retrieve**  
The tool has zero input parameters. The model writes a tool's arguments, so giving it no way to name an employee means it cannot ask for another person's data. Code enforcement: empty Pydantic input model.

**G2: Asker identity is never controlled by the model**  
The `asker_id` comes from request metadata set by the desk's handler, not from tool arguments the model writes. Code enforcement: read with `getattr(ctx.request_context.meta, "asker_id", None)`.

**G3: Failed authentication stops execution**  
A request with no asker metadata fails immediately with a clear error. Code enforcement: check `asker_id is None` and raise an error before reading the CSV.

**G4: No secrets leak to standard output**  
The MCP protocol uses stdout for structured messages. Any debug print would break the connection. Code enforcement: use `logger.info()` for debugging, which writes to stderr.

## How Requirements Are Tested

| Requirement | Test |
|-------------|------|
| FR1: Only asker's claims | `test_an_employee_sees_only_their_own_claims`, `test_an_unknown_employee_gets_no_claims` |
| FR2: Newest first | `test_claims_come_newest_first` |
| FR3: All fields present | `test_each_claim_has_the_described_fields` |
| FR4: No inputs | `test_the_tool_takes_no_inputs` |
| FR5: Metadata authentication | `test_a_call_with_no_asker_is_refused` |
| G1-G2: Security | All tests; model cannot override asker_id |
| G3: Auth failure handling | `test_a_call_with_no_asker_is_refused` |
| G4: Logging | Manual: `uv run tools_check.py` works without breaking protocol |
