# Plan — Fix Resume Parser Resume Section Handling

## Objective
Address the resume parser issue described in issue #1 by making the parser handle resumes without a work-experience section safely and robustly.

## Current Reproduction
I reproduced the problem locally by running:

```bash
.venv\Scripts\python.exe -m pytest tests/unit/test_resume_parser.py -q
```

The current run fails with 5 parser-related test failures, showing that the parser does not reliably detect common section headers for simple resumes and markdown resumes.

## Proposed Approach
1. Inspect the existing parser implementation in ingestion/parsers/resume_parser.py and the current regression tests in tests/unit/test_resume_parser.py.
2. Identify the root cause of the missing section detection and the missing safe handling for resumes with no experience content.
3. Update the parser to:
   - handle missing or empty experience sections gracefully,
   - preserve expected section detection for plain text and markdown resumes,
   - avoid crashing on minimal resumes from new graduates.
4. Add or refine tests to cover:
   - resumes with no experience section,
   - resumes with an empty experience list,
   - normal resumes with standard sections.
5. Re-run the targeted unit tests and relevant lint/format checks before preparing the PR.

## Files to Touch
- ingestion/parsers/resume_parser.py
- tests/unit/test_resume_parser.py

## Risks / Unknowns
- The repository’s current parser implementation is slightly different from the issue description, so I may need to adapt the fix to the code that is actually present.
- The Windows test environment uses a local virtual environment, so verification should run via the repo’s .venv interpreter.
