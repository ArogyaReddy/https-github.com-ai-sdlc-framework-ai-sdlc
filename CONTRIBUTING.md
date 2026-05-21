# Contributing to AI-SDLC Framework

Thank you for your interest in contributing to the AI-SDLC Framework specification. This document explains how to participate.

## Issue-first, please — it ships your idea faster

**If you have a bug report, feature request, or code change in mind, please open an Issue before opening a PR.** This is the path of least resistance for both contributors and maintainers, and we mean it sincerely — it's not about gatekeeping, it's about leveraging the autonomous orchestrator that powers this repo.

### Why issue-first?

This repo dogfoods its own autonomous pipeline. Maintainers pick up Issues via `/ai-sdlc execute <task-id>`, which:

1. Creates an isolated worktree for the change
2. Dispatches an AI developer subagent to implement against the Issue's acceptance criteria
3. Runs three reviewer subagents (code, test, security) on the resulting diff
4. Signs a cryptographic attestation of the review
5. Opens the PR with verdict + envelope + linked Issue

The end-to-end cycle from `/ai-sdlc execute` to PR-opened is typically 5–20 minutes for small-to-medium changes. That's faster than most contributor PRs land.

### External-contributor PRs have real overhead

External PRs work, and we welcome them — but the cryptographic trust chain creates friction:

- **Reviewer signing keys aren't onboarded** for external machines. The attestation gate requires `AI_SDLC_LEGACY_VERDICTS=1` escape for now.
- **Any rebase invalidates the attestation envelope.** The fork-PR rebase + maintainer-resign cycle takes 30+ minutes.
- **Branch protection requires specific status checks.** Until [AISDLC-380.2](backlog/tasks/) lands, some checks need maintainer intervention.

If you've found a bug or want a feature, opening an Issue and letting `/ai-sdlc execute` handle the implementation is almost always the better experience.

### When a PR is the right choice

You absolutely should open a PR (not an Issue) when:

- You're a maintainer running `/ai-sdlc execute` locally (that's how all internal work lands)
- You're contributing a one-line typo / link / formatting fix where the Issue and PR would be the same content
- You're a security researcher disclosing a critical vulnerability (please email `security@reliablegenius.io` first)
- You're an external contributor who has already done the work and prefers to carry it through — that's welcome, just see the "Issue link required" note below

### Issue link required on PRs

CI enforces that every PR body references an Issue via a closing keyword (`Closes #123`, `Fixes #456`, `Resolves #789`). The `ai-sdlc/issue-link` status check fails open PRs missing this link. To fix: open an Issue, then edit the PR body to add the link — the check re-runs automatically when the body is saved.

Maintainers can bypass with the `ci:no-issue-required` label for self-evident chore PRs (release-please bumps, dependency upgrades), but this is exceptional.

## Types of Contributions

### Spec Edits (Normative)

Changes to normative documents (`spec.md`, `adapters.md`, `policy.md`, `autonomy.md`, `agents.md`, `metrics.md`) affect the formal specification. These changes:

- **MUST** go through the [RFC process](spec/rfcs/README.md) if they add, remove, or modify normative requirements
- **MUST** receive approval from at least 2 maintainers
- **MUST** observe a 7-day comment period before merging
- **SHOULD** include corresponding JSON Schema updates where applicable
- **SHOULD** include updates to the glossary for new terms

### Schema Updates

Changes to JSON Schema files in `spec/schemas/`:

- **MUST** remain valid JSON Schema draft 2020-12
- **MUST** match the normative text in spec documents
- **MUST** preserve backward compatibility within a spec version (no removing required fields)
- **SHOULD** include example resource documents that validate against the updated schema

### RFCs (Enhancement Proposals)

Significant changes to the specification require a formal RFC:

- Copy `spec/rfcs/RFC-0001-template.md` to `spec/rfcs/RFC-NNNN-title.md`
- Fill in all sections
- Submit as a pull request for discussion
- See the [RFC process](spec/rfcs/README.md) for the full lifecycle

### Editorial Changes

Typo fixes, formatting improvements, and clarifications that do not change normative meaning:

- May be submitted directly as a pull request
- Require 1 maintainer approval
- No comment period required

### Informative Content

Changes to informative documents (`primer.md`, `glossary.md`):

- Require 1 maintainer approval
- No RFC required unless the change introduces new concepts

### Reference Implementation

Changes to the reference implementation (`reference/`):

- **MUST** maintain consistency with the normative specification
- **MUST** include or update tests for new functionality
- **SHOULD** update TypeScript types when schemas change
- Require 1 maintainer approval

### Conformance Tests

Changes to the conformance test suite (`conformance/`):

- **MUST** use language-agnostic YAML fixtures
- **MUST** follow the `valid-*` / `invalid-*` naming convention
- **SHOULD** cover edge cases defined in normative text
- Require 1 maintainer approval

### SDKs

Changes to SDK packages (`sdk-typescript/`, `sdk-python/`, `sdk-go/`):

- **MUST** maintain type-level compatibility with JSON schemas
- **SHOULD** follow idiomatic patterns for the target language
- Require 1 maintainer approval from a sig-sdk member

### Community Adapters

New or updated adapters in `contrib/adapters/`:

- **MUST** include a valid `metadata.yaml`
- **MUST** implement at least one interface contract from `spec/adapters.md`
- **SHOULD** include usage examples in the adapter README
- Require 1 maintainer approval

## Style Guide

### Normative Language (RFC 2119)

This specification uses [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) keywords:

- **MUST** / **MUST NOT** — Absolute requirement or prohibition
- **SHOULD** / **SHOULD NOT** — Recommended, with valid reasons to deviate
- **MAY** — Optional behavior

These keywords:
- **MUST** be capitalized when used with their normative meaning
- **MUST** only appear in normative documents (not in `primer.md` or `glossary.md`)
- **MUST NOT** be used in headings

### Formatting

- Use [GitHub-Flavored Markdown](https://github.github.com/gfm/)
- Wrap lines at 80 characters in normative documents where practical
- Use fenced code blocks with language identifiers (```yaml, ```json)
- Use HTML comments for PRD traceability: `<!-- Source: PRD Section 8.1 -->`
- Cross-reference glossary terms on first use: `[reconciliation loop](glossary.md#reconciliation-loop)`
- Cross-reference between spec documents with relative links and anchors: `[Pipeline](spec.md#51-pipeline)`

### Schema Conventions

- JSON Schema draft 2020-12
- `$id` base URL: `https://ai-sdlc.io/schemas/v1alpha1/`
- Resource names: DNS-label format `^[a-z][a-z0-9-]*$`, max 253 characters
- Enum values: lowercase-kebab-case
- Timestamps: ISO 8601 `date-time` format
- Durations: pattern `^\d+[smhdw]$` or ISO 8601
- Shared types via `$ref` to `common.schema.json#/$defs/...`

## Review Process

1. **Author** submits a pull request with a clear description of the change
2. **Reviewers** provide feedback within 7 days (normative changes) or 3 days (editorial)
3. **Maintainers** approve (2 required for normative, 1 for editorial)
4. **Comment period** runs for 7 days after the last substantive change (normative only)
5. **Merge** after approvals and comment period are complete

## Development Setup

This is a pnpm monorepo. To get started:

```bash
# Prerequisites: Node.js >= 20, pnpm >= 9

# Install all dependencies
pnpm install

# Build all packages
pnpm build

# Run all tests
pnpm test

# Validate JSON schemas
pnpm validate-schemas
```

### Should co-developers use the published `@ai-sdlc/orchestrator` or a local checkout?

**Use a local checkout when contributing changes to AI-SDLC itself.** Run
`pnpm --filter @ai-sdlc/orchestrator build` and link the dist binary
(`pnpm --filter @ai-sdlc/orchestrator exec node dist/cli/index.js …`) so
the version you exercise is the one your branch ships. The published npm
package is a snapshot — if you `npm i -g @ai-sdlc/orchestrator` while
hacking on a feature branch, the global binary will mask your edits and
you will silently test the wrong code.

**Use the published package when integrating AI-SDLC into a downstream
project.** Run `npm i -g @ai-sdlc/orchestrator@latest` (or pin a specific
version in your project's tooling) and let `ai-sdlc init` write a pinned
`@ai-sdlc/mcp-advisor@<version>` into your `.mcp.json`. Reproducible
deploys come from pinned dependencies, not floating tags.

`ai-sdlc --version` prints a 3-line block (CLI / orchestrator / plugin
versions) so you can spot drift between a global install and a
co-located plugin checkout. If the lines disagree, the CLI emits a
`WARN  versions out of sync` line pointing at the upgrade command.

## Commit Messages

This project uses [Conventional Commits](https://www.conventionalcommits.org/) enforced by [commitlint](https://commitlint.js.org/). Every commit message must follow this format:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | Purpose |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, missing semicolons, etc. |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `chore` | Build process, tooling, dependencies |
| `ci` | CI configuration |
| `revert` | Reverts a previous commit |

### Scopes

Scopes are optional but encouraged. Allowed scopes: `reference`, `conformance`, `sdk`, `sdk-typescript`, `orchestrator`, `mcp-advisor`, `sdk-python`, `sdk-go`, `dashboard`, `dogfood`, `deps`, `ci`, `spec`, `docs`.

### Examples

```bash
feat(reference): add pipeline validation endpoint
fix(sdk-typescript): handle null stage metadata
chore(deps): bump eslint to v9
docs: update contributing guide
```

### Breaking Changes

Add `!` after the type/scope, or include a `BREAKING CHANGE:` footer:

```bash
feat(sdk)!: rename Pipeline to Workflow
# or
feat(sdk): rename Pipeline to Workflow

BREAKING CHANGE: Pipeline class has been renamed to Workflow.
```

## Versioning & Releases

This project uses [release-please](https://github.com/googleapis/release-please) to automate versioning and changelogs. **You do not need to manually bump versions or write changelog entries.**

How it works:

1. Write commits using conventional commit format (enforced by the commit-msg hook)
2. When commits land on `main`, release-please automatically creates or updates a **Release PR** that accumulates version bumps and changelog entries
3. When a maintainer merges the Release PR, packages are published to npm/PyPI automatically

Only `feat`, `fix`, `perf`, and `revert` commits appear in changelogs. Other types (`chore`, `refactor`, `test`, `ci`, `docs`) are processed for version bumps but hidden from changelogs.

### Working with specific packages

```bash
# Build only the reference implementation
pnpm --filter @ai-sdlc/reference build

# Run tests for the conformance suite
pnpm --filter @ai-sdlc/conformance test

# Type-check the SDK
pnpm --filter @ai-sdlc/sdk lint
```

### Validating schemas manually

```bash
# Validate a resource against its schema
npx ajv-cli validate -s spec/schemas/pipeline.schema.json -r "spec/schemas/common.schema.json" -d example.json
```

To check markdown links:

```bash
npx markdown-link-check spec/spec.md
```

## Code of Conduct

All contributors must follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Open a [GitHub Discussion](../../discussions) for questions about contributing.
