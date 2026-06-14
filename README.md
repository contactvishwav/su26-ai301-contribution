# su26-ai301-contribution

# Contribution #1: [Feature][Retrieval] GLM-OCR

**Contribution Number:** 1  
**Student:** Thalapathy  
**Issue:** https://github.com/RailtownAI/railtracks/issues/1175  
**Status:** Phase I — Complete 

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

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
