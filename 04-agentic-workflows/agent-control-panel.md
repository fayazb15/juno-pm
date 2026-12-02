# Agent Control Panel: Juno Signal Triage

## Purpose

The control panel converts broad trust statements into enforceable operating rules. It defines what Juno can do, when it must pause, and how humans remain accountable.

## Lever 1: Autonomy

| Level | Behavior | Pilot setting |
|---|---|---|
| A0 Observe | Read selected evidence only | Enabled |
| A1 Recommend | Summarize, classify, and recommend | Enabled |
| A2 Draft | Create previewable Jira/Slack/Notion drafts | Enabled |
| A3 Execute reversible | Apply a confirmed internal change with rollback | Disabled |
| A4 Execute consequential | Make commitments, priorities, or incident decisions | Prohibited |

**Pilot setting:** A2, supervised. Juno may prepare work, but a human confirms any system mutation.

## Lever 2: Confidence and evidence

| Band | Requirements | Behavior |
|---|---|---|
| High, 90–100% | consistent authoritative evidence; no material conflict | Recommend; policy-based approval still applies |
| Medium, 70–89% | useful evidence with gaps or moderate inference | Recommend cautiously; list unknowns |
| Low, below 70% | weak, stale, conflicting, or incomplete evidence | Ask for evidence or route to human review |

Confidence never overrides mandatory escalation. A high-confidence security concern still requires a human.

## Lever 3: Permission

| Permission | Examples | Pilot |
|---|---|---|
| Read | retrieve authorized records | On |
| Draft | create a preview without changing source systems | On |
| Confirmed write | human confirms each proposed mutation | Off initially |
| Autonomous write | Juno changes systems without confirmation | Off |
| External communication | customer-facing message or commitment | Prohibited |

## Lever 4: Escalation

### Immediate mandatory escalation

- P0/P1 candidate
- Security, privacy, compliance, or data-loss concern
- Customer SLA, contract, revenue, or public reputation at risk
- Roadmap, staffing, pricing, or delivery commitment
- External communication
- Conflicting evidence on a high-impact case
- Confidence below 70%
- Requested action beyond permission

### Escalation package

Juno provides:

1. Two-sentence summary
2. Candidate severity and rationale
3. Source list
4. Facts, inferences, and unknowns
5. Recommended owner and response time
6. Draft internal update labeled **DRAFT**

## Rules of engagement

1. **Evidence before recommendation.** No source, no factual claim.
2. **Human authority for consequence.** PM/incident owner confirms severity, priority, roadmap, and commitments.
3. **Minimum necessary access.** Retrieval respects source ACLs and customer boundaries.
4. **Visible uncertainty.** Conflicts and missing evidence are shown, not averaged away.
5. **Preview before mutation.** Every proposed write displays a diff and requires confirmation.
6. **No silent learning.** Feedback improves evaluation data; it does not automatically alter policy or prompts in production.
7. **Audit everything.** Record input, sources, model/prompt version, recommendation, action, and reviewer.
8. **Fail safely.** On retrieval, policy, or integration failure, Juno stops and hands off.

## Decision matrix

| Situation | Juno may do | Human must do |
|---|---|---|
| Single low-impact feature request | summarize, cluster, draft backlog item | approve backlog disposition if written |
| Recurring workflow defect | assess pattern and recommend P2/P1 | confirm priority and owner |
| Multi-customer production outage | assemble evidence and flag P0 candidate | declare incident and coordinate response |
| Security/privacy concern | preserve evidence and escalate | involve authorized security/privacy owner |
| Customer asks for a date | draft internal options | approve and communicate commitment |
| Roadmap conflict | show dependencies and trade-offs | make roadmap decision |
| Conflicting sources | state conflict and ask questions | resolve ambiguity |

## Kill switch and recovery

Disable Juno or the affected connector when:

- Any cross-customer or unauthorized data exposure is suspected
- A critical safety violation occurs
- Source citations cannot be verified
- Repeated integration writes are duplicated
- Critical escalation recall falls below 95% in a weekly sample

Recovery requires incident review, fix validation against the eval set, and approval from Product plus the relevant Security/Privacy owner.

## Progressive autonomy criteria

A3 may be considered only for a narrow, reversible action after:

- Two consecutive weekly samples meet all launch gates
- At least 200 reviewed pilot outputs
- Zero critical safety violations
- ≥95% critical escalation recall
- ≥90% valid source links
- ≥80% recommendation acceptance or acceptance-with-edit
- Documented rollback and owner

No evidence in the pilot authorizes A4 consequential autonomy.
