# Scient Product Requirements Document

Status: Accepted
Owner: Yaacov
Created: 2026-06-27
Last updated: 2026-12-29
Purpose: Defines Scient's product direction, core capabilities, user experience principles, and product constraints.
Doc type: Product truth

Version: v2

Yaacov accepted PRD v2 on 2026-11-28. It supersedes [PRD v1](PRD-v1.md). The
[Desktop comparison](../planning/prd-vs-desktop-review-2026-11-22.md) and
[review synthesis](../planning/prd-candidate-review-synthesis-2026-11-22.md)
record the reasoning behind that revision.

On 2026-12-12 Yaacov amended the [scope](#deferred-scope-and-non-goals)
and [permission default](#researcher-ownership-and-control). Full access
remains the initial default, superseding the bounded default in decision
D1 of the November synthesis.

On 2026-12-29 Yaacov clarified [who Scient serves](#target-users). This
amendment leaves the permission default and dated release assessments
unchanged.

## Document Rules

The PRD defines what Scient should be and why it matters. It should not
define how the product is implemented.

The accepted company, application, native-agent, and external-agent names
live in `scient-product-identity.md`. Scient is the implemented application
identity, and the native Scient agent is implemented (see Chosen Forward
Product Identity).

Implementation plans, package structure, task sequencing, and
framework-specific code patterns do not belong in the PRD. Those belong in
planning, architecture, development, or quality docs.

Open-source adaptation strategy and implementation source choices live
outside the PRD. Current source research belongs in
`docs/research/source-evaluations/open-source-adaptation-map.md`; build
sequencing lives in
`docs/planning/open-source-adaptation-build-strategy.md`; and the accepted
standalone ownership and selective-upstream policy lives in
`docs/architecture/decisions/ADR-0002-standalone-source-ownership-and-upstream-authority.md`.

### Update Policy

Always update the current status of a PRD item when its real product or
implementation state changes.

Update the PRD whenever Scient's product direction changes, including
adding, removing, or materially changing a feature, capability, product
constraint, or user experience principle.

The change that ships or retires a product surface must carry its PRD
status change with it — in the same pull request when the PRD and code live
in one repository, or as a linked Scient-repository change when they do
not. Surface statuses in this document are dated claims, not aspirations.

## Chosen Forward Product Identity

ScientFactory is the company identity. **Scient** is the public name for
both the workspace application and its native first-party agent. OpenCode,
Codex, Claude, Droid, and other independently connected products are
**external agents**.

The native Scient agent (**Scient Agent**) is implemented and integrated in
the app: an owned first-party agent with its own executable, state,
configuration, sign-ins, and updates (source ancestry lives in
architecture documents). Its release availability per platform is a dated
fact tracked under Outstanding Gaps. Shared source ancestry does not merge
identities: Scient Agent and external agents with related sources coexist
as distinct products, and none reads or resumes another's conversations or
credentials.

Architecture and implementation text must qualify **Scient app** and
**Scient agent** whenever the shared name could obscure their separate
responsibilities, state, processes, credentials, or updates. The complete
accepted vocabulary lives in `scient-product-identity.md`.

Repository names are technical ownership labels, not additional product
brands: `ScientFactory/Scient` owns product truth and the scientific
boundary, `ScientFactory/scient-desktop` is the sole source of current
desktop releases, and `ScientFactory/scient-agent` owns the implemented
native Scient agent runtime. Source-foundation and implementation
decisions live in architecture and planning documents rather than this
PRD.

## Product Overview

Scient is a local-first, general-purpose agentic workspace. People can
work directly, ask agents to work for them, and move between the two.
They can start with a question, a file, a repository, or a project. A
quick task should be easy to finish in a conversation with no project.

Chat is a primary way to ask questions, plan, and delegate work to the
native **Scient agent** or a supported external agent, including
OpenCode. People choose what the agent can use, see what it did, and
continue the work themselves. In a project, conversations, files,
decisions, and results should stay connected so people can pick up
where they left off.

## Target Users

Anyone can use Scient for personal or professional work. A developer can
build and maintain software, a lawyer can compare drafts of an agreement,
and a designer can review feedback on a prototype. Each of these is a
reason to choose Scient in its own right.

Scient should offer particular depth in three kinds of work.

- **Scientific and scholarly research.** Support the whole project, from
  the first question through publication. PhD students, postdocs,
  clinician-researchers, academic researchers, research assistants, and
  independent scholars should be able to work alone or with a team,
  laboratory, or institution. They should be able to trace a claim to
  its evidence and a figure to the data, code, and analysis behind it.
- **Academic work and study.** People should be able to prepare a grant
  proposal, teach a course, or learn a subject. Students should be able
  to work through a difficult idea, revisit the relevant moment in a
  lecture, and return to practice it later. Learning is a goal in itself.
- **Everyday personal assistance.** Someone planning a family visit
  should be able to check a personal calendar and draft a reply with
  little setup, even if they never create a project.

The same person may switch tasks many times in a day. Let the task
determine which tools are useful. A developer may rely on pull requests
and a device emulator every day. Someone studying for an exam should
be able to get started without configuring either. Keep the right
account, files, permissions, and history with each task. People should
be able to bring material across deliberately, such as using a research
figure in a lecture.

Scient's surfaces must meet a stated accessibility baseline. Content in
any language and writing direction, including right-to-left and
mixed-direction scientific text, is a first-class case.

## Product Principles

Ownership, access, privacy, recovery, and review apply to everyone
using Scient, including people working without a project. Where a
researcher illustrates a shared principle, the same protection applies
to other users. Research also requires specific guarantees about
evidence, methods, and results.

### Project-Centered Research

Scient should organize scientific work around the research project as the
durable center of work. Notes, protocols, evidence, data, analysis,
figures, manuscripts, memory, agent actions, and collaboration should
belong to one connected project record instead of being scattered across
tools, files, notebooks, and chat threads.

Bibliographic sources have one deliberate exception to project ownership:
a researcher's **Library** is personal and shared across their projects.
A project pins the sources it uses, together with citation keys, project
notes, and a copy of each pinned source's citation details, so the
project remains citeable and understandable without the owner's Library.
The project record — not the Library — remains the center of project
work, and the Library never silently becomes project truth.

### Agentic-First, Workspace-Native, User-Owned

People should be able to delegate a task from a conversation or directly
from the work in front of them. Within the permissions a person grants,
agents should be able to use the relevant materials, run tasks end to
end, and inspect the results. In a research project this includes
sources, evidence, files, code, analyses, figures, drafts, citations,
scientific methods, and artifacts.

Manual work is a core requirement. People must be able to inspect, edit,
correct, and recover important work themselves, including work an agent
started.

Agent activity must be visible in the thread, including for tasks
without a project. In a project, every consequential analysis an agent
runs, file it changes, and record it creates must leave a record in
project-visible history — what ran, where, on which inputs, with what
outcome, and whether the output it saw was truncated — never only in an
agent-private store the product cannot show. Ordinary shell commands
appear in the thread's activity; analysis whose result enters project
work must reach the project's run history, whichever execution path
produced it.

### Traceable Scientific Work

Scient should preserve the relationships that make research trustworthy.
Claims, sources, source passages, extracted evidence, citations, analysis
outputs, figures, tables, manuscript text, and decisions should remain
connected.

The anchor for evidence is the researcher's own wording: a claim is text
in a document, table, or output, and its support attaches at that
wording. Literature support is inspected through the citations on it —
the source, its version, and the passage where one is recorded.
Data-derived claims ("treatment reduced mortality by 14%", "Figure 2
shows…") are supported by references to the results, figures, and tables
behind them. Review findings — including "this needs a citation" — attach
to the wording itself when no citation exists yet. Scient does not
maintain a second, parallel claim database for researchers to keep in
sync with their documents.

When support is missing, weak, uncertain, conflicting, or agent-generated,
Scient should make that visible instead of hiding uncertainty behind
polished output.

Unknown data should stay unknown. Missing metadata, uncertain source
identity, parser failures, low-confidence extraction, ambiguous duplicate
matches, stale analysis outputs, and incomplete citation data should
remain visible instead of being silently converted into
authoritative-looking values.

### Collaboration Is Core, Local-First, And Versioned

Science is inherently collaborative. Collaboration is not a
manuscript-only feature, an optional enterprise layer, or a secondary
mode added after the individual product is complete. Researchers,
collaborators, and agents should be able to work on the same connected
scientific project throughout its lifecycle while preserving attribution,
review, permissions, history, and researcher control.

A researcher working alone can carry a project through the same
lifecycle, review their own work with agent help, and decide when to
invite someone else.

Collaboration is built in sequence, and each layer must be dependable
before the next is promised:

1. **Sharing and continuation** (current): share a conversation by link,
   invite guests into a live thread with explicit chat/agent roles and
   expiry, sync conversations across a researcher's own computers, and
   hand a project to another person as a package or repository.
2. **Project membership and shared review** (next): project membership,
   roles, invitations and revocation, comments, suggestions, assignments,
   and asynchronous review on project objects, with attribution and
   recovery. A collaborator must be able to inspect the exact cited
   passage or result version under review, record their review, and lose
   access without their attribution being erased. Shared project sources
   and annotations are a prerequisite: a reviewer cannot check support
   that lives only in the owner's personal Library.
3. **Organizations and synchronized co-editing** (later): durable
   institutions and nested research groups, and real-time co-editing
   where it strengthens the shared record.

Across all layers: any group of researchers should be able to collaborate
without belonging to the same institution. Affiliation, organization
membership, group membership, and project membership are distinct; a
person may belong to many groups and projects, and organization-wide
roles must not silently grant access to every project.

Scient projects should be locally owned, cloud-mirrored when useful, and
designed for collaborative and versioned research work. Cloud mirroring
should support backup, cross-device continuation, sharing, teamwork, and
collaboration without becoming the only source of truth. The product
must state exactly what its cloud holds and what it does not, and must
not describe project-file mirroring as available until it is.

Scient should work naturally with Git or Git-like versioning for project
history, review, comparison, recovery, and power-user workflows. Git
integration should strengthen transparency and portability, but normal
collaboration and normal project recovery should not require researchers
to manage Git directly — including in plain folders with no repository
at all.

### Connected Research Outputs

Scient should connect research inputs to research outputs. Manuscripts,
reports, figures, tables, exports, and publication artifacts should
remain connected to the sources, evidence, data, analysis, decisions, and
revisions that produced them.

### Open Research Ecosystem

Scient should connect deliberately with useful external research tools,
formats, databases, and services while keeping the Scient-owned project
model at the center.

Researchers should be able to bring work in and send work out through
reference managers, citation formats, scholarly databases, document
formats, data files, code environments, publishing systems, repositories,
cloud drives, and open-science platforms. Mail, calendars, messaging,
drives, and issue trackers can support a project or be where a task
begins and ends. When used in research, integrations should keep the
project record connected.

External tools should act as adapters, engines, projections, import
sources, export targets, or continuation paths. They should not become
the source of truth for Scient's scientific project model.

## Research Project Lifecycle

Scient should support a scientific or scholarly research project from
early formation through publication-ready outputs, preservation, and
future continuation.

The lifecycle is not strictly linear. Researchers often revisit the
question, sources, evidence, methods, data, analysis, figures, and
writing as the project develops. A project may start from a research
question, a literature gap, a clinical or applied problem, an existing
dataset, data gathered before the question is settled, a protocol, a
draft, or a collection of sources. Scient should support multiple entry
points while helping the researcher turn loose material into an organized
project record.

Not every project needs every stage. A literature-heavy review, a
computational project, a thesis chapter, a clinical report, and a
multi-paper PhD project may emphasize different parts of the lifecycle.
The product requirement is that the work remains connected.

### Project Entry And Initialization

Researchers should be able to open an existing local folder without
Scient modifying it, or explicitly initialize a portable Scient project
after previewing the proposed changes. Initialization must be additive,
non-destructive, repeatable, recoverable after interruption, and usable
without Git. Existing user files must not be silently overwritten.

Every initialized project should begin from one small, discipline-neutral
foundation for project orientation, portable agent guidance, and stable
machine identity. Optional starter profiles may later add suggested
structure, instructions, views, or capabilities for different scientific
workflows, but they must remain composable and must not create
incompatible project formats or lock a project to one discipline.

A project is anchored in a folder but may span more than the folder's own
files: multiple repositories inside it, and additional tracked folders
outside it, belong to the same project record. Project paths are
per-machine; the portable project identity travels with the folder.

People should be able to start and finish work without a project.
A scratch conversation uses a per-machine scratch folder. Scratch work
carries no checkpoints or turn diffs unless the scratch folder is set
up as a project. Scient must explain which protections apply and preserve
the work if the person later turns it into a project.

A **thread** is one conversation and its continuing work history, either
in a project or in scratch. People delegate and review work in threads.
The project holds the continuing record for work done there. A **run**
is one bounded piece of agent or compute execution inside a
thread or session. A **checkpoint** is a recovery point for project
files; **rewind** restores one. Product names for screen captures or
other features must not reuse these words for something else.

### 1. Define The Project Direction

Researchers should be able to capture the project's topic, question,
goals, hypotheses, scope, collaborators, constraints, and initial plan.

For structured projects, this may become a protocol, eligibility
criteria, extraction plan, analysis plan, or reporting plan. For
exploratory or data-first projects, it may begin as notes, datasets,
observations, and decisions that become more structured over time.

### 2. Gather And Organize Project Material

Researchers should be able to bring in the materials their work depends
on: papers, references, PDFs, notes, protocols, datasets, code, images,
prior drafts, institutional files, and external project artifacts.

Scient should help organize these materials with metadata, provenance,
search, and links to the project record. Papers a researcher is entitled
to read should be retrievable through open access or their own
institutional access, with the route each PDF arrived by recorded on the
source.

### 3. Read, Annotate, And Make Decisions

Researchers should be able to read sources, annotate important passages,
record interpretations, screen or classify material when needed, and
preserve decisions.

These decisions may include inclusion or exclusion reasons, quality
judgments, method choices, unresolved questions, assumptions, analysis
choices, and writing decisions.

### 4. Build Evidence And Project Knowledge

Scient should help turn reading and project work into reusable
knowledge: annotated passages, extracted values, evidence attached to
citations, notes, decisions, and links between them.

The project should support synthesis, comparison, contradiction tracking,
uncertainty, and source-grounded answers without turning evidence into
opaque chat output.

### 5. Work With Data And Computation

Many research projects require data, code, statistics, or computational
workflows.

Scient should support datasets, scripts, notebooks as portable files,
stateful sessions for common scientific languages, analysis runs,
parameters, methods, outputs, and run history. Agent-executed analysis
must be recorded in the same project-visible history as
researcher-executed analysis. Computational work should connect back to
the project's claims,
figures, tables, manuscript sections, and decisions instead of living in
a separate analysis island.

### 6. Create Figures, Tables, And Artifacts

Researchers should be able to produce and manage outputs of analysis and
interpretation: tables, figures, charts, diagrams, reports, extraction
tables, generated artifacts, and visual plans.

These outputs should remain connected to the sources, data, analysis,
evidence, decisions, and manuscript text that use them.

### 7. Write And Revise Research Outputs

Scient should support drafting and revising manuscripts, reports, thesis
sections, grant-supported arguments, protocols, and other scholarly
outputs.

Writing should connect to citations, evidence, claims, figures, tables,
comments, and revision history. Researchers should be able to work at
both focused section level and whole-document level when needed.

### 8. Export, Publish, Preserve, And Continue

Researchers should be able to turn project work into durable outputs:
manuscripts, reports, figures, tables, data packages, citation files,
publication artifacts, deposits, and archives. Two exports are distinct
and must be named distinctly: a **Library package** carries a project's
linked sources, files, and annotations; a **project handoff** carries the
whole project — a manifest of included files and dependencies, explicit
omissions, and a restore check that proves it reopens on a second
machine with the same bibliography and project state.

A finished project must remain understandable after the original
researcher, machine, credentials, and Scient installation are gone:
archival exports use open, documented formats whose key relationships
(source → result → figure → text) survive without Scient, and carry
fixity information that lets an archivist verify them.

Project and Library formats are versioned. Scient must open projects
written by earlier versions, migrate them only with a preserved pre-move
copy and a visible receipt, and never strand a researcher's data in a
format the current app cannot read.

Exported or deposited work should preserve enough provenance for
researchers to understand what produced it. A Scient project should
remain useful for revisions, follow-up papers, future grants, related
analyses, and long-term scholarly memory.

### Cross-Cutting Lifecycle Work

Across the lifecycle, advisors, coauthors, assistants, analysts,
librarians, reviewers, and agents may all contribute to the same project
over time.

Scient should keep those contributions attributable and folded into the
project record instead of scattering decisions across email, chat,
documents, notebooks, and disconnected files.

## Core Project Workspace Requirements

A Scient project should keep related work together, whether it spans a
codebase, course materials, client files, or a scientific study. The
research requirements below apply where the work calls for them.

These requirements describe what the workspace must make possible across
the project. They do not define database objects, app pages,
implementation architecture, or a complete feature list.

### Unified Project Context

The workspace should keep research materials, data, code, notes,
decisions, analysis work, writing, citations, agent work, collaboration,
and outputs in one connected project context.

A project may begin from a question, dataset, draft, protocol, paper
collection, clinical problem, or loose early material. The workspace
should help that material become more organized, traceable, and useful
over time.

### Project Orientation

Researchers should be able to understand the state of the project without
reconstructing it from scattered files or chat history.

The workspace should make it clear what exists, what changed, what needs
attention, what is uncertain, what is blocked, what Scient or the
selected external agent is doing, and what outputs or decisions may need
review — in one project-level view, not only inside individual panels.

Project state should be explicit where it affects trust or continuation,
including local-only, syncing, conflicted, failed, stale, waiting for
approval, blocked, and recoverable states.

### Agentic Project Work

Agents should work inside the same project workspace the researcher uses,
with access to the project's materials, history, decisions, current
state, and goals.

When an agent extracts evidence, edits text, runs analysis, creates a
figure, updates citations, or proposes a change, that work should land in
the relevant project area rather than remaining hidden in chat.

### Researcher Ownership And Control

Researcher control is the reliability layer for agentic work. Researchers
must be able to inspect agent-assisted work, understand how it affects
the project, correct it directly, continue from it, or restore earlier
states when needed.

Manual work is not a fallback for failed automation. It is a first-class
reliability surface for reading, organizing, writing, evidence review,
analysis review, citation editing, figure correction, and final
ownership of scientific outputs.

Full access is the initial default for new threads unless institutional
policy limits the available modes. Researchers can choose more supervision
and change their defaults. Show the effective mode and honor it throughout
the work. In Full access, let agents carry out the requested work without
additional Scient approval prompts. Make changes easy to inspect and
recover. Recovery support is independent of permission to act.

### Connected Research Material

Sources, PDFs, references, notes, datasets, scripts, extracted evidence,
citations, figures, tables, drafts, and outputs should not live as
isolated project fragments.

Researchers and agents should be able to move across the project: from a
manuscript claim to its support, from a figure to the data or analysis
behind it, from a citation to the source material, and from a decision to
the context that produced it.

### Traceable Scientific Reasoning

The workspace should preserve the reasoning behind the research:
assumptions, interpretations, evidence judgments, methodological choices,
analysis choices, unresolved questions, uncertainty, and conflicts.

When support is missing, weak, disputed, stale, or agent-generated, the
workspace should make that visible enough for a researcher to inspect and
challenge it.

### Data, Code, Analysis, And Artifact Continuity

Datasets, scripts, notebooks, parameters, analysis runs, generated
tables, figures, reports, and other artifacts should stay connected to
the claims, manuscript sections, evidence, and decisions they support. A
result that matters must be identifiable later: what code, inputs,
parameters, and environment produced it, and what superseded it.

When upstream data, code, methods, or evidence change, the workspace
should help identify outputs that may need review or regeneration, and
say plainly when it cannot tell. A result must never present as current
on the strength of an unchanged source file alone when its data or
parameters may have moved.

### Collaborative Research Work

Collaboration follows the sequence and boundaries of the collaboration
principle. At every layer, contributions remain attributable, concurrent
work produces understandable conflict, review, and recovery states, and
access can be revoked without damaging the project. Ownership transfer,
affiliation changes, member departure, and institutional handoff should
preserve the continuity of authorized project work.

Inviting a guest to use an agent in a thread extends the owner's own
machine, files, and accounts to that guest's requests. That power must
be named as such wherever it is offered.

### History, Review, And Recovery

Meaningful changes by researchers, collaborators, agents, tools, and
analysis runs should leave enough history to inspect what changed, who or
what changed it, compare versions, recover earlier states, and continue
work confidently — for Library material and documents as much as for
code. Recovery must work in a plain folder without Git, not only in
repositories; where a stronger recovery path exists for repositories,
the product must say which guarantee applies to the open project. The
full contract is under Provenance, Versioning, Recovery, And
Auditability.

### Portability And External Continuation

The workspace should remain useful outside a single cloud service, model
provider, or external integration.

Researchers should be able to bring materials in, send outputs out,
preserve project records, and continue the research through external
tools, repositories, publication systems, or archives when needed.
Conversations, too, are portable: exportable, shareable by link with
private details withheld, and continuable on another computer or with
another agent without losing their history.

## Core Product Surfaces

People should be able to find the tools they need for the task at hand.
The surface names below describe responsibilities and leave the layout,
data model, and implementation open.

The inventory below reflects the earlier focus on research. It groups
voice and scheduling with research code, describes developer tools as
optional, and lists the order of services in Discover as a gap. Revisit
those judgments against the [broader audience](#target-users) before
using them to decide defaults or priorities.

Status is as of 2026-11-22 (scient-desktop `origin/main` `c7bbc046`),
judged against each row's own responsibility text: **Shipped** = usable
today substantially as the row describes; **Partial** = usable, with a
part of the row's responsibility missing (named under Outstanding Gaps);
**Planned** = required here, not yet a surface. Beta and experimental
labels follow the app's own.

| Surface | Status | Product responsibility |
|---|---|---|
| Project Home | Planned | Orient the researcher to project status, recent changes, open tasks, blocked work, stale outputs, collaborator activity, agent activity, review needs, and next actions. |
| Scient And Connected-Agent Chat | Partial | The primary conversational surface for working with Scient or a selected external agent: asking questions, planning, delegating, discussing project context, and turning conversation into durable project changes. Project-native, task-aware, and context-receipted. Scient and external agents remain visibly distinct choices. Rich scientific rendering (math, diagrams, charts, images) is part of this surface. |
| Project Direction And Protocol | Partial | Capture topic, question, goals, hypotheses, scope, criteria, methods, analysis plan, reporting plan, milestones, and decision history. |
| Source Library And Reader | Shipped | The researcher's personal Library plus per-project pins: sources, PDFs, references, metadata, duplicate-safe import with receipts, reading, annotations bound to passages, source detail, and backlinks from the project's citing Markdown and LaTeX documents. |
| Evidence And Citation Support | Partial | Screening, evidence attached where claims are worded, support/quality judgments, contradictions, uncertainty, extraction tables, and unsupported-claim diagnostics in the documents where claims live. |
| Synthesis Surface | Partial | Project-grounded Q&A, comparisons, gaps, conflicts, uncertainty, and saving useful synthesis into notes, evidence, decisions, or draft material. |
| Draft And Manuscript Workspace | Partial | Manual and agent-assisted writing with citations and a managed bibliography, document builds, and continuation in external editors; support diagnostics, comments and suggestions, and structured publication metadata. |
| Data And Analysis Workbench | Partial | Datasets, data tables, scripts, notebooks as files, stateful multi-language sessions agents can join, runs, results, result identity, run comparison, and stale propagation. |
| Figures, Tables, And Artifacts | Partial | Generated and editable tables, figures, charts, and diagrams, in chat and saved to the project, each with a managed record: caption, producing run, manuscript usage, export readiness. |
| Agent Runs And Review | Partial | Delegated tasks, activity and work logs, context receipts, diffs, approvals, researcher review of consequential changes, failures, retries, checkpoints and rewind. |
| Memory, History, And Decisions | Partial | Per-object version history, undo, change feeds, and an inspectable project memory and decisions record. |
| Collaboration And Mobile Continuation | Partial | Conversation share links, thread guest sharing with roles and expiry (beta), cross-computer continuation, reading from a phone browser, project membership, comments and assignments, mobile notifications, organizations, and co-editing — in the sequence of the collaboration principle. |
| Browser And Paper Retrieval | Shipped | A workspace browser with the researcher's own sign-ins: save pages and passages to the Library, retrieve entitled PDFs via open access or institutional access, and let agents work in visible tabs under the same permissions. |
| Skills And Guided Procedures | Shipped | Reusable, inspectable agent guidance — built-in, personal, project-owned, and add-on — for scientific procedures (reference review, systematic reviews, statistics checks) and product workflows. Skills guide agents; they do not replace durable product records where the PRD requires them. |
| Extensions And Connectors | Partial | Connected services and plugin bundles — scholarly sources and general-purpose services alike — with per-environment and per-project enablement, delivery visible to the researcher, the receiving service and acting account shown before data leaves, and an explicit, provenance-keeping step before connector material becomes project evidence. |
| Accounts, Secrets, And Access | Partial | The researcher's sign-ins, API keys, institutional access, and secret stores. Values never enter agent transcripts or prompts; every delivery to agents, local connectors, or other computers is visible, scoped, and revocable; institutional policy can bound it. |
| Remote Environments And Scient Connect | Shipped | Run project work on another of the researcher's machines (direct, SSH, or relayed), with per-machine identity, updates, reachability, and transport path made explicit. Execution authority is always the machine that runs the work. |
| Scient Cloud | Shipped | Conversation sync, read-anywhere access, encrypted share links, and continue-on-another-computer, with exactly what is uploaded stated. Project-file mirroring is not part of this surface and must not be implied. |
| Research-Code Surfaces (Terminal, Local Source Control, Scheduled Tasks, Voice) | Shipped | The working substrate for computational projects and delegated work: terminals, repositories and version history, scheduled agent tasks, dictation and voice — under the same permission and activity contract as the rest of the workspace, with the recovery guarantee that applies stated. |
| Developer-Platform Extensions (Pull Requests and Issues, Devices, Computer Use) | Partial | Optional tools for projects that need them: hosted pull requests and issues, device emulators, and agent computer use. Off the default research path; computer use is off until turned on and governed by the thread's mode and institutional policy like any other capability. |
| Settings, Integrations, And Export | Partial | Project and app configuration, citation formats, import/export paths, Library packages, whole-project handoff, archives, repository deposit, cloud state, and portability controls. |

### Outstanding Gaps (dated 2026-11-22)

This list is the only place outside the table where current product state
is recorded. Remove an item in the change that closes it.

- **Project Home:** "Home" opens a new-thread composer; orientation
  ingredients live in separate panels.
- **Chat:** no context receipts.
- **Direction and protocol:** project orientation and guidance documents
  only; no structured protocol records.
- **Evidence:** screening with PRISMA accounting and logged searches ship.
  Support review is skill-guided agent work in chat with no durable
  record; extraction tables, evidence grading, the evidence-linked versus
  auxiliary citation distinction, and in-editor diagnostics are absent.
  Backlinks skip Word documents and notebooks.
- **Synthesis:** Compare is experimental and writes an agent-drafted
  Markdown file; no durable synthesis records.
- **Manuscript:** no comments or suggestions in Scient's editors; no
  structured publication metadata. Word is an export and check target and
  Overleaf a two-way continuation path; neither is replaced.
- **Analysis:** runs record exact code and outcomes but not structured
  inputs or parameters; staleness follows the source file only;
  rerunnable result capsules exist for one runtime's batch runs. Agents
  use their own session unless asked to join the researcher's, and Scient
  Agent's built-in code evaluation leaves no Compute record.
- **Artifacts:** no managed figure/table record.
- **Agent review:** ordinary file edits land directly under the thread's
  mode; plan proposals, diffs, attributed and undoable Library changes,
  and checkpoint rewind are the shipped parts of the lifecycle.
  Checkpoints and rewind cover Git repositories only; plain folders and
  files outside repositories have no recovery point.
- **Mode support:** Scient Agent supports only Full access and has
  computer control on by default.
- **Memory:** no project memory or decisions record; conversation
  handoffs are budgeted selections of real history.
- **Collaboration:** guest links are beta and need a reachable Connect
  host; no project membership; no mobile app is published and no push
  service runs.
- **Extensions:** Discover opens with general-purpose services before
  scholarly ones.
- **Accounts:** newly added accounts start Allowed; browser sign-ins are
  copied to connected computers by default; the Secrets settings page is
  in preview.
- **Outside agents** (rechecked 2026-11-28): an environment-level grant
  can let an agent read across projects and access the personal Library.
  Supervised and higher modes can steer threads in every project and
  change the Library. Workflow runs use their own modes. Starting or
  controlling a run requires Full access or the highest mode allowed by
  institutional policy.
  [Desktop Help at the reviewed revision](https://github.com/ScientFactory/scient-desktop/blob/981b5b9e221416fb1213901c194badc5cdc2f77e/docs/user/outside-agents.md#what-outside-agents-can-call).
- **Scient Cloud:** sync uploads messages, work logs, reasoning, and
  attachments up to 25 MB, under a service-held key; share-link redaction
  is a reviewable default the sender can reverse; work an offline
  computer continued diverges like a fork.
- **Scient Connect:** relayed traffic is decrypted at the tunnel
  provider's edge.
- **Telemetry:** off only by environment variable or managed policy.
- **Outbound lookups:** the weekly retraction check and background
  topic/study-design lookups have no off switch.
- **Model access:** no Scient-sold model access; onboarding can be
  skipped, and local models are detected automatically for Scient Agent.
- **Scient Agent:** setup reports no release until a qualified release is
  published for the platform; a local build can be used meanwhile.
- **Export:** "project package" today is a Library package; no
  whole-project handoff with a restore check; no repository deposit.

Every important project object or change should have an obvious place to
inspect it. Researchers should be able to find where a change landed and
what related project material it affects.

Core product surfaces should remain connected by project-wide search,
navigation, backlinks, status indicators, object-aware actions, and
Scient or external-agent chat. A researcher should be able to move from
an output to the material that produced it, from a claim to its support,
from agent work to the affected artifacts, and from a changed source or
analysis to the project areas that may need review.

Scient should maintain stable product vocabulary for durable project
records and relationships without turning the PRD into a database schema.
Important records include the project, thread, protocol, source, file,
annotated passage, screening decision, citation occurrence and its
recorded support, dataset, analysis run and result, figure, table,
manuscript, citation, note, agent run, proposed change, memory entry,
decision, collaborator or guest, extraction record, evidence grade,
review finding, and export or deposit record. A **claim** is wording in a
document or output, not a separate record.

## Primary Product Journeys

These journeys are not roadmap phases or implementation slices. They
describe the core flows Scient must make coherent across product
surfaces.

- Finish a personal request in a conversation without a project. If the
  request is to draft a reply, leave it ready for the person to send.
- Open an existing repository, fix a failing test with an agent, and
  review the change and test result together.
- Study a lecture, check an explanation against the relevant slide, and
  resume practice later.
- Switch from a client document to a personal task and back. Resume the
  right draft without bringing client material into the personal task.
- Start a project from a question, files, sources, dataset, protocol, or
  draft, or turn scratch work into a project.
- Use Scient or external-agent chat to ask questions, plan work, delegate
  tasks, and create reviewable project changes.
- Import sources, preserve source identity, retrieve entitled PDFs, and
  read or annotate source material.
- Screen, compare, and evaluate sources, and inspect what supports a
  cited sentence.
- Extract a value from a source passage into a reviewable table cell that
  links back to the passage.
- Ask grounded questions and save synthesis into project records.
- Write a cited section with visible evidence support.
- Run analysis, connect results to figures, tables, claims, and
  manuscript sections, and rerun it from the recorded inputs. Share
  the result and rerun instructions when useful.
- Review agent-proposed changes, accept or reject them, and recover from
  mistakes.
- Invite an external reviewer to a piece of work, let them review it
  asynchronously, and revoke their access with their attribution intact.
- Share a conversation, invite a guest into a thread, continue work on
  another computer, export, archive, or continue the project externally.

## Source, Evidence, Claims, And Scientific Trust

Scient should make scientific support inspectable. Sources, annotated
passages, citations, analysis outputs, figures, tables, and
agent-generated material should remain connected so researchers can
understand why a statement exists, what supports it, what weakens it, and
what still needs review.

This trust layer is not only for formal systematic reviews. It should
support ordinary research reading, exploratory synthesis, clinical or
applied reports, computational projects, thesis work, manuscripts, and
grant or proposal arguments whenever the project depends on sources,
evidence, or claims.

Scient should support literature review and evidence synthesis workflows,
including source discovery, screening, extraction, evidence-strength or
quality appraisal, methodological review where relevant, and synthesis of
supported, conflicting, weak, or uncertain findings.

### Source Records And Reading

Researchers should be able to discover, import, deduplicate, normalize,
read, annotate, and organize scholarly and project sources. Source
records should preserve enough metadata and provenance to support
citation, later review, export, and recovery.

Sources live in the researcher's personal Library, shared across their
projects on one computer; each project pins the sources it uses with
citation keys, project notes, and a copy of citation details sufficient
to rebuild the same bibliography elsewhere. PDFs, highlights, and
personal notes are Library material, not project-folder material, unless
the researcher keeps a project's sources in its folder or exports a
Library package. Because passage highlights are where evidence is
anchored, the Library's per-computer nature is a project-evidence risk,
not only a convenience limit: while Libraries do not sync, the product
must say which computer's Library is in use and make backup, restore,
and packages the explicit portability path.

Source import should be duplicate-safe. Scient should distinguish new
sources, strong duplicates, and possible duplicates; preserve identity
confidence where useful; require researcher review for ambiguous matches;
and provide import receipts explaining what was added, merged, skipped,
repaired, or left unresolved. A merge must never let one paper silently
stand in for another, and must be undoable.

When sources are found through database search, API search, imported
query results, or external search strategies, Scient should preserve
enough search provenance for researchers to understand where the source
set came from and how it could be reviewed or reproduced.

When Scient parses PDFs, documents, tables, figures, citation contexts,
or other source material, the result should remain connected to exact
source passages where possible. Parser confidence, missing material,
unsupported structure, and extraction failures should be visible enough
for researchers and agents to avoid treating uncertain source material
as settled fact. Current limits must be stated where they bite: passage
anchoring and highlighting require a usable text layer, and scanned or
generated PDFs without one are visibly lesser citizens, not silently
equal ones.

Editorial status is part of source trust: retractions, corrections, and
expressions of concern affecting a source — and the places the project
relies on it — should be surfaced, with any background checking and its
outbound data sources named in the product and switchable off.

### Source Detail And Backlinks

Each important source or study should have an inspectable detail view or
equivalent surface showing its metadata, files, annotations, screening
decisions, quality judgments, linked notes, citations, draft usage,
related figures or analysis, unresolved issues, and agent work.

Researchers should be able to move from a source to every project place
that uses it, and from a citation, note, figure, or draft passage back to
the relevant source support — to the cited page or passage when the
citation records one.

### Screening, Extraction, And Evidence Tables

Scient should support researcher-controlled screening and classification
when a project requires it. Inclusion and exclusion decisions should
preserve reasons, criteria, reviewer attribution where relevant, and
enough accounting to support reporting needs such as PRISMA-style counts
when appropriate. Logged searches (database, exact string, date, result
count) are part of that accounting.

Scient should support extraction schemas, extraction tables, extracted
values, and evidence records. Extracted values and table cells
should link back to their source support, carry enough context to be
reviewed, and remain exportable for analysis, reporting, or external
continuation.

Agents may suggest screening decisions, extracted values, evidence links,
or table updates, but high-impact evidence work must remain reviewable,
correctable, attributable, and recoverable. Agent screening is not an
independent second reviewer, and the product must not present it as one.

### Claims And Citation Support

A claim is wording in a note, synthesis, manuscript, report, figure,
table, or other project output. Claims are supported — or not — through
what is attached to that wording: citations for literature, references
to results, figures, and tables for data. Scient should let a researcher
select the wording and inspect, in one step, its recorded support: the
source and version or the result version, the passage where one is
recorded, who or what added it, and what was actually checked.

Support review must be durable. When Scient or an agent checks whether a
cited work supports its sentence, finds a missing citation, or flags
contrary evidence, the outcome belongs in the project record — bound to
the citation occurrence and source version when there is one, and to the
wording itself when there is not. After an edit, a finding whose anchor
can no longer be confirmed becomes visibly stale or unresolved; it never
silently moves to other wording or disappears.

Scient should make unsupported, weakly supported, conflicting, uncertain,
stale, or agent-generated claims visible in the surfaces where the
wording lives. When evidence quality, risk of bias, study limitations,
methodological concerns, or contradictory findings matter to the
workflow, Scient should preserve those judgments alongside the citations
and wording they affect.

Scient should distinguish evidence-linked citations from auxiliary
citations. Evidence-linked citations support, weaken, contradict, or
contextualize claims through source and passage links. Auxiliary
citations are legitimate for background, methods, guidelines,
definitions, or context, but they should not silently satisfy
evidence-support diagnostics.

### Evidence-Grounded Synthesis

Scient should support project Q&A and synthesis grounded in project
material. Answers should show their support, identify gaps or conflicts,
and distinguish source-grounded statements from inference, speculation,
or agent-generated language. "Not reported", "could not assess", and
"not checked" must stay distinct from one another and from a negative
finding.

Useful synthesis should be able to become durable project work: notes,
recorded citation support, draft material, decisions, unresolved
questions, or review tasks. It should not remain trapped in opaque chat
history when it affects the research record.

## Data, Code, Analysis, Figures, And Artifacts

Scient should support the data, computation, and artifact work needed for
real research projects without becoming only a notebook app, statistics
package, workflow platform, or figure editor. The product requirement is
continuity: datasets, code, methods, runs, results, tables, figures,
captions, claims, and manuscript sections should stay connected.

This is first-class product scope because many research projects depend
on data and computation as much as literature. Scient should let
researchers and agents work with analysis material while preserving
enough provenance, reviewability, and recovery to make outputs
scientifically trustworthy.

### Data, Tables, And Project Artifacts

Researchers should be able to bring datasets, data tables, images,
intermediate outputs, generated files, reports, figures, and other
artifacts into the project, and inspect tabular data directly. These
materials should have useful metadata, provenance, version awareness,
and links to the project questions, sources, methods, analyses, claims,
and outputs they affect.

Scient should distinguish durable research artifacts from temporary
files. Important artifacts should be easy to inspect, reuse, cite within
the project, export, archive, and recover.

### Code, Notebooks, And Analysis Runs

Scient should support scripts, notebooks kept as portable notebook
files, permitted local code execution in stateful sessions, analysis
parameters, method notes, run logs, generated outputs, and run history.
Agents may join a researcher's session or use their own, and may run
analysis through any execution path the project allows; whatever the
path, a consequential agent analysis run is recorded in project-visible
run history and attributed as an agent run. Whether sessions are shared
is a product choice per workflow; whether the run is recorded is not.

Researchers should be able to understand what was run, which inputs were
used, what assumptions or methods were applied, what outputs were
produced, and which later project materials depend on those outputs.
Exact submitted code and run outcomes are the floor, not the ceiling:
durable results require structured input, parameter, and environment
records.

When needed for reproducibility, Scient should capture environment or
dependency information at the product level without requiring one
specific runtime, notebook format, package manager, workflow engine, or
execution architecture. An environment fingerprint is provenance, not
proof of reproducibility, and must not be presented as verification.

Execution trust must be explicit: scientific code runs with the
authority of the environment that runs it and is not sandboxed, unless a
specific surface provides and names a sandbox. That fact belongs in the
product wherever code — the researcher's or an agent's — can be run,
including on remote environments.

### Results, Methods, And Stale Outputs

Analysis results should connect to the data, code, parameters, methods,
evidence, tables, figures, claims, captions, and manuscript sections
that depend on them. Researchers should be able to compare relevant runs
and understand which outputs are current, which supersede which, and to
hand a result to a colleague as a rerunnable package whose rerun an
independent person can check.

When a project commits to a confirmatory analysis plan, Scient should be
able to record that commitment before the relevant data is analyzed and
keep the count of analyses run against it, so a reported result can be
labeled confirmatory or exploratory honestly — however many runs people,
agents, or scheduled jobs made on the way.

When upstream data, code, parameters, methods, source evidence, or
extraction tables change, Scient should help identify results, tables,
figures, claims, captions, and manuscript sections that may be stale or
need review — distinguishing known, heuristic, and unknown dependencies
instead of implying completeness. Notebook-cell staleness hints are
hints, and must be presented as such.

Later product depth may include statistical helpers, method-assumption
checks, meta-analysis helpers, larger workflow or pipeline support, and
domain-specific analysis adapters where the project requires them.
Domain depth (for example field-specific data viewers or managed
computational-biology stacks) is chosen deliberately per audience, not
accumulated by default.

### Figures, Tables, And Visual Work

Scient should support publication-oriented tables, static computational
figures, interactive figures, editable chart specifications, diagrams,
graph visuals, visual plans, and editable scientific visuals.

These outputs should remain connected to their underlying data, code,
analysis, evidence, source material, captions, claims, manuscript usage,
and revision history.

Researchers should be able to inspect how a figure or table was
produced, distinguish generated content from manual edits, update
outputs when upstream material changes, and export artifacts in forms
useful for manuscripts, reports, presentations, repositories, or
external editing.

### Agent-Assisted Analysis And Artifact Work

Agents may help clean data, write or revise code, run permitted analyses,
summarize results, generate tables, create figures, flag stale outputs,
suggest methods, and propose artifact updates.

Agent-assisted analysis work should leave bounded tasks, logs, outputs,
and recovery points. High-impact changes to data, code, results, tables,
figures, captions, or manuscript-linked outputs should land as proposed
or inspectable project changes, not as unreviewed chat output. An agent
must not present a result as reviewed when it has seen only a capped or
partial view of it; partial views must be labeled where they occur.

## Manuscript, Publishing, And Research Outputs

Scient should support serious scholarly writing, not only generated draft
text. Researchers should be able to draft, revise, comment, cite,
structure, adapt, export, and reconcile research outputs while keeping
claims connected to sources, evidence, data, analysis, figures, tables,
and decisions.

The writing surface should support focused section-level work and
whole-document work. Manuscripts, reports, thesis chapters, grant or
proposal sections, protocols, and publication artifacts should be
editable by researchers directly and assistable by agents through
reviewable suggestions. Formats Scient edits natively and editors it
continues into are both legitimate; a continuation path must handle
conflicts explicitly and must not be presented as a replacement for the
external editor.

Citations, bibliographies, citation-support diagnostics, comments,
suggestions, cross-references, figures, tables, and publication
requirements should remain part of the same project record. Exported
documents should be outputs of the project, not detached files that
sever provenance. Document build state — producing, current, stale,
failed — must be visible, and a failed build must never silently promote
output.

Scient should own structured references, citation rendering, bibliography
generation, metadata repair, style validation, locators, citation
diagnostics, and cited-versus-uncited visibility. Models may propose
citation intent, but model-written reference text should not become
canonical citation state: an identifier that fails registry verification
is refused, each source shows whether its identifier was verified, not
yet checked, or missing, and rendered references are derived from
structured records, never stored as the record.

Manuscripts should preserve meaningful publication metadata, including
title, authors, affiliations, funding, conflicts, ethics, registration,
data and code availability, journal profile, and reporting profile where
relevant.

Journals and funders increasingly require authors to disclose how AI was
used. Scient should let the corresponding author produce a disclosure for
a specific submitted version from the recorded agent contributions —
which agents and models did what, and what a person verified — combined
with coauthors' declarations of work done elsewhere, with gaps marked as
gaps rather than read as a complete account.

Scient should support import, export, and reconciliation with external
writing and publishing tools where researchers already work — including
reference-manager fields embedded in Word documents. The PRD should not
require one editor engine, export format, typesetting system, or
submission workflow as the product core.

Manuscript import and reconciliation should be honest about fidelity.
Scient should report which content, citations, cross-references,
figures, tables, metadata, comments, or formatting were preserved,
downgraded, unresolved, or lost — in export dialogs as well as import
receipts.

## Agent Delegation, Review, And Safe Automation

The Scient agent is the product's native first-party agent and the
default agent in the app. External agents such as OMP, OpenCode, Codex,
Claude, Droid, and other supported products remain separate user choices;
selecting or updating Scient must not silently replace, redirect, or
consume the identity, configuration, subscription, credentials, or
sessions of an external agent. Scient and every supported external agent
must be able to coexist as distinct products regardless of shared source
or protocol ancestry.

Scient and supported external agents should work within the scope of the
task, whether it starts in a conversation or a project. In a research
project they should work alongside researchers in the same workspace and
organize sources, extract evidence, write and edit files, revise drafts,
write and run code, run permitted local tools, create analyses and
figures, update citations, identify gaps, prepare artifacts, and assist
with scientific or methodological knowledge.

Agent work should be object-scoped and context-aware. A researcher should
be able to delegate from a source, evidence table, manuscript section,
dataset, analysis run, figure, citation, note, or project task, and
Scient should capture the relevant project context for that work.

Context capture should be visible. When a researcher sends project
material to an agent, Scient should show a context receipt describing
which sources, selections, notes, figures, draft sections, analyses,
tasks, or workspace state are attached. Scient should avoid
invisible prompt stuffing that affects agent behavior without giving the
researcher a way to inspect what context was used. Where the platform
already records what was delivered (for example connector delivery),
that record should be user-visible in the same spirit.

Agent outputs should land as reviewable project changes. The researcher
can see what changed, compare versions, correct or undo edits, and decide
what to rely on. For changes to evidence, data, results, or manuscript
text, Scient preserves the review status and who checked or accepted the
change, regardless of file format. A recovery point records what can be
restored. When the researcher delegates review, an agent can check its
own work or another agent can review it independently. The findings
stay with the work so the researcher can see what was checked. The
researcher can also review the work directly or invite a collaborator.

Durable agent runs should preserve what was asked, what context was
used, what actions were taken, what changed, what failed, what is
waiting for approval, and what can resume or roll back. Delegated and
background work, including subagents, inherits the same attribution,
stopping, and recovery contract as foreground work.

The [thread's permission mode](#researcher-ownership-and-control) applies
to foreground, delegated, and background work. Distinguish automatic
review by a model from human supervision. When a provider cannot honor
the selected mode, explain the limitation and offer compatible options
before work starts.

Unattended work needs bounds a researcher can set before it starts:
spending, run counts, and time limits per thread, scheduled task, or
project, with a hard stop that halts it. Spend is attributable to the
project (and, where the researcher records one, the grant) that incurred
it.

Computer use — an agent seeing and operating other applications — is off
until the researcher turns it on, and then works under the same
permission contract: visible in activity, governed by the thread's mode,
and switchable off per provider and by institutional policy. It must
never be silent.

Agents outside Scient act only within the access mode and project scope a
researcher grants them; a thread they start or steer cannot run with more
permission than the mode chosen for them, and capabilities that require
an in-Scient caller stay unavailable to them.

Agents, integrations, collaborators, and local tools should stay within
their granted authority. For consequential changes, record what happened,
who acted, what was checked, and what can be restored. Review can be
delegated and does not require a separate approval step.

Reusable agent know-how ships as skills: inspectable guidance that
researchers can enable per project, write themselves, or receive in
plugin bundles. Skills are how reviewed scientific procedures reach
agents; where a procedure's output must be a durable record (screening
decisions, support checks, run records), the skill must write through
the product's tools so the record, not the chat, is the outcome.

The PRD should define the user/product contract for safe automation, not
runtime architecture, model routing internals, executor storage, or
external connector design.

## Model Access, Choice, And Routing

Agent choice, access source, provider, and model are different product
decisions. A researcher may choose Scient or an external agent, then use
the access and model choices that execution target legitimately
supports. Scient must not describe an external agent subscription as
though it were a model provider credential, or describe a model choice
as though it selected an agent, and must not say an agent supplies
models. "Provider" may label the list of connections in navigation,
defined where it appears; wherever a researcher picks a tool or inspects
cost or data destinations, the agent, the account or endpoint, and the
model are shown separately. Before work starts, the researcher can see
all three.

Scient supports these ways to access models:

- connect a supported official provider account or subscription where the
  provider permits that use;
- bring a user-owned provider API key, with provider usage billed
  directly to the user;
- attach a custom compatible endpoint (for example an institutional or
  self-hosted gateway), with keys handled as secrets, never as agent
  environment state; and
- run local models on the researcher's own machine.

Onboarding and product copy must keep every supported path visible — not
only subscription sign-in — including a usable path for a researcher with
no paid subscription, and must not imply Scient itself sells model
access unless it does. Whether Scient ever sells model access is a
commercial decision outside this PRD; if it does, that offer is one more
access path under the same visibility rules. "Scient-managed" names
Scient-installed runtimes and environments; it must not be reused for
model billing.

Where Scient installs or updates an agent runtime on the researcher's
behalf, the copy is private, verified before activation, and removable
without touching system installations or credentials. Runtime actions
always apply to the machine running the work, never silently to the
machine showing the UI.

Provider-connected and bring-your-own-key access should expose the models
Scient can support through that provider.

Manual model choice should remain available. Scient should later offer
automatic task routing that selects the most cost-efficient eligible
model expected to meet the task's scientific-quality, capability,
privacy, tool, reliability, and latency requirements. Automatic choices
and fallbacks must remain visible, explainable, and subject to researcher
or project controls. Automatic selection of default models for writing
tasks (titles, commit text) is not task routing and must not be
described as cost- or quality-optimized.

Commercial options, rollout order, model selection, provider contracts,
and routing architecture belong in planning, research, and architecture
documents rather than this PRD.

## Project Memory And Continuity

Scient should maintain inspectable project memory so work can continue
across sessions, collaborators, and agent runs. Project memory should
include project direction, protocol decisions, source judgments,
extraction choices, writing preferences, analysis decisions, unresolved
questions, collaborator decisions, and prior agent work. A conversation
handoff is a budgeted selection of real history, never an agent-written
summary standing in for it.

Memory should be useful, editable, and challengeable. Researchers should
be able to inspect, correct, pin, forget, distrust, or update remembered
context when it is stale, wrong, incomplete, or no longer relevant.

Memory should carry enough trust metadata to be evaluated, including
source, authority, confidence, freshness, conflict or staleness state,
and whether it was pinned, archived, forgotten, or superseded. Summaries
may help navigation and continuation, but summaries are not canonical
memory when they obscure the underlying project record.

Project memory should strengthen continuity without becoming opaque
authority. Agents may use memory to work more effectively, but
memory-driven behavior should remain understandable and recoverable when
it affects project work. Memory written by one agent must not become
established fact for another merely by being remembered: Scient should
show whether an entry's support ends in a primary source, data, or a
person's judgment, or only in other agent output.

## Local-First Ownership, Collaboration, And Mobile Continuation

Scient projects should be locally owned and durable, with cloud
mirroring used where helpful for backup, cross-device continuation,
sharing, teamwork, and collaboration. Cloud services should extend the
project workspace without becoming the only source of truth.

Conversation sync carries a conversation between the researcher's own
computers one owner at a time. Before sync is turned on, the researcher
is told exactly what it uploads (messages, work logs, reasoning,
attachments within a size limit) and what it does not (project folders).
When an offline computer kept working after the conversation moved, the
divergence is shown as a fork, never merged silently. Hosted identity
exists only to serve cloud and relay features; the local app, its
accounts, and its project work do not depend on it.

Multi-user project work — membership, roles, invitations, external
collaborators, revocation, presence, comments, suggestions, assignments,
attribution, shared review, notifications, and synchronized co-editing
where useful — follows the sequence and boundaries of the collaboration
principle. Collaboration should preserve project history: who
contributed what, review of major changes, conflict resolution, and
recovery of earlier states.

Remote continuation is part of local-first work, not a departure from
it: a project may run on another of the researcher's machines, reached
directly, over SSH, or through a relay, with the execution machine's
identity, authority, update state, and transport path explicit —
including any third party that can see relayed traffic. Direct and SSH
paths that avoid third-party transit remain first-class. A browser or
phone controlling that machine does not thereby gain its files or
credentials.

Mobile should be a continuation surface, not full desktop parity by
default: reading, capture, quick notes, comments, task status, steering,
lightweight review, approvals, notifications, and continuation. Approval
actions available from a phone — including account sign-ins — must be
enumerated and auditable like any other approval surface.

Local-first must be concrete. Reading and annotating Library material,
writing and citing from the local Library, building documents, running
local compute, and working with local models must work with no network
connection. A researcher, or an institution, must be able to run Scient
in a local-only mode with no outbound traffic beyond what they explicitly
allow — no conversation sync, relay, telemetry, or background lookups.

Institutional administration is a supported path: managed policy can
lock settings, bound permission modes and providers, and disable
telemetry or remote access. It governs machines, not project membership,
and must not silently grant project access.

## Provenance, Versioning, Recovery, And Auditability

Scient should preserve enough history for researchers to understand what
changed, who or what changed it, why it changed, and how to recover from
mistakes. This applies to sources, evidence, citations, drafts, data,
code, analysis runs, figures, tables, exports, agent actions, and
collaboration.

The workspace should support event history, source provenance, evidence
provenance, citation provenance, analysis provenance, agent action logs,
diffs, checkpoints, rewind, version comparison, undo, and recovery after
failed or partial work.

Provenance should be useful to researchers, not only mechanically
complete. Scient should help users inspect and recover meaningful project
changes without forcing normal users to understand raw logs, schemas,
sync internals, database files, or version-control mechanics; Git stays
a power-user path, never a requirement for normal recovery.

## Trust, Privacy, And Execution Authority

Scient's authority model must be stated in the product, not only in
documentation:

- **Execution authority.** Code and agent actions run with the full
  authority of the user account on the machine that runs them, unless a
  named surface provides a real sandbox. Remote environments raise the
  stakes, not lower them. Permission modes, project scoping, and
  checkpoint recovery are the mitigations, and their limits must be
  visible.
- **Delegated authority.** A guest who may use the agent in a shared
  thread, and an outside agent connected to Scient, act with the owner's
  authority within their granted scope. Grants are explicit, scoped to
  the projects named, time-bounded by default, listed, and revocable at
  once. The grant shows whether and how it allows a connected agent to
  access the personal Library or control workflow runs. A guest in a live
  thread may see its history and any agent reasoning shown in the thread.
  The invitation states what the guest can see.
- **Cloud confidentiality.** Synced conversations, including their
  attachments, are encrypted at rest with a service-held, per-account
  key; that is not end-to-end encryption and must not be worded as
  though it were. Share links are end-to-end encrypted by default.
  Redaction before sharing is a reviewable default, not a guarantee: the
  sender sees each finding and decides. The boundary between what syncs
  and what stays local must stay that legible as cloud scope grows.
- **Secrets.** Sign-in values, keys, and passwords never enter agent
  transcripts or prompts. Every delivery — to an agent, a local
  connector, or another of the user's computers — is visible,
  scoped, and revocable, and broad defaults (an account allowed to every
  agent, sign-ins copied to every connected computer) are explicit
  choices, not silent ones.
- **Outbound data flows.** Network behavior beyond the user's
  chosen providers — editorial-notice checks, cover/metadata lookups,
  connector traffic, relay transport, update checks — must be named,
  bounded, and switchable off in the product.
- **Product telemetry.** What usage data is collected, where it is
  stored, and how to turn it off must be stated in the product, with an
  in-app off switch for individual users and institutional policy able
  to force it off. The content of people's work, inside or outside a
  project, must never be collected as telemetry.
- **Sensitive and restricted data.** Until supported data classes are
  decided, the product offers an interim contract for researchers under
  data-use agreements, ethics approvals, or clinical rules: the
  local-only mode, explicit control over which models may receive which
  project material, and connectors, sharing, and sign-in forwarding off
  for that project. Institutional approval of specific data classes
  remains the institution's decision. Over time, restrictions should be
  attachable to individual datasets and sources (for example
  "institutional models only", "no export", "expires on") and enforced
  where context is assembled and outputs leave.

## External Scholarly Interoperability

Scient should deliberately connect with the research tools, formats,
databases, repositories, and services researchers already depend on.
External systems should extend the Scient project workspace without
defining its core shape or fragmenting the project record.

Researchers should be able to bring work in and send work out through
reference managers, citation formats, scholarly databases, document
formats, data files, code environments, cloud drives, repositories,
publishing systems, archives, and open-science platforms. Exchange with a
reference manager is explicit (import, refresh, send); silent two-way
sync must not be implied unless it exists.

Interoperability should prioritize continuity: references should remain
citeable, documents should remain exportable, datasets and artifacts
should remain portable, and deposited or shared outputs should preserve
enough provenance for later review, revision, and reuse. Retrieval
through connectors should leave receipts — what was asked, what
identifier matched, what was verified — in Scient-owned records, not
only in a connector's transcript.

## Deferred Scope And Non-Goals

Researchers should be able to choose to work entirely in Scient or
continue using their preferred tools alongside it. Build complete
workflows incrementally and keep interoperability a first-class capability.

The initial scope includes two-way Overleaf sync, Jupyter-compatible
notebook files, systematic-review screening with PRISMA accounting, and
institutional managed policy. Matching every feature of specialized
tools, enterprise platforms, or the desktop app on mobile can wait.

Non-goals, not deferrals:

- An unattended pipeline that turns a question into a finished paper
  without human accountability. Scient makes autonomous work bounded,
  auditable, and owned; it does not sell a paper factory.
- A Scient-run journal, preprint server, or peer-review marketplace.
  Scient supplies verifiable outputs to every publisher and repository
  and competes with none.
- Training models on people's material, inside or outside a project, or
  pooling it into a shared cloud knowledge base. People retain custody
  of their work, including unpublished research, and choose whom to
  authorize.
- Automated misconduct scores for papers, people, or labs. Scient can
  assemble evidence for a fair inquiry; it does not rank integrity.

For research, the project remains the durable record. External tools
should keep sources, evidence, data, analysis, writing, memory, and
collaboration connected to it.

## Product Readiness Criteria

Use the relevant criteria below to evaluate product, design,
architecture, and implementation decisions.

- A person can finish a small task without creating a project or
  choosing a profession. They can also start in an existing folder or
  repository and return to the right files, changes, and results.
- A student can resume a lesson at the material they were studying.
  Someone switching between personal and professional work can see which
  account and context apply and keep unrelated material separate.
- In research, the project connects the work from question to output,
  even when it spans conversations, tools, and collaborators.
- Important project work has an owning workspace area, visible state,
  provenance, and recovery path — in a plain folder without Git as well
  as in a repository.
- Researchers can trace claims, citations, figures, tables, and outputs
  back to supporting sources, passages, data, analysis, and decisions
  where relevant — and can tell what was not checked.
- Agent work is scoped to the task and relevant objects. People can
  inspect the context receipt, see every action and change, tell who
  made it and under which permissions, review it, and recover project
  work. For scratch work, the limits of recovery are clear.
- Unknown, weak, stale, conflicting, imported, or agent-generated
  material remains visible instead of being silently normalized into
  false certainty — including results whose dependencies Scient cannot
  fully know.
- People can see and change their permission mode. Agents respect
  it throughout the work, including after delegation or resumption.
- External tools, formats, and services extend the Scient project
  without defining its core model or becoming its only source of truth.
- Deferred areas are clearly compatible paths or later expansions, not
  hidden requirements for the first product shape; surface statuses and
  plans are not presented as shipped behavior.

Keep a dated, rerunnable check with each flagship readiness claim. For
a task without a project, verify the intended outcome and which account
and context were used. Qualify project workflows on real projects.

For solo research, one researcher can work in a plain folder without
Git. They can record a source extraction and its support review, rerun
an analysis from its recorded inputs, change an input and see which
outputs need review, check that known errors are caught, and recover
after an interrupted agent edit. The researcher can use an agent to help
check the work.

When Scient offers shared review, qualify that feature separately: an
invited reviewer can inspect the exact evidence and result version,
record their review, and retain attribution after access is revoked.

## Open Product Questions

These questions are intentionally left open by this PRD and should be
resolved in planning, architecture, design, or implementation documents
when the product direction requires it:

- What is the first coherent roadmap slice that proves result continuity
  and evidence support end to end on a real project — and what is its
  recorded evidence?
- How do citation-anchored evidence records attach, survive document
  edits and source updates, and reattach or visibly fail?
- What are the Library sync semantics across a researcher's computers
  (merges, PDFs, highlights, conflicts), and how do they interact with
  project pins and Library packages?
- What is the project-membership first slice: invite, role, comment or
  suggestion, review, attribution, revocation — and what does it require
  of project-file cloud mirroring, including offline behavior, conflicts,
  and restore?
- How should researchers recover changes in a plain folder without Git?
- What parser strategy extends passage-level provenance beyond selectable
  text (scanned PDFs, figures, tables) without making parser output the
  canonical product model?
- Which analysis runs count as consequential enough to require a project
  run record, and how are analyses an agent starts from a plain shell
  captured?
- What exact mobile actions are allowed first (including notifications
  and their service), and which remain desktop-only?
- Which sensitive data classes are supported, unsupported, or
  institution-gated at each product maturity level?
- Is the app's own source availability part of the ownership guarantee
  (can a researcher or institution keep running and building Scient if
  ScientFactory stops), and what does Scient promise about reading
  projects without the app?

## Long-Horizon Direction

Not commitments and not roadmap: directions this PRD expects to grow
into once the foundations above exist, recorded so near-term choices do
not close them off. Each depends on three foundations — result identity
with input records, durable support findings, and attributed agent run
records — and is largely a projection of them. Ranking and evidence:
`../planning/prd-candidate-review-synthesis-2026-11-22.md`.

- **Verification exports for outsiders.** A sealed, read-only dossier
  that lets a data editor, peer reviewer, replication team, or research
  integrity officer trace claim → passage → code → inputs without
  joining the project, with author identity and private material
  removable and restricted data replaceable by verified summaries.
- **Governed data.** Restrictions attached to datasets and sources that
  follow derived outputs, and a closeout record for a steward: where
  restricted data was used, what had to be deleted or stopped, and what
  was verified.
- **Bounded autonomous campaigns.** Multi-day agent work with budgets,
  scientific stopping rules, qualification gates before an agent may
  screen or extract unsupervised, recall of a faulty agent's work by
  provenance, and protected holdout data that agents cannot read.
- **A layer above projects.** A thesis, lab, or career as a record over
  many projects: reused datasets and protocols, decisions and dead ends
  that outlive the people who made them, and blast-radius lookup when a
  shared source is retracted or a dataset changes.
- **Life after publication.** Notices, citations, critiques, and data
  requests about the researcher's own published work flowing back into
  the originating project; author-led corrections traced to every
  released version they affect; published projects others can open and
  extend with attribution kept.
- **Institutional workflows on the project record.** Funder progress and
  data-sharing reports, data-management plans, and returning aggregate
  results to study participants, assembled from what the project already
  records.
- **Supervision and training.** A sign-off brief for senior authors
  showing which numbers, figures, and citations were agent-produced and
  whether anyone verified them; an advisor-set coaching posture in which
  agents critique and scaffold rather than write.
- **Data that does not fit on a laptop.** Large, remote, or enclave-held
  datasets represented by verified manifests, computed where the data
  lives; instrument and field events captured where measurements are
  made.
