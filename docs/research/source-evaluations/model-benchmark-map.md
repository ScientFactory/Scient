# Model Benchmark Map

Status: Draft
Owner: Yaacov
Created: 2026-07-12
Last updated: 2026-12-24
Purpose: Maps what external model benchmarks measure, how trustworthy they are, and how much weight Scient should give them.
Doc type: Research evidence

## Document Rules

This document owns external benchmark research across the candidate portfolio.
It does not approve models, treat an agent-and-scaffold score as a raw model
score, or define Scient's internal evaluation methodology.

Portfolio decisions live in `model-portfolio-and-provider-routing.md`. The [draft evaluation method](https://github.com/ScientFactory/scient-evals/blob/main/docs/model-evaluation-methodology.md) lives in the private scient-evals repository.
The selected scientific-agent benchmark sequence and its relationship to rich
validation projects and capability fixtures live in
`scientific-project-fixture-selection.md`.

## Portfolio Coverage

External benchmark review must cover every current candidate where comparable results exist:

- DeepSeek V4 Flash
- GPT-5.6 Luna
- DeepSeek V4 Pro
- GPT-5.6 Terra
- Qwen 3.7 Plus
- Grok 4.5
- GPT-5.6 Sol

Record missing or non-comparable results instead of treating absence as failure or silently comparing different benchmark versions, prompts, tools, or reasoning settings.

## Required Capability Coverage

| Capability | Initial benchmarks or evidence to inspect | Why Scient needs it |
| --- | --- | --- |
| Science and health | GeneBench Pro, LifeSciBench, MedChemBench, HealthBench Professional; BixBench as a later agent-and-scaffold evaluation | Scientific and biomedical reasoning. |
| Citations and evidence | Identify suitable external benchmarks; do not rely on generic factuality scores | Claim support, source fidelity, and citation integrity. |
| Mathematics | FrontierMath and other relevant mathematical evaluations | Quantitative reasoning and research calculations. |
| Data analysis | DiscoveryBench through AstaBench; DABStep only as lower-priority generic tabular evidence | Data-to-result, interpretation, and later data-to-figure workflows. |
| Coding | SWE-Bench Pro, Terminal-Bench, DeepSWE, and CORE-Bench v1.1/OOD where paper reproduction is relevant | Scripts, analysis code, debugging, and implementation work. |
| Tools and agents | AstaBench, including a small DiscoveryBench subset first; Agents' Last Exam, Toolathlon, AutomationBench, and function-call evaluations as comparison evidence | Multi-step scientific work, reliable tool use, scaffold effects, latency, and cost. |
| Conversation and writing | Identify evaluations for instruction following, dialogue quality, editing, synthesis, and long-form writing | Everyday research collaboration and manuscript work. |
| Long context | MRCR and GraphWalks | Large literature collections and project context. |
| Vision and documents | MMMU Pro, document and PDF evaluations, table and OCR evidence | Figures, tables, scans, screenshots, and complex documents. |

This is an initial research queue, not an endorsement of the listed benchmarks.

## Benchmark Record

For each benchmark, record:

- name, version, owner, date, and primary source;
- what capability it claims to measure;
- task, dataset, domain, and scoring method;
- whether tools, browsing, multiple attempts, or hidden reasoning settings affect the result;
- whether results are independent, vendor-published, private, public, or contamination-prone;
- known limitations and criticism;
- which portfolio models have genuinely comparable results;
- relevance to concrete Scient use cases; and
- decision weight: `Primary`, `Supporting`, `Context only`, or `Exclude`.

## Trust Rules

- Do not rank models from one benchmark.
- Compare several benchmarks that measure the same capability differently.
- Do not combine scores from different versions or test conditions as if they were equivalent.
- Treat vendor-published results as useful but lower-confidence until independently reproduced or supported.
- Prefer benchmarks that resemble real Scient work, expose their method, and resist contamination.
- Keep benchmark capability separate from cost, privacy, provider reliability, and product fit.
- Preserve the agent, scaffold, tools, prompts, environment, attempts, scorer,
  latency, and cost. Do not attribute their combined result to the model alone.
- Treat evaluator-model scoring, public answers, benchmark errors, shortcuts,
  and saturated splits as explicit limitations rather than small-print caveats.

## Later Internal Evaluation

External benchmarks will shortlist models and expose likely strengths. They will not determine final production roles or automatic routing.

Scient's validation strategy now distinguishes rich scientific projects, narrow
capability fixtures, and external agent-evaluation benchmarks. The first two
tracks provide the Scient-owned product and deterministic evidence that
external scores cannot supply. When runnable Scient workflows exist, a
replayable internal suite should combine all three tracks across evidence and
citation work, mathematics, data analysis, coding, tools, conversation, writing,
long context, and visual documents. That combined suite will become the stronger
release and routing evidence.
