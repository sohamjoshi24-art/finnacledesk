# Requirement Verification Questions - Module 5

## Question 1: Signature algorithm digest size
The HMAC-SHA256 signature produces a 32-byte digest. Should the signature in the token be represented as:
- A. 64 hexadecimal characters (each byte becomes two hex digits)  **[Recommended]**
- B. 32 hexadecimal characters (abbreviated form)
- C. Base64 encoding
- D. Other (please describe)

**Why A is recommended:** The docstring in `links.py` and the locked test both specify "64 lower-case hexadecimal characters," and the test expects exactly this format.

[Answer]: A

---

## Question 2: Token validation order
When checking a token in `check_token()`, if multiple problems exist (bad form, bad signature, expired), which should be reported?
- A. Check form first, then signature, then expiry; return the first problem found  **[Recommended]**
- B. Check expiry first (cheapest operation), then form, then signature
- C. Check all three and return the most severe problem
- D. Other (please describe)

**Why A is recommended:** The docstring says outcome is "invalid" for wrong form or bad signature, and "expired" if the expiry has passed. Checking in this order (form, signature, expiry) means we only compute the signature if the form is valid, and we only check the time if the signature matches.

[Answer]: A

---

## Question 3: Database transaction isolation
The `record_decision()` function runs inside a transaction managed by `approvals.py`. Should the function:
- A. Execute one UPDATE with a WHERE clause and return whether it changed a row  **[Recommended]**
- B. Use SELECT FOR UPDATE to lock the row, then UPDATE if needed
- C. Use a database constraint or trigger to enforce the rule
- D. Other (please describe)

**Why A is recommended:** The module's rules explicitly require "one guarded UPDATE whose WHERE clause includes `status = 'manager_review'`; its row count says whether this click was first." This is the simplest and clearest implementation.

[Answer]: A

---

## Question 4: Empty or whitespace tokens
If `check_token()` receives an empty string or only whitespace, should it:
- A. Return ("invalid", "", "") immediately  **[Recommended]**
- B. Try to parse it and let the validation fail naturally
- C. Raise an exception
- D. Other (please describe)

**Why A is recommended:** The locked test includes `check_token("", KEY, NOW) == ("invalid", "", "")`, so empty input must return invalid.

[Answer]: A

---

## Question 5: Claim ID format in validation
The docstring says "claim IDs look like EXP-0035". Should `check_token()`:
- A. Validate that the claim ID matches the pattern `EXP-\d+`  **[Recommended]**
- B. Accept any non-empty string as a claim ID
- C. Check that the claim ID exists in the database
- D. Other (please describe)

**Why A is recommended:** The docstring explicitly states that the form check includes "claim IDs look like EXP-0035", and the locked test uses TOKEN_PATTERN in `approvals.py` which enforces this format.

[Answer]: A

---

## Assumptions

1. **The key is always 32 bytes:** The locked test uses `KEY = b"k" * 32`, and `approvals.py` creates a 32-byte key with `secrets.token_bytes(32)`.

2. **Expiry is compared with `>=`:** A token is expired if `now >= expiry` (the expiry time itself is considered expired). The locked test confirms this: `check_token(make_token("EXP-0035", "reject", NOW, KEY), KEY, NOW)[0] == "expired"`.

3. **The signature is lowercase hex only:** The locked test checks `all(c in "0123456789abcdef" for c in sign("a", KEY))`, so uppercase hex is not allowed.

4. **Decision must be "approve" or "reject":** The token form check includes "the decision is approve or reject" per the docstring.

5. **The expiry must be digits (1-12 of them):** The TOKEN_PATTERN in `approvals.py` shows `(\d{1,12})` for the expiry field.

6. **record_decision() sets decided_by to 'manager':** The locked test expects `decided_by` to be set to 'manager' when a decision is recorded, as shown in `test_the_first_click_records_the_decision()`.
