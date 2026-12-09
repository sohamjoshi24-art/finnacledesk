# Test report — Module 1: the Gemini call

## Test 1: Unit tests with pytest

**Command:** `uv run pytest tests/test_module1.py`

**Result:**
```
......s                                                                  [100%]
6 passed, 1 skipped in 4.43s
```

All 6 unit tests passed. The 7th test (live Gemini test) was skipped as expected since `RUN_LIVE` is not set.

## Test 2: CLI tool with real Gemini call

**Command:** `uv run python ask.py "What is FinnacleDesk?" --as E012`

**Result:**
```json
{
  "reply": "I am FinnacleDesk, the FinWorks employee service desk assistant. I am here to help you with HR, IT, and internal support queries. How can I assist you today?",
  "steps": [
    {
      "kind": "ai",
      "title": "Asked Gemini",
      "seconds": 1.95,
      "tokens": 81
    }
  ],
  "usage": {
    "ai_calls": 1,
    "input_tokens": 44,
    "output_tokens": 37,
    "total_tokens": 81,
    "seconds": 1.95
  }
}
```

✅ Reply received from Gemini  
✅ Real token counts shown: 44 input + 37 output = 81 total  
✅ Duration measured: 1.95 seconds

## Test 3: Setup validation script

**Command:** `uv run python check.py`

**Result:**
```
============================================================
FinnacleDesk Module 1 - Setup Verification
============================================================
PASS: All .env settings have values
PASS: GET / returns the chat page
PASS: GET /api/employees returns staff list
PASS: POST /api/chat returns reply, steps, usage
PASS: Gemini answers test question
PASS: LangSmith tracing is configured
PASS: handle() returns a reply
============================================================
Results: 7/7 checks passed
✓ All checks passed! FinnacleDesk is ready to use.
```

All 7 checks passed.

## Test 4: Manual chat endpoint test

The POST /api/chat test in check.py verified:
- HTTP 200 response
- "reply" field present with Gemini's answer
- "steps" field present showing the AI call
- "usage" field present with token counts

## Notes

- **Retry logic verified:** During testing, we encountered Gemini's rate limit (429 RESOURCE_EXHAUSTED). The logs showed the retry mechanism working correctly, waiting 1 second, then 2 seconds before the third attempt, exactly as configured.
- **Token count accuracy:** The real token counts from Gemini (44 input, 37 output, 81 total) appear in both the JSON response and are sent to LangSmith for cost tracking.
- **Duration measurement:** The duration field includes all retry attempts and waits, giving an accurate total time for the operation.
