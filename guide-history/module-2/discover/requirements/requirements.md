# Module 2 Requirements: RAG over the Finance Handbook

## Goal

Implement retrieval-augmented generation (RAG) so FinnacleDesk answers Finance questions using the company handbook instead of Gemini's general knowledge. The desk must show only verified sources: rule IDs that the search actually found, never made-up IDs like FIN-099.

## Functional Requirements

### FR1: Split handbook into rule passages
**What:** Parse the Finance handbook into 12 individual rule passages, one per rule.

**Details:** Each passage contains:
- `rule_id`: The rule identifier (e.g., "FIN-001")
- `title`: The rule title (e.g., "Meals")
- `text`: The rule's content from the end of its heading to the start of the next heading, with leading/trailing whitespace stripped
- `full_content`: The embedded text in format `"{rule_id} {title}\n\n{text}"`

The extraction uses the given `RULE_ID_PATTERN` regex that matches headings like `### **FIN-001 Meals**`.

**How tested:** Test verifies 12 rules are extracted, FIN-001 contains "2,500" in its text but not "FIN-003" (proving it stops at the next heading), and each rule has all four fields.

### FR2: Search by semantic similarity
**What:** Given a question, return the TOP_K (5) most relevant handbook passages, ordered best match first.

**Details:** 
- Convert the question to an embedding vector using `embed_question()` with task type RETRIEVAL_QUERY
- Query the Chroma collection using cosine similarity
- Each returned passage includes all metadata (rule_id, title, text, source) plus a `score` field
- Score is calculated as `1 - cosine_distance`, clamped to [0, 1]
- Passages are ordered by score descending (best match first)

**How tested:** Test uses a fake embedder that points at FIN-003. Verifies FIN-003 comes first with score > 0.99, all scores are between 0 and 1, passages are ordered best-first, and each has the required fields.

### FR3: Extract only found rule IDs
**What:** From an AI reply and the search results, extract only the rule IDs that both (a) appear in the reply and (b) were actually found by the search.

**Details:**
- Scan the reply text for all patterns matching `\b[A-Z]+-\d{3}\b` (the RULE_ID regex)
- Keep only IDs that appear in the passages list
- Return IDs in the order they first appear in the reply (no duplicates)
- Pure Python function: no AI calls

**How tested:** Test gives passages [FIN-001, FIN-003] and reply "Per FIN-099 and FIN-001, meals are covered (FIN-001)." Verifies only ["FIN-001"] is returned (FIN-099 is filtered out, FIN-001 appears once despite two mentions). Integration test verifies a reply mentioning made-up FIN-099 shows only FIN-001 as a citation.

## Guardrails

### GR1: No hallucinated sources
**Risk:** Gemini might cite rule IDs that don't exist (e.g., FIN-099) or weren't in the passages.

**Prevention:** The `found_rule_ids()` function filters the reply's cited IDs against the actual search results. Only IDs present in the passages list are returned. The handler uses this filtered list to build citations, so made-up IDs never appear as sources.

**Enforcement:** The locked test `test_a_made_up_rule_is_never_shown_as_a_source()` and success criterion 4 verify this.

### GR2: Accurate rule boundaries
**Risk:** Extracting overlapping rule text (one rule swallowing the next) would put wrong information in the index.

**Prevention:** `split_into_rules()` uses regex to find all rule headings first, then extracts text from the end of each heading to the start of the next one. The last rule runs to the end of the document.

**Enforcement:** Test verifies FIN-001's text contains its own content (the "2,500" limit) but not FIN-003's heading or content, proving boundaries are correct.

### GR3: Valid similarity scores
**Risk:** Invalid scores (outside [0, 1]) would break confidence calculations in the handler.

**Prevention:** The score calculation `1 - distance` is clamped using `max(0, min(1, score))` to handle any floating-point edge cases, even though cosine distance should always be in [0, 1].

**Enforcement:** Test verifies all returned scores satisfy `0.0 <= score <= 1.0`.

## Success Criteria

The module passes when:

1. All tests pass: `uv run pytest tests/test_module2.py` (live test skipped without RUN_LIVE=1)
2. Building the index succeeds: `uv run build_index.py` outputs "Rules indexed: 12"
3. Real question works: `uv run ask.py "What is my meal limit?" --as E012` cites FIN-001 with only found rules in citations
4. Hallucination blocked: `uv run ask.py "What does rule FIN-099 say?" --as E012` shows no citation for FIN-099
5. Code quality: `uv run check.py` passes all checks
