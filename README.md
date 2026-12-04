## Abraham Robison

**I build the systems that let people and coding agents ship reliably: gated pipelines,
independent review, evaluation. Ex-Google Treasury.** I help finance organizations put AI
to work, and I design and ship agentic, full-stack AI systems — autonomous, judge-gated,
cost-aware — grounded in real financial work: treasury, forecasting, portfolio, risk, and valuation.

Most recently an **Applied AI Scientist (contract) at FEV**, building AI and data tooling for
private-asset valuation. Before that, **Senior Quantitative Analyst, Treasury at Google**, where I
led AI enablement for the finance org: I co-founded Treasury's AI/ML/Automation group, which vetted
SME ideas and got 2–5 AI projects a year funded and built, and I built DocIt, which turns training
videos into workflow documentation (~1,000 FTE hours a year saved). Earlier, **Senior Quantitative
Research Analyst at Russell Investments**, shipping applied-ML and forecasting systems into
large-scale finance operations.

### What I build

- **Agentic systems & LLM orchestration** — autonomous, judge-gated pipelines with cost ledgers and audit trails
- **Applied ML & forecasting** — self-improving models, closed-loop learning, decision systems
- **End to end** — research → models → data pipelines → UI → production
- **Cost-aware AI** — local-model routing with fail-safe fallback; distillation and efficiency

### Latest release: Skill Mesh v3

[Skill Mesh v3.0.2](https://github.com/aberson/skill-mesh/releases/tag/v3.0.2) is the latest
release. The catalog now holds 47 skills for Claude Code, with 45 also packaged for OpenAI Codex
(GitHub Copilot support is deprecated; v3.0.0 was its last release).
Shared behavior contracts connect planning, implementation, independent review, and
session continuity. Separate utility projects support retrieval, evidence, and validation.

[Explore all 47 workflows](https://github.com/aberson/skill-mesh/tree/main/docs/workflows)
· [Skill reference](https://github.com/aberson/skill-mesh/blob/main/documentation/skill-reference.md)
· [Install v3](https://github.com/aberson/skill-mesh#install-or-upgrade)
· [Portfolio case study](https://aberson.github.io/work/skill-mesh/)

### Selected projects

- **[Skill Mesh v3](https://github.com/aberson/skill-mesh)** — a released catalog of 47 agent skills for planning, building, reviewing, and shipping software. Shared contracts and host adapters package 45 portable skills for Claude Code and OpenAI Codex (GitHub Copilot deprecated, last shipped in v3.0.0); two remain Claude-native. Required independent-review capabilities stay explicit. *Markdown contracts; Python + PowerShell tooling.*
- **[Alpha4Gate](https://github.com/aberson/Alpha4Gate)** — a self-improving StarCraft II bot: a Claude-advised loop that reads its own telemetry and auto-commits fixes (gated by tests + validation games), plus a self-play arena with an Elo ladder. *Python, PyTorch/SB3, FastAPI, React.*
- **[toybox](https://github.com/aberson/toybox)** — a local-first home AI: passive listening (VAD + Whisper) → intent detection → a branching activity engine → parent-approval UI → a kids' PWA with generated sprites and on-device TTS. Runs fully offline. *Python/FastAPI + React/TypeScript.*
- **[np-finance](https://github.com/aberson/np-finance)** — a finance toolkit for non-profits: Google Sheets budgets, reimbursement review, and a coordinated five-report set. *Python, `mypy --strict`, GitHub Actions.*
- **[measure-twice](https://github.com/aberson/measure-twice)** — a local benchmarking toolkit for deciding which model should do which job with measurements instead of assertions: author suites, sweep them across a model roster, score through calibrated instruments, and keep an evidence ledger that ties every routing claim to the run behind it — or honestly marks it `ASSERTED`. *Python, stdlib-only core, `mypy --strict`.*
- **[citation-needed](https://github.com/aberson/citation-needed)** — gives every design choice buried in an LLM-facing file (skills, rules, `CLAUDE.md`, plans) a citation trail — research literature first, workspace provenance second — plus an anchored 0–100 score and a corpus that compounds across reviews. Reviews are read-only toward their targets; the CLI never calls an LLM. *Python, SQLite/FTS5.*
- **Pipeline utilities** — separate local-first tools for inspection and coordination: [tripwire](https://github.com/aberson/tripwire), [changed-check](https://github.com/aberson/changed-check), [heads-up](https://github.com/aberson/heads-up), [paper-trail](https://github.com/aberson/paper-trail), [find-again](https://github.com/aberson/find-again), [same-page](https://github.com/aberson/same-page), and [mesh-lens](https://github.com/aberson/mesh-lens). The [v3 integration table](https://github.com/aberson/skill-mesh#how-utility-projects-are-used) distinguishes actual callers, optional helpers, and deferred hookups; not every utility is installed or wired by the skill release. *Python.*
- **[shake_spear](https://github.com/aberson/shake_spear)** — a markdown-first creative-writing workshop: a stdlib-only `ss` CLI that scaffolds and manages independent story projects, with AI as coach and continuity assistant. The product is plain-markdown files on disk — no web app, no database, no API. *Python.*
- **[applied_learning](https://github.com/aberson/applied_learning)** — hands-on ML ramps (diffusion, knowledge distillation) with runnable notebooks; distillation tied to real cost reduction. *Jupyter.*
- **[walkies](https://github.com/aberson/walkies)** — a native dog-walking decision app fusing weather, air quality, and pavement temperature into a go/no-go verdict. *React Native, TypeScript.*

### Writing

- **[What My StarCraft II Bot Taught Me About Contract Drift](https://medium.com/@aberobison/what-my-starcraft-ii-bot-taught-me-about-contract-drift-9e3b368152cf)** — a postmortem from Alpha4Gate: the bot's trained network won an evaluation game against the built-in Easy AI, and its own evaluator logged the win as a crash. The bug lived in the handoff between two correct components (a changed ID shape); the lesson is to test the round trip end to end. *Medium, Oct 2026.*
- **[A StarCraft II bot, now with more Jev](https://medium.com/@aberobison/my-starcraft-ii-bot-now-with-more-jev-5581c1ff03d2)** — a proof of concept: Typesafe's hosted Jev decision model answered in a median ~0.53 s, versus a median ~6.2 s for my April 2026 Claude advisor run as a CLI subprocess — fast enough to make strategic calls in a live real-time game while a local decision graph (~300 nodes, nine lanes) issues every command. *Medium, Oct 2026.*

### How I build with AI

I treat agent work as a **pipeline with quality gates**: plan one step at a time, build each in
isolation, review with independent adversarial passes, and only then ship. Much of it runs as a
provider-neutral collection of agent skills I use daily — open-sourced as skill-mesh.

**Today, end to end** — from an idea to shipped work. Each idea gets a route: the full pipeline,
a bounded goal, or a direct task. I start each stage; agents do the work inside it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-today-dark.svg">
  <img alt="How work moves today: an idea is talked through in a live agent conversation and gets route advice. Core-pipeline work is planned, independently reviewed, redlined by me, wrapped and synced to issues; build-phase runs each build-step in an isolated worktree with tests, independent reviewers and landing gates. Bounded goals run with a budget and stop rule; direct tasks run inline with a named check. Results come to my acceptance, then wrap-up and hygiene." src="assets/pipeline-today-light.svg">
</picture>

**The core pipeline, zoomed in:**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/core-pipeline-dark.svg">
  <img alt="Plan, review, redline and wrap; sync issues and save a durable handoff; build-phase runs each build-step with its own checks, selected review lane and landing gates; acceptance and repository publishing follow." src="assets/core-pipeline-light.svg">
</picture>

Several skills use multi-agent fan-out — parallel reviewers, judge panels, and generate-then-grade
loops — so a change clears independent scrutiny before it lands.

<details>
<summary><b>Where it's heading</b> — future state: approved work queues and runs without me starting each stage</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-future-dark.svg">
  <img alt="Future state: one conversation on desktop or phone captures ideas. Route advice and plan approval work today; an outcome queue and an isolated builder VM are being built now; a scheduler, a coordinator that routes questions back to me, automatic reporting and live dashboards are planned. Every route keeps its project checks, and my acceptance stays separate." src="assets/pipeline-future-light.svg">
</picture>

Solid boxes work today, dashed blue boxes are being built now, and grey dashed boxes are planned.
The current focus is the isolated builder: a sandboxed VM where an agent can build and test
without reaching my own machine or home network.

</details>

→ **[github.com/aberson/skill-mesh](https://github.com/aberson/skill-mesh)** — the full
collection, now released as v3 with installation guidance and source-linked diagrams
generated through [Show Your Work](https://github.com/aberson/show-your-work).
Portable skills share behavior contracts across host adapters; native capabilities
and external dependencies remain explicit. [Drift Ranger](https://github.com/aberson/drift-ranger)
tracks intended outcomes, Find Again supports prior-work retrieval, and Citation Needed
owns evidence records for the citation workflows. These tools support the gates;
they do not replace independent review.

### GitHub activity

![Abraham Robison — top languages and recent GitHub activity](./github-metrics.svg)

### Background

10+ years across Google Treasury, Russell Investments, and BlackRock. MA Economics + Graduate
Certificate in Computational Finance (University of Washington); BS Computer Science + BA
Mathematics. Google Cloud Certified — Generative AI Leader.

**Stack:** Python · R · SQL · PyTorch · GCP/Vertex AI · BigQuery · FastAPI · React/TypeScript · Docker

*Bay Area · open to remote and relocation.*
