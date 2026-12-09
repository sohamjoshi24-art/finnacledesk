# Requirements verification questions — Module 1

Before I write the requirements, I need to clarify a few design choices:

## Q1: Empty response handling
When Gemini returns a response but the text is empty, what should `call_gemini()` return in the "reply" field?

A. Return an empty string `""` as specified in the docstring  
B. Return a fallback message like "No response"  
C. Raise an exception  
D. Other (please describe)  

**Recommended:** D - Return the empty string as it is.

[Answer]: D

## Q2: Retry scope
Which errors should trigger a retry (up to 3 attempts)?

A. All exceptions from `generate_content()` (network, rate limits, server errors)  
B. Only specific error types (e.g., rate limits, 503 service unavailable)  
C. Only errors that contain "503" or "overloaded" in their message  
D. Other (please describe)  

**Recommended:** D — A short message such as 'Failed to reach Gemini after 3 attempts'; handler.py turns it into the friendly reply. Nothing logs the key or the settings.

[Answer]: D

## Q3: Duration measurement
Should the "duration" field include the wait time between retries, or only the actual API call time?

A. Include everything: all attempts and the waits between them  
B. Only count the successful call's time  
C. Sum only the API call times, excluding waits  
D. Other (please describe)  

**Recommended:** D — Yes: the total time, including the retries and waits, as the docstring says.

[Answer]: D

## Q4: Error message content
When all 3 retry attempts fail, what should the `GeminiAPIError` message say?

A. The original error message from the last attempt  
B. A fixed message like "Gemini API unavailable after 3 attempts"  
C. A message that includes the error type and attempt count  
D. Other (please describe)  

**Recommended:** B — a short, clear message as the rules say; the handler turns it into a friendly reply anyway.

[Answer]: A

## Q5: Logging during retries
Should `call_gemini()` log retry attempts (at INFO or WARNING level)?

A. Yes, log each retry with the error message  
B. No, logging is noisy and tenacity already logs if configured  
C. Only log the final failure  
D. Other (please describe)  

**Recommended:** D — No extra logging. The @traceable line already traces each call, and nothing logs the key or the settings.

[Answer]: D

## Q6: Response field extraction
The test expects `usage_metadata` to have keys `input_tokens`, `output_tokens`, `total_tokens`, but Gemini's response has `prompt_token_count`, `candidates_token_count`, `total_token_count`. Should I rename them?

A. Yes, rename to match what the test expects and what LangSmith understands  
B. No, use Gemini's field names as-is  
C. Use both sets of names (redundant)  
D. Other (please describe)  

**Recommended:** D — Don't handle it specially. Read the token counts from usage_metadata, mapped as in the answer about token names.

[Answer]: D

---

## Assumptions I'm making

1. **The `@traceable` decorator is already configured correctly** — I'll keep it as-is and return a dict with the shape LangSmith expects.

2. **The tenacity decorator will wrap the actual API call** — I'll define an inner function or use `@retry` directly on the logic that calls `generate_content()`.

3. **The API key in `.env` is valid** — the tests use a fake client, but the live test and `ask.py` need a real key.

4. **`response.text` is the way to get the reply text** — based on the test's fake response structure.

5. **The module name is `gemini-3.5-flash-lite` as written in `MODEL_NAME`** — I won't second-guess it even though I'd normally check the current model list.

6. **Only one message is sent per call** — no conversation history in Module 1; `contents` is just the message text.
