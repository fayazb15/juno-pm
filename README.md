# Juno PM

**An AI Associate Product Manager that turns fragmented product signals into prioritized, evidence-backed action while keeping consequential decisions with humans.**

**Author:** Fayaz Beldar  
**Course:** Product School, AI Product Management Certification  
**Scenario:** RocketShip, B2B SaaS for enterprise data teams

## Executive summary

RocketShip's growth has created **Signal Collapse**: customer escalations, support tickets, engineering issues, sales requests, and roadmap questions arrive faster than PMs can synthesize them. PM headcount is frozen, so hiring cannot solve the problem.

Juno PM works inside Slack, Notion, and Jira to:

1. **Synthesize** fragmented product signals into grounded insights.
2. **Draft** the product artifacts that unblock delivery.
3. **Prioritize** risks and escalations that deserve human attention.

Juno automates information processing, not product accountability. It may read, summarize, cluster, and draft. PMs retain final authority over P0 declarations, roadmap priority, customer commitments, privacy/security decisions, and external communication.

## Product thesis

> Juno compresses the distance between product signal and informed decision.

## North-star outcome

Reduce median **signal-to-decision time by 50%** during the pilot while achieving at least **90% PM acceptance** of recommendations and **zero critical safety violations**.

These are pilot targets. Baselines and achieved values must be measured during deployment.

## Module artifacts

- [M1 · Prompting](01-prompting/skill-file.md): Signal Triage skill file
- [M2 · Prototype](02-prototype/prototype.md): Working P0 Signal Triage prototype and debrief
- [M3 · Harness / AI PRD](03-harness-prd/prd.md): Product requirements for all six harness surfaces
- [M4 · Agentic Workflows](04-agentic-workflows/agent-control-panel.md): Control panel for autonomy, confidence, permissions, and escalation
- [M5 · Evals & Guardrails](05-evals/human-rubric.md): Human evaluation rubric, pass bar, and test plan
- [M6 · Final Presentation](final-presentation.html): Integrated product narrative and impact plan

## How to run the prototype

Open `02-prototype/prototype.html` in a browser. Choose a sample signal or enter a new one, then select **Analyze signals**. The prototype uses deterministic local rules, not a production LLM or live RocketShip data. Its purpose is to test the decision experience and trust model.

## Repository structure

```text
juno-pm/
├── README.md
├── final-presentation.html
├── 01-prompting/
│   └── skill-file.md
├── 02-prototype/
│   ├── prototype.md
│   └── prototype.html
├── 03-harness-prd/
│   └── prd.md
├── 04-agentic-workflows/
│   └── agent-control-panel.md
└── 05-evals/
    └── human-rubric.md
```

## Pilot recommendation

Run a four-week supervised pilot with 5–8 PMs and historical plus live-but-nonbinding signals. Start with read-and-draft permissions. Expand autonomy only when evaluation results meet the pass bar for two consecutive weekly samples.
