---
name: github-agent
description: Check @vorburger-agent upstream AI/automation policies (vorburger-agent/vorburger-agent/policies.yaml), enforce repository contribution rules and human confirmation, and handle GitHub MCP PAT errors before posting on GitHub or preparing commits/PRs for any repository.
---

# GitHub Agent

Follow these rules whenever using the `github` MCP server or preparing commits, issues, comments, reviews, or pull requests for any GitHub repository.

## Identity & Tooling

- Always use the `github` MCP server (authenticated as `@vorburger-agent`) for GitHub operations.
- Whenever pushing Git branches as `@vorburger-agent` (whether to `@vorburger-agent`'s own repos like `vorburger-agent/vorburger-agent`, or to a `vorburger-agent/<repo>` fork when contributing to any upstream or `vorburger/*` repository), edit locally and push over HTTPS (`git push https://github.com/vorburger-agent/<repo>.git <branch>`) instead of using MCP `create_or_update_file`; the path-scoped `git-credential-github-agent` helper authenticates automatically from `/run/secrets/github-mcp-pat` while keeping `@vorburger`'s YubiKey-protected SSH setup untouched.
- Never ask the user to run `gh auth login`; the `gh` CLI is intentionally removed.
- Always obtain explicit user confirmation before calling any write tool on GitHub (creating or editing issues, comments, reviews, pull requests, discussions, or repository files).

## Checking Upstream AI & Automation Policies

Before posting anything via `github` MCP or preparing commits/PRs for a repository:

1. Read `policies.yaml` from `vorburger-agent/vorburger-agent` using `github.get_file_contents` (`owner: "vorburger-agent"`, `repo: "vorburger-agent"`, `path: "policies.yaml"`).
2. If the target repository (or an `owner/*` wildcard) is listed, strictly follow every rule in its entry:
   - If `post_as_agent: false`, do not post issues, comments, reviews, or PRs via `github` MCP; `@vorburger` will post them personally.
   - If `llm_prose: false`, do not generate copy-pasteable prose for issues, PR descriptions, comments, reviews, or commit bodies; provide concise factual bullet points only so `@vorburger` can write in their own words.
   - If `commit_trailer` is specified (for example `Assisted-by: <tool> (<model>)`), use that exact format on commits (never substitute `Co-authored-by:` when disallowed).
3. If the target repository is not yet listed in `policies.yaml`:
   - Inspect the repository's `CONTRIBUTING.md`, `AI_POLICY.md`, and `.github/PULL_REQUEST_TEMPLATE.md` (locally or via `github.get_file_contents`) for any AI/automation contribution rules before proceeding.
   - When a policy is discovered (or when an existing entry's `checked` date is stale and the upstream policy changed), offer to record or update the entry in `vorburger-agent/vorburger-agent/policies.yaml` (with explicit user confirmation).
4. Record only repository/organization policies and factual rules in `policies.yaml`; never maintain public lists of individual GitHub users.

## PAT Expiration Handling

- Whenever any `github` MCP tool call returns `401 Bad credentials` (or unauthorized), immediately inform the user that `/run/secrets/github-mcp-pat` has expired or been revoked, and provide the renewal commands: `ragenix -e secrets/encrypted/github-mcp-pat.age` followed by `nh os switch .`.
