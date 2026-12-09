# Requirements — Module 1: the Gemini call

## Goal
Fill the body of `call_gemini(message_text, system_instruction)` in `gemini_client.py` so FinnacleDesk can ask Gemini questions and get back the answer with accurate token counts for cost tracking.

## Functional requirements

### FR1: Call Gemini with the message and system instruction
`call_gemini()` creates a Gemini client with the API key from `.env` and calls `generate_content()` with the model name, the message text, and the system instruction wrapped in a `GenerateContentConfig`.

**How tested:** The test `test_it_sends_the_question_and_the_instruction` checks that the fake client receives the right model, message, and instruction.

### FR2: Return the answer text
The function returns a dict with a "reply" key containing Gemini's answer text. If the response has no text, return an empty string `""`.

**How tested:** `test_it_returns_the_answer` checks that the reply field contains the text from the fake response.

### FR3: Return real token counts
The function reads the token counts from the response's `usage_metadata` (fields: `prompt_token_count`, `candidates_token_count`, `total_token_count`) and returns them in a "usage_metadata" dict with keys renamed to `input_tokens`, `output_tokens`, `total_tokens`. Never estimate or invent these numbers.

**How tested:** `test_it_returns_the_real_token_counts` verifies the exact counts from the fake response appear in the return dict.

### FR4: Return the duration
The function measures how long the entire operation takes (including all retry attempts and waits) and returns it in seconds as the "duration" key.

**How tested:** `test_it_reports_how_long_the_call_took` checks that duration is a number >= 0.

### FR5: Retry on failure
If `generate_content()` raises an exception, retry the call. Allow at most 3 attempts in all, waiting longer between each retry (exponential backoff: multiplier=1, min=1 second, max=4 seconds). Retry applies to all exceptions.

**How tested:** `test_a_failure_is_retried` gives the fake client one failure then success, and checks that 2 calls were made.

### FR6: Raise GeminiAPIError after 3 failures
If all 3 attempts fail, raise `GeminiAPIError` with a short message like "Gemini API unavailable after 3 attempts". The handler will turn this into a friendly reply for the user.

**How tested:** `test_it_gives_up_after_three_attempts` gives the fake client 5 failures and checks that exactly 3 calls were made and `GeminiAPIError` was raised.

### FR7: Log retry attempts
When a retry happens, log it at INFO level with the error message so we can see what's happening during development.

**How tested:** Manual inspection of logs when running `ask.py` or `check.py`.

## Guardrails

### G1: API key security
The API key is read from `os.getenv("GEMINI_API_KEY")` only. It must never be printed to stdout/stderr, written to any file, or included in log messages.

**How enforced:** Code uses `os.getenv()` and never references the key variable after creating the client. The workflow's key check scans staged files before commit.

### G2: Preserve tracing setup
The given `@traceable` decorator above `call_gemini()` must stay exactly as written. It sends each call to LangSmith with the token counts and cost calculated from the "usage_metadata" dict we return.

**How enforced:** Code review and the locked test verify the return dict shape matches what `@traceable` expects.

### G3: Don't modify given files
Only `gemini_client.py` changes (specifically, only the body of `call_gemini()`). All other files (`handler.py`, `main.py`, `ask.py`, `check.py`, `tests/test_module1.py`) stay as given.

**How enforced:** Code review and the execution plan checklist.

## Success criteria
The module is complete when:
1. `uv run pytest tests/test_module1.py` passes all tests (live test skipped)
2. `uv run ask.py "What is FinnacleDesk?" --as E012` prints a reply with token counts > 0
3. `uv run check.py` passes every check
