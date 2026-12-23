## Abraham Robison

**AI enablement and agent tooling engineer with quantitative finance depth.** I build the
systems that let people and coding agents ship software reliably: work is planned one step at
a time, built in isolation, checked by independent reviewers, and only then shipped.

One result: version 3 of [Skill Mesh](https://github.com/aberson/skill-mesh), my open-source
set of agent skills, cut its own full release test run from about 3 h 46 min to about
1 h 05 min ([case study](https://aberson.github.io/work/skill-mesh/),
[release](https://github.com/aberson/skill-mesh/releases/tag/v3.0.4)).

[Portfolio](https://aberson.github.io/) · [Resume (PDF)](https://aberson.github.io/resume.pdf) ·
[LinkedIn](https://www.linkedin.com/in/abraham-robison-7183982a/) ·
[Contact](https://aberson.github.io/#contact)

### Main projects

- **[Skill Mesh](https://github.com/aberson/skill-mesh)**: skills that make one Claude Code or
  OpenAI Codex window plan, build, check and ship a project with you, one step at a time.
  Released, with install instructions and a diagram for every workflow.
  *Markdown contracts; Python and PowerShell tooling.*
- **[Alpha4Gate](https://github.com/aberson/Alpha4Gate)**: a StarCraft II bot that improves
  itself. A Claude-advised loop reads the bot's own telemetry and commits fixes, gated by tests
  and validation games, with a self-play ladder to measure progress.
  *Python, PyTorch, FastAPI, React.*
- **[np-finance](https://github.com/aberson/np-finance)**: a finance toolkit for non-profit
  organizations, in real use: budgets in Google Sheets, reimbursement review, and a set of five
  coordinated reports. *Python, strict type checking.*
- **say-no-more** (private): a game I am building now with this same setup. It stays private
  until it is closer to release.

Also public: [Passing Notes](https://github.com/aberson/passing-notes) (notes and hand-offs
between agent sessions), [measure-twice](https://github.com/aberson/measure-twice) (measuring
which model should do which job, with the evidence kept), and
[always-best-estimates](https://github.com/aberson/always-best-estimates) (a portfolio
forecasting engine).

### How I work with agents

I design the system, write the plans and the rules, and decide what ships. Coding agents write
most of the code under those plans. Independent agent reviewers check each change before it
lands, and I check the result against real use. The repositories show this openly, including the
agent instruction files and the review evidence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/core-pipeline-dark.svg">
  <img alt="Plan, review, redline and wrap; sync issues and save a durable handoff; build-phase runs each build-step with its own checks, selected review lane and landing gates; acceptance and repository publishing follow." src="assets/core-pipeline-light.svg">
</picture>

### Background

Most recently **Applied AI Scientist (contract) at FEV Analytics** (April to July 2026),
building AI and data tooling for private-asset valuation. Before that, **Senior Quantitative
Analyst, Treasury at Google**, where I led AI enablement for the finance organization: I
co-founded Treasury's AI/ML/Automation group, which vetted ideas from subject experts and got
2 to 5 AI projects a year funded and built, and I built DocIt, which turns training videos into
workflow documentation (about 1,000 hours a year saved). Earlier, **Senior Quantitative Research
Analyst at Russell Investments**, shipping applied-ML and forecasting systems into large-scale
finance operations, and before that BlackRock.

MA Economics and Graduate Certificate in Computational Finance (University of Washington);
BS Computer Science and BA Mathematics. Google Cloud Certified, Generative AI Leader.

**Stack:** Python · R · SQL · PyTorch · GCP/Vertex AI · BigQuery · FastAPI · React/TypeScript · Docker

### Writing

- **[What My StarCraft II Bot Taught Me About Contract Drift](https://medium.com/@aberobison/what-my-starcraft-ii-bot-taught-me-about-contract-drift-9e3b368152cf)**:
  the bot won an evaluation game and its own evaluator logged the win as a crash. The bug lived
  in the hand-off between two correct components.
- **[A StarCraft II bot, now with more Jev](https://medium.com/@aberobison/my-starcraft-ii-bot-now-with-more-jev-5581c1ff03d2)**:
  a proof of concept where a hosted decision model answered in about half a second, fast enough
  to make strategic calls in a live game.

### GitHub activity

![Abraham Robison: top languages and recent GitHub activity](./github-metrics.svg)

*Bay Area · open to remote and relocation.*
