# 06 — Source Code Review Basics

## Objective

Perform a basic source code review on a small intentionally vulnerable application or script, identify insecure patterns and propose secure fixes.

## Authorized Code Sources

Use only:

- personal code
- intentionally vulnerable demo code
- open-source code where review is allowed
- training lab code

## Tools

- Manual review
- Semgrep
- Bandit for Python
- grep/ripgrep
- Optional: npm audit or pip-audit depending on the project

## Codebase Overview

[SCREENSHOT_REQUIRED: Project folder structure in VS Code or terminal.]

[TEXT_REQUIRED: Explain what the code does and what security areas are relevant.]

## Manual Review

[SCREENSHOT_REQUIRED: Code snippet showing a vulnerable or insecure pattern in a lab context.]

[TEXT_REQUIRED: Explain the insecure pattern: input handling, command execution, hardcoded secret placeholder, weak validation, unsafe deserialization, SQL query construction, etc.]

## Static Analysis

[SCREENSHOT_REQUIRED: Semgrep or Bandit output. Example command: `bandit -r .` or `semgrep scan --config auto`.]

[OUTPUT_REQUIRED: Paste sanitized findings.]

## Finding Example

| ID | Severity | File | Issue | Recommendation |
|---|---|---|---|---|
| SCR-001 | [TBD] | [TBD] | [TBD] | [TBD] |

## Secure Fix

[SCREENSHOT_REQUIRED: Before/after code snippet or patch showing remediation.]

[TEXT_REQUIRED: Explain why the fix reduces risk.]

## Lessons Learned

[TEXT_REQUIRED: Explain what this project demonstrates for EY-style audit work: code review basics, evidence, risk, remediation and communication.]
