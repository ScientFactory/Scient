# ADR-0007: Oh My Pi as the Scient agent foundation

Status: Accepted
Owner: Yaacov
Created: 2026-12-12
Last updated: 2026-12-12
Purpose: Records the agent source decision and the boundary between Scient and external Oh My Pi.
Doc type: Architecture decision

## Decision

On 2026-09-22 Yaacov selected **Oh My Pi (OMP)** as the source foundation
and primary upstream for the first-party Scient agent. This replaces the
OpenCode source choice in [ADR-0001](ADR-0001-synara-opencode-foundation-and-scient-ownership-boundary.md).
[ADR-0002](ADR-0002-standalone-source-ownership-and-upstream-authority.md)
still governs ownership, upstream intake and attribution.

## Why OMP

The [August comparison](../../research/source-evaluations/scient-agent-foundation-and-capability-strategy-2026-08-06.md)
favored a smaller core. The September review asked how much infrastructure
Scient would have to integrate and maintain itself. OMP already coordinated
sessions, tools, delegation and background jobs. Porting those pieces
individually into Pi would leave Scient responsible for keeping them working
together. The earlier OpenCode build proved compatibility with the retired
desktop. It never became the first-party product.

The September comparison examined [OMP](https://github.com/can1357/oh-my-pi/tree/d49918fab2dba3986927f2d46721629ed0f3a02c)
and [Pi](https://github.com/earendil-works/pi/tree/1e0fe20497ede31346957636d1ee38a2e61f69d0).
Those revisions record the evidence at the time. The [agent manifest](https://github.com/ScientFactory/scient-agent/blob/main/scient.json)
tracks the actual upstream revision.

## Consequences

The integration plan started with external OMP to exercise its RPC protocol
before adapting the source for Scient. The two integrations can share
protocol code. Each owns its executable, process, home, credentials,
configuration, sessions, caches, logs and updates. Installing or updating
one must leave the other alone. External OpenCode remains a separate choice.

Scient owns the project record, including the evidence and decisions a
researcher accepts. Runtime history can help explain a run. See
[ADR-0004](ADR-0004-scient-operation-capability-and-provenance-boundary.md)
for the scientific operation and provenance boundary.

Scient takes on the cost of maintaining the fork. Revisit the choice if
isolation or scientific authority requires replacing the core runtime,
distribution terms prevent shipping, or repeated updates prove unsustainable.
Pi is the fallback in that case. Ordinary integration defects belong in
the owning repository.
