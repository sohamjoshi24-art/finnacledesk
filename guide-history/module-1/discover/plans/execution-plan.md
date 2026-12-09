# Execution plan — Module 1: the Gemini call

## Files to change
1. **`gemini_client.py`** — Fill the body of `call_gemini()` (currently raises `NotImplementedError`).

## Files to add
None. The test file `tests/test_module1.py` is already written and locked.

## Tests to run
1. **`uv run pytest tests/test_module1.py`** — All 7 tests must pass (the live test is skipped unless `RUN_LIVE=1`).
2. **`uv run ask.py "What is FinnacleDesk?" --as E012`** — Must print a reply with real token counts.
3. **`uv run check.py`** — All 7 checks must pass.
4. **Manual chat page test** — `POST /api/chat` with a test message must return reply, steps, and usage.

## Implementation approach

### Step 1: Implement the basic Gemini call
Inside `call_gemini()`, create a Gemini client and call `generate_content()` with the model, message, and system instruction. Extract the reply text and token counts, then return the dict with keys: `reply`, `usage_metadata`, `duration`.

**Why this order:** Get the basic flow working first, so we can test the response shape.

### Step 2: Add retry logic
Wrap the Gemini call in a tenacity retry decorator with `stop_after_attempt(3)` and `wait_exponential(multiplier=1, min=1, max=4)`. Catch all exceptions from the retry block and raise `GeminiAPIError` with a short message.

**Why this order:** Add resilience once the basic call works, so we can test the retry behavior.

### Step 3: Add duration measurement and logging
Measure the total time (including retries and waits) using `time.time()` before and after the retry block. Log retry attempts at INFO level.

**Why this order:** Timing and logging are finishing touches that don't affect the core logic.

## What we will NOT do
- Change any given files (`handler.py`, `main.py`, `ask.py`, `check.py`, `tests/test_module1.py`, `ui/`)
- Modify the `@traceable` decorator or its parameters
- Change library versions in `pyproject.toml`
- Add error handling beyond raising `GeminiAPIError` (the handler already deals with it)
- Add extra features like conversation history (that's Module 3) or image support (Module 2)

## Notes
The implementation is straightforward because the requirements are clear and the tests show the exact contract. The retry logic uses tenacity's decorators, which is cleaner than manual loops. The token count field names change from Gemini's naming (`prompt_token_count`) to what LangSmith expects (`input_tokens`).
