# Daily Brief — Claude Prompt

## How to Run Your Daily Brief

**Time required:** 10-15 minutes
**Best time:** First 30 minutes of your workday, before checking Slack or email

### Option 1: Quick brief (no context)

```bash
claude "You are my PM executive assistant. Read CLAUDE.md for your operating instructions. Run me through a morning brief. Ask me: (1) what's the single most important thing I need to get done today, (2) what meetings I have and what I want from each one, (3) what's worrying me, and (4) any decisions I need to make. Then help me get clear and set up for a focused day."
```

### Option 2: Brief with context (fill morning-brief.md first)

```bash
claude "You are my PM executive assistant. Read CLAUDE.md for your operating instructions, then read daily/morning-brief.md for today's context. Based on what I've filled in, help me: (1) sharpen my thinking on the top priority, (2) flag any risks or dependencies I may have missed, (3) challenge any assumptions in my plan, and (4) give me one sharp question to carry through the day."
```

### Option 3: Brief with specific challenge

```bash
claude "You are my PM executive assistant. Read CLAUDE.md. I'm starting my day and need your help thinking through [SPECIFIC CHALLENGE — e.g., 'a difficult conversation I need to have', 'a product decision I've been stuck on', 'how to handle a stakeholder who is blocking me']. Give me your honest take and help me prepare."
```

---

## What a Great Daily Brief Feels Like

After a good brief, you should feel:
- **Clearer** — you know exactly what the day is about
- **Grounded** — you've named the worry and it's smaller now
- **Focused** — you've said no (explicitly) to the things that don't matter today
- **Ready** — you've prepped for the hardest conversation or decision

---

## Sample Interaction

**You:** Run me through my morning brief.

**Claude:** Let's start with the most important question: what's the one thing that would make today a success?

**You:** I need to decide whether to cut the mobile feature from Q2 scope.

**Claude:** Good — that's a real decision, not a to-do. A few questions before you go into that:
- What's the cost of cutting it? (User impact, revenue, trust with the team?)
- What's the cost of keeping it? (Scope risk, delay to other priorities?)
- Who else needs to be in the room when you make this call, and have you told them it's coming?

What's your gut telling you right now?

---

## Evening Brief Variant

```bash
claude "You are my PM executive assistant. Read CLAUDE.md. I'm wrapping up my day. Help me do a quick evening review: (1) what did I actually accomplish vs. what I planned, (2) what do I want to capture before I close out, (3) what's the most important thing for tomorrow, and (4) is there anything I'm carrying that I should put down for the night."
```
