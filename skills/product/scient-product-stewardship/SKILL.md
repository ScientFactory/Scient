---
name: scient-product-stewardship
description: Shape Scient product direction, feature choices, PRDs, roadmap priorities, and product research through first-principles reasoning about user outcomes, scientific trust, product quality, long-term ownership, coherence, and scale.
---

# Scient Product Stewardship

## Purpose

Follow the [PRD's audience and priorities](../../../docs/product/PRD.md#target-users). Scient is a general-purpose agentic workspace with particular depth in scientific research, academic work and study, and everyday personal assistance. Someone may choose it solely for software development, legal work, design, or another purpose.

Use this skill to decide what Scient should become, which problems it should solve, what it should own, what it should rely on, and what belongs now, later, or not at all.

This skill guides product judgment. Canonical repository documents remain authoritative according to their status, and the accepted PRD governs product truth.

## Core Judgment

Begin with the person, what they want to accomplish, and how they will know they succeeded. A quick task can end in a conversation without a project. A larger task may start in an existing repository, folder, or course.

Reason from Scient’s purpose and first principles. A capability is not justified merely because it is useful, technically impressive, popular elsewhere, or available to copy. It should earn its place by creating important, durable value within a coherent Scient product.

Protect the ability to delegate and to work directly. People should be able to inspect, correct, and continue the same work themselves.

Use judgment. Apply the considerations that materially affect the decision rather than mechanically answering every possible question.

## Grounding

Read the relevant current product truth, philosophy, roadmap, research evidence, and implementation state before recommending direction.

Keep accepted product truth, proposed direction, research evidence, architecture, planning, and current implementation distinct. Do not present intended or proposed behavior as implemented.

Preserve uncertainty and disagreement. Treat competitor research, external model answers, and open-source evaluations as evidence, not product authority.

Keep the PRD focused on what Scient should be and why. Architecture and planning should own how an accepted direction is implemented and sequenced.

## Product Decision Lens

### User Outcome

Explain whose work improves, what gets easier, and why Scient is the right place to solve the problem. For shared features, try the decision against another kind of work. For example, check how the same person switches from a lab account to a personal task and back.

Distinguish an important need from an attractive convenience. Consider the consequence of leaving the problem unsolved.

### Product Fit, Quality, And Scientific Trust

Judge the complete experience, including failure, recovery, scale, permissions, and manual continuation. Check whether people can understand, challenge, and correct what an agent did.

Preserve the depth a specialist task requires. For research, keep the project connected and check provenance, attribution, and visible uncertainty. A researcher must be able to trace a result to its inputs. A person drafting a personal reply should be able to do so without setting up a research project.

### Coherence And Durable Value

Prefer capabilities that compound Scient’s value and strengthen the rest of the product.

Consider how the direction relates to existing project objects, workflows, principles, and future capabilities. Avoid isolated features, repeated special cases, and competing product models that make Scient less understandable or harder to evolve.

Do not import another product’s shape merely because its tooling is attractive.

### Ownership, Dependence, And Separability

Decide what Scient is choosing to own.

Distinguish core Scient value from generic platform functionality. Consider whether Scient should own the capability, rely on an existing foundation, adapt an external idea, or deliberately leave it behind.

Prefer limited, replaceable dependencies when they preserve the desired experience. Accept deeper integration or divergence when the lasting benefit to users justifies the maintenance, compatibility, and ownership costs.

### Timing And Scope

Decide whether the capability is necessary now, valuable later, or not worth owning.

Seek the smallest complete version that preserves Scient’s quality, trust, and intended product direction. Do not reduce scope so far that the result stops solving the real problem.

Consider platform roles such as desktop, web, or mobile only when they materially affect the product decision.

## Long-Term Ownership And Scale

Prefer directions that remain coherent, inspectable, extensible, replaceable, and sustainable as Scient grows.

Consider scale across personal tasks, project complexity, data and history, agents, collaborators, teams, laboratories, institutions, and potentially millions of users. Include technical, economic, operational, and organizational consequences.

Do not overbuild today merely to imitate future scale. Preserve a credible path to that future by avoiding product boundaries, dependencies, and special cases that would require Scient’s core model to be replaced later.

A short-term improvement should not create disproportionate permanent complexity. A foundational decision should be judged by how it shapes the work that follows.

## Recommendation Standard

Compare real alternatives and make a concrete recommendation. Depending on the decision, the right answer may be to build, own, integrate, adapt, rely on an existing foundation, defer, learn without adopting, or reject.

Explain the user outcome, product fit, quality, long-term ownership, timing, and material uncertainty. Include scientific trust and scale where they affect the decision.

Use real evidence without fake precision. Express the recommendation in the lightest form that makes the reasoning and decision understandable.

A strong decision advances Scient’s purpose while preserving quality, coherence, user ownership, and the ability to evolve.
