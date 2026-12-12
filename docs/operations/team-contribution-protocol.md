# Team Contribution Protocol

Status: Active
Owner: Yaacov
Created: 2026-07-22
Last updated: 2026-12-12
Purpose: Defines the minimum shared workflow and verification evidence for contributions across maintained ScientFactory repositories.
Doc type: Operational procedure

## Outcome

Make a coherent change in its owning repository and show that it works.
A passing check, product acceptance, merge, deployment and release each
answer different questions. Report only what the evidence establishes.

## Document Rules

This protocol owns shared review and evidence expectations. Each repository
owns its commands, PR template, platform checks, UI evidence and technical
constraints. Public contributors should have everything they need there.
The [GitHub operating model](github-operating-model.md) owns branch authority,
worktrees, deployment and release promotion.

### Update Policy

Revise this protocol when shared responsibilities or acceptance decisions
change. Keep repository-specific procedures with the implementation.

## Shared Contribution Flow

Use a short-lived branch from the intended integration base. Open a draft
when hosted checks or early feedback would help. Push related fixes to the
same branch. For work across repositories, use separate PRs and identify
dependencies and landing order. Matching branch names establish neither.

## Verification Standard

Choose evidence that would expose a realistic failure. The draft
[Testing Philosophy](../quality/testing-philosophy.md) explains the reasoning.

### Automated Verification

Run focused checks during development. Rely on CI for equivalent coverage.
Check gaps locally when risk warrants it. For a bug fix, show the regression
and its correction. When automation is impractical, explain why and give a
repeatable way to verify the fix.

### Manual Verification And Human UI Review

Before merge, a human exercises changed user-facing behavior and inspects
the rendered UI, including wording. The author can perform this review
unless the repository requires someone else. Judge the actual experience,
including relevant failure and recovery states.

Only the owner may explicitly accept a trusted agent's visual review for a
particular PR. Record that decision and the visual evidence. Contributors
cannot grant themselves this exception. A screenshot exemption changes the
evidence to attach, never who decides whether the UI is acceptable.

## Quality Review

Before presenting work as ready, compare the complete diff with the intended
outcome, affected callers, tests and documentation. The contributor remains
accountable for agent-assisted changes. The draft [Code Quality Principles](../quality/code-quality-principles.md)
offer three useful questions. What can we reuse? Will the change stay correct
and maintainable? Does it avoid unnecessary work or retained resources?

Investigate material concerns beyond the diff. For a defect, show the trigger
and consequence. Distinguish a missing proof from an observed failure. Resolve
findings or explain why they do not apply, who accepts the remaining risk or
where follow-up lives.

## Integration Readiness Review

Before merging, verify the final head against its current base, dependencies,
required checks, review conversations and applicable human acceptance. Look
closely at risks that could harm user work, privacy, access, reliability or
release safety. Check that changes to assertions, fixtures or workflows still
prove the intended behavior. Justify any change to a verification gate.

Record the head and whether it is ready, needs changes or lacks evidence or
authority. A material unresolved risk blocks readiness unless the appropriate
owner explicitly accepts it. After a change, revisit the evidence it could
invalidate and decide again on the new head.

## Pull Request Evidence

Make the problem, scope, affected behavior, checks and results easy to find.
Include relevant manual steps, candidate, reviewer, environment, observations
and UI evidence. State review findings, remaining uncertainty and any
deployment, release or cross-repository consequences. Use the repository's
template. Include one applicable declaration:

```text
Documentation impact: None — <reason>
Documentation impact: Updated — <paths>
Documentation impact: Dependent PR — <repository and link>
```

## Review And Merge

Quality review improves the work. Integration review decides whether the
current candidate can land. One pass can answer both for a small unchanged
candidate. Seek independent perspectives when they improve confidence.
There is no shared reviewer count. Honor any specific review requirements.

Resolve conversations and satisfy branch protections before merge. Verify
publication or deployment separately when relevant.

## Exceptions And Deferrals

Name skipped or failed checks, why they could not pass, what other evidence
exists and who accepts the risk. Record follow-up ownership where known.
An exception applies only to the decision the owner made.
