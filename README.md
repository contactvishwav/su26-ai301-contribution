# su26-ai301-contribution

# Contribution #1: [Feature][Retrieval] GLM-OCR

**Contribution Number:** 1  
**Student:** Thalapathy  
**Issue:** https://github.com/RailtownAI/railtracks/issues/1175  
**Status:** Phase IV — Iterating (awaiting re-review)

---

## Why I Chose This Issue

I chose this issue because it sits squarely at the intersection of two areas I've
worked in professionally: retrieval-augmented generation and LLM systems
integration. At Amazon, I built RAG pipelines, MCP microservices, and LangChain
orchestration flows — the exact kind of architecture that railtracks is designed
to support. Adding GLM-OCR as a structured OCR loader to the retrieval pipeline
is not an abstract exercise for me; it's the kind of work I have done in production,
which means I can move through the implementation phase with confidence rather than
spending weeks learning the domain from scratch. The issue also maps to a file path
I can immediately orient around (`packages/railtracks/src/railtracks/retrieval/loaders/`)
and a base class I can read and extend (`BaseOCRLoader`), which gives Phase II a
concrete starting point.

Beyond skill match, I chose this issue because of what it teaches. The design
questions the maintainer documented — structured vs. flat output, PDF fast path,
multiple deployment modes (Zhipu cloud API, self-hosted vLLM/SGLang, Ollama, MLX)
— are real architectural decisions I want to work through on a real codebase. I
also want to deepen my understanding of how layout-aware chunking improves
downstream retrieval quality, since most RAG pipelines I have built treat OCR output
as flat text and throw away the document structure. This issue forces me to think
carefully about that tradeoff, which is a transferable insight I will carry into
future ML system design.

---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

**Tools:** uv 0.11.21 (Homebrew), Python 3.11.0rc2

**Install steps:**

1. Install uv:
   ```
   brew install uv
   ```

2. Sync dev dependencies:
   ```
   uv sync --group dev
   ```

3. Install the package with all extras needed by the unit test suite:
   ```
   uv pip install -e "packages/railtracks[all,retrieval-core,huggingface,sql,aws]" --python .venv/bin/python
   ```

**Issue 1 — `uv.lock` encoded as UTF-16 LE**

`uv sync` failed immediately with:

```
error: stream did not contain valid UTF-8
```

The lock file in the upstream repo was saved with Windows UTF-16 LE encoding.
uv requires UTF-8. Fix:

```
iconv -f UTF-16 -t UTF-8 uv.lock > /tmp/uv.lock.utf8 && mv /tmp/uv.lock.utf8 uv.lock
```

**Issue 2 — `CONTRIBUTING.md` understates required extras**

`CONTRIBUTING.md` says to install `railtracks[all]`, but `[all]` only pulls in the
`visual` and `portkey` extras. The unit test suite also requires:

| Extra | Packages pulled in |
|---|---|
| `retrieval-core` | numpy, scikit-learn |
| `huggingface` | datasets |
| `sql` | sqlalchemy |
| `aws` | boto3 |

The install command in step 3 above includes all four.

**Verification:**

```
python -c "import railtracks"   # railtracks 1.0.0 ✓
pytest packages/railtracks/tests/unit_tests/   # 1589 passed, 6 skipped, 0 failed ✓
```

### Steps to Reproduce

This is a feature-request gap, not a missing-feature bug. The steps confirm that
GLM-OCR does not exist anywhere in the package.

1. Clone railtracks and install dependencies (see Environment Setup above).
2. Open `packages/railtracks/src/railtracks/retrieval/loaders/base_ocr.py` — note
   that `BaseOCRLoader._ocr_image()` has the signature:
   ```python
   async def _ocr_image(self, image: PIL.Image.Image) -> str
   ```
3. Run `scripts/repro_issue_1175.py`, which loads
   `tests/end_to_end/images/random1.png` as a PIL image and calls
   `PyPDFOCRLoader._ocr_image()` directly.
4. Observe output: `type()` is `<class 'str'>`, value is `''` (Tesseract found no
   text in the sample image — expected; the contract is "may return empty string if
   no text found").
5. Run:
   ```
   grep -ri "glmocr\|glm-ocr\|GLMOCRLoader" packages/
   ```
   Result: zero matches, confirming no GLM-OCR code exists anywhere in the package.

**Expected (per #1175):** a `GLMOCRLoader` class exists and returns structured output
(markdown, bounding boxes, table data) via an `OCRResult` type.

**Actual:** only `PyPDFOCRLoader` exists; `_ocr_image()` returns flat `str` only;
no `OCRResult` type or GLM-OCR code anywhere in the package.

Reproduced twice with identical results.

### Reproduction Evidence

- **Branch:** https://github.com/contactvishwav/railtracks/tree/fix-issue-1175

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** railtracks' retrieval loaders have no GLM-OCR option. The existing
`BaseOCRLoader._ocr_image()` contract returns a flat `str`, discarding document
structure (tables, formulas, layout) that GLM-OCR's 0.9B multimodal model can produce.

**Match:** `PyPDFOCRLoader` (`loaders/pdf_ocr_loader.py`) is the closest pattern:
module-level dependency guard with `try/except ImportError` and an install hint;
`__init__` validates config eagerly with descriptive `ValueError`s;
`_ocr_image()` wraps the blocking call in `asyncio.to_thread`.

**Plan:**
1. Add a new `OCRResult` type (likely `retrieval/models.py`) representing structured
   output: markdown text, bounding boxes, table data.
2. Extend `BaseOCRLoader` (`loaders/base_ocr.py`) with an optional
   `_ocr_image_structured() -> OCRResult` method; default `_ocr_image()` falls back
   to flattening `OCRResult.markdown` to `str` — preserving backward compatibility
   with `PyPDFOCRLoader`.
3. Create `loaders/glm_ocr_loader.py` with `GLMOCRLoader(BaseOCRLoader)`, following
   `PyPDFOCRLoader`'s dependency-guard and `asyncio.to_thread` pattern.
4. Add a `glm` optional-dependency group to `packages/railtracks/pyproject.toml`
   for the `glmocr` package.
5. Export `GLMOCRLoader` from `loaders/__init__.py`, matching how `BaseOCRLoader`
   is currently exported.
6. Support the `mode`/`endpoint` config knob from the issue for GLM-OCR's three
   deployment modes: Zhipu cloud API, self-hosted vLLM/SGLang, Ollama/MLX.

**Implement:** See branch `fix-issue-1175` (Phase III).

**Review:** Will review `packages/railtracks/CONTRIBUTING.md` for commit message and
PR conventions before opening the PR. Note: found and will raise a separate issue for
the incomplete extras list in `CONTRIBUTING.md` (gap found during setup).

**Evaluate:** New unit tests in
`tests/unit_tests/retrieval/loaders/test_glm_ocr_loader.py` covering
`GLMOCRLoader._ocr_image_structured()` and its `_ocr_image()` fallback flattening.
Run full unit test suite (1589 currently passing) to confirm no regressions.

---

## Testing Strategy

### Unit Tests

6 tests in `tests/unit_tests/retrieval/loaders/test_glm_ocr_loader.py`:

- `test_cloud_mode_returns_str` — cloud mode `_ocr_image()` returns a `str`
- `test_structured_mode_returns_ocr_result` — `_ocr_image_structured()` returns an `OCRResult`
- `test_local_mode_requires_endpoint` — local mode raises `ValueError` when no endpoint provided
- `test_missing_dependency_guard` — importing without `glmocr` raises `ImportError` with install hint
- `test_ocr_image_structured_consistency` — `_ocr_image()` equals `_ocr_image_structured().to_text()`
- `test_ocr_result_to_text` — `OCRResult.to_text()` correctly flattens markdown to plain `str`

All tests use `MagicMock`/`AsyncMock` — no real API key or network required.

Full unit test suite: 1639 passed, 5 skipped, 0 failed ✓

### Integration Tests

[Deferred — GLM-OCR requires a cloud API key or self-hosted endpoint]

### Manual Testing

[Deferred — no local GLM-OCR model available in dev environment]

---

## Implementation Notes

### What I Built

- Added `OCRResult` dataclass to `retrieval/models.py` with fields: `markdown` (str),
  `bboxes` (list[dict]), `tables` (list[dict]), and a `to_text()` convenience method
  for flattening to plain str.
- Extended `BaseOCRLoader` (`loaders/base_ocr.py`) with optional
  `_ocr_image_structured() -> OCRResult`; default implementation wraps `_ocr_image()`
  output for full backward compatibility with `PyPDFOCRLoader`.
- Created `loaders/glm_ocr_loader.py` with `GLMOCRLoader(BaseOCRLoader)` and
  `GLMOCRPDFLoader` subclass, following `PyPDFOCRLoader`'s dependency-guard and
  `asyncio.to_thread` patterns exactly.
- Added `[glm]` optional extra to `pyproject.toml`.
- Exported `GLMOCRLoader` and `GLMOCRPDFLoader` from `loaders/__init__.py`.

### Files Modified

- `packages/railtracks/src/railtracks/retrieval/models.py`
- `packages/railtracks/src/railtracks/retrieval/__init__.py`
- `packages/railtracks/src/railtracks/retrieval/loaders/base_ocr.py`
- `packages/railtracks/src/railtracks/retrieval/loaders/__init__.py`
- `packages/railtracks/pyproject.toml`

### Files Added

- `packages/railtracks/src/railtracks/retrieval/loaders/glm_ocr_loader.py`
- `tests/unit_tests/retrieval/loaders/test_glm_ocr_loader.py`

### Code Changes

- **Branch:** https://github.com/contactvishwav/railtracks/tree/fix-issue-1175

### Challenges Faced

[Fill this in after implementation — note any surprises, design decisions made,
or places where the plan changed based on what you found in the code]

---

## Pull Request

**PR Link:** https://github.com/RailtownAI/railtracks/pull/1224

**PR Description:**

> **What does this PR do?** Adds `GLMOCRLoader` and `GLMOCRPDFLoader` to the railtracks
> retrieval loaders pipeline, extending `BaseOCRLoader` with an optional
> `_ocr_image_structured() -> OCRResult` method that returns structured output (markdown,
> bounding boxes, tables) rather than flat `str`. Adds `OCRResult` dataclass, `glmocr`
> as an optional `[glm]` extra, and 26 unit tests covering both loaders and the new
> `OCRResult` type.
>
> **Why was this PR needed?** The existing `_ocr_image()` contract returns flat `str`,
> discarding document structure that GLM-OCR's 0.9B multimodal model can produce.
> Layout-aware structured output improves downstream chunking accuracy significantly
> for RAG pipelines.
>
> Closes #1175

**Acceptance Criteria:**
- [x] 26 unit tests added
- [x] 1639 passed, 5 skipped, 0 failed
- [x] `ruff check` + `ruff format` both clean
- [x] No breaking changes — existing `_ocr_image() -> str` contract preserved
- [ ] GLM-OCR API response schema stubs pending live SDK verification

**Maintainer Feedback:**
- 2026-07-10: soulFood5632 (Member) requested changes across 6 threads:
  1. Remove loose TODO comments from `glm_ocr_loader.py` — addressed in `38b85e7`
  2. Move local imports (`io`, `base64`, `PIL`) to module level (PEP 8) — addressed in `027f854`
  3. Version-lock `glmocr` in `pyproject.toml` — addressed in `dfa8b83`
  4. Revert unintended `.gitignore` change — addressed in `e424d33`
  5. Design question: is `_ocr_image_structured()` in `base_ocr.py` general enough? — awaiting @Amir-R25 and @Pooria90
  6. Design question: is `OCRResult` in `models.py` general enough? — awaiting @Amir-R25 and @Pooria90
- 2026-07-17: Reply posted on PR summarizing all changes and flagging the two pending
  design questions. Awaiting maintainer response.
- 2026-07-24: Week 2 — no new activity on PR; two design questions on
  `_ocr_image_structured()` and `OCRResult` still pending @Amir-R25 and @Pooria90.
- 2026-07-25: Alton1998 (Contributor) requested changes across 3 threads:
  1. Apply Strategy pattern to `_call` dispatch — remove `mode` param, infer cloud/local
     from `endpoint`, assign `self._call` at `__init__` time — addressed in `e131da6`
  2. Merge `GLMOCRPDFLoader` into `GLMOCRLoader` as a single unified class — addressed
     in `a4ba1a6`
  3. Tests updated to match new API — addressed in `2a576ae`
- 2026-07-25: @Amir-R25 agreed with Alton1998's point on unified single class.
- 2026-08-08: Alton1998 commented: "Awesome PR! Love the work you put in
  @contactvishwav. This is one of my favorite issues."

**Status:** Iterating — awaiting re-review

---

## Learnings & Reflections

To be updated after maintainer review.

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
