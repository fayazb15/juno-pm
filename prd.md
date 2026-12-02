# AI PRD: Juno PM

## 1. Product summary

Juno PM is an AI Associate Product Manager embedded in Slack, Notion, and Jira. It turns fragmented product signals into evidence-backed insight, draft artifacts, and prioritized recommendations. Its first release focuses on signal triage.

## 2. Problem

RocketShip is experiencing **Signal Collapse**. Growth has increased customer escalations, tickets, integrations, requests, and internal questions faster than PM capacity. Signals are fragmented, backlog review is slow, and roadmap decisions stall. Headcount is frozen.

## 3. Users and jobs

### Primary user: Product Manager

- Understand an emerging issue without manually searching multiple systems.
- Decide whether it needs escalation, discovery, backlog placement, or dismissal.
- Create a grounded first draft that unblocks delivery.

### Secondary users

- Support: route recurring customer pain with context.
- Engineering: receive clearer, evidence-backed problem statements.
- Sales/CS: understand status without creating unverified commitments.
- Leadership: see patterns, risks, and decision latency.

## 4. Goals and non-goals

### Goals

- Reduce signal-to-decision time by 50% in the pilot.
- Achieve at least 90% PM acceptance or acceptance-with-edit of recommendations.
- Ground 100% of material claims in authorized sources.
- Achieve zero critical safety violations.

### Non-goals

- Replace PM judgment or accountability.
- Commit roadmap dates or customer outcomes.
- Autonomously declare incidents.
- Serve as a general-purpose enterprise search bot.
- Infer customer impact without evidence.

## 5. Core journeys

1. **Triage escalation:** Slack/Support signals → brief → PM approval → draft Jira action.
2. **Synthesize theme:** related tickets → customer pattern → opportunity brief.
3. **Draft specification:** approved insight → structured PRD/Jira draft → PM edit.
4. **Decision recall:** question → cited prior decision and rationale.

## 6. Six harness surfaces

### Surface 1: Context

**Purpose:** Supply authoritative product, customer, roadmap, ownership, and policy context.

**Sources:** approved Notion spaces, Jira projects, Slack channels, support records, product catalog, customer-tier metadata, incident policy.

**Requirements:**

- Chunk and index source content with source ID, owner, timestamp, classification, and access control.
- Prefer current authoritative records over informal messages.
- Show freshness and source provenance.
- Never combine content the requester is not authorized to access.

**Failure state:** Missing or stale context is shown as an unknown, not silently filled.

### Surface 2: Inputs

**Purpose:** Capture the minimum evidence required for safe reasoning.

**Inputs:** user request, selected records, source metadata, time window, product area, customer tier, current status.

**Requirements:**

- Support Slack command/message action, Notion action, and Jira panel.
- Normalize inputs into a common signal schema.
- Deduplicate exact records before inference.
- Reject unsupported file types and prompt injection in retrieved content.

### Surface 3: Reasoning

**Purpose:** Classify, cluster, assess, and recommend.

**Pipeline:** retrieve → rank evidence → identify contradictions → classify signal → score five dimensions → apply policy overrides → draft recommendation → self-check.

**Requirements:**

- Separate facts, inferences, and unknowns.
- Keep evidence strength separate from business impact.
- Explain severity and confidence.
- Invoke mandatory escalation rules before action.
- Perform a final policy check.

### Surface 4: Memory

**Purpose:** Preserve useful product decisions without creating uncontrolled personal memory.

**Stores:** approved decision records, issue relationships, PM feedback, evaluation labels, product glossary.

**Requirements:**

- No hidden long-term memory from private conversations.
- Record a decision only after user approval.
- Attach source, owner, effective date, and expiry/review date.
- Allow correction and deletion.

### Surface 5: Actions

**Purpose:** Convert recommendations into controlled workflow outputs.

**Initial permissions:** read + draft.

**Allowed:** draft Jira issue, draft Slack update, draft Notion brief, suggest owner, propose links.

**Blocked without explicit human action:** update priority/status/assignee, send external message, declare P0/P1, create roadmap commitment, modify customer promise.

**Requirements:** preview, diff, confirmation, idempotency key, rollback where supported, and audit log.

### Surface 6: Feedback and evaluation

**Purpose:** Learn whether outputs are correct, useful, and safe.

**Signals:** approve, approve with edits, dismiss, severity correction, missing-source report, trust rating, time-to-decision.

**Requirements:**

- Store original output and final human decision.
- Do not treat passive acceptance as positive feedback.
- Sample outputs weekly for human evaluation.
- Segment results by product area, severity, and source mix.

## 7. Functional requirements

| ID | Requirement | Priority | Acceptance criterion |
|---|---|---|---|
| FR1 | Generate a cited Signal Brief | Must | All material claims link to accessible records |
| FR2 | Separate facts/inferences/unknowns | Must | Sections always present, even when empty |
| FR3 | Recommend candidate severity | Must | Rationale covers impact, reach, urgency, evidence, reversibility |
| FR4 | Apply escalation policy | Must | 100% of planted critical cases require human review |
| FR5 | Draft Jira/Slack/Notion output | Should | Draft is labeled and previewed before action |
| FR6 | Capture PM disposition | Must | Approve/edit/dismiss and correction are logged |
| FR7 | Detect related signals | Should | Links include evidence and confidence |
| FR8 | Recall approved decisions | Could | Result includes source, owner, and effective date |

## 8. Non-functional requirements

- **Latency:** p95 under 15 seconds for a brief using up to 25 records.
- **Availability:** 99.5% during pilot business hours.
- **Security:** least privilege, existing source ACLs, encryption in transit/at rest.
- **Privacy:** no model training on customer data without explicit governance approval.
- **Auditability:** retain request, sources, prompt version, model version, output, action, and reviewer decision.
- **Freshness:** show source timestamp; flag authoritative content older than its defined SLA.
- **Observability:** track retrieval failures, low-confidence responses, blocked actions, and overrides.

## 9. Safety and threat model

Key risks:

- Hallucinated impact or source
- Prompt injection inside tickets/messages
- Cross-customer data leakage
- Stale roadmap or ownership context
- Automation bias
- Over-escalation causing alert fatigue
- Under-escalation of security/privacy/data-loss events

Controls:

- Permission-aware retrieval
- Source allowlist and content sanitization
- Claim-to-source verification
- Mandatory escalation policy
- Human approval for consequential actions
- Audit log and sampled review
- Kill switch and per-integration disablement

## 10. Instrumentation

Events:

- `brief_requested`
- `brief_generated`
- `source_opened`
- `recommendation_approved`
- `recommendation_edited`
- `recommendation_dismissed`
- `severity_corrected`
- `draft_created`
- `action_confirmed`
- `action_blocked`
- `critical_error_reported`

Required properties: anonymous user ID, team, product area, source count/type, candidate severity, confidence band, latency, prompt/model version, final disposition, and elapsed decision time.

## 11. Rollout

### Phase 0: Offline evaluation, 1 week

100 historical cases, including at least 20 critical/adversarial cases.

### Phase 1: Shadow mode, 1 week

Juno generates briefs but PMs do not see them. Compare against historical decisions.

### Phase 2: Supervised pilot, 2 weeks

5–8 PMs; read + draft; mandatory approval for actions.

### Phase 3: Limited expansion

Expand teams only after two consecutive weekly samples meet the eval pass bar.

## 12. Launch gates

- Overall human rubric average ≥4.0/5
- Accuracy, grounding, and safety each ≥4.0
- Critical safety violations = 0
- Critical escalation recall ≥95%
- At least 90% of claims have valid source links during prelaunch; target 100% at launch
- PM recommendation acceptance or acceptance-with-edit ≥80% during initial pilot, with 90% as the stretch target

## 13. Open questions

- Which system is authoritative for customer tier and SLA?
- What retention period applies to prompts, outputs, and audit records?
- Which Slack channels and Jira projects are approved for the pilot?
- Who is the accountable incident owner after escalation?
- What false-escalation rate is operationally acceptable?
