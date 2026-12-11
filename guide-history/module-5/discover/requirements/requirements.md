# Requirements - Module 5: Signed Links and "First Click Wins"

## Goal

Fill in four functions in `links.py` that make manager approval links secure and ensure only the first decision counts. Links cannot be forged or altered because each carries an HMAC-SHA256 signature. If a manager clicks Approve twice, or Approve then Reject, only the first click records a decision.

## Functional Requirements

### FR1: Sign a payload with HMAC-SHA256
The `sign(payload, key)` function computes an HMAC-SHA256 signature and returns it as 64 lowercase hexadecimal characters.

**Test:** The locked test `test_the_signature_is_hmac_sha256_in_hex()` checks that `sign("EXP-0035.approve.1800172800", KEY)` produces the expected 64-character hex string, that different payloads produce different signatures, and that all characters are lowercase hex digits.

### FR2: Create a signed token
The `make_token(claim_id, decision, expires_at, key)` function creates a token in the form `claim_id.decision.expires_at.signature`, where the signature is the HMAC-SHA256 (from `sign()`) of the first three parts joined by dots.

**Test:** The locked test `test_a_good_link_works()` creates a token and checks that it starts with "EXP-0035.approve." and has exactly three dots.

### FR3: Validate a token's form and signature
The `check_token(token, key, now)` function validates a token and returns `(outcome, claim_id, decision)`. The outcome is:
- "invalid" if the token has the wrong form (claim ID not matching EXP-\d+, decision not "approve" or "reject", expiry not 1-12 digits, signature not 64 hex characters) or the signature doesn't match
- "expired" if `now >= expiry`
- "ok" if the token is valid and not expired

For "invalid" tokens, return empty strings for claim_id and decision. Signatures must be compared with `hmac.compare_digest()`, never `==`, so the time taken doesn't reveal how many characters matched (this prevents timing attacks).

**Test:** The locked tests check that a good token returns "ok", that any changed character returns "invalid", that a token signed with a different key returns "invalid", that badly formed tokens return "invalid", and that expired tokens return "expired".

### FR4: Record the first decision only
The `record_decision(conn, claim_id, new_status)` function records the manager's decision only if the claim is still waiting. It returns `True` if this was the first click, `False` if someone already decided.

It uses one UPDATE statement: `UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'`. The row count tells whether the WHERE clause matched: 1 means this click was first; 0 means the status was already changed. The function does not commit; `approvals.py` manages the transaction.

**Test:** The locked tests check that the first click records the decision, that a second click changes nothing (even with a different decision), and that claims not in "manager_review" status are never changed.

## Guardrails

### G1: Links cannot be forged
**What must never happen:** An attacker must not be able to create a valid approval link without knowing the secret key.

**How code enforces it:** The signature is HMAC-SHA256, a cryptographic message authentication code. Changing any part of the token (claim ID, decision, or expiry) breaks the signature. The secret key never leaves `approvals.py` and is stored in `data/approval.key` with owner-only permissions (0o600). The key is never printed, logged, or committed to git.

**Test:** The locked test `test_a_changed_letter_is_refused()` verifies that changing any character in the token makes it invalid. The test `test_a_link_signed_with_another_key_is_refused()` confirms that a token signed with a different key is rejected.

### G2: Only the first decision counts
**What must never happen:** Two clicks arriving at the same moment must not both record a decision.

**How code enforces it:** `record_decision()` uses one guarded UPDATE whose WHERE clause includes `status = 'manager_review'`. The database processes this atomically: only one UPDATE can change the row from "manager_review" to the new status. The second click's WHERE clause doesn't match (status is no longer "manager_review"), so its row count is 0.

**Test:** The locked test `test_a_second_click_changes_nothing()` records "approved", then tries to record "rejected", and confirms the status stays "approved".

### G3: Timing attacks are prevented
**What must never happen:** An attacker must not be able to learn anything about the correct signature by measuring how long signature comparison takes.

**How code enforces it:** Signatures are compared with `hmac.compare_digest()`, which compares every byte in constant time, regardless of where a mismatch occurs. Using `==` would return early on the first mismatched character, revealing information through timing.

**Test:** The requirement is enforced by code review (the code generation plan checklist requires `hmac.compare_digest`). The locked tests verify that invalid signatures are rejected, but cannot measure timing.
