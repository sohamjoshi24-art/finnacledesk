# Code generation plan — Module 1: the Gemini call

## Steps

- [x] **Step 1:** Remove the `NotImplementedError` line from `call_gemini()`.

- [x] **Step 2:** Add duration measurement: record the start time with `time.time()` at the beginning of the function.

- [x] **Step 3:** Define an inner function `_make_call()` that creates the Gemini client with `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))` and calls `client.models.generate_content()` with:
  - `model=MODEL_NAME`
  - `contents=message_text`
  - `config=types.GenerateContentConfig(system_instruction=system_instruction)`

- [x] **Step 4:** In `_make_call()`, extract the reply text from `response.text` (use `getattr(response, "text", "")` to safely get empty string if no text).

- [x] **Step 5:** In `_make_call()`, extract token counts from `response.usage_metadata` and rename them:
  - `prompt_token_count` → `input_tokens`
  - `candidates_token_count` → `output_tokens`
  - `total_token_count` → `total_tokens`

- [x] **Step 6:** Make `_make_call()` return the reply text and usage dict.

- [x] **Step 7:** Add tenacity's `@retry` decorator to `_make_call()` with:
  - `stop=stop_after_attempt(3)`
  - `wait=wait_exponential(multiplier=1, min=1, max=4)`
  - `before_sleep=before_sleep_log(logger, logging.INFO)` to log retry attempts
  - `reraise=True` to let the final exception through

- [x] **Step 8:** Wrap the call to `_make_call()` in a try-except block. If it raises any exception after all retries, catch it and raise `GeminiAPIError("Gemini API unavailable after 3 attempts")`.

- [x] **Step 9:** After the try-except block, calculate the duration with `time.time() - start_time`.

- [x] **Step 10:** Return a dict with keys:
  - `reply`: the text from `_make_call()`
  - `usage_metadata`: the token counts dict
  - `duration`: the calculated duration

## Notes

**Why an inner function?** The `@retry` decorator needs to wrap just the API call, not the duration measurement or the final dict construction. An inner function keeps the retry logic clean.

**Why `before_sleep_log`?** Tenacity provides this callback to log retry attempts automatically, which is cleaner than manual logging in a `before` callback.

**Why `reraise=True`?** We want the final exception to propagate out of the retry block so we can catch it and raise our custom `GeminiAPIError`.

**Why `getattr(response, "text", "")`?** Some responses might not have a text attribute (though unlikely); this handles it gracefully per FR2.
