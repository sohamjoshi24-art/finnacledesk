# Code Generation Plan - Module 5

## Step 1: Implement sign()
- [x] Import `hmac` and `hashlib` at the top of `links.py`
- [x] In `sign()`: compute HMAC-SHA256 of payload (encoded as UTF-8) with the key
- [x] Return the digest as 64 lowercase hexadecimal characters using `.hexdigest()`

## Step 2: Implement make_token()
- [x] Build the payload string: `f"{claim_id}.{decision}.{expires_at}"`
- [x] Call `sign(payload, key)` to get the signature
- [x] Return the token: `f"{payload}.{signature}"`

## Step 3: Implement check_token()
- [x] Import `re` at the top for pattern matching
- [x] Handle empty or whitespace-only tokens: strip and check for empty string, return `("invalid", "", "")`
- [x] Define the token pattern: `^(EXP-\d+)\.(approve|reject)\.(\d{1,12})\.([0-9a-f]{64})$`
- [x] Try to match the pattern; if no match, return `("invalid", "", "")`
- [x] Extract the four parts: claim_id, decision, expiry_str, provided_signature
- [x] Rebuild the payload from the first three parts and compute expected_signature using `sign()`
- [x] Compare signatures using `hmac.compare_digest(provided_signature, expected_signature)`
- [x] If signatures don't match, return `("invalid", "", "")`
- [x] Convert expiry_str to int and check if `now >= expiry`; if expired, return `("expired", claim_id, decision)`
- [x] Otherwise return `("ok", claim_id, decision)`

## Step 4: Implement record_decision()
- [x] Execute: `UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'` with parameters `(new_status, claim_id)`
- [x] Get the row count from the cursor: `cursor.rowcount`
- [x] Return `True` if row count is 1 (first click), `False` otherwise (already decided)
- [x] Do NOT call `conn.commit()` (the caller manages the transaction)

## Step 5: Run tests and verify
- [x] Run `uv run pytest tests/test_module5.py` and confirm all tests pass
- [x] Run `uv run pytest` and confirm all tests from earlier modules still pass
- [x] Run `uv run approvals.py list` and confirm a waiting claim appears with links
- [x] Run `uv run approvals.py decide "<approve link>"` and confirm it prints "Decision recorded: approved"
- [x] Run the same decide command again and confirm it prints "Decision already recorded"
- [x] Run `uv run check.py` and confirm all checks pass
