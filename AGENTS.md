# AGENTS.md

Status: Active
Owner: Yaacov
Created: 2026-06-27
Last updated: 2026-12-12
Purpose: Routes Scient planning and documentation work to its owner.
Doc type: Agent protocol

## What belongs here

This private repository owns Scient product direction, cross-repository decisions,
planning and research. Start with the [documentation map](docs/README.md).
The [PRD](docs/product/PRD.md) describes the product we want. Verify shipped
behavior in the owning repository. A roadmap, prototype or historical snapshot
alone cannot establish what ships.

- `scient-desktop` owns the T3-derived app and its Help. The website publishes
  selected Help pages. The Synara desktop is retired. See [ADR-0005](docs/architecture/decisions/ADR-0005-t3-derived-desktop-foundation.md).
- `scient-agent` owns our first-party agent based on Oh My Pi. Its
  [maintainer guide](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md)
  covers isolation, upstream alignment and releases. Older OpenCode comparisons
  and lab snapshots are historical. External agents keep separate identities,
  credentials, configuration, sessions and updates.
- ScientFactory is the company. Both products are **Scient** publicly. Use
  **Scient app** and **Scient agent** to distinguish them. Public release
  requires brand and trademark clearance.

## Working across repositories

See [local setup](docs/development/local-workspace-setup.md) for the current
clone procedure. Use a plain parent folder with independent sibling checkouts
and a separate worktree directory. Keep unrelated private material out of a
shared contributor workspace. Public contributors can work in the owning
repository without access to this one.

Read across repositories as needed. Limit edits to the task. Run Git in the
owning checkout and use a separate branch and PR per repository. Follow the
[team contribution protocol](docs/operations/team-contribution-protocol.md)
for evidence, review and cross-repository dependencies.

## Working with decisions

Explain the problem, the constraint that matters and the evidence behind a
recommendation. Separate product requirements, architecture decisions,
implementation options and open questions. Surface conflicting sources for the
owner to resolve. Only a human can accept a decision.

Follow the [documentation policy](docs/documentation-policy.md). Update the
existing owner where possible. Preserve reasoning and history when reorganizing
material. Keep secrets, sensitive records and company-wide authority outside
this repository.

## Project Skills

Project-specific skills live under `skills/`.

Use `skills/product/scient-product-stewardship/SKILL.md` for product management work, including PRD changes, feature analysis, roadmap notes, product decisions, and product research synthesis.

Use `skills/documentation/scient-documentation-stewardship/SKILL.md` when creating, reviewing, moving, promoting, retiring, or reconciling durable documentation and project progress records.

Project skills are workflow helpers. They should point agents back to the canonical repo documents and must not override `docs/product/`, `docs/architecture/`, `docs/documentation-policy.md`, or this `AGENTS.md` file.
