# Execution Plan - Module 5

## Files to change

### 1. `links.py`
Fill in the four empty functions:
- `sign()`: compute HMAC-SHA256 and return as 64 lowercase hex characters
- `make_token()`: build the token string with the signature
- `check_token()`: validate form, signature, and expiry; return outcome tuple
- `record_decision()`: execute the guarded UPDATE and return whether it was first

This is the only application file that changes.

## Tests to run

All tests already exist in `tests/test_module5.py` (locked, don't change):
- `test_the_signature_is_hmac_sha256_in_hex()`: verify signature format and correctness
- `test_a_good_link_works()`: verify token creation and validation
- `test_a_changed_letter_is_refused()`: verify signature detects tampering
- `test_a_link_signed_with_another_key_is_refused()`: verify key mismatch detection
- `test_a_badly_formed_token_is_refused()`: verify form validation
- `test_an_expired_link_is_refused()`: verify expiry checking
- `test_the_first_click_records_the_decision()`: verify first click succeeds
- `test_a_second_click_changes_nothing()`: verify second click is ignored
- `test_a_claim_that_is_not_waiting_is_never_changed()`: verify WHERE clause guards

After implementing the functions, run:
1. `uv run pytest tests/test_module5.py` to verify the new code
2. `uv run pytest` to verify all earlier modules still work
3. `uv run approvals.py list` to see a waiting claim with links
4. `uv run approvals.py decide "<approve link>"` twice to verify first-click-wins
5. `uv run check.py` to verify code style

## What we will NOT do

- Not changing `approvals.py`, `approval_pages.py`, or `tests/test_module5.py` (they are given and locked)
- Not adding any web routes or UI changes (the pages already exist)
- Not modifying the token format or signature algorithm (HMAC-SHA256 is specified)
- Not adding logging or printing inside the four functions (they are pure functions; `approvals.py` handles logging)
- Not creating or managing the secret key (that's `approvals.py`'s responsibility)
- Not adding database schema changes (the claims table already exists)
- Not filing claims or setting up test data (Module 4 already filed RC-10 as E013)

## Implementation order

1. Implement `sign()` first (the foundation for the signature)
2. Implement `make_token()` next (uses `sign()`)
3. Implement `check_token()` (uses `sign()` to verify)
4. Implement `record_decision()` last (independent, uses SQL only)
5. Run all tests and verification commands
