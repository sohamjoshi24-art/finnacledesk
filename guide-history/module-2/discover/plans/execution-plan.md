# Execution Plan - Module 2

## Files to modify

### 1. `build_index.py`
**What changes:** Implement `split_into_rules(text)` function (currently raises NotImplementedError)

**Why:** This function parses the cleaned handbook text into individual rule passages that will be embedded and stored in Chroma.

**What it does:**
- Use `RULE_ID_PATTERN.finditer()` to find all rule headings and their positions
- For each match, extract rule_id (group 1) and title (group 2)
- Extract text from end of heading to start of next heading (or end of document for last rule)
- Strip leading/trailing whitespace from text
- Build full_content as `f"{rule_id} {title}\n\n{text}"`
- Return list of dicts with rule_id, title, text, full_content

### 2. `handbook_search.py`
**What changes:** Implement two functions:
- `search(question)` (currently raises NotImplementedError)
- `found_rule_ids(reply, passages)` (currently raises NotImplementedError)

**Why:** These provide the search capability (finding relevant passages) and hallucination prevention (filtering to only found IDs).

**What `search()` does:**
- Call `embed_question(question)` to get the question vector
- Call `open_collection()` to get the Chroma collection
- Query collection with the vector, requesting TOP_K results
- For each result, calculate score as `max(0, min(1, 1 - distance))`
- Build passage dict with metadata fields (rule_id, title, text, source) plus score
- Return list ordered by score descending

**What `found_rule_ids()` does:**
- Use `RULE_ID.findall(reply)` to extract all rule IDs mentioned in the reply
- Build set of passage IDs from passages list for fast lookup
- Filter mentioned IDs to only those in the passages set
- Return in order of first appearance (no duplicates)

## Tests to write

No new test files needed. The locked test file `tests/test_module2.py` already contains comprehensive tests for all three functions:
- `test_the_handbook_splits_into_its_12_rules()` - verifies split produces 12 rules with valid IDs
- `test_each_rule_has_its_id_title_and_text()` - verifies FIN-001 structure and boundaries
- `test_the_closest_rule_comes_first()` - verifies search ordering and scoring
- `test_passages_are_best_first_with_all_their_fields()` - verifies search result structure
- `test_only_rule_ids_the_search_found_are_kept()` - verifies found_rule_ids filtering
- `test_a_made_up_rule_is_never_shown_as_a_source()` - integration test with handler
- `test_live_the_meal_question_finds_fin_001()` - optional live test with real API

## What we will NOT do

1. **Not changing given code:** Will not modify the download logic, embedding logic, Chroma setup, `handler.py`, `main.py`, UI files, or the locked test file
2. **Not adding dependencies:** chromadb stays at 1.5.9 as pinned; no new packages
3. **Not changing the handbook:** Will work with the handbook as-is (12 rules)
4. **Not implementing conversation history:** Module 2 focuses on RAG; history handling comes later
5. **Not adding new test files:** The existing tests are comprehensive

## Order of implementation

1. Implement `split_into_rules()` in `build_index.py`
2. Implement `search()` in `handbook_search.py`
3. Implement `found_rule_ids()` in `handbook_search.py`
4. Run tests to verify all three functions work
5. Build the index with `uv run build_index.py`
6. Test through CLI with real questions

This is a focused module: just three functions, about 50-60 lines of code total.
