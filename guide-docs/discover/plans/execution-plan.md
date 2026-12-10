# Module 3a Execution Plan

## Files to Change

### 1. `finnacle_mcp_server/server.py`
Add the `get_my_expense_claims` tool after the existing `search_handbook` tool. This is the only production file that changes.

**What will be added:**
- An empty Pydantic input model `GetMyExpenseClaimsInput` with no fields
- The `@mcp.tool()` decorated function `get_my_expense_claims`
- Logic to read asker_id from request metadata
- CSV reading and filtering by employee_id
- Sorting by submitted_on date, newest first
- JSON serialization of the claims list

**Pattern to follow:** The existing `search_handbook` tool shows how to declare a tool with FastMCP, write its docstring for the AI model, read the asker with `asker_id_from(ctx)`, log to stderr with `logger.info()`, and return JSON as a string.

## Tests to Run

### Automated tests
- `uv run pytest tests/test_module3a.py` — all 7 tests in the locked test file must pass
- `uv run check.py` — the project's quality checks must pass

### Manual verification
- `uv run tools_check.py --as E017` — must list only EXP-0033
- `uv run tools_check.py --as E012` — must list EXP-0031 and EXP-0027, in that order
- `uv run tools_check.py --as E999` — must return empty list for unknown employee

## What Will Not Be Done

- No changes to `mcp_runtime.py`, `handler.py`, or the chat page (Module 3b will integrate this tool into the agent)
- No changes to the locked test file `tests/test_module3a.py`
- No changes to the CSV data files
- No new dependencies (all required libraries are already pinned)
- No user interface for browsing claims (the tool is called by the AI model only)
- No filtering by claim status, date range, or amount (the model can filter the results itself)
- No claim creation, update, or deletion features (read-only tool)
