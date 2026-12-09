# Code Generation Plan - Module 2

## Step 1: Implement `split_into_rules()` in build_index.py
- [x] Read the existing function signature and docstring
- [x] Use `RULE_ID_PATTERN.finditer(text)` to find all rule heading matches
- [x] Convert matches to list to get positions and enable indexing
- [x] Loop through matches with enumeration to access current and next positions
- [x] For each match: extract rule_id (group 1), title (group 2)
- [x] Calculate text start position (end of current heading line)
- [x] Calculate text end position (start of next heading, or end of document for last rule)
- [x] Extract text slice, strip leading/trailing whitespace
- [x] Build full_content string as `f"{rule_id} {title}\n\n{text}"`
- [x] Append dict with rule_id, title, text, full_content to results list
- [x] Return the list of rule dicts

**Why this approach:** Using finditer gives us match objects with position info, letting us slice the text between headings precisely. Converting to a list allows us to look ahead to the next heading's position.

## Step 2: Implement `search()` in handbook_search.py
- [x] Read the existing function signature and docstring
- [x] Call `embed_question(question)` to get the query vector
- [x] Call `open_collection()` to get the Chroma collection
- [x] Query the collection with `collection.query(query_embeddings=[vector], n_results=TOP_K)`
- [x] Extract results from the query response (ids, distances, metadatas)
- [x] Loop through results using zip to combine ids, distances, metadatas
- [x] For each result: calculate score as `max(0.0, min(1.0, 1 - distance))`
- [x] Build passage dict with metadata fields (rule_id, title, text, source) plus score
- [x] Append passage to results list
- [x] Return the list of passages (already ordered best-first by Chroma)

**Why this approach:** Chroma's query method returns lists of ids, distances, and metadatas. We zip them together and calculate the score (1 minus distance, clamped). Chroma already orders by best match first.

## Step 3: Implement `found_rule_ids()` in handbook_search.py
- [x] Read the existing function signature and docstring
- [x] Use `RULE_ID.findall(reply)` to extract all rule ID patterns from the reply text
- [x] Build a set of rule IDs from passages: `{p["rule_id"] for p in passages}`
- [x] Create empty result list to preserve order
- [x] Loop through found IDs from the reply (in order)
- [x] For each ID: if it's in the passages set AND not already in results, append it
- [x] Return the results list

**Why this approach:** `findall` preserves the order IDs appear in the reply. Using a set for passages gives O(1) lookup. Tracking already-added IDs in the result list prevents duplicates while preserving first-mention order.

## Step 4: Run the tests
- [x] Run `uv run pytest tests/test_module2.py -v` to verify all functions
- [x] Check that all non-live tests pass
- [x] Review any failures and fix them

## Step 5: Build the index
- [x] Run `uv run build_index.py` to build the full index
- [x] Verify it outputs "Rules indexed: 12" at the end
- [x] Check that chroma_data/ directory is created

## Step 6: Test with real questions
- [x] Run `uv run ask.py "What is my meal limit?" --as E012`
- [x] Verify FIN-001 appears in citations
- [x] Run `uv run ask.py "What does rule FIN-099 say?" --as E012`
- [x] Verify FIN-099 does NOT appear in citations

## Step 7: Run code quality checks
- [x] Run `uv run check.py` to verify code quality
- [x] Fix any issues reported

**Total estimated lines of code:** ~50-60 lines across 3 functions
- split_into_rules: ~20 lines
- search: ~20 lines  
- found_rule_ids: ~10 lines
