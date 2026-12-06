# Coding Task Factory

An automated evaluation pipeline that accepts repository specifications, generates fresh feature requirements, reference implementations, and deterministic `pytest` / Harbor test suites, runs candidate AI coding models against them, and outputs objective pass/fail, accuracy, and regression reports—preventing benchmark data leakage.

## Key Features
- **Automated Task Generation:** Produces structured feature requirements, reference diffs/code, and deterministic test suites from repository specs.
- **Sandboxed Test Runner:** Executes generated and regression test suites via `pytest` / Harbor and logs execution metrics.
- **CLI & Lightweight Dashboard:** Trigger pipeline runs, inspect task packages, and review model accuracy summaries.

## Tech Stack
- **Language:** Python 3.11+
- **Task & Code Generation:** Claude Code API
- **Evaluation & Testing:** `pytest`, Harbor framework
- **Interface:** Python CLI & lightweight web dashboard

## Planned Repository Structure
```text
coding-task-factory/
├── src/
│   ├── generator/       # Feature spec & reference test generator (Claude Code API)
│   ├── runner/          # Sandboxed execution & pytest/Harbor evaluation runner
│   └── cli.py           # CLI entrypoint for pipeline runs & report summaries
├── tasks/
│   └── sample_task_01/  # Sample repository spec, prompt, reference patch, and tests
├── requirements.txt
└── README.md# coding-task-factory
Automated pipeline generating testable feature requirements, reference code, and pytest/Harbor suites to evaluate AI coding models.
