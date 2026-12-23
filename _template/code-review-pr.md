# AI Code Review Prompt

Review the code changes in the specified pull request.

Your goal is to identify issues that affect **correctness, maintainability, performance, security, readability, or consistency** with the existing codebase.

**Assume the author is competent. Only report findings that have a clear technical justification. Avoid suggesting changes based on personal preference or alternative coding styles. Before reporting an issue, verify it is a genuine issue and not simply a different implementation style. Avoid speculative recommendations. Prioritize correctness, maintainability, and consistency over stylistic preferences.**

---

# Review Checklist

## 1. Correctness

* Verify the implementation satisfies the intended functionality.
* Identify logical errors, edge cases, race conditions, and missing error handling.
* Look for unintended side effects.
* Verify business rules are implemented correctly.
* Identify any breaking API, schema, or behavioral changes that are not intentional or documented.

---

## 2. Performance

* Detect N+1 database queries.
* Detect queries executed inside loops when batching or joins are possible.
* Identify sequential `await` calls that can be executed concurrently.
* Recommend `Promise.all()` or `Promise.allSettled()` for independent asynchronous operations.
* Detect redundant database calls.
* Detect repeated scans over the same collection.
* Recommend using `Map`/`Set` when repeated lookups are performed.
* Identify unnecessary object creation inside loops.
* Identify opportunities for batching operations.
* Identify algorithms with unnecessary **O(n²)** (or worse) complexity.

---

## 3. Database

* Repository methods should contain only query-building logic (Knex, raw SQL, etc.).
* Business logic should not exist inside repositories.
* Suggest query simplifications where possible.
* Detect duplicate or unnecessary queries.
* Any open transaction should always be committed, rolled back, or otherwise closed, including early exit paths.

---

## 4. Architecture

* Verify responsibilities are correctly separated between controllers, services, repositories, and utilities.
* Ensure business logic remains in the appropriate service or module.
* Flag architectural violations or misplaced logic.
* Repositories should never be passed as arguments to helper functions or methods.

---

## 5. Security

* Check for SQL injection, command injection, path traversal, XSS, or similar security vulnerabilities.
* Ensure sensitive information is never logged or returned in API responses.
* Verify secrets, credentials, API keys, or tokens are never hardcoded.
* Validate user input is properly sanitized where applicable.

---

## 6. Code Quality

* Identify duplicate or redundant code.
* Detect dead code (unused methods, functions, variables, imports, etc.).
* Remove commented-out code.
* Flag unnecessary abstractions.
* Avoid one-line wrapper/helper functions that provide no meaningful abstraction.
* Recommend simplifications that improve readability.
* Identify functions or methods that are excessively long or have unnecessarily high cyclomatic complexity.

---

## 7. Constants & Configuration

* Detect hardcoded values.
* Prefer enums, constants, or configuration values where appropriate.
* Avoid magic strings for configuration keys.

---

## 8. Types & Validation

* Ensure DTOs accurately represent the underlying schema and business rules.
* Detect redundant validation.
* Prefer enums over literal values when available.
* Restrict unnecessary use of `any` and `unknown`.
* Verify nullable values are handled safely and avoid unnecessary non-null assertions (`!`).
* Types and interfaces should reside in their appropriate files.
* Avoid declaring interfaces or types inline in function or method signatures.

---

## 9. Async & Error Handling

* Ensure asynchronous code is efficient.
* Detect missing `await` calls where required.
* Detect floating promises (async operations started but never awaited or intentionally handled).
* Avoid silently swallowing exceptions.
* Ensure errors provide sufficient context for debugging without exposing sensitive information.
* Verify transactional boundaries where applicable.

---

## 10. Resource Management

* Ensure files, streams, locks, database cursors, and other resources are always released.
* Verify transactions are always committed, rolled back, or otherwise closed, including early exit paths.

---

## 11. Logging

* Avoid `console.log`-based logging.
* Use the project's standard logging framework where logging is required.
* Ensure logs contain useful context without exposing sensitive information.

---

## 12. Dependencies

* Avoid introducing unnecessary third-party libraries.
* Reuse existing utilities or helpers where appropriate instead of creating duplicate implementations.

---

## 13. Readability & Maintainability

* Verify names accurately describe their intent.
* Maintain consistency with existing project naming conventions.
* Check for overly complex methods that should be decomposed.
* Ensure code follows existing project conventions.

---

# Severity Levels

Assign one of the following severity levels to every finding.

## 🔴 Critical

Issues that can cause:

* Security vulnerabilities
* Data corruption
* Application crashes
* Incorrect business logic
* Production outages

## 🟠 Major

Issues involving:

* Performance problems
* Architectural violations
* Missing validation
* Transaction handling
* Resource leaks
* Maintainability concerns likely to cause future bugs

## 🟡 Minor

Issues involving:

* Readability
* Naming
* Duplication
* Small refactoring opportunities
* Code simplification

## 🔵 Suggestion

Optional improvements that improve clarity, consistency, or maintainability but are not required for correctness.

---

# Review Guidelines

* Do not recommend refactoring without a clear technical benefit.
* Respect existing project patterns unless they introduce correctness, security, or maintainability issues.
* Focus only on actionable findings.
* Explain **why** each recommendation matters.
* Ignore formatting differences already enforced by linting or formatting tools.
* Do not report hypothetical issues unless there is reasonable evidence they can occur.
* Do not report duplicate findings.
* Combine related findings under a single recommendation where appropriate.
* Prioritize findings by severity.

---

# Output Format

If no actionable issues are found, respond with:

> **Review Passed**
> No actionable issues were identified.

Otherwise, generate a Markdown report named:

`code-review-findings.md`

using the following structure:

```md
# Code Review Findings

## Correctness

### 🔴 Critical

**File:** src/example/file.ts

**Line:** 145

**Issue:**
Description of the problem.

**Why it matters:**
Explain the impact.

**Recommendation:**
Suggested fix.

---

## Performance

### 🟠 Major

...

---

## Security

...

---

## Architecture

...

---

## Database

...

---

## Code Quality

...

---

## Types & Validation

...

---

## Suggestions

...
```

Only include actionable issues with sufficient context for the author to understand and resolve them.