# Independent Code Verifier

**An independent, evidence-driven code verification and quality management system.**

Independent Code Verifier is a vendor-neutral tool designed to inspect, evaluate, and track code produced by external AI language models or human developers.

It separates code generation from code verification.

External models such as Gemini, DeepSeek, Claude, and ChatGPT may produce or modify code. This system independently evaluates the resulting files using established verification tools, tests, and project-specific requirements.

The user remains in control of all code changes and approval decisions.

## Core Principle

**AI models produce code. The verification system evaluates evidence. The human makes the decision.**

## Why This Project?

AI-generated code can contain:

- Syntax and type errors.
- Logical and behavioral defects.
- Security vulnerabilities.
- Dependency problems.
- Maintainability issues.
- Regressions introduced by seemingly small changes.
- Inconsistencies with existing project architecture.

Repeatedly asking the same model to review and repair its own output is not an independent verification process.

This project aims to provide a separate verification layer that produces reproducible evidence and focused correction reports.

## Main Capabilities

Planned capabilities include:

- Static code analysis.
- Type checking.
- Unit and integration test execution.
- Security and dependency analysis.
- Project snapshots and baseline management.
- Change and regression detection.
- Requirements and acceptance criteria tracking.
- Protected tests and specifications.
- File and dependency mapping.
- Human-controlled quality gates.
- Actionable reports for external AI models.

Not all capabilities are available in the initial release.

## How It Works

flowchart TD
    A["External AI Model or Developer"] --> B["Code Files"]
    B --> C["Independent Verification System"]
    C --> D["Static Analysis and Type Checking"]
    C --> E["Tests and Security Checks"]
    C --> F["Baseline and Regression Analysis"]
    D --> G["Evidence and Findings"]
    E --> G
    F --> G
    G --> H["Verification Report"]
    H --> I["Human Review"]
    I --> J["External AI Model: Targeted Correction"]
    J --> B
    I --> K["Approve or Reject"]
    K --> L["New Approved Baseline"]
```

The system does not require an LLM API and does not automatically generate or repair application code.

## Architecture

The initial implementation follows a Python Modular Monolith architecture.

Main logical modules:

| Module | Responsibility |
|---|---|
| Core | Shared models and system rules |
| Project | Project registration and discovery |
| Snapshots | Version snapshots and comparisons |
| Context | Dependency mapping and task context |
| Verification | Verification orchestration and tool adapters |
| Evidence | Findings and verification history |
| Policies | Quality gates and approval rules |
| Reporting | Reports and external LLM repair packages |
| Storage | SQLite persistence |

The architecture is designed to support additional programming languages through future tool adapters.

## Proposed Repository Structure

```text
independent-code-verifier/
├── README.md
├── PROJECT_PLAN.md
├── pyproject.toml
├── docs/
│   ├── architecture/
│   ├── data-model/
│   ├── workflows/
│   └── templates/
├── src/
│   └── independent_verifier/
│       ├── core/
│       ├── project/
│       ├── snapshots/
│       ├── context/
│       ├── verification/
│       ├── evidence/
│       ├── policies/
│       ├── reporting/
│       └── storage/
├── tests/
├── examples/
└── notebooks/
    └── colab/
```

See the project documentation for the detailed directory responsibilities.

## Data Model

The initial metadata layer uses SQLite.

Core entities:

| Entity | Purpose |
|---|---|
| Projects | Registered target projects |
| Snapshots | Recorded project states |
| Snapshot Files | File metadata and content hashes |
| Tasks | User-defined development tasks |
| Acceptance Criteria | Approved expected behavior |
| Change Sets | Proposed file modifications |
| Change Set Files | Individual file changes |
| Verification Runs | Independent verification sessions |
| Tool Executions | Individual verification tool records |
| Findings | Detected issues and recommendations |
| Artifact Policies | Protected files and specifications |
| Context Packages | Context prepared for external LLMs |
| Approvals | Explicit human decisions |

The database stores structured metadata and relationships. Project source files and verification evidence remain outside the database.

Detailed schema: `docs/data-model/schema.md`

## Initial Technology Direction

The MVP is Python-first.

Candidate verification tools:

- Ruff — linting and code quality checks.
- Pyright — static type checking.
- Pytest — test execution.
- Coverage.py — test coverage measurement.
- Bandit — security-oriented static analysis.
- pip-audit — dependency vulnerability checks.

Tool selection and compatibility will be validated before implementation.

## Development Environment

The initial development environment targets Google Colab and CPU-based execution.

Design priorities:

- Minimal infrastructure.
- No mandatory GPU.
- No continuously running server.
- Persistent project state.
- Open-source verification tools.
- Separation between the verifier and target projects.

Colab is a development environment, not an assumed secure sandbox for arbitrary code execution.

## Project Status

**Current phase:** P0 — Architecture and Requirements.

**Implementation status:** Not Started.

The current focus is validating the architecture, repository structure, data model, and MVP boundaries before implementation.

See `PROJECT_PLAN.md` for the development roadmap and current decisions.

## Design Principles

1. Independent verification.
2. Evidence over unsupported claims.
3. Human-controlled approval.
4. Reproducible verification records.
5. Explicit project requirements.
6. Protected acceptance tests and specifications.
7. Minimal complexity.
8. No automatic code rewriting.
9. Clear distinction between failed checks and untested properties.
10. Incremental development with explicit quality gates.

## Limitations

Passing available checks does not prove that software is completely correct or secure.

The system can only evaluate properties for which suitable evidence, tests, analysis tools, or explicit requirements exist.

Findings may include false positives and require human interpretation.

## Documentation

- `PROJECT_PLAN.md` — Project vision, scope, roadmap, and current status.
- `docs/architecture/` — Architecture and architectural decisions.
- `docs/data-model/schema.md` — Detailed SQLite data model.
- `docs/workflows/` — Verification and external LLM workflows.
- `docs/templates/` — Reusable task templates.

## License

To be determined.

