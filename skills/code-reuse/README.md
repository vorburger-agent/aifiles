# Code Reuse

## Rationale

AI coding agents frequently copy-paste localized helper code instead of reusing or extracting shared abstractions (as documented in GitClear's 2024–2025 code-quality studies showing rising cloned blocks and declining refactoring). Because agents optimize locally for the immediate task diff, they often miss existing test fixtures or write identical anonymous helpers in two files within the same change.

At the same time, blanket "always DRY everything" rules trigger the opposite failure mode: premature over-abstraction for single-use code, and bloated root `AGENTS.md` files degrade task performance and inflate cost (see Gloaguen et al., _"Evaluating AGENTS.md"_, https://arxiv.org/abs/2602.11988).

This skill calibrates the boundary cleanly:

- Keep single-use code local and simple (no speculative wrappers).
- Search shared/fixture locations (`**/testlib/**`, `shared/`, `utils/`, `lib/`) before writing new helpers or test doubles.
- Extract immediately once a non-trivial helper or test double is needed in 2 or more files (for example, extracting `MutableClock` into `dev.enola.common.concurrent.testlib` alongside `FakeWaitingTicker` instead of duplicating an anonymous `Clock` subclass across a unit test and an integration test).
- Perform a quick `git diff` self-review for duplication before finishing.
