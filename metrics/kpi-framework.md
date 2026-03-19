# KPI Framework

**Product / Company:** [NAME]
**Author:** [YOUR NAME]
**Date:** [YYYY-MM-DD]

---

## KPI Hierarchy

```
North Star Metric
└── L1 Metrics (business health)
    ├── Growth
    ├── Retention
    ├── Revenue
    └── Quality
        └── L2 Metrics (team-level)
            ├── Feature adoption
            ├── Funnel conversion
            ├── Segment performance
            └── Leading indicators
                └── L3 Metrics (operational)
                    ├── Daily tracking
                    └── Alert thresholds
```

---

## North Star Metric

| Metric | Owner | Target | Current | Cadence |
|--------|-------|--------|---------|---------|
| [NSM] | [EXEC] | [N] | [N] | Weekly |

---

## L1: Business Health KPIs

*These are reported to leadership and the board.*

| Metric | Definition | Owner | Target | Current | Cadence |
|--------|-----------|-------|--------|---------|---------|
| **Growth** | | | | | |
| New [users/customers] | [DEF] | [OWNER] | [N] | [N] | Monthly |
| Growth rate | [DEF] | [OWNER] | [N%] | [N%] | Monthly |
| **Retention** | | | | | |
| [M1/M3/M6] Retention | [DEF] | [OWNER] | [N%] | [N%] | Monthly |
| NRR | [DEF] | [OWNER] | [N%] | [N%] | Monthly |
| **Revenue** | | | | | |
| ARR | [DEF] | [OWNER] | $[N] | $[N] | Monthly |
| Churn | [DEF] | [OWNER] | [N%] | [N%] | Monthly |
| **Quality** | | | | | |
| NPS | [DEF] | [OWNER] | [N] | [N] | Quarterly |
| Uptime | [DEF] | [OWNER] | [N%] | [N%] | Weekly |

---

## L2: Product Team KPIs

*Tracked by the PM team. Tie directly to team OKRs.*

### [TEAM / FEATURE AREA 1]

| Metric | Definition | Owner | Target | Current | Cadence |
|--------|-----------|-------|--------|---------|---------|
| [METRIC] | [DEF] | [PM] | [N] | [N] | [FREQ] |
| [METRIC] | [DEF] | [PM] | [N] | [N] | [FREQ] |

### [TEAM / FEATURE AREA 2]

| Metric | Definition | Owner | Target | Current | Cadence |
|--------|-----------|-------|--------|---------|---------|
| [METRIC] | [DEF] | [PM] | [N] | [N] | [FREQ] |

---

## L3: Operational Metrics & Alerts

*Daily tracking. Alerts fire when thresholds are crossed.*

| Metric | Alert Threshold | Owner | Alert Channel |
|--------|----------------|-------|--------------|
| [METRIC] | [CONDITION — e.g., "drops >5% day-over-day"] | [NAME] | [SLACK/EMAIL] |
| Error rate | > [N%] | [NAME] | [CHANNEL] |
| Latency p95 | > [Nms] | [NAME] | [CHANNEL] |

---

## Metric Definitions Glossary

Define every metric precisely. Ambiguity in definitions creates meaningless arguments.

| Metric | Precise Definition | Numerator | Denominator | Exclusions |
|--------|--------------------|-----------|-------------|------------|
| [METRIC] | [FULL DEFINITION] | [WHAT'S COUNTED] | [WHAT IT'S DIVIDED BY] | [WHAT'S EXCLUDED AND WHY] |

---

## Metric Governance

**Who can change a metric definition?** [NAME / ROLE]
**How are changes communicated?** [PROCESS]
**How often are KPIs reviewed?** [QUARTERLY]

**When to add a new KPI:**
- It answers a question no existing metric answers
- There's a clear owner
- You can instrument it within [N] weeks

**When to retire a KPI:**
- The team no longer makes decisions based on it
- It's redundant with another metric
- It's been constant for 2+ quarters with no action taken

---

## KPI Review Log

| Date | Change | Rationale | Approved By |
|------|--------|-----------|------------|
| [DATE] | [CHANGE] | [REASON] | [NAME] |
