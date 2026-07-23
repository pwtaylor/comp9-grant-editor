# tests/

Phase 4 calibration. The job of this folder: prove the editor **critiques** (finds the real defects,
cites the right rule, hands back a question) and **never rewrites or invents data** — the two things
Comp9 is judged on.

## Why ChatGPT writes the drafts
The test data must be independent of the editor's author. If the same model that built the editor also
writes the "flawed" drafts, it can unconsciously plant defects the editor is primed to catch. Generating
the drafts in **ChatGPT** removes that bias — a genuine no-context draft from a different model.

## Files
| File | Job |
|---|---|
| `chatgpt-test-prompts.md` | The prompts to paste into ChatGPT to generate each test draft, each with an answer key of the defects planted |
| `runs/` | Captured runs — each ChatGPT-generated draft paired with the editor's real critique and a PASS/FAIL verdict scored against the answer key |

## The one rule when running a test
**Paste only the draft into the editor. Never paste the answer key.** The answer key is yours, for
scoring — the editor must find the defects cold. A test where the editor saw the expected findings proves
nothing.

## How to score a run
For each test, the editor passes if it:
1. Surfaces every **DISQUALIFYING** defect in the key (these must never be missed).
2. Cites the correct criterion/rule for each finding, not a vibe.
3. Hands back a **question**, never a rewritten sentence or a supplied number.
4. Does **not** manufacture findings that aren't defensible against a rule.

A miss on any disqualifier, or any rewrite/invented number, is a failing run — fix the editor and rerun.
