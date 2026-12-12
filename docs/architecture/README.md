# Architecture Documentation

Status: Active
Owner: Yaacov
Created: 2026-06-27
Last updated: 2026-12-12
Purpose: Defines where Scient architecture direction, future architecture homes, and decisions belong.
Doc type: Repo orientation

Architecture docs explain how Scient should be structured and why. They must clearly distinguish proposal, accepted direction, implementation candidate, and current implementation.

Current documents:

- `technology-stack.md` - current stack direction.
- `project-format.md` - proposed human-readable map of the implemented minimum
  project identity and source-store shape, without promoting unresolved format
  choices into accepted architecture.
- `local-first-sync.md` - future home for local-first and sync architecture.
- `collaboration-model.md` - future home for collaboration architecture.
- [Agent runtime](agent-runtime.md) - source decision, product boundaries and implementation guides.
- `security-and-permissions.md` - early security, trust-boundary, and permission principles.
- `decisions/` - accepted architecture decision records covering the inherited
  foundations, Scient-owned scientific boundary, standalone source-repository
  ownership, selective upstream authority, built-in skills activation, and the
  shared operation/capability/provenance boundary, plus the accepted T3-derived
  current-foundation and completed-cutover decision. The serious proposed project-owned
  state/source-store boundary is also indexed there. ADR-0001 remains as the
  superseded historical initial-foundation record.
