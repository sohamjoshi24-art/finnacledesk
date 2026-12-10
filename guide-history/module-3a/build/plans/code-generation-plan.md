# Module 3a Code Generation Plan

## Steps

- [x] **Step 1:** Read the current `finnacle_mcp_server/server.py` to understand where to add the new tool.

- [x] **Step 2:** Create the empty Pydantic input model `GetMyExpenseClaimsInput` with no fields, following the pattern of `SearchHandbookInput`.

- [x] **Step 3:** Write the `get_my_expense_claims` function with the `@mcp.tool()` decorator.

- [x] **Step 4:** Write the docstring that describes what the tool returns (JSON list of claims), each field and its format (dates as YYYY-MM-DD, amounts in rupees), and that it takes no input.

- [x] **Step 5:** Add the function signature with `ctx: Context` parameter only (no other inputs).

- [x] **Step 6:** Inside the function, read `asker_id` using `asker_id_from(ctx)` helper.

- [x] **Step 7:** If `asker_id` is `None`, raise a `ValueError` with message "asker_id is required but missing from request metadata".

- [x] **Step 8:** Log the call with `logger.info("get_my_expense_claims called by %s", asker_id)`.

- [x] **Step 9:** Read `data/expense_claims.csv` using Python's `csv.DictReader`.

- [x] **Step 10:** Filter rows where `employee_id` matches `asker_id`.

- [x] **Step 11:** Convert the `amount` field from string to integer for each claim.

- [x] **Step 12:** Sort the filtered claims by `submitted_on` date in descending order (newest first).

- [x] **Step 13:** Return the claims list as JSON string using `json.dumps()` with `ensure_ascii=False`.

- [x] **Step 14:** Run `uv run pytest tests/test_module3a.py` and verify all tests pass.

- [x] **Step 15:** Run `uv run tools_check.py --as E017` and verify it lists only EXP-0033.

- [x] **Step 16:** Run `uv run tools_check.py --as E012` and verify it lists EXP-0031 and EXP-0027 in that order.

- [x] **Step 17:** Run `uv run check.py` and verify all checks pass.
