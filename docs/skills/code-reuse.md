# Code Reuse

> Prevents copy-pasted helpers, test doubles, and duplicated logic across files while avoiding premature abstraction. Use whenever writing or refactoring production code or tests across multiple files.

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

---

## Rationale

AI coding agents frequently copy-paste localized helper code instead of reusing or extracting shared abstractions (as documented in GitClear's 2024–2025 code-quality studies showing rising cloned blocks and declining refactoring). Because agents optimize locally for the immediate task diff, they often miss existing test fixtures or write identical anonymous helpers in two files within the same change.

At the same time, blanket "always DRY everything" rules trigger the opposite failure mode: premature over-abstraction for single-use code, and bloated root `AGENTS.md` files degrade task performance and inflate cost (see Gloaguen et al., _"Evaluating AGENTS.md"_, https://arxiv.org/abs/2602.11988).

This skill calibrates the boundary cleanly:

- Keep single-use code local and simple (no speculative wrappers).
- Search shared/fixture locations (`**/testlib/**`, `shared/`, `utils/`, `lib/`) before writing new helpers or test doubles.
- Extract immediately once a non-trivial helper or test double is needed in 2 or more files (for example, extracting `MutableClock` into `dev.enola.common.concurrent.testlib` alongside `FakeWaitingTicker` instead of duplicating an anonymous `Clock` subclass across a unit test and an integration test).
- Perform a quick `git diff` self-review for duplication before finishing.
