# Cisco IQ Proactive AI Assistant — Prototype Conversation Flows

## Design Goals
- Keep the assistant **proactive but controlled**: it suggests actions and confirms before execution when impact is high.
- Use a consistent 5-step structure so users can quickly understand state and next actions.
- Include explicit user choices at each step and clear confirmations.
- End every workflow with optional reporting/audit output.

---

## Scenario 1 — Network Administrator: Critical Security Patch Required

**Persona:** Network Administrator  
**Trigger moment:** Immediately after login to Cisco IQ dashboard  
**Business priority:** Security compliance, downtime prevention

### Step-by-step prototype flow

1. **Trigger detection and priority alert**
   - **System condition:** Vulnerability intelligence + asset inventory shows Device X requires a critical patch within 48 hours.
   - **Assistant message:**
     > “A security patch is needed within 48 hours for device X. This is classified as critical due to active exploit risk.”
   - **UI elements:** Severity badge (Critical), impacted device list, countdown timer, “Review details” CTA.

2. **Guided recommendation (proactive plan offer)**
   - **Assistant message:**
     > “Would you like me to schedule a patch window during off-hours?”
   - **Suggested options:**
     - “Yes, use recommended window”
     - “Adjust timing”
     - “Show impacted dependencies first”
   - **Behind the scenes:** Assistant pre-checks maintenance policy, change freeze windows, and known dependency constraints.

3. **User response and negotiation of timing**
   - **User path A (quick accept):** “Yes.”
   - **User path B (adjust):** “Move it to tomorrow at 3 AM instead of tonight.”
   - **Assistant response examples:**
     - Path A: “Got it. I’ll use the lowest-traffic off-hours slot.”
     - Path B: “3 AM tomorrow is available. That still keeps us inside the 48-hour compliance window.”

4. **Execution and confirmation**
   - **Assistant message:**
     > “Patch scheduled for 2 AM. I’ll notify you upon completion.”
   - **Confirmation payload (UI/Chat):**
     - Device: Device X
     - Window: 2:00–2:30 AM local time
     - Pre-check: Config backup + health snapshot enabled
     - Rollback plan: Automatic if post-check fails
   - **Admin controls:** “Edit window”, “Cancel”, “Notify team channel”.

5. **Post-action follow-up and reporting**
   - **Assistant message after completion:**
     > “Patch completed successfully; would you like a summary report?”
   - **If user says yes:** Provide patch status, before/after software version, service impact, compliance state, and ticket link.
   - **If user says no:** Store report in activity feed and include downloadable audit log.

### Failure/exception branch (recommended in prototype)
- If patch fails validation:
  - Assistant: “Post-patch health checks failed on interface group A. I rolled back automatically. Would you like me to open a P1 incident and propose a new window?”

---

## Scenario 2 — Partner Manager: Contract Renewal Risk

**Persona:** Partner Manager  
**Trigger moment:** Dashboard login / morning digest  
**Business priority:** Revenue retention and renewal SLA

### Step-by-step prototype flow

1. **Trigger detection and alert**
   - **System condition:** Top-tier partner contract renews in 14 days; no legal approval yet.
   - **Assistant message:**
     > “A strategic partner contract is due for renewal in 14 days and is at risk due to pending approvals.”

2. **Proactive plan offer**
   - **Assistant message:**
     > “Would you like me to create a renewal action plan and schedule stakeholder reminders?”
   - **Options:**
     - “Yes, generate plan”
     - “Adjust reminder cadence”
     - “Show risk factors first”

3. **User confirmation or adjustment**
   - **User path A:** “Yes.”
   - **User path B:** “Set reminders every two days and include legal + finance.”
   - **Assistant response:** “Done. I’ve tailored reminders and included legal and finance reviewers.”

4. **Execution and scheduling confirmation**
   - **Assistant confirmation:**
     > “Renewal workflow is scheduled. First stakeholder reminder goes out at 9:00 AM tomorrow.”
   - **Plan details:** Owner assignments, dependency checklist, escalation date, draft review milestones.

5. **Post-action follow-up**
   - **Assistant message:**
     > “Initial reminders were sent and two approvals are complete; would you like a renewal status summary?”
   - **Optional outputs:** Risk score trend, pending approvers, predicted close probability.

---

## Scenario 3 — Network Administrator: Certificate Expiry Prevention

**Persona:** Network Administrator  
**Trigger moment:** Login or daily health scan  
**Business priority:** Service continuity, avoid trust failures

### Step-by-step prototype flow

1. **Trigger detection and alert**
   - **System condition:** SSL certificate for edge gateway expires in 7 days.
   - **Assistant message:**
     > “Certificate for edge gateway GW-12 expires in 7 days, which may disrupt secure traffic.”

2. **Proactive plan offer**
   - **Assistant message:**
     > “Would you like me to prepare a renewal and schedule deployment in a maintenance window?”

3. **User response**
   - **User path A:** “Yes.”
   - **User path B:** “Deploy Friday after 11 PM only.”
   - **Assistant:** “Confirmed. Friday 11 PM is available and policy-compliant.”

4. **Execution and confirmation**
   - **Assistant confirmation:**
     > “Certificate renewal deployment is scheduled for Friday at 11:00 PM. I’ll notify you once validation is complete.”
   - **Checks included:** Chain validation, handshake test, failover node sync.

5. **Post-action follow-up**
   - **Assistant message:**
     > “Certificate deployed successfully across all nodes; would you like a validation summary report?”

---

## Scenario 4 — NOC Lead: Capacity Hotspot Mitigation

**Persona:** NOC Lead / Senior Network Administrator  
**Trigger moment:** Real-time telemetry alert on login  
**Business priority:** Performance and incident avoidance

### Step-by-step prototype flow

1. **Trigger detection and alert**
   - **System condition:** Core link utilization predicted to exceed 95% during next business peak.
   - **Assistant message:**
     > “Traffic forecasts show Core Link C-7 may saturate during tomorrow’s peak window.”

2. **Proactive plan offer**
   - **Assistant message:**
     > “Would you like me to schedule a policy-based traffic rebalance during off-hours?”

3. **User response**
   - **User path A:** “Yes, use recommended policy.”
   - **User path B:** “Rebalance only non-critical traffic classes.”
   - **Assistant:** “Understood. I’ll apply the rebalance to non-critical classes only.”

4. **Execution and confirmation**
   - **Assistant confirmation:**
     > “Traffic rebalance is scheduled for 1:30 AM. I’ll confirm after post-change KPI checks.”
   - **KPI checks:** Latency, packet loss, top-application throughput, rollback threshold.

5. **Post-action follow-up**
   - **Assistant message:**
     > “Rebalance completed and peak utilization forecast dropped to 72%; would you like the optimization summary?”

---

## Reusable UX Pattern (for all Cisco IQ proactive flows)

Use this template for rapid scenario expansion:

1. **Detect** — “I found [issue/opportunity] with [urgency/time bound].”
2. **Offer** — “Would you like me to [recommended action]?”
3. **Negotiate** — User accepts or modifies constraints/time.
4. **Execute + Confirm** — “Scheduled/executed at [time]. I’ll notify you on completion.”
5. **Follow up** — “Completed successfully; would you like a summary report?”

This creates a consistent, trustworthy human-AI exchange while preserving human approval at control points.
