# Juno PM Prototype: P0 Signal Triage

## Prototype link

Open [`prototype.html`](prototype.html) locally in a browser. After publishing the repository with GitHub Pages, update this section with the public URL.

## Problem tested

PMs lose time gathering fragments from Slack, Support, and Jira before they can judge an escalation. The prototype tests whether a single evidence-grounded brief helps a PM reach a safe decision faster.

## Experience

1. Select a sample scenario or paste signal text.
2. Select **Analyze signals**.
3. Review candidate severity, evidence, confidence, unknowns, and next action.
4. Select **Approve escalation**, **Modify**, or **Dismiss**.
5. The system records the human disposition locally in the interface.

## Primary hypothesis

> If Juno consolidates scattered signals into a traceable recommendation with visible uncertainty, PMs will complete triage at least 50% faster without reducing decision quality.

## What the prototype proves

- A PM can understand evidence, severity, and uncertainty in one view.
- High-risk recommendations can end in a human approval checkpoint.
- Confidence alone is insufficient; source traceability and unknowns are essential.
- The interaction can fit into a Slack/Jira workflow without requiring a separate analytics tool.

## What it does not prove

- Production LLM accuracy or latency
- Live Slack, Notion, Jira, or Support integration
- Permission-aware retrieval
- Reliable duplicate detection at RocketShip scale
- Causal impact on PM productivity

## Test plan

Run five moderated sessions with PMs using three scenarios: true P0, ambiguous P1/P2, and low-impact duplicate request.

Measure:

- Time to disposition
- Correct severity band
- Whether the PM can identify supporting sources
- Trust rating from 1–5
- Edit/approval/dismissal rate
- Missed escalation and false-escalation rate

## Debrief

The prototype supports the product direction, but only for a supervised workflow. The safest launch posture is **read + draft**, with mandatory approval for incident escalation. Before production, Juno needs permission-aware retrieval, source-level citations, audit logging, red-team tests, and a measured baseline.

## Decision

Proceed to a four-week supervised pilot. Do not enable autonomous Jira updates, external messages, P0 declaration, or roadmap changes.
