# GitHub Operating Model

Status: Active
Owner: Yaacov
Created: 2026-07-20
Last updated: 2026-12-12
Purpose: Identifies who owns integration, release and deployment decisions across Scient repositories.
Doc type: Operational procedure

Start in the [repository that owns the change](../../README.md#related-repositories-and-local-workspace).
The [team contribution protocol](team-contribution-protocol.md) defines
verification, review and UI acceptance, including the owner's PR-specific
exception. Each repository owns its implementation checks and delivery
procedure.

## Normal Change Flow

Start a short-lived branch and dedicated worktree from the current remote
integration branch or the base required by a dependency. Keep unrelated
changes out of the commit. Open a PR against the intended integration
branch. Keep product work separate from
[upstream alignments](upstream-intake.md).

Before an authorized merge, verify the reviewed head, required checks,
resolved conversations and applicable acceptance decisions. Follow the
target repository's merge procedure.

| Repository | Integration into `main` | What happens next |
| --- | --- | --- |
| [Scient](../../AGENTS.md) | Squash the reviewed PR to preserve linear history. | Updates private planning and shared guidance. |
| [Desktop](https://github.com/ScientFactory/scient-desktop/blob/main/AGENTS.md) | Use the merge queue. Preserve literal T3 ancestry during alignment. | Stable and Beta have separate publication paths. |
| [Agent](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md) | Rebase merge to keep individual commits and linear history. | A separate release workflow prepares a draft. |
| [Website](https://github.com/ScientFactory/ScientFactory-website/blob/main/CONTRIBUTING.md) | Check the preview and production impact before merging. | **Merging deploys the site to production.** |

## Local Worktrees

Follow the [local setup guide](../development/local-workspace-setup.md).
Keep task worktrees outside the shared workspace. Run Git, builds and checks
in the intended checkout. Keep unrelated private material outside the
product workspace.

Clean up the specific task worktree after merge or deliberate abandonment.
First confirm it is clean and no active task, editor, terminal, server or
build depends on it. Preserve dirty or active worktrees and tell the owner
what remains. Check branch deletion separately, including whether other
work still depends on the branch.

## Cross-Repository Changes

Link dependencies using PRs or exact revisions. Prefer landing a compatible
producer first, followed by consumers and any dependent pins or documentation.
Verify the integrated behavior before release.

## Desktop Release Promotion

The [Desktop release runbook](https://github.com/ScientFactory/scient-desktop/blob/main/docs/operations/scient-release.md)
owns candidate selection, verification, signing, publication and recovery.
For Stable, promote an exact green commit from `main` to `release/stable`
by fast-forward. Promotion creates no new commit. A rehearsal cannot
substitute for the candidate to be published. Stable publication requires
explicit production approval of the verified candidate.

[Beta](https://github.com/ScientFactory/scient-desktop/blob/main/docs/operations/beta-releases.md)
publishes to a separate repository. Dispatching a Beta authorizes publication
without a second approval. Only dispatch when that publication is authorized.
Promoting an accepted Beta uses its verified source commit and still requires
the Stable gates.

## Agent Release Promotion

A person starts the release workflow on `main`. After verification it drafts
the release. A person publishes the draft, creating the version tag on the
built commit. See the [Agent release guide](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md#release)
for the current checks and publication procedure.

Draft PRs normally run Linux only. Marking a PR ready or applying `ci:full`
triggers the full matrix.

## Website Deployment

Cloudflare Pages builds PR previews and deploys production from
`ScientFactory/ScientFactory-website:main`. Check the preview under the
[website contribution rules](https://github.com/ScientFactory/ScientFactory-website/blob/main/CONTRIBUTING.md)
and record any owner-authorized exception accurately. Require `Website quality`
and `Cloudflare Pages` checks. Verify the production result after merge.
The download page must use trusted Stable artifacts from the Desktop
repository. If the feed or artifact cannot be verified, withhold the download.
The [release mirror](https://github.com/ScientFactory/ScientFactory-website/blob/main/README.md#desktop-update-feeds-deploy-and-verify)
and events gateway under `workers/` deploy separately. A Pages deployment
leaves both Workers unchanged.

## Hotfixes

Use the owning repository's reviewed fix or revert path. For a Desktop
incident, identify the affected release, land the fix on `main` and promote
it through the Stable procedure. If that path cannot deliver the fix in
time, agree on an exception with the release owner first. Ensure the next
release includes the fix. Verify the installed update or deployed site.

## Access And Review

Organization owners retain administrative authority. The `Scient 001`
team has write access to the four repositories. Yaacov and Yishay maintain
the team. Team maintenance does not confer release authority. Protect public
integration branches against direct changes, force pushes and deletion.
Require passing checks and resolved conversations before merge. Seek peer
review when useful. There is no general requirement for a separate approving
GitHub review. Changing that policy requires Yaacov's decision.

Treat private `Scient/main` as protected by team procedure even where
GitHub cannot enforce the requirements. Use a PR, resolve conversations
and require [evidence-manifest](../../.github/workflows/gate-1-5-evidence.yml).
If hosted Actions cannot start, run the linked job's bootstrap tests,
manifest verification, evidence tooling tests and consistency check
locally. Include the remote checks selected by the [changed paths](../../lab/scripts/owned-source-evidence-scope.mjs).
Report results and gaps. Administrative recovery access does not waive
normal review.

## Definition Of Done

Report the outcome the task authorized.

- **Handoff.** A requested proposal, review or PR can be complete before
  merge. Identify the candidate, evidence, gaps and outstanding decisions.
- **Integration.** Confirm the merge and required checks on the intended
  branch. Account for dependent work and clean up eligible worktrees.
- **Delivery.** Verify the requested release or deployment separately.
  Confirm the actual artifact or live behavior before reporting success.
