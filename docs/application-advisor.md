<!-- .slide: data-background-color="#191e1e" -->

# Application Advisor

### 🍋 → 🍬 Tanzu's tool for automating the sour parts

Notes:
12 min — deep dive into commercial product, how it works, why it matters for upgrades.

---

## What is Application Advisor?

Commercial product from VMware Tanzu that:

- Analyzes your existing Spring Boot application
- Generates SBOM and build metadata  
- Creates automated upgrade plans (no manual code changes)
- Applies transformations to modernize your app

> Zero manual coding.

---

## Why use it instead of manual upgrade?

| Manual                    | Application Advisor       |
|---------------------------|---------------------------|
| Days to weeks of dev time | Minutes                   |
| One app at a time         | Entire portfolio          |
| Risky (human error)       | Auditable, repeatable     |
| No SBOM generation        | Built-in CycloneDX output |

> Application Advisor automates what you'd do manually, faster and more reliably.

---

## Why not just point an AI agent at it?

| Coding agent (per-repo)                                          | Application Advisor                              |
|------------------------------------------------------------------|--------------------------------------------------|
| 💸 Tokens cost real money—every repo re-derives the same upgrade | Deterministic recipe, run once, reuse everywhere |
| 🎲 Non-deterministic: same upgrade, different code each run      | Same transform, same result, every time          |
| 🧩 Drift compounds towards unmaintainable                        | Auditable, repeatable across the whole portfolio |

> Even on-prem models aren't free: re-running AI for the *same* upgrade across hundreds of repos is wasteful, and the output diverges every time.

Alibaba case study — ~273 days, 70+ commits, 18 agents: [arxiv.org/abs/2603.03823](https://arxiv.org/abs/2603.03823)

Notes:
Token cost is real even for on-prem/self-hosted models—you're paying in compute to re-derive an upgrade you already solved once. The deeper problem is non-determinism: the same migration gets delivered differently each run, and across many repos and iterations the codebase drifts into something no one can maintain.

The Alibaba study makes this concrete: a single large migration ran **~273 days, 70+ commits, across 18 coordinated agents**. That's the cost of doing it the agentic way at scale—not a one-time recipe.

---

## AI has a place—use it to build OpenRewrite recipes

The win isn't AI *doing* the upgrade. It's AI *authoring the OpenRewrite recipe* that does:

- Use AI to **generate OpenRewrite recipes** for the migration
- Review the recipe once—deterministic, auditable
- Execute it **at scale, with consistency**, across every repo
- Application Advisor runs these transforms as part of its plan

> Let AI write the recipe; let the recipe do the work. One review, infinite consistent runs.

Notes:
This is the punchline of the section: AI is great at the *creative* part—drafting an OpenRewrite recipe from examples—and terrible at the *repetitive, must-be-identical* part. Author once with AI, review once, then run deterministically everywhere. That's the bridge between "AI is powerful" and "AI is non-deterministic and expensive."

---

## Commercial support context

Application Advisor is part of VMware Tanzu Spring:

- Day 0 access to security patches via Spring Enterprise Repository  
- Professional services for complex migrations  
- SLA-backed support

> You pay for time, reliability, and speed, not just the tool.
