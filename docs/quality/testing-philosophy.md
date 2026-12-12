# Testing Philosophy

Status: Draft
Owner: Yaacov
Created: 2026-06-27
Last updated: 2026-12-12
Purpose: Explains how to choose evidence for a change and protect scientific integrity.
Doc type: Testing doctrine

What could go wrong? How would we notice? Which check would give us
confidence that the work is safe to use?

Choose evidence according to the likely failure, its consequences and the
cost of detecting it. A rare failure that silently changes a result can
warrant more protection than a frequent inconvenience.

## Show that a fix works

Establish the trigger, the behavior that went wrong and the expected result.
Prefer the same reproduction before and after the fix. For an intermittent
failure, control the trigger or compare traces that show how the sequence
changed. A passing rerun alone says little about a race.

When automation is impractical, explain why and give a repeatable way to
check the behavior. State what the evidence establishes and what remains
uncertain. A visual review helps judge usability. It cannot establish
whether saved data survives a restart.

Decide separately whether to keep a permanent test. Consider how likely
the failure is to return, what it would cost, which existing checks would
catch it and how dependable the new test would be. Preserve meaningful
coverage when changing tests. If the intended behavior changes, make the
new expectation clear.

## Exercise the part that can fail

Use the least expensive check that exposes the failure. Add another when
it covers a different risk. A calculation can be correct while a report
shows the wrong units.

- Assert observable behavior and durable contracts. Allow the implementation
  to change without breaking tests that still describe the right behavior.
- Control clocks, providers or expensive dependencies when doing so preserves
  the risk under test. A simulated write can test error handling. To establish
  durability, save and reopen through the real storage path.
- Use the actual editor, browser or platform when selection, rendering or
  native behavior determines the outcome. For performance claims, use
  representative project sizes and workloads.
- If a failure is hard to observe, look for hidden state or unclear ownership
  before adding more test machinery.

## Protect the researcher's work

Choose cases relevant to the change. These examples illustrate what a
successful operation can still get wrong.

| Risk | Evidence to look for |
| --- | --- |
| Missing evidence | A failed extraction stays visibly incomplete. A missing measurement never silently becomes zero. |
| Provenance | A figure leads back to the run, environment, inputs and parameters that produced it. A mismatched result cannot be attributed to that run. |
| Freshness | A failed rebuild leaves the last good output recognizable as out of date. Changed inputs flag dependent results for review. |
| Researcher control | A researcher can inspect, correct and continue important agent work after the session ends. |
| Recovery | Resuming an interrupted migration preserves intervening edits. Reconnecting a replica exposes conflicts and avoids duplicate changes. |
| Compatibility | A saved project survives reopening and migration with its content and relationships intact. |

For reproducible analyses, capture inputs and pin relevant dependencies
where practical. Check that rerunning the analysis reproduces the result
within the variation the method allows.

For consequential agent actions, check the actor, authorized scope and
observable outcome. Verify that researchers can inspect high-impact
changes before accepting them. Exercise recovery where possible. For irreversible
effects, verify the required authorization before execution. If an external
request times out after it may have succeeded, preserve the uncertainty and
reconcile the outcome before retrying. See [ADR-0004](../architecture/decisions/ADR-0004-scient-operation-capability-and-provenance-boundary.md#decision).

## Interpret evaluation results carefully

A capability fixture can isolate a regression. A scientific project can
exercise the full workflow through review and reopening. External benchmarks
help compare systems. A benchmark score alone cannot establish release
readiness. The [validation portfolio](../research/source-evaluations/scientific-project-fixture-selection.md)
explains what each can establish.

An agent score reflects the model, tools, environment, instructions and
scoring method together. Before assigning production model roles or enabling
automatic routing, run replayable evaluations on representative Scient tasks.
Record the revisions, provider and model settings, inputs, attempts, scorer,
quality, latency, usage and cost needed to interpret and repeat the comparison.
Measure variation across runs before treating a score change as a regression.

## Review the result

Use the [team contribution protocol](../operations/team-contribution-protocol.md#verification-standard)
for local and CI coverage, human UI review and exceptions. Each repository
owns its commands, test placement and evidence format. Revisit the checks a
later change could invalidate and report any remaining gaps.
