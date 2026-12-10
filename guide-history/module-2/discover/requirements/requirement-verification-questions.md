# Requirement Verification Questions - Module 2

## Question 1: Rule text boundaries
When extracting a rule's text, should it include the blockquote markers (`>`) from the handbook, or should we extract the clean text without Markdown formatting?

**Options:**
A. Keep the blockquote markers and all Markdown formatting as-is
B. Remove blockquote markers but keep other formatting like list markers
C. Extract only plain text, removing all Markdown formatting
D. Other (please describe)

**Recommended:** B - Remove blockquote markers but keep list markers and other formatting, since the `clean_markdown()` function already handles some cleanup but preserves structure like bullet lists that make the text readable.

**Reason:** The rule text needs to be readable by Gemini, and list structure helps convey information clearly.

[Answer]: B

---

## Question 2: Score boundary handling
The score is "1 minus cosine distance, kept between 0 and 1." If Chroma returns a distance outside [0, 1] (which shouldn't happen with cosine but could due to floating point), should we:

**Options:**
A. Clamp the final score to [0, 1] using max(0, min(1, score))
B. Trust that cosine distance is always in [0, 1] and don't add clamping
C. Raise an error if the distance is outside [0, 1]
D. Other (please describe)

**Recommended:** D - 1 minus the cosine distance, kept between 0 and 1.

**Reason:** Defensive programming; the clamping has no cost and prevents potential edge cases.

[Answer]: D

---

## Question 3: Rule ID extraction order
When a reply mentions the same rule ID multiple times (e.g., "FIN-001 covers meals. See FIN-001 for limits."), should `found_rule_ids()` return it:

**Options:**
A. Only once, at the position of its first mention
B. Multiple times, once for each mention
C. Only once, but at the position of its most prominent mention (e.g., start of sentence)
D. Other (please describe)

**Recommended:** A - Only once at first mention, since the citations list should not have duplicates and the order represents the reply's flow.

**Reason:** The handler uses this to build a citation list, and duplicate citations don't add value.

[Answer]: A

---

## Question 4: Whitespace in rule text
A rule's text runs from the end of its heading to the start of the next heading. Should we:

**Options:**
A. Include all whitespace exactly as it appears, including leading/trailing newlines
B. Strip leading and trailing whitespace from each rule's text
C. Normalize internal whitespace (collapse multiple newlines) but preserve structure
D. Other (please describe)

**Recommended:** D - From the end of its heading to the next rule heading, or to the end of the handbook.

**Reason:** Clean boundaries without changing the rule's internal formatting, which may be significant.

[Answer]: D

---

## Question 5: Empty or malformed rules
If a rule heading exists but has no text before the next heading (empty rule), should we:

**Options:**
A. Include it with empty text field
B. Skip it entirely
C. Raise an error during indexing
D. Other (please describe)

**Recommended:** A - Include it with empty text, so the count and IDs are accurate even if content is missing.

**Reason:** The handbook should control content; our job is to index what's there faithfully.

[Answer]: A

---

## Question 6: Last rule in handbook
The last rule in the handbook has no "next heading" after it. Should its text run:

**Options:**
A. To the end of the entire document
B. To the end of the document, but strip any trailing sections that aren't part of the rule (like footer or appendix)
C. Only until a certain marker or pattern
D. Other (please describe)

**Recommended:** A - To the end of the document, since the given handbook structure has rules followed by explanatory sections that are part of the last rule's context.

**Reason:** Looking at the handbook, the "How to claim" section appears to be general guidance that extends the final AUTO-001 rule.

[Answer]: A

---

## Assumptions

1. **Handbook format is stable:** The handbook always uses the pattern `### **RULE-ID Title**` for rule headings, as defined by `RULE_ID_PATTERN`.

2. **Chroma is correctly configured:** The collection uses cosine distance (`hnsw:space: cosine`) and returns valid distance values.

3. **Rule IDs are unique:** No two rules share the same rule ID in the handbook.

4. **Search quality:** TOP_K=5 passages is sufficient to capture relevant rules for typical finance policy questions.

5. **Embedding consistency:** The same embedding model (gemini-embedding-2) with appropriate task types (RETRIEVAL_DOCUMENT for indexing, RETRIEVAL_QUERY for searching) will produce meaningful similarity scores.

6. **Case sensitivity:** Rule IDs in replies are case-sensitive and match exactly (e.g., "FIN-001" not "fin-001").
