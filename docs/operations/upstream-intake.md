# Upstream Intake

Status: Active
Owner: Yaacov
Created: 2026-07-18
Last updated: 2026-12-12
Purpose: Defines shared upstream responsibilities and distinguishes current evidence from historical snapshots.
Doc type: Operational procedure

## What Scient owns

Track changes in the projects we build on. Scient decides which behavior to
keep, adapt or retire. Preserve attribution, licenses, source history and
the ability to explain how a release differs from its upstream source.
Reconsider local changes when upstream provides an equivalent solution.

[ADR-0002](../architecture/decisions/ADR-0002-standalone-source-ownership-and-upstream-authority.md)
establishes independent ownership. [ADR-0005](../architecture/decisions/ADR-0005-t3-derived-desktop-foundation.md)
applies it to T3. Each implementation repository owns its cadence, commands,
checks and current checkpoint. Use a writable ScientFactory `origin` and a
verified fetch-only `upstream` with push URL `DISABLED` for intake.

## Choose the right procedure

**Desktop** follows the [T3 alignment protocol](https://github.com/ScientFactory/scient-desktop/blob/main/docs/internals/upstream-alignment-protocol.md).
A normal alignment merges a bounded range of `pingdotgg/t3code` with its
literal ancestry. Review the whole range and record how conflicts and
Scient-specific behavior were resolved. The [checkpoint](https://github.com/ScientFactory/scient-desktop/blob/main/upstream-state.json)
distinguishes the last commit reviewed (`reviewedThrough`) from the latest
contiguous base present in history (`integrationBase`). Follow `reviewRecord`
for the evidence. A cherry-pick cannot advance that base.

**Scient Agent** follows the [maintainer guide](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md).
Start with the Oh My Pi release and commit in [scient.json](https://github.com/ScientFactory/scient-agent/blob/main/scient.json).
Replay the Scient changes on the selected `can1357/oh-my-pi` release and
account for each divergence. Verify the imported tree against the reviewed
replay and preserve the annotated alignment tag and its Scient checkpoint.
Importing the tree alone does not add upstream ancestry to Agent's `main`.

## From observation to integration

- **Monitor.** Detect movement and flag urgent fixes. Seeing a new tip
  gives no basis to advance a checkpoint or change code.
- **Review.** Account for the range and affected contracts. Record what to
  adopt, adapt, reimplement, defer or reject, and why. Distinguish a decision
  about behavior from the commits that enter history.
- **Integrate.** Work in isolation on a dedicated PR. Preserve product
  decisions, compatibility and recovery paths. When conflicts recur, look
  for a clearer extension point or make the divergence explicit.
- **Verify.** Follow the repository's gates on the exact candidate. Exercise
  both sides when a host or provider contract changes. Record the revisions,
  checks, gaps and rollback plan. A source review alone cannot establish
  behavior in the running app.

Keep inherited publication, deployment, automated writes and community
moderation disabled unless separately reviewed and authorized for Scient.
Check workflow state after a repository transfer, recreation or rename, or
when intake changes workflows. Confirm required checks still run.

Keep ordinary product work separate from alignment. Link dependent PRs
and state their order. Advance each checkpoint only on the evidence its
repository requires. For rollback, prefer reverting the isolated change.
Use the tested recovery procedure for migrations and persisted state.
Preserve protected history and accepted checkpoints.

## Parent Evidence Verification

The [snapshot](../../lab/external/owned-sources.json) and [source lock](../../lab/external/sources.lock.md)
in this repository still describe the former Synara and OpenCode sources.
Use them to interpret those historical reviews. For current T3 or Oh My Pi
provenance use the repository records above. Migrating the snapshot would
require reconciling both entries and the verifier together.

The [evidence workflow](../../.github/workflows/gate-1-5-evidence.yml)
applies these checks to the recorded sources.

- Local consistency checks compare the manifest, lock and review records
  on every PR and push to `main`.
- Changes to owned-source evidence or its tooling trigger verification
  against the recorded commits and live default branch names.
- Changing either snapshot file also requires **every** recorded tested
  head to match its live branch head.
- Scheduled and manually dispatched checks report freshness. A moved head
  is reported as stale. An unavailable or malformed result is an error.

The Agent entry still names `dev`. The [verifier](../../lab/scripts/verify-owned-sources.mjs)
checks that name against the current default branch, `main`. This mismatch
can fail remote verification even when local consistency passes. The workflow
never updates the snapshot.
