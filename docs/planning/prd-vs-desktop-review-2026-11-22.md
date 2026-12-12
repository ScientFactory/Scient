# PRD vs Scient Desktop: Deep Review

Status: Historical
Owner: Yaacov
Created: 2026-11-22
Last updated: 2026-12-12
Purpose: Compares PRD v1 with Desktop as of November 22, 2026.
Doc type: Planning note

The [accepted PRD](../product/PRD.md) governs later product decisions.

## Evidence base and method

| Source | Revision | Note |
|---|---|---|
| PRD | [Local v1](../product/PRD-v1.md), updated 2026-09-22. The committed copy at `1e974e7` was dated 2026-08-06. | Product truth under review |
| Product identity | `Scient/docs/product/scient-product-identity.md`, 2026-09-22 | Accepted naming/status |
| Desktop app | `scient-desktop` `origin/main` `c7bbc046` (2026-11-22, PR #1070 merged) | Reviewed from a detached worktree of `origin/main`; the in-workspace `scient-desktop` checkout is a stale September branch and was not used |
| Native agent | `scient-agent` `origin/main`: Scient Agent 0.1.11 on Oh My Pi 19.0.1 (`scient.json`) | The in-workspace checkout is at 2026-10-03 |
| Planning record | Scient local working tree | 63 modified/untracked files; `origin/main` stops at 2026-09-06 |

Six read-only slice reviews (projects/threads; agents/providers; documents/
compute; Library/sources; cloud/collaboration; shell/onboarding) plus
first-hand reads of the PRD, identity doc, roadmap, capability map, the
2026-11-07 capability review, the 2026-11-16 Library merged vision, and the
current user guides for Library, Scient Cloud, thread rooms, providers, and
Scient Agent. Nothing was built or exercised in the UI; "shipped" means code
plus user-guide evidence on `origin/main`. App paths below are relative to
`scient-desktop` at `c7bbc046`.

Corrections from the independent review round are applied inline and
marked *Corrected after review*; the full round is in
`prd-candidate-review-synthesis-2026-11-22.md`.

## Bottom line

The PRD and the app have diverged in both directions, and the PRD's own
update policy ("Always update the current status of a PRD item when its real
product or implementation state changes") has not been followed since
2026-09-22 — roughly 880 desktop PRs ago.

- **The app outgrew the PRD.** Scient Agent ships (0.1.11), as do Scient
  Cloud conversation sync, thread rooms, remote environments, a general
  connector catalog, computer control, devices, scheduled tasks, managed
  institutional policy, and a 19-skill built-in library. The PRD describes
  none of these and still calls the native agent "planned, not
  implemented."
- **The app has not built the PRD's center.** The PRD's readiness criteria
  rest on traceable claims/evidence, result continuity, project
  orientation, project memory, and a project-membership collaboration
  model. Of these, only the source-management half of the trust layer is
  real. There are no extraction/evidence/claim records, no claim-support
  diagnostics, no result identity or stale-propagation beyond source-file
  revision, no Project Home, no project memory store, and no
  organization/project membership model.
- **What the app is today:** a strong multi-agent workspace (chat, threads,
  providers, permissions, worktrees) with a genuinely good Library
  (identity-safe import, PDF reading/quoting, citation→passage navigation,
  systematic-review screening with PRISMA), real scientific computing
  (Python/R/Julia/SQL/MATLAB, notebooks, shared agent sessions), and strong
  document tooling (Markdown/LaTeX/Word export, Overleaf sync). The
  scientific *workflow* layer on top is delivered mainly as agent skills
  (references, systematic-review, compare-sources, statistics-review, …)
  whose results are documents or chat, not durable product records.
- **Two defaults contradict PRD principles today:** the initial permission
  default is Full access and Scient Agent runs only in full access
  (`--approval-mode yolo`); product telemetry has no in-app off switch
  (environment variable or managed policy only).

Neither document wins wholesale. The PRD's principles (project-centered,
traceable, researcher-owned, unknowns stay visible) are validated by what
shipped well — Library merge rules, import receipts, quote checking,
no-silent-overwrite file handling all follow them. The PRD's *object model
and present-tense scope* are what failed to track reality.

## PRD surface scorecard

Scoring is this review's synthesis of the slice evidence: 3 = shipped,
2 = shipped minus a named PRD element, 1 = partial/substitute, 0 = missing.

| PRD surface | Score | State in one line |
|---|---:|---|
| Project Home | 0 | "Home" opens a new-thread composer; no orientation/status surface (`docs/user/thread-sidebar.md`) |
| Scient & Connected-Agent Chat | 2.5 | Chat, rich rendering, queue, forks, handoffs ship; no context receipt (0 hits for `contextReceipt` in `apps/`+`packages/`) |
| Project Direction & Protocol | 1 | `PROJECT.md`/`AGENTS.md` starters only; no protocol/criteria/plan records |
| Source Library & Reader | 3 | Personal Library + project pins, duplicate-safe import with receipts, PDF reader, annotations, citation→passage, Zotero bridge (`docs/user/sources.md`, `packages/scient-sources`) |
| Evidence Ledger & Claims | 1 | Screening+PRISMA inside systematic reviews ship; extraction schemas/tables, evidence records, claims, quality appraisal absent ("does not yet provide evidence grading", `sources.md` limits) |
| Synthesis | 1 | Ask the Library inserts a composer prompt (`apps/web/src/scient/sources/askLibrary.ts`); Compare writes a cited Markdown doc; no durable synthesis records |
| Draft & Manuscript Workspace | 2 | Markdown + LaTeX (source/visual) + Word export + Overleaf sync + managed bibliography; no evidence rail, claim diagnostics, publication-metadata model, comments/suggestions |
| Data & Analysis Workbench | 2 | Sessions/notebooks/runs with exact code + env fingerprint; run inputs/parameters not recorded; AnalysisRun capsule is MATLAB-batch only |
| Figures, Tables & Artifacts | 1.5 | Inline figures, Plotly/Vega-Lite, Save-to-project, paged data grid; no artifact registry, captions, or manuscript-usage links |
| Agent Runs & Review | 1.5 | Activity/diffs/checkpoint rewind/plan proposals; file edits land directly under permission mode, no propose–accept–reject lifecycle |
| Memory, History & Decisions | 1 | Strong per-object history in Library (versions, Undo, Recent changes); no project memory/decisions record with trust metadata |
| Collaboration & Mobile Continuation | 1 | Thread rooms (guest links, beta), cloud conversation sync/share/continue, reading from a phone browser (no mobile app is published; `docs/user/mobile-notifications.md:3`); no org/group/project membership, roles, comments, co-editing, notifications |
| Settings, Integrations & Export | 2.5 | ~40 settings pages, connector catalog, accounts/secrets, project packages, conversation export; deposit to repositories (OSF/Zenodo) absent |

Surfaces shipped with no PRD surface at all: Browser (with university
sign-in paper retrieval), Terminal, Devices (iOS/Android), Computer control,
Extensions/Discover (remote MCP catalog, science-first sections over a
general SaaS home), Accounts & secrets (incl. 1Password), Scient Cloud +
Connect relay, Remote/SSH/Tailscale environments, Scheduled tasks, Source
control (PRs/issues in-app), Usage review, Voice (dictation + live voice).

## A. Where the PRD should be adjusted

Ordered by how wrong the current text is. "PRD" includes
`scient-product-identity.md` where named.

1. **Native agent status (false today).** PRD identity section and identity
   doc ("The Scient agent is planned but not implemented", agent-home names
   "remain planned until that runtime exists", repository topology listing
   `scient-desktop-next` as successor candidate) are stale. Fact: Scient
   Agent 0.1.11 (OMP 19.0.1 fork) is the default first provider with
   managed install/update/repair (`docs/user/providers-scient-agent.md`,
   `apps/server/src/provider/Drivers/ScientAgentDriver.ts`). State plainly
   that the shipped native agent is an owned OMP fork with its own state,
   not a from-scratch runtime.
2. **Model access (present tense overclaims).** "Initially support three
   ways" — two ship (provider account/subscription; BYO key), plus two the
   PRD omits (custom OpenAI/Anthropic-compatible endpoints; local models).
   The Scient-managed billed plan does not exist (0 hits for billing/
   entitlement in `packages/scient-cloud`). Move it to planned, and rename
   it: "Scient-managed" in the app already means managed *runtimes*
   (Python, Codex, OMP, Droid). Onboarding copy steers to existing
   subscriptions. *Corrected after review:* onboarding can be skipped
   (`docs/user/getting-started.md`) and Scient Agent detects local model
   servers such as Ollama on its own (`providers-scient-agent.md:90`), so
   a no-subscription path exists but is hardware-dependent and not
   surfaced in onboarding.
3. **Evidence/claims model (adopt the shipped direction).** PRD requires
   extraction/claim/evidence-link records (§ objects list, Evidence Ledger
   surface). The 2026-11-16 merged Library vision already revises this:
   claim = wording in a document, evidence attaches at citations, "no
   second claim database." That matches what shipped (citation pickers,
   SourceUses backlinks, citation→passage opening, quote check). Rewrite
   the PRD sections to the citation-anchored model; keep the diagnostics
   requirement (unsupported/weak/conflicting/stale must be visible) as an
   app obligation (B2). Extraction tables remain a genuine unbuilt
   requirement for systematic-review-grade work — keep, marked planned.
4. **Library ownership model.** PRD implies project-scoped sources. Shipped
   model: a personal per-computer Library; the project keeps pins +
   citation-detail copies in `.scient/library/pins.json`; PDFs/highlights/
   personal notes do not travel with the folder; project packages are the
   portable unit; Libraries do not sync between computers
   (`docs/user/sources.md`). The PRD must state this split and its
   collaboration consequence instead of "sources belong to the project
   record."
5. **Collaboration (re-scope to a sequence).** PRD presents nested
   organizations, project membership, presence, comments, assignments, and
   co-editing as core present scope. Shipped: per-thread guest links with
   chat/agent roles and expiry (beta, Labs), conversation cloud sync with
   single-owner lease, share links. No membership model exists anywhere in
   `packages/`/`apps/server/src`. Rewrite as the roadmap already orders it:
   rooms/sharing now → project membership + async review next → orgs and
   co-editing later. Narrow "cloud mirroring" to what ships: conversations
   only, files move by Git, service-held encryption key (not E2E); share
   links are the E2E path (`docs/user/scient-cloud.md`).
6. **Project definition and vocabulary.** Add: multi-repository/multi-folder
   projects (up to 128 tracked folders, `docs/user/multi-repo-projects.md`),
   projectless scratch threads (explicitly no checkpoints/diffs), and the
   thread (the app's actual unit of work) with its relation to project,
   run, and checkpoint. Fix collisions: "snapshot" in the PRD vs SnapShot =
   screen capture in the app; "room" = thread guest share, not a project
   room; "workspace" undefined in PRD, overloaded in code.
7. **Agent/provider/model vocabulary vs the product's own words.** PRD and
   identity doc insist agent ≠ access ≠ model and ban calling an external
   agent a model provider. The app's Help opens with "A provider supplies
   the AI models" and lists Scient Agent, Codex, and Claude as providers
   (`docs/user/providers.md`). Either the PRD accepts "provider" as the
   user-facing word (keeping the three-way distinction internally) or the
   app copy changes. Silence is the worst option; pick one.
8. **Surfaces table: add shipped surfaces, mark status.** Add Browser,
   Extensions/Connectors, Accounts & secrets, Scient Cloud/Connect, Remote
   environments, Scheduled tasks, Voice, Terminal/Devices as platform
   surfaces; mark every surface Shipped / Partial / Planned. Admit general
   SaaS connectors (Gmail, Drive, Slack, Notion, … are the Discover home;
   science sections follow) as an adjacent-integration class that never
   becomes project truth — or remove them. "External Scholarly
   Interoperability" as written does not cover them.
9. **Trust model section (currently absent).** State explicitly: code and
   agent execution are unsandboxed with full server authority
   (`docs/user/scientific-computing.md`); a room guest with "Can use agent"
   drives the owner's machine/accounts; computer control is on by default
   for Scient Agent; cloud conversation storage is service-key encrypted;
   telemetry contents and its off switches. A trust-centered PRD cannot
   leave these to Help pages.
10. **Close answered open questions; open live ones.** Answered by shipped
    code: first source connector (Zotero + identifier/PDF/reference-file),
    citation paths (CSL rendering, BibTeX/RIS/CSL-JSON/EndNote). Replace
    with: evidence-attachment storage/reattachment design; Library sync
    semantics across computers; Scient-managed plan go/no-go; approval
    defaults (D1); sensitive-data classes (still open, now with telemetry
    and cloud facts to decide against).
11. **Deferred-scope list refresh.** Note bounded versions now shipped:
    Overleaf two-way sync (not a replacement), notebook editing
    (Jupyter-compatible files), systematic-review screening + PRISMA (not
    an enterprise SR platform), managed institutional policy (admin layer
    exists; the non-goal was about the collaboration model).
12. **Developer-work stance.** Target users are written as researchers
    only, but the shell is also a full coding-agent control surface
    (worktrees, PRs, issues, diffs, devices, terminals — inherited T3
    platform, ADR-0005). Adopt it explicitly ("research software work is
    in-scope project work") or scope it as platform-for-those-who-code.
    Do not leave the PRD implying these surfaces should not exist.

Also fix in the Scient repo, same pass: roadmap and capability map are
frozen at Aug–Sep (capability map evidence ends at desktop PR #190);
`docs/design/chat-interface-ux.md` still says no chat interface is
implemented. In the desktop repo: `docs/user/providers.md` and
`providers-scient-agent.md` contradict each other on Scient Agent install;
Scient Agent qualification text cites 0.1.0 while 0.1.11 ships; T3 brand
strings remain user-visible (`apps/web/src/i18n/translations/en.json`
"T3 Code"/"T3 Chat"/`t3` CLI errors) contrary to the identity doc.

## B. Where the app should catch up

### P0 — the PRD's readiness criteria fail without these

1. **Result continuity (adopt the 2026-11-07 recommendation; still open).**
   Runs record code + outputs but not structured inputs/parameters
   (`packages/scient-analysis/src/capsule.ts` has no input/parameter
   fields); staleness = source-file revision only
   (`apps/web/src/scient/analysis/analysisArtifactPresentation.ts:82-84`),
   so a figure from changed data can read "current." Generalize
   AnalysisRun beyond MATLAB batch, add result identity, input
   fingerprints, predecessor/compare, stale propagation to figures/tables/
   manuscript sections, and a handoff package proven by an independent
   rerun. Also resolve the dual Python path: Scient Agent's private `eval`
   kernel leaves no Compute record; only a prompt steers agents to the
   visible sessions.
2. **Evidence support as durable product state.** Today support-checking
   lives in the `references` skill (chat, no durable result) and Compare
   documents. Persist support-review outcomes against citation
   occurrences; surface unsupported/weak/conflicting/stale in the
   Markdown/LaTeX editors; add the evidence-linked vs auxiliary citation
   distinction. Extraction schemas/tables for review-grade work remain
   entirely unbuilt.
3. **Agent work lifecycle.** Implement the context receipt (what material
   was sent, per run) and a propose–inspect–accept/reject path for
   high-impact objects. The Library already proves the pattern (agent
   attribution, versioned writes, Undo, registry-verified adds); file
   edits and analysis changes do not have it — they land directly under
   the permission mode, with checkpoint rewind as the only recovery.
4. **Recovery for non-Git projects.** Checkpoints/rewind/turn-diffs are
   Git-backed; the app's own Help states plain folders and scratch
   threads have none (`docs/user/multi-repo-projects.md`,
   `thread-sidebar.md`). The PRD's core audience works in plain folders.
5. **Project Home / orientation.** One surface aggregating what exists,
   what changed, what needs review: Library Activity, recent results and
   stale outputs, threads waiting on the user, Overleaf/cloud state,
   blocked items. Every ingredient exists in a separate panel; the
   project-level view does not.

### P0 — safety/defaults (small, trust-critical)

6. **Permission defaults.** Initial default Full access for all providers
   (`docs/user/permission-modes.md:14`), and Scient Agent has no
   Supervised runtime mode at all while also having computer control on
   by default. Decide D1; if the PRD principle stands, new users start
   Supervised and Scient Agent gains a supervised mode.
7. **Telemetry off switch in-app.** Collection includes per-message signal
   counts and, with account analytics, sign-in email/plan/IP-derived
   location; off only via `SCIENT_ANALYTICS_ENABLED=false` or managed
   policy (`docs/user/telemetry.md:89-94`). Add the toggle.

### P1 — next layer of the PRD

8. Project memory/decisions as an inspectable project record (today:
   `PROJECT.md` prose only). Start with a decisions log linked from
   threads; trust metadata can follow the Library's versioning pattern.
9. Artifact registry for figures/tables: caption, producing run, data
   inputs, manuscript usage, export readiness — build on the existing
   document-artifact binding states (`producing|current|stale|…`).
10. Document comments/suggestions, or an explicit PRD deferral to
    Overleaf/Word continuation. Today there is no suggestion mode in
    either editor.
11. Library sync across computers (or accept per-computer Libraries +
    project packages as the permanent model and say so in the PRD). This
    gates any shared-project story.
12. Mobile notifications (`docs/user/mobile-notifications.md` states none
    exist and no mobile app is published) if mobile continuation is to
    include approvals-that-find-you.
13. Qualify the first end-to-end scientific slice with evidence (planted
    errors, interruption, reopen, independent check) before more breadth;
    the roadmap's Many Labs 2 validation project has no shipped evidence
    trail in either repo.
14. *Added after review — trust defaults:* accounts start Allowed and
    browser sign-ins copy to connected computers by default
    (`docs/user/accounts.md:35,162-174`); outside-agent write grants cover
    every project (`outside-agents.md:54-56`); Discover leads with
    general services (`extensions.md:12-17`); the weekly retraction check
    and background topic lookups have no off switch (`sources.md`);
    `pdf-reader.md:132` still says the reader adds no annotations,
    contradicting `sources.md`.

### P2 — keep deferred until P0/P1 land

Organization/group administration beyond managed policy; synchronized
co-editing; repository deposit (OSF/Zenodo/Dataverse are catalog/icon
entries only); automatic model routing; domain data viewers (AnnData/BAM/
VCF) and HPC/workflow monitoring — the last two only if a lead audience is
chosen (open question carried from 2026-11-07).

## C. Decisions for the owner

| # | Decision | Options | This review's recommendation |
|---|---|---|---|
| D1 | Full-access default + Scient Agent full-access-only vs PRD "high-impact actions need approval" | (a) App: Supervised default, add supervised Scient Agent mode. (b) PRD: accept full-access default, rely on worktrees/checkpoints | (a) for new users; keep remembered per-thread choice. Researchers' data is often irreplaceable and non-Git (see B4) |
| D2 | Scient-managed model plan | Keep as planned business line / drop from PRD | Keep, marked planned + renamed; until it exists, PRD must not promise a no-subscription path |
| D3 | Evidence model | PRD claim-record DB / citation-anchored (merged vision) | Citation-anchored (A3); it is already the shipped architecture |
| D4 | Collaboration scope | PRD org model as near-term / sequenced rooms→membership→orgs | Sequenced (A5) |
| D5 | Developer surfaces (worktrees/PRs/devices) | PRD-absorb as research-software work / hide by persona / cut | Absorb + keep; consider persona-based default visibility later. Cutting would remove the foundation's value |
| D6 | "Provider" user vocabulary | PRD relaxes / app renames to agents+access+models | PRD relaxes publicly, keeps the distinction as an internal contract; fix the Scient-managed collision in both |
| D7 | General SaaS connectors | Admit as adjacent class / restrict catalog to scholarly | Admit with the never-project-truth rule; keep science-first curation honest in ordering |

## Process findings

- The Scient planning repo is itself a risk: 63 modified/untracked files on
  a local branch, `origin/main` at 2026-09-06, including the November
  reviews this document builds on. Commit or explicitly discard; product
  truth cannot live only in one working tree.
- The capability map's evidence boundary (desktop PR #190, 2026-08-28) is
  ~880 PRs stale; either refresh it in the same pass as the PRD or retire
  it in favor of the desktop Help index (`scient-desktop/docs/README.md`),
  which is current.
- Desktop Help is unusually complete and candid (limits sections state
  real limits). Use it as the PRD-refresh source of truth for shipped
  behavior, then keep the PRD at principle/contract level so it drifts
  slower.
- Add one PRD maintenance rule with teeth: a surface's status line changes
  in the PR that ships or retires it. The current update policy failed
  silently for two months.

## Limits of this review

Read-only source and documentation review; the app was not run, so live
qualification gaps (e.g. Scient Agent signed-release availability per
platform, plugin-key live delivery, Windows managed Python) are recorded
from documents, not re-verified. Voice, devices, and terminal surfaces were
inventoried but not deeply audited. Scores in the scorecard are synthesis
judgments over the cited evidence, not measurements.
