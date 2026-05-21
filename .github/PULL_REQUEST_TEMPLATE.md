<!--
  Thanks for contributing to AI-SDLC!

  Before submitting, please skim "Before you open a PR" below.
  If you're not a maintainer, the issue-first flow will get your idea
  shipped 5-10x faster than carrying a PR through the trust chain.
-->

## Before you open a PR — please consider opening an Issue first

This repo uses an autonomous orchestrator (AI-SDLC) that signs cryptographic attestations for every PR. External contributor PRs have meaningful overhead because:

- Reviewer signing keys aren't onboarded for external machines
- Any rebase invalidates the attestation envelope; only the original signer can re-sign
- Branch protection requires specific status checks that some workflows can't post on fork PRs

**Issue-first is much faster** for bug reports + feature requests. A maintainer picks up your issue via `/ai-sdlc execute <task-id>` and lands the change through the same automated pipeline that keeps the trust chain intact. Your idea ships in hours, not weeks.

**If you've already started this PR**, no problem — please continue and we'll help land it. Just make sure:
- [ ] **An Issue exists** describing this work, linked below with `Closes #N` (a CI check enforces this).
- [ ] **"Allow edits from maintainers"** is checked on this PR so we can rebase + re-sign on your behalf when needed.

## Issue link (required — CI enforces)

<!--
  Use GitHub auto-close keywords so the issue closes on merge.
  Example: Closes #123, Fixes #456, Resolves #789
-->

Closes #

## Summary

<!-- Brief description of what this PR does and why. -->

## Changes

<!-- Bullets describing the specific changes. -->

-

## Testing

<!-- How were the changes tested? Tests added? -->

-

## Checklist

- [ ] Issue link above resolves to an open or maintainer-acknowledged issue
- [ ] Tests pass (`pnpm test`)
- [ ] Lint clean (`pnpm lint`)
- [ ] Format clean (`pnpm format:check`)
- [ ] Documentation updated (if applicable)
- [ ] AI-generated changes are attributed
- [ ] "Allow edits from maintainers" is enabled (External contributors only)
