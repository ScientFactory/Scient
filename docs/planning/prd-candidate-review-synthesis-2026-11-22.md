# PRD Candidate Review Round: Synthesis and Proposition

Status: Historical
Owner: Yaacov
Created: 2026-11-22
Last updated: 2026-12-12
Purpose: Records the candidate reviews and decisions behind PRD v2.
Doc type: Planning note

The [accepted PRD](../product/PRD.md) governs later product decisions.

## Bottom line

- **All three reviews say "accept with named edits."** None asked to
  reject. Every factual correction they raised was re-checked against
  scient-desktop `origin/main` `c7bbc046` and holds; all are applied in
  candidate revision 2.
- **The candidate's real failure was the one it set out to fix.** It
  overclaimed shipped state (five surfaces marked too high, six body
  statements wrong) and scattered about 25 dated "today… planned" asides
  through requirement prose. Revision 2 keeps dated state in two places
  only: the surface status column and a new **Outstanding Gaps** list.
- **Six of seven assumed decisions changed** (D1, D2, D3, D5, D6, D7).
  The direction held; the wording was too blunt or too narrow.
- **Long term:** the three long-horizon scans converged on the same
  handful of directions, and nearly all of them are projections of three
  foundations the PRD already requires: result identity with input
  records, durable support findings, and attributed agent run records.
  The proposition is to build those three well and treat the long-term
  list as what they unlock — not as separate products.
- **Adoption:** Yaacov accepted revision 4 on 2026-11-28. The
  [accepted PRD](../product/PRD.md) governs product direction, including
  the changes made after revision 2.

## Who reviewed what

| Reviewer | Task | Verdict |
|---|---|---|
| Antigravity `gemini-4-neon` (high) | Independent review of the candidate | Accept with named edits |
| Codex `gpt-6.2-sol` (high) | Independent review of the candidate | Accept with named edits |
| Muse (candidate author) | Self-review, written before reading the others (`prd-candidate-review-muse-2026-11-22.md`) | Accept with edits |
| Antigravity `gemini-4-neon` (high) | What is missing long-term, neither built nor in the PRD | 10 proposals, top 5, 3 rejects |
| Codex `gpt-6.2-sol` (high) | Same | 10 proposals, top 5, 3 rejects |
| Muse | Same (in the self-review) | 10 proposals, top 5, 3 rejects |
| Claude Opus (this note) | Re-verified every disputed fact, resolved disagreements, applied revision 2 | — |

Full reviewer reports are in the Scient thread "Desktop App and PRD
Review" (runs 3–8); this note keeps the conclusions.

## Factual corrections (all verified at `c7bbc046`)

| Candidate said | Fact | Evidence (scient-desktop) | Found by |
|---|---|---|---|
| Accounts & secrets **Shipped**, "scoped, visible requests" | New accounts start Allowed; sign-ins copy to connected computers by default; Secrets page is preview | `docs/user/accounts.md:35,162-174`; `secrets.md:7` | Neon, Sol |
| Platform surfaces **Shipped** under one permission and recovery contract | Scient Agent is full-access only with computer control on by default; rewind leaves non-repository files unchanged | `providers-scient-agent.md:44-46,169-176`; `multi-repo-projects.md` | Neon, Sol |
| Settings/Export **Shipped** while its own row names a planned part | Violates the candidate's own rubric | candidate table | Neon, Muse |
| Extensions "curated science-first" | Discover opens with Gmail, Calendar, Drive, Outlook, iMessage, Telegram, GitHub, Slack, Notion before PubMed | `extensions.md:12-17` | Neon |
| Collaboration: "a mobile remote client ship[s]" | No mobile app is published; phones read in the browser | `mobile-notifications.md:3`; `scient-cloud.md:97-98` | Neon (also an error in the evidence review) |
| Outside agents act "per project" | A write grant covers threads in every project | `outside-agents.md:54-56` | Neon, Sol |
| "Project files are not uploaded by conversation sync" (unqualified) | Attachments up to 25 MB, work logs, and reasoning sync | `scient-cloud.md:15-19` | Neon, Sol |
| Share redaction stated as a guarantee | Default findings the sender can reverse | `scient-cloud.md:46-50` | Sol |
| Single-owner sync | Offline work on the first computer diverges like a fork | `scient-cloud.md:91-93` | Neon |
| Trust section silent on relay transit | Cloudflare decrypts tunnel traffic at its edge | `remote-access.md:105-106` | Neon |
| Library backlinks "to every citing document" | Markdown and LaTeX only | `sources.md:1033-1053` | Neon, Sol |
| Browser "ask about passages" | Documented for Library PDFs, documents, Compute — not Browser | `sources.md`; `scientific-computing.md` | Neon |
| Identifiers "verified before a source is added" | Unverified and not-yet-checked identifiers exist and are labeled | `sources.md:1641-1673` | Sol |
| Scient Agent "shipped" | Setup reports no release until a qualified one is published | `providers-scient-agent.md:32-33` | Neon |
| Evidence review: "no path without subscription or key" | Onboarding can be skipped; local models are detected | `getting-started.md`; `providers-scient-agent.md:90` | Neon |

Also found, outside the candidate: `pdf-reader.md:132` still says the
reader adds no annotations, contradicting `sources.md`; the weekly
retraction check and background topic lookups have no off switch.

## Internal contradictions fixed

1. **Private execution** was banned in three places and left open in one
   question. Resolution: the execution path is free; the record is not.
   Every consequential agent analysis must reach project-visible run
   history whatever path ran it. The open question now asks what counts
   as consequential and how plain-shell analyses are captured. (All three
   reviewers.)
2. **"Project package"** meant both today's Library export and a promised
   whole-project restore. Now two named exports: Library package and
   project handoff with a manifest and restore check. (Sol.)
3. **Support findings anchored to a citation occurrence** cannot record
   "missing citation." Findings now anchor to the wording, and to the
   citation occurrence and source version when one exists. (Sol.)
4. **Implementation leaks** (Oh My Pi ancestry, MATLAB capsules,
   SnapShot, MCP) removed against the candidate's own document rules.
   (Neon, Muse.)

## Decisions

| # | Was | Neon | Sol | Muse | Decided (rev. 2) |
|---|---|---|---|---|---|
| D1 | New users start Supervised | Endorse principle, oppose prompt-everything (approval fatigue drives users to full access) | Endorse; if an agent can't enforce it, offer another or ask for the broader grant | Flagged flat present tense | **Bounded default**: in-project reads/edits proceed with automatic recovery points; destructive, outside-project, credentialed, network-writing, and OS-automation actions need approval; computer control off until turned on; an agent that can't honor it must not silently run with more |
| D2 | Billed plan stays as planned business line | Endorse, but it belongs in a commercial doc | Oppose committing it in the PRD | Unsure; argued for deleting | **Removed from product truth.** PRD requires every access path be visible, including a no-subscription path |
| D3 | Citation-anchored evidence | Oppose as sole model: data claims have no citation; reviews need pre-draft structure | Endorse with a wording anchor | Defended | **Document-anchored**: citations for literature, result/figure/table references for data, findings on uncited wording; extraction tables for review-grade work; still no claim database |
| D4 | Sequenced collaboration | Endorse; name shared sources as a prerequisite | Endorse; define what async review must prove | — | **Kept**, plus both additions |
| D5 | All developer surfaces in scope | Oppose: rationalizes inheritance, clutters the research path | Endorse research software; devices optional | Least sure of it | **Split**: research-code surfaces core; PRs/issues, devices, computer use optional extensions off the default path |
| D6 | Public "provider", internal three-way split | Endorse with copy fix | Oppose: users need the split where they choose and see costs | — | **Middle**: "provider" allowed as a navigation label; agent, account/endpoint, and model shown separately wherever choice, cost, or data destination is visible; "a provider supplies the models" must go |
| D7 | Admit general connectors | Endorse; drop the "science-first" fig leaf | Endorse with a promotion rule | — | **Kept**, described honestly; explicit, provenance-keeping step before connector material becomes evidence; recipient and acting account shown before data leaves |

The two open disagreements (D5, D6) were settled on the evidence: the
app's Discover order and default-on computer control show the
inheritance cost Neon described, and the providers guide's opening line
shows the conflation Sol described.

## Added to the candidate

Each was raised by at least one reviewer and checked absent from v1 and
the candidate:

- **Accessibility and multilingual baseline**, including right-to-left
  scientific text (Muse, Neon; the app already ships RTL support).
- **Offline and local-only contract**: named journeys that must work
  offline; a mode with no outbound traffic beyond what is allowed (Muse,
  Neon).
- **Format succession**: versioned project and Library formats,
  migration only with a preserved copy and receipt (Muse; the app already
  lived through one Library migration).
- **Archival readability without Scient**: open formats, fixity (all
  three long-horizon scans).
- **Spend and automation bounds** with project/grant attribution (Muse,
  Neon).
- **Interim restricted-data contract** for clinician-researchers, a named
  audience (Neon, Sol).
- **Confirmatory-plan record** that labels results confirmatory or
  exploratory honestly (Neon, Sol long-term scans; cheap once run records
  exist).
- **AI-use disclosure** for a submitted version (all three long-term
  scans; policy pressure is current).
- **Memory grounding**: show whether a memory entry's support ends in a
  primary source or only in other agent output (Neon).
- **Two restored journeys**: passage → extraction cell; external reviewer
  invited, reviews, revoked with attribution intact (Sol).
- **A falsifiable readiness test** (planted errors, plain-folder
  rollback, interruption, independent rerun, revocation) (all three).
- **Non-goals** from the rejected long-term ideas.
- **Long-Horizon Direction** section (below, condensed).

The candidate grew from 1,344 to 1,553 lines. The growth is new
requirements; duplicated collaboration and provenance text was cut.

## Long-term proposition

### Where the three scans converged

| Direction | Neon | Sol | Muse | Status after rev. 2 |
|---|---|---|---|---|
| Verification / integrity export for outsiders (editors, reviewers, integrity officers) | #2 | #4 | #3 | Long-horizon |
| AI-use and contribution disclosure | #3 | #10 | #4 | **Now a requirement** |
| Confirmatory lock / protected holdout | #1 | #7 | — | Plan record now a requirement; holdout long-horizon |
| Governed data (per-asset agreements, license limits, closeout) | #4 | #6 | — | Interim contract now a requirement; per-asset rules long-horizon |
| Bounded autonomous campaigns (budgets, qualification gates, recall) | #5 | — | #8 | Budgets now a requirement; rest long-horizon |
| Layer above projects (lab, thesis, career; dead ends) | #7 | — | #5 | Long-horizon |
| Life after publication (inbound notices, author corrections, forkable releases) | #8 | #3 | #1 | Long-horizon |
| Archival survival without the app | #9 | #8 | #9 | **Now a requirement** (open formats, fixity, format succession) |
| Supervision and teaching | #10 | — | #10 | Long-horizon |
| Large/remote/enclave data; instrument and field provenance | #6 | #5 | #7 | Long-horizon |
| Institutional reporting (funder reports, participant results, feasibility) | — | #2, #9, #1 | #2 | Long-horizon |
| Confidential peer-review workspace | — | — | #6 | Not added; audience-gated |

Rejected by all three in some form: an unattended question-to-paper
autopilot; a Scient journal or preprint server; training on or pooling
users' unpublished work. Sol adds automated misconduct scores. All four
are now explicit non-goals.

### My proposition

1. **Build the three foundations to a standard the long-term list can
   stand on.** Result identity with input records, durable support
   findings anchored to wording, and attributed agent run records with
   context receipts. These are already P0 in the evidence review. Every
   convergent long-term direction is an export, view, or gate over them.
   Building them as one coherent provenance record is the single
   decision that keeps the long horizon open; building them as three
   separate features closes most of it.
2. **First long-term bets, in order:**
   - **Verification export + AI-use disclosure.** Unanimous, near, and
     the only items with outside pull (journals, integrity offices). The
     disclosure is now a requirement; the export is its natural sequel.
   - **Bounded campaigns with protected holdouts.** Agents running
     overnight make this a scientific-validity problem, not a feature
     gap. Budgets and the confirmatory record are now requirements; the
     holdout gate is next.
   - **Governed data.** The door to clinical and data-agreement work,
     where a named audience currently has only an open question.
3. **Next ring, once Project Home and project memory exist:** the layer
   above projects and life after publication. Both compound value from
   records Scient already keeps.
4. **Audience-gated:** institutional reporting, supervision and teaching,
   large and instrument data, and confidential peer review. Each needs a
   chosen lead audience and a named partner; do not start them on spec.
5. **Cheap insurance now:** the archival and format-succession
   requirements cost little if decided before the record formats harden,
   and a great deal later.

### Make the PRD stay true this time

All three reviewers predicted the update policy will fail again across
repositories. Proposal: each desktop release's notes step (which already
exists per release) includes a check of the PRD Outstanding Gaps list —
remove what the release closed, add what it introduced. The release is
the one moment that already reconciles shipped state; attaching the PRD
there gives the rule a mechanism.

## App catch-up added by this round

Beyond the evidence review's P0/P1 list, verified this round:

- Accounts default to Allowed; browser sign-ins copy to connected
  computers by default — make both explicit choices.
- Outside-agent write grants cover every project — add project scope.
- Computer control is on by default for Scient Agent — default off.
- Discover leads with general services — reorder or stop calling it
  science-first.
- Weekly retraction check and background lookups have no off switch.
- `pdf-reader.md:132` contradicts `sources.md` on annotations.

## Limits

Read-only documentation and source review; the app was not run. Reviewer
claims were re-checked at the cited lines only. Long-term horizons and
kill criteria are the reviewers' proposals, not validated plans; dated
regulatory references in the reviewer reports were not independently
verified here.
