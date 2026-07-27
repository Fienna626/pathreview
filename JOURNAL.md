# PathReview — Module 3 Journal

> Fienna Angeline ([@Fienna626](https://github.com/Fienna626))

---

## Week 7 — Environment Setup & Issue Claim

**Date:** 2026-07-12

**Issue claimed:** [#1 — Resume parser raises `IndexError` on resumes with no work experience section](https://github.com/jamjamgobambam/pathreview/issues/1)
- Labels: `tier-1`, `good first issue`, `ingestion`, `bug`
- Relevant files: `ingestion/parsers/resume_parser.py`, `tests/unit/test_resume_parser.py`
- Estimated effort: 2–4 hours

### What the issue is
`resume_parser.py` assumes at least one work-experience entry exists and accesses
`sections['experience'][0]` without a bounds check. Resumes from new graduates with no
work history cause an `IndexError` crash.

### Environment setup (Windows 11 Home)
- Installed prerequisites: Python 3.11+ (venv), Node.js LTS + npm, Docker Desktop + WSL 2.
- Created `.env` from `.env.example` (Postgres on port **5433**, `LLM_PROVIDER=mock` so no API key needed).
- Installed backend dependencies: `pip install -e ".[dev]"` and pre-commit hooks.
- Installed frontend dependencies: `npm install`.
- Started backing services: `docker compose up -d` (Postgres + Redis healthy).
- Ran database migrations (`alembic upgrade head`) and seeded sample data (3 users, 3 profiles, 6 reviews).
- Verified the running app — backend at http://localhost:8000 (`/docs`), frontend at
  http://localhost:5173 — and logged in successfully as `user1@example.com`.

### Plan / approach
1. Reproduce the crash with a fixture resume that has **no** work-experience section
   (new-grad case) and add a failing unit test in `tests/unit/test_resume_parser.py`.
2. Trace the exact code path that indexes the experience section and add a bounds /
   empty-list check before accessing element `[0]`; return a safe default when absent.
3. Add unit tests covering: no experience section, empty experience list, and the normal case.
4. Run `make check` (ruff + black + mypy) and `make test-unit` before opening a PR,
   following the Conventional Commits format in `docs/CONTRIBUTING.md`.

### Blockers / notes
- `make` is not installed by default on Windows — ran the Makefile steps directly.
- `scripts/seed_db.py` prints a Unicode `✓`/`✗` that crashes on the Windows cp1252 console
  (cosmetic only — the data commits before the print); worked around with `PYTHONUTF8=1`.
- The pinned Chroma vector-db image (`chromadb/chroma:0.4.22`) fails to start
  (`np.float_` removed in NumPy 2.0). This only affects RAG features, not this issue.

### Hours logged this week
- Environment setup & issue claim: _<3 hours>_

---

## Week 8 — Reproduction & Solution Plan

**Date:** 2026-07-19

**Issue being worked:** [#1 — Resume parser raises `IndexError` on resumes with no work experience section](https://github.com/jamjamgobambam/pathreview/issues/1)

### Reproduction summary
I reproduced the parser problem locally by running the targeted unit suite:

```bash
.venv\Scripts\python.exe -m pytest tests/unit/test_resume_parser.py -q
```

Observed result:
- 5 failures in `tests/unit/test_resume_parser.py`
- The parser does not reliably detect sections such as `Experience`, `Education`, and `Skills` for simple plain-text and Markdown resumes
- The current implementation is therefore not yet robust for minimal resumes, including the new-graduate case described in the issue

### Evidence recorded
- Reproduction command: `.venv\Scripts\python.exe -m pytest tests/unit/test_resume_parser.py -q`
- Failure mode: section detection returns empty results for common resume examples, and markdown syntax is not stripped as expected by the existing tests

### Solution plan
1. Inspect `ingestion/parsers/resume_parser.py` and the current regression tests in `tests/unit/test_resume_parser.py`.
2. Fix the parser so it handles missing or empty experience sections gracefully and detects standard resume sections reliably for plain-text and Markdown resumes.
3. Add or refine regression tests covering missing experience sections and standard resume content.
4. Re-run the targeted unit tests and relevant quality checks before preparing the PR.

### Notes
- The work is being recorded on branch `fix/1-resume-parser-index-error`.
- A companion planning file has been added at `PLAN.md` with the implementation steps and file list.

### Hours logged this week
- Reproduction & solution planning: _<2 hours>_

## Week 9 — Solution building & PR submission

### Check-in 1 (mid-week)

**Current progress:**
Implemented the resume parser fix by hardening section detection and markdown stripping in `ingestion/parsers/resume_parser.py`. The parser now detects common resume sections for plain-text and markdown resumes, and it handles resumes with missing or empty experience sections without crashing.

**Next steps:**
Finish the regression tests and verify the targeted unit suite and quality checks before preparing the PR.

**Blockers:**
The local Windows shell does not expose `make`, so I verified the equivalent checks with the project virtual environment directly.

---

### Check-in 2 (end of week)

**PR link:** [link to your submitted pull request]

**Branch:** `fix/1-resume-parser-index-error`

**What you built:**
I updated the resume parser to detect standard resume sections more reliably and to handle resumes without a work-experience section or with an empty experience heading safely. The parser now also strips markdown headings more robustly, which improves parsing for simple and markdown-based resumes.

**Tests added or updated:**
Updated `tests/unit/test_resume_parser.py` to cover resumes with no experience section, resumes with an empty experience heading, and the existing markdown/section detection behavior.

**Self-review confirmation:** [x] make check passes  [x] make test-unit passes

**Draft PR feedback received from:** none