*[中文版](ai_customer_support_workflow.zh-TW.md)*

# Next-Generation AI Customer Support Workflow

> This workflow design is primarily built around scenarios where both sides discuss, by phone or meeting, a complex situation within a professional SaaS product, or a bug reported by an experienced customer. Even when the interaction isn't a live call, the underlying logic for making support more efficient applies equally to voice or text-based replies.

## 1. Design Goals

| Pain Point | Solution |
|---|---|
| Writing up the call summary / escalation afterward wastes time | Generate transcript, summary, and ticket in real time during the call — done by the time the call ends |
| Human laziness leads to thin summaries, forcing engineering to circle back to Tier 1 for details | AI structures the content live, so detail doesn't depend on memory |
| Tier 1 doesn't know the customer's past ticket / bug status and can't respond in real time | Live cross-reference against past tickets + JIRA status, surfaced in a side panel |
| Direction for the next meeting is unclear; customer and rep don't agree on "what's next" | AI auto-generates follow-up items and a suggested time window, then pushes a scheduling link |
| No mechanism to track when a ticket should actually close | A parent-ticket + sub-ticket (follow-up item) model — the parent only closes once every sub-item is resolved |
| Limited flexibility to compensate customers; soothing them requires layers of approval | Give Tier 1 a self-service allowance to issue demo access / subscription extensions within a set limit |

---

## 2. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      During the Call / Meeting                   │
│                                                                   │
│  Customer audio ──▶ [Real-time STT] ──▶ [Filler removal /        │
│                                            normalization]         │
│                                       │                          │
│                                       ▼                          │
│                       [Real-time Summary Agent]                  │
│                                       │                          │
│                    ┌──────────────────┴───────────────────┐      │
│                    ▼                                      ▼      │
│        [Context-Matching Agent]                 [Prompting Agent] │
│        - Past meeting records                    - What to ask next│
│        - CRM customer data                        - What to avoid │
│        - JIRA bug/ticket status                    saying        │
│                    │                              - Risk alerts   │
│                    │                                      │      │
│                    └──────────────┬───────────────────────┘      │
│                                   ▼                              │
│                   [Support Agent Side Panel UI]                  │
│              (live prompts, historical context, suggested lines) │
└─────────────────────────────────────────────────────────────────┘
                                   │
                          Call ends / hangs up
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Immediate Post-call Generation                  │
│                                                                   │
│  [Ticket Drafting Agent] ──▶ Parent ticket + escalation (if needed)│
│  [Follow-up Decomposition Agent] ──▶ Sub-tickets (action items)  │
│  [Next-Step Recommendation Agent] ──▶ Suggested follow-up window  │
│                                        + format (meeting / email) │
│  [CRM Sync Agent] ──▶ Writes to customer timeline & open items   │
└─────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Customer-side Wrap-up                      │
│                                                                   │
│  - Auto-sends a Calendly-style booking link (based on the        │
│    suggested time window)                                        │
│  - Or, if no meeting is needed, sends an email reply directly    │
│    (with summary and next steps)                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Workflow Stages

### Phase 0: Pre-call Brief
- The system detects an upcoming call/meeting with a specific customer (identified via calendar or caller ID).
- The **Pre-call Agent** automatically pulls:
  - All of that customer's open tickets and sub-item status
  - The summary and commitments from the last meeting
  - The latest engineering status on the corresponding JIRA bugs
- Produces a "30-second read" pre-call brief and pushes it to the support rep.

### Phase 1: During the Call (Real-time Processing)
1. **Real-time STT**: speech-to-text with speaker diarization.
2. **Filler removal / normalization**: strips filler words ("um," "like," "you know") while preserving meaning and emotional cues (e.g., a shift to a sharper tone).
3. **Rolling summary**: the summary updates continuously every 30–60 seconds or per topic segment, rather than waiting until the call ends.
4. **Context-Matching Agent** (runs continuously in the background):
   - Semantically compares the current conversation against past meeting records and CRM notes
   - Flags whether anything the customer says contradicts or repeats a past statement
   - Detects whether a bug/issue the customer mentions already has a corresponding JIRA ticket and pulls its latest status
5. **Prompting Agent** (rendered in the rep's side panel):
   - Suggests key follow-up questions (e.g., the customer mentions a performance issue without context → prompt: "Ask which feature and when it occurred")
   - Surfaces engineering status the rep can relay directly (e.g., "This bug was fixed in v2.3 — suggest the customer upgrade")
   - Flags risk (e.g., "This customer already expressed frustration last time — skip repeated apologies, lead with the solution")
   - Flags compliance / scripting red lines (commitments that cannot be made)

### Phase 2: Immediate Post-call Output (Auto-wrap-up)
The moment the call ends (or within seconds of hang-up), the system automatically completes:
1. **Transcript + structured summary**: background/motivation, customer sentiment, resolved items, unresolved items
2. **Parent ticket creation or update**: updates the existing ticket if this is a continuation, or creates a new one with key transcript excerpts and a suggested severity if it's a new issue
3. **Escalation decision**: AI determines whether escalation is needed based on rules (sentiment intensity, SLA breach, repeat occurrences, customer tier) and auto-fills an escalation draft (the rep confirms and submits with one click instead of typing from scratch)
4. **Follow-up item (sub-ticket) decomposition**: every action item/commitment from the call is broken into its own sub-item, tagged with:
   - Owner (us / customer / engineering)
   - Expected completion date
   - Linked parent ticket
5. **Next-Step Recommendation Agent**:
   - Suggests the next follow-up window based on the urgency and type of open sub-items (e.g., "within 3 business days," "pending the engineering fix")
   - Decides the format: a meeting → triggers the scheduling widget; a simple reply → generates an email draft directly

### Phase 3: Customer-side Wrap-up
- **Meeting needed**: the system sends a Calendly-style booking link based on the suggested window; the customer picks a slot, and a successful booking writes back to the CRM and the parent ticket.
- **No meeting needed**: AI drafts an email (summary, resolved items, next steps); the rep reviews and sends with one click.
- **Compensation**: if sentiment analysis + issue severity indicate the customer needs to be soothed, the side panel suggests "issue X days of demo access / subscription extension." The rep can approve it on the spot within their own allowance; the system logs the reason and allowance usage automatically for later auditing and limit adjustments.

### Phase 4: Tracking and Closure
- A parent ticket's status is a roll-up of all its sub-tickets (follow-up items):
  - All sub-items complete → the parent ticket can close
  - Any sub-item overdue → auto-reminds the owner and resurfaces it in the pre-call brief before the next interaction with that customer
- The CRM customer timeline shows each follow-up item as a card with its status (pending / in progress / done), so the account owner can see at a glance what's still owed to this customer.

---

## 4. AI Agent Responsibilities

| Agent | Responsibility | Primary Input | Primary Output |
|---|---|---|---|
| Pre-call Brief Agent | Summarizes customer background before the call | CRM, past tickets, JIRA | Brief card |
| STT / Normalization Agent | Real-time transcription, filler removal | Audio stream | Structured transcript |
| Rolling Summary Agent | Continuous rolling summary | Transcript | Segmented summaries |
| Context-Matching Agent | Compares against history, flags contradictions/repeats | Transcript, past records | Match results, alerts |
| JIRA Bridge Agent | Queries/syncs engineering status | Bug/feature keywords mentioned by the customer | JIRA ticket status |
| Prompting Agent | Suggests what to ask/say in real time | Transcript, match results, JIRA status | Side panel prompt cards |
| Risk & Compliance Agent | Detects sentiment risk and compliance red lines | Transcript, sentiment analysis | Alerts, compensation suggestions |
| Ticket Drafting Agent | Drafts the parent ticket / escalation post-call | Full transcript and summary | Ticket / escalation form |
| Follow-up Decomposition Agent | Breaks commitments into sub-tickets | Summary | Sub-ticket list |
| Next-Step Recommendation Agent | Suggests next-step format and timing | Sub-ticket urgency | Meeting invite / email draft |
| CRM Sync Agent | Writes all outputs back to the CRM timeline | All of the above | CRM update |

---

## 5. Data Model (Simplified)

```
Ticket (parent)
 ├─ id, customer_id, status (open/closed), severity
 ├─ source_call_id (links to the call/meeting record)
 ├─ summary, transcript_ref
 ├─ jira_links: [JIRA-1234, ...]
 ├─ escalation: { needed: bool, reason, status }
 └─ follow_up_items: [FollowUpItem]

FollowUpItem (sub-ticket)
 ├─ id, parent_ticket_id
 ├─ description
 ├─ owner (us / customer / engineering)
 ├─ due_date
 ├─ status (pending / in_progress / done / overdue)
 └─ resolution_note

CallRecord
 ├─ id, customer_id, participants, datetime
 ├─ transcript (with speaker diarization)
 ├─ rolling_summaries: [{timestamp, summary}]
 ├─ sentiment_trace
 └─ compensation_issued: { type: demo/subscription_extension, duration, issued_by, reason }
```

---

## 6. Permissions and Compensation Design

- Support reps have a tiered "compensation allowance" (e.g., Tier 1 can self-issue up to 7 days of demo access / subscription extension; anything beyond that requires Tier 2 approval).
- Issuing compensation requires selecting a reason category (service delay, bug impact, miscommunication, etc.) to support later root-cause and cost analysis.
- The system aggregates compensation usage monthly/quarterly so managers can decide whether to adjust allowances or prioritize fixing high-cost issue categories.

---

## 7. Suggested Success Metrics (KPIs)

- Average time reps spend writing up summaries/escalations after a call (target: near zero)
- Rate at which engineering has to circle back to the customer due to incomplete escalation info
- Follow-up overdue rate (overdue sub-tickets / total sub-tickets)
- Rate of duplicate tickets opened by the same customer for the same issue (validates whether context-matching actually reduces repeat issues)
- Customer satisfaction / renewal rate change after compensation is issued
- Pre-call brief usage rate and in-call prompt adoption rate (validates whether the AI prompts are actually being used)

---

## 8. Risks and Considerations

- **Privacy and compliance**: call transcripts involve personal data and potentially sensitive business information — customers must be clearly informed of recording/transcription and consent obtained, with tiered access control.
- **Trustworthiness of AI prompts**: prompts based on a stale or incorrect JIRA match could lead a rep to make a wrong commitment to the customer. Design a confidence score and data-source timestamp so reps can judge whether to trust a given prompt.
- **Over-reliance on AI summaries**: reps must retain a one-click edit/supplement step so AI misinterpretation doesn't distort the record.
- **JIRA data freshness**: the JIRA Bridge Agent must pull live status, not a stale cache, or prompts will mislead the customer.
- **Compensation abuse risk**: allowance caps and post-hoc audits are needed to prevent abuse or a perception of unfair treatment between customers.

---

## 9. Phased Rollout

| Phase | Scope | Notes |
|---|---|---|
| Phase 1 | Post-call auto-summary + parent ticket draft generation | Solves the "writing it up after the fact" problem first — lowest risk, most direct value |
| Phase 2 | JIRA integration + historical matching, plus the in-call prompting side panel | Requires stable transcript and ticket data before matching is reliable |
| Phase 3 | Follow-up sub-ticket decomposition + next-step recommendation + scheduling widget integration | Builds on a mature ticket structure |
| Phase 4 | Self-service compensation issuance + allowance audit dashboard | Requires an established trust baseline and governance rules before opening up this permission |

---

## 10. Summary

The core idea is to systematize what a human rep does in real time during a call — recalling past context, judging what to ask, writing the report afterward — into a workflow that AI agents can own, freeing reps to focus on conversation and judgment rather than documentation and admin. The key structural decision is the parent-ticket + sub-ticket model, which is what lets follow-up tracking and the pre-call brief form a clean closed loop.
