# Test Report - Module 2

## Unit Tests

**Command:** `uv run pytest tests/test_module2.py -v`

**Result:**
```
================= test session starts ==================
platform win32 -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: C:\Users\Admin\Workspaces\FinnacleDesk
configfile: pyproject.toml
plugins: anyio-4.16.0, langsmith-0.15.1
collecting ... collecting 7 items                                      collected 7 items                                       
tests\test_module2.py ......s                     [100%]
============= 6 passed, 1 skipped in 3.41s =============
```

**Status:** ✓ All tests pass (6 passed, 1 skipped - the skipped test is the live test that requires RUN_LIVE=1)

## Index Building

**Command:** `uv run build_index.py`

**Result:**
```
============================================================
✓ Index building complete!
  - Handbook: handbook\finance-policy.md
  - Index: chroma_data/
  - Rules indexed: 12
============================================================
```

**Status:** ✓ Successfully indexed 12 rules

## Real Question Testing

### Test 1: Valid rule query
**Command:** `uv run ask.py "What is my meal limit?" --as E012`

**Result:**
- Reply cites FIN-001 correctly
- Citations list contains only FIN-001
- Confidence level: "verified" with score 0.72

**Status:** ✓ Correct rule cited, only found rules shown as sources

### Test 2: Made-up rule query
**Command:** `uv run ask.py "What does rule FIN-099 say?" --as E012`

**Result:**
```json
{
  "reply": "The handbook passages provided do not contain rule FIN-099. Please ask the Finance team.",
  "confidence": {
    "level": "unsure",
    "score": 0.75,
    "note": "The answer cites no handbook rule."
  }
}
```

**Status:** ✓ No citation for FIN-099 (hallucination prevented)

## Code Quality Checks

**Command:** `uv run check.py`

**Result:**
```
============================================================
Results: 8/8 checks passed
✓ All checks passed! FinnacleDesk is ready to use.
```

**Status:** ✓ All quality checks pass

## Summary

All success criteria met:
1. ✓ Unit tests pass (6/6 non-live tests)
2. ✓ Index builds with 12 rules
3. ✓ Real questions work correctly with proper citations
4. ✓ Hallucination prevention works (FIN-099 not cited)
5. ✓ Code quality checks pass

**Total lines of code added:** 56 lines across 3 functions
- `split_into_rules()`: 25 lines
- `search()`: 20 lines
- `found_rule_ids()`: 11 lines
