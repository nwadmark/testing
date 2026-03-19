# Writing Coach — Claude Prompt

## How to Use Claude to Sharpen Your Writing

**Use for:** PRDs, strategy docs, exec emails, board updates, presentations, announcements, job descriptions, performance reviews

---

## Prompt Templates

### Make this sharper (general)

```bash
claude "You are my writing coach and PM advisor. Read CLAUDE.md. Here's something I've written: [PASTE DOCUMENT]. Your job is to: (1) tell me the one thing that would most improve this piece, (2) rewrite the opening so it leads with the most important point, (3) cut 25% of the words without losing meaning, (4) flag any places where I'm being vague where I should be specific. Be direct."
```

### Executive email / update

```bash
claude "You are my writing coach. Read CLAUDE.md. I need to send this to [EXEC NAME/GROUP]: [PASTE EMAIL DRAFT]. The context: [WHAT THEY KNOW, WHAT I NEED FROM THEM]. Rewrite this so it (1) leads with the most important thing, (2) makes the ask crystal clear, (3) is under [N] sentences, and (4) sounds like me — not like a committee wrote it."
```

### PRD / strategy doc review

```bash
claude "You are a senior PM advisor. Read CLAUDE.md, then review this document: [PASTE OR LINK DOC]. I need your sharpest feedback on: (1) is the problem statement specific enough that a new engineer would understand exactly what we're solving? (2) are the success metrics outcome-based, or are they measuring activity? (3) what's the weakest assumption in this doc? (4) what would a skeptical VP cut or push back on?"
```

### Announcement or all-hands message

```bash
claude "You are my communications advisor. Read CLAUDE.md. I need to communicate [TOPIC] to [AUDIENCE — team, company, customers]. Here's my draft: [PASTE]. This announcement needs to: (1) be honest and direct, (2) give people what they need to know without burying it, (3) acknowledge the hard parts without being defensive. Give me a version that lands well."
```

### Job description

```bash
claude "You are my PM hiring advisor. Read CLAUDE.md and team/hiring-rubric.md. I need to write a job description for a [ROLE] at [COMPANY/TEAM]. The most important qualities for this role are: [LIST]. Write a JD that (1) is specific about what the person will actually do, (2) is honest about the challenges of the role, (3) attracts candidates who are a real fit — not everyone — and (4) is no more than 400 words."
```

---

## Writing Principles to Enforce

When Claude reviews your writing, it should check:

1. **Does the first sentence deliver the most important point?**
   Executives and busy readers decide in the first sentence whether to read on.

2. **Is the ask explicit?**
   What do you need the reader to do after reading this? If it's not obvious, you've failed.

3. **Are you being specific when it matters?**
   "Significant improvement" → "32% increase"
   "Soon" → "by March 15"
   "Most users" → "72% of users in the cohort"

4. **Is the tone appropriate?**
   Board update ≠ team update ≠ customer email.
   Match the register to the audience.

5. **Does it pass the 60-second test?**
   A busy exec should understand the key point in 60 seconds.

---

## Quick Editing Prompts

For fast edits without full review:

```bash
# Cut 30% of words
claude "Cut this by 30% without losing any meaning: [PASTE]"

# Make the opening stronger
claude "Rewrite the first paragraph of this to lead with the most important point: [PASTE]"

# Make the ask clearer
claude "Rewrite the closing of this to make the ask unmissable: [PASTE]"

# Adjust tone
claude "Rewrite this for a board audience — more direct, less jargon, shorter: [PASTE]"
```
