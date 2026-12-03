---
name: code-reuse
description: Prevents copy-pasted helpers, test doubles, and duplicated logic across files while avoiding premature abstraction. Use whenever writing or refactoring production code or tests across multiple files.
---

# Code Reuse

## Search Before Writing Helpers or Test Doubles

- Before writing any new utility, helper, mock, fake, stub, or test fixture (for example a mutable clock, ticker, HTTP stub, or builder), search the repository's shared packages and test fixture directories first (such as `**/testlib/**`, `shared/`, `utils/`, `lib/`).
- If an existing abstraction covers the need — or can be cleanly extended without breaking callers — reuse or extend it instead of writing a parallel implementation.

## Abstraction Threshold (Avoid Both Copy-Paste and Premature Abstraction)

- **Single call site**: Keep one-off logic simple and local (inline or a private helper). Do NOT invent speculative factories, interfaces, or generic wrappers for a single use.
- **Two or more files (Rule of Two across files)**: The moment you need the same non-trivial helper, fake, anonymous subclass, or setup block in **2 or more files or packages** — including within the same task or PR (e.g. a unit test and an integration test) — **stop and extract it immediately** into a named, reusable abstraction in the repository's shared or test-fixture package, with its own co-located unit test.
- **Domain-neutral primitives**: Prefer small, named types implementing standard interfaces (such as `MutableClock extends Clock` or `FakeWaitingTicker`) over copy-pasted anonymous subclasses or inline boilerplate.

## Pre-Finish Diff Self-Review

- Before finishing any multi-file change, inspect your `git diff` specifically for:
  1. Newly introduced duplicate helpers, test doubles, or setup blocks across the files you touched.
  2. Inline implementations that duplicate an existing utility or `testlib` fixture in the repository.
- Extract and deduplicate before reporting the task done.
