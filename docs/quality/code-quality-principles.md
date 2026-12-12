# Code Quality Principles

Status: Draft
Owner: Yaacov
Created: 2026-06-27
Last updated: 2026-12-12
Purpose: Guides engineering decisions that protect research work as Scient evolves.
Doc type: Engineering doctrine

A researcher should be able to understand, correct and continue important
work even after a session ends, a provider changes or an operation fails.
Use the [product principles](../product/PRD.md#product-principles) to judge
the outcome and the [team contribution protocol](../operations/team-contribution-protocol.md)
for review and delivery.

## Solve the problem at the right level

Start with the behavior people need and the conditions that break it. Choose
the simplest change that addresses the cause. If the cause affects
several paths, address it where they meet. Flag wider work outside the
agreed scope.

When a complete repair would put more work at risk, containment can be the
right first step. For example, pausing a faulty import may protect existing
records while a format change is investigated. Explain what the mitigation
protects, what remains exposed and when to revisit it.

## Make ownership and recovery clear

For each durable record, identify what determines its current version, who
can change it and how concurrent changes are reconciled. Manual edits,
agent actions and sync should follow the same product rules. Keep those
rules independent of the UI, provider and transport used to invoke them.

Caches, indexes and replicas serve different purposes. A derived index can
be rebuilt. A replica may contain the only copy of an offline edit. Before
replacing either, know which changes must survive. Recovery after an
interruption must account for work done since the interruption.

Preserve the link between a scientific result and the run, inputs, method
and environment that produced it. Make missing, conflicting and outdated
evidence visible. Give researchers a way to inspect and correct the work.

## Keep changes understandable

Reuse an existing type, component or service when it owns the same concept.
Give a shared product rule a clear owner. Similar-looking code can stay
separate when the two pieces change for different reasons.

A useful abstraction removes real complexity, protects a contract or makes
behavior easier to verify. Repeated flags for unrelated cases are a reason
to reconsider the boundary. Explain non-obvious constraints where the next
maintainer will encounter them. Update guidance when its advice changes.

When changing a contract, consider saved projects, supported clients and
integrations. Preserve required compatibility. Where a transition is needed,
make migration, failure and recovery behavior explicit. An older client may
be able to preserve a field it cannot display.

## Protect responsiveness and resources

Consider how a change behaves on a large project or in a long session.
Avoid unnecessary reads, writes and retained resources. If an update leaves
state unchanged, a wrapper should preserve that signal so it does not trigger
a render, notification or write.

Use concurrency when it helps. Account for ordering, resource limits,
cancellation, partial failure and cleanup. A file can change between a check
and a write. Enforce the relevant precondition at the write itself.

## Learn from recurring failures

Ask what makes the mistake easy. A clearer interface, safer default or
focused regression test may prevent it for every caller. Add guidance when
contributors need knowledge they cannot readily discover. Put specialized
advice beside the task it helps with.

Before adding an automated rule, identify the failure it can detect, test
the rule and consider the cost of false alarms. Retire rules that have
outlived the risk they address.
