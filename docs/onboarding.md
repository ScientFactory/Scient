# Collaborator Onboarding

Status: Active
Owner: Yaacov
Created: 2026-07-12
Last updated: 2026-12-29
Purpose: Helps contributors find the repository, decisions and checks relevant to their work.
Doc type: Repo orientation

Scient is a general-purpose agentic workspace. Someone might start with
a quick personal request, a software repository, a course, or a research
project. A person should be able to work directly, delegate, check the
result, and pick up where they left off. Start with the
[product overview](product/PRD.md#product-overview),
[target users](product/PRD.md#target-users), and
[product principles](product/PRD.md#product-principles).

## Where to start

For internal work, follow the [local setup guide](development/local-workspace-setup.md).
The [workspace map](../README.md#related-repositories-and-local-workspace)
shows the independent repositories. Public contributors can work directly
in the relevant public repository without access to private planning files.

| If you are working on… | Start with… |
| --- | --- |
| Product direction or scope | The relevant [requirements](product/PRD.md) and [roadmap](planning/product-roadmap.md). The roadmap describes sequencing. |
| Design | The relevant product journey and [design notes](design/README.md). Check current interactions in the app. |
| Architecture | The affected [architecture decisions](architecture/decisions/README.md) and the code that implements them. |
| Desktop, Help, Agent or website | The owning repository's contributor guide, local instructions and affected code. The [capability map](product/scient-capability-map.md) helps locate related work. |
| Engineering review | The intended behavior and the diff. Consult [quality guidance](quality/README.md) for design trade-offs and test examples. |
| Research or experiments | The [research index](research/README.md) and relevant [lab evidence](../lab/README.md). Check the source and scope of the result. |
| Upstream changes | [Upstream intake](operations/upstream-intake.md) and the appropriate repository's alignment procedure. |
| Planning or documentation | The [documentation map](README.md), the [documentation policy](documentation-policy.md) and the document that owns the decision. |

For agent-assisted work, start with [AGENTS.md](../AGENTS.md) and the
instructions in each affected repository. The [project skills](../skills/README.md)
guide specialized tasks such as product analysis and documentation updates.

## How to judge a source

The accepted PRD describes the intended product. For current behavior,
inspect the owning repository at the relevant version. For example,
[Scient Agent](https://github.com/ScientFactory/scient-agent/blob/main/SCIENT.md)
uses Oh My Pi. Earlier OpenCode investigations record how the team explored
alternatives. External agents remain separate user choices.

Check the [status](documentation-policy.md#status-values) of what you read.
Drafts and proposals are open to change. A placeholder reserves a location.
If sources disagree, identify the decision or factual claim in dispute and
surface it to the owner. Keep working on independent parts of the task.

## Contributing

Agree on the intended outcome and scope. Use the [team contribution protocol](operations/team-contribution-protocol.md)
for review and evidence, and the [GitHub operating model](operations/github-operating-model.md)
for branches, worktrees and delivery. Follow the repository's own commands
and PR template. A change spanning repositories needs a PR in each one and
a clear landing order.
