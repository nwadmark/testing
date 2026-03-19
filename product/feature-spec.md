# Feature Specification

**Feature:** [NAME]
**Parent PRD:** [LINK]
**Author:** [YOUR NAME]
**Engineer:** [NAME]
**Designer:** [NAME]
**Date:** [YYYY-MM-DD]
**Scope:** [SMALL / MEDIUM / LARGE]
**Status:** `#draft` / `#ready-for-dev` / `#in-progress` / `#done`

---

## What We're Building

[2-3 sentences. What is this feature and what user problem does it solve?]

---

## Acceptance Criteria

The feature is complete when:

- [ ] [CRITERION 1 — specific, testable]
- [ ] [CRITERION 2]
- [ ] [CRITERION 3]
- [ ] Error states are handled: [DESCRIPTION]
- [ ] Performance target met: [e.g., "loads in <200ms"]
- [ ] Accessible: [WCAG level or specific requirements]
- [ ] Analytics event fires: [EVENT NAME + PROPERTIES]

---

## Functional Requirements

### Core Behavior

**Trigger:** [WHAT INITIATES THIS FEATURE]
**Action:** [WHAT THE SYSTEM / USER DOES]
**Result:** [WHAT STATE WE END UP IN]

### States

| State | When It Occurs | UI/UX Behavior |
|-------|---------------|----------------|
| Default | [CONDITION] | [DESCRIPTION] |
| Loading | [CONDITION] | [DESCRIPTION] |
| Success | [CONDITION] | [DESCRIPTION] |
| Error | [CONDITION] | [DESCRIPTION] |
| Empty | [CONDITION] | [DESCRIPTION] |

---

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Performance | [e.g., p95 latency <500ms] |
| Availability | [e.g., 99.9% uptime] |
| Error rate | [e.g., <0.1%] |
| Browser support | [e.g., Chrome 90+, Safari 14+] |
| Mobile | [e.g., iOS 14+, Android 10+] |

---

## Analytics

Events to instrument:

| Event Name | When | Properties |
|------------|------|-----------|
| [event_name] | [TRIGGER] | [PROPERTIES: key, value] |
| [event_name] | [TRIGGER] | [PROPERTIES] |

---

## Design

**Designs:** [FIGMA LINK]
**Prototype:** [LINK if exists]

Key design decisions made:
- [DECISION + RATIONALE]

---

## Edge Cases & Error Handling

| Scenario | Expected Behavior |
|----------|------------------|
| [EDGE CASE] | [WHAT SHOULD HAPPEN] |
| Network failure | [BEHAVIOR] |
| Timeout | [BEHAVIOR] |
| Invalid input | [BEHAVIOR] |

---

## Dependencies

- [INTERNAL SERVICE / API]
- [EXTERNAL DEPENDENCY]

---

## Out of Scope

- [THING WE'RE NOT DOING IN THIS SPEC]

---

## Open Questions

| Question | Owner | Status |
|----------|-------|--------|
| [QUESTION] | [NAME] | [OPEN / ANSWERED] |
