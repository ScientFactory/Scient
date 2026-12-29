# Scient Product Identity

Status: Accepted
Owner: Yaacov
Created: 2026-07-17
Last updated: 2026-12-29
Purpose: Defines the accepted company, product, agent, and external-agent naming system for Scient.
Doc type: Product truth

## Document Rules

This document owns the chosen public names, their meanings, the vocabulary used
to distinguish the Scient app, the Scient agent, and external agents, and the
forward naming/no-regression boundary. The PRD owns the broader product
requirements. Architecture documents own runtime and state boundaries. The
historical rename execution plan preserves migration order, detailed
compatibility behavior, verification, and rollback.

The identity decision is active for the company, repositories, application,
new first-party Scient package names, new product state, and new project
metadata. It does not require a bulk rename of inherited private implementation
identifiers. PapiLab remains only where required for migration compatibility or
historical truth. The public website cutover is complete in its independently
owned repository. The native Scient agent is implemented and integrated in
Desktop. Availability depends on the platform and the qualified agent
release.

## Decision

Yaacov chose these public names on 2026-07-17. The descriptions were
updated on 2026-12-29 to reflect Scient's broader audience. The names
remain unchanged.

| Layer | Chosen public name | Meaning |
|---|---|---|
| Company and product umbrella | **ScientFactory** | The company, website owner, and future umbrella for Scient and possible later products |
| Workspace application | **Scient** | The local-first, general-purpose agentic workspace |
| Native first-party agent | **Scient** | The owned first-party agent that works inside the Scient app |
| Independently connected products | **External agents** | OMP, OpenCode, Codex, Claude, Droid, and other agents that retain their own identity and access paths |
| Primary website | **scientfactory.com** | The company and product website; deployment cutover is separate execution work |

The application and native agent intentionally share the public name
**Scient**. They are one coherent product experience, not two public brands
called “ScientApp” and “ScientAgent.” Context normally distinguishes them:

- “Open the project in Scient” refers to the app.
- “Ask Scient to analyze the dataset” refers to the agent.
- “Connect OpenCode to Scient” refers to an external-agent connection.

## Product Positioning

Describe Scient as a general-purpose agentic workspace. The
[PRD](PRD.md#target-users) explains who it serves and where it should
offer particular depth. A person can choose Scient for software
development, study, or everyday assistance alone.

For materials about scientific research, the working descriptor and
positioning are still useful.

> **Scient — Scientific Workspace**
>
> One workspace for the whole scientific project.

These lines may evolve through brand and product-design work without changing
the accepted company, app, agent, or external-agent names.

## Precise Internal Vocabulary

Public copy may use **Scient** naturally. Architecture, implementation, tests,
support, and diagnostics must qualify the name whenever the app and agent could
be confused.

| Term | Meaning |
|---|---|
| **Scient app** / `ScientApp` | The workspace application and product shell |
| **Scient agent** / **Scient Agent** / `ScientAgent` | The native first-party agent. Capitalization and the compound code form may vary with context |
| **Scient project** / `ScientProject` | A project owned by the Scient app and usable independently of any one agent runtime |
| **External agent** / `ExternalAgent` | An independently identified agent product such as OpenCode, Codex, Claude, or Droid |
| **External-agent connection** / `ExternalAgentConnection` | One configured installation, endpoint, account, or connection for an external agent |
| **Execution target** / `ExecutionTarget` | The Scient agent or external-agent connection selected for a task |
| **Access method** | A subscription/account, API key, local model, or ScientFactory-managed access path |
| **Model** | The inference model available through the selected agent and access method |

`Scient Agent`, `ScientApp`, `ScientAgent`, and similar qualified or compound
forms are acceptable technical vocabulary, not additional public brands.

## Product And Agent Ownership Boundary

The Scient app owns the workspace, the project where one exists, and
accepted state. The Scient agent works within the authority the user
grants and makes its changes visible for review.

The Scient agent and every external agent may retain useful execution state,
including sessions, transcripts, logs, caches, and native checkpoints. None of
those stores becomes canonical Scient project truth. Project intent, selected
context, permission scope, proposals, review decisions, provenance, accepted
state, and recovery remain owned by the Scient app and project format.

## Agent And Access Vocabulary

Agent selection and access are separate product decisions:

1. Choose the Scient agent or an external agent.
2. Configure an access method legitimately supported by that target.
3. Choose an available model when the target supports model selection.

Recommended settings groups:

- **Scient**
- **External agents**
- **Models and access**

“External subscription” may describe an access method. It must not be used as
the category name for external agents because some agents use local binaries,
endpoints, accounts, API keys, or no subscription at all.

## Product Namespace

Initialized Scient project metadata uses `.scient/`.

`.scient/` is the **Scient app's project metadata directory**. It is not the
Scient agent's home, session store, cache, credential location, or private
memory. A project must remain understandable and recoverable when the Scient
agent is unavailable and must remain usable manually or through an external
agent.

The exact contents and versioning of `.scient/` remain governed by the project
format and implementation evidence. The implemented project-init package
creates `.scient/project.json` and provides additive, conflict-safe migration
from supported `.papilab/project.json` projects.

## Technical Naming

These names define the conventions for the app, project metadata, and native
Scient agent:

| Surface | Target direction |
|---|---|
| Company namespace | `scientfactory` |
| Product namespace | `scient` |
| New first-party Scient package scope | `@scientfactory/*` |
| Project metadata directory | `.scient/` |
| Application protocol | `scient://app` |
| Production bundle ID | `com.scientfactory.scient` |
| Development bundle ID | `com.scientfactory.scient.dev` |
| Product storage prefixes | `scient:` and `scient.` |
| Application-specific environment variables | `SCIENT_APP_*` where qualification is required |
| Agent-specific environment variables | `SCIENT_AGENT_*` |
| Application profile | `scient` and a separate development profile |
| Agent home/profile | A dedicated `scient-agent` location, isolated from the app, external OMP, external OpenCode, and every other external agent |
| Agent scratch workspaces | `scient-agent-workspaces` |

Any material change to the public identity returns to this document for owner
review.

## Repository Topology

The owned topology is:

| Repository role | Confirmed owner and target name |
|---|---|
| GitHub organization | `ScientFactory` |
| Parent product and documentation repository | `ScientFactory/Scient` |
| Current desktop source and releases | `ScientFactory/scient-desktop` |
| Owned first-party agent source repository | `ScientFactory/scient-agent` |
| Public website repository | `ScientFactory/ScientFactory-website` |

The `ScientFactory` GitHub organization was created on 2026-07-17.
[ADR-0005](../architecture/decisions/ADR-0005-t3-derived-desktop-foundation.md)
records the choice of T3 as the desktop foundation.
The [agent repository](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md)
tracks the native agent's Oh My Pi foundation. External OMP and external
OpenCode remain distinct external-agent identities regardless of repository
topology or shared source lineage with native Scient.

## Current State

After the verified rename:

- Scient is the active parent repository and implemented desktop identity.
- `@scientfactory/project-init` and `.scient/` are the implemented first-party
  project-initiation names; PapiLab inputs are accepted only by the documented
  migration path.
- The T3-derived Scient Desktop is released from
  [`ScientFactory/scient-desktop`](https://github.com/ScientFactory/scient-desktop).
- The native Scient agent is available through Desktop where a qualified
  release exists. The [PRD](PRD.md#outstanding-gaps-dated-2026-11-22) tracks
  the dated implementation gaps for the workspace.
- The public website is deployed from `ScientFactory-website:main` to
  `scientfactory.com` through Cloudflare Pages.

Do not rewrite historical LitRev or PapiLab evidence as though it occurred
under Scient.

## Forward Naming And Compatibility Policy

The completed LitRev-to-PapiLab-to-Scient product rename has this forward
boundary:

- New first-party Scient packages use `@scientfactory/*`, and new active product
  surfaces use Scient/ScientFactory names. Do not introduce a new active LitRev
  or PapiLab identifier.
- Historical evidence keeps the names, URLs, SHAs, filenames, commands,
  screenshots, and paths that were true when it was produced.
- Supported `.papilab/` project inputs remain read-and-migrate compatibility.
  New project state is written to `.scient/`; migration must not silently
  choose between conflicting old and new identities.
- Every retained active LitRev or PapiLab compatibility identifier must have a
  specific migration or recovery reason and a verifiable retirement condition
  before it is removed. No sunset date is implied by this policy.

The legacy continuity application's inherited workspace packages used
`@synara/*`. Compatibility variables such as `SYNARA_*`, service identifiers,
upstream names, persistence identifiers, and OpenCode internals follow the historical
inherited-source boundary in
`../architecture/decisions/ADR-0001-synara-opencode-foundation-and-scient-ownership-boundary.md`,
the accepted forward boundary in
`../architecture/decisions/ADR-0005-t3-derived-desktop-foundation.md`, and
separately reviewed source-adaptation and compatibility work. Public
product surfaces and new first-party Scient packages still follow the Scient
naming rules above.

## Clearance Boundary

Ownership of `scientfactory.com` supports the chosen website strategy but is
not legal, trademark, package-registry, marketplace, repository, or
international brand clearance. Complete appropriate clearance before public
release. If clearance forces a material public-name change, revisit this
accepted identity before changing durable technical state.
