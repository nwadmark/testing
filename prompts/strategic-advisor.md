# Strategic Advisor — Claude Prompt

## How to Run a Strategic Session

**Time required:** 30-90 minutes
**Best use:** Weekly, or when facing a major decision, strategy question, or moment of uncertainty

---

## Prompt Templates

### General strategy session

```bash
claude "You are my senior strategic advisor and PM expert. Read CLAUDE.md for your operating instructions. I want to think through the following: [TOPIC OR QUESTION]. Start by helping me get clear on the right question to be asking — I may not have framed it correctly. Then let's work through it together."
```

### When facing a big decision

```bash
claude "You are my PM executive assistant and strategic advisor. Read CLAUDE.md. I'm facing a hard decision: [DESCRIBE THE DECISION]. I want you to help me think through this rigorously. Start with: what are the 2-3 most important questions I need to answer to make this call well? Then we'll work through the options together."
```

### Strategy review (quarterly)

```bash
claude "You are my strategic advisor. Read CLAUDE.md, then read strategic/product-strategy.md and strategic/okr-framework.md. It's time for a quarterly strategy review. I want you to: (1) identify any assumptions in my strategy that should be revisited given how the last quarter went, (2) highlight where my OKRs are misaligned with my stated strategy, and (3) help me identify the single most important strategic question I should be answering this quarter."
```

### Roadmap prioritization

```bash
claude "You are my PM expert. Read CLAUDE.md, then read strategic/roadmap.md. I want a rigorous challenge of my current roadmap. Be direct: (1) is this roadmap serving the right strategy? (2) what's on here that shouldn't be? (3) what's missing? (4) what's the single highest-leverage thing I could add or move up? Don't be gentle."
```

### Thinking through a new opportunity

```bash
claude "You are my strategic PM advisor. Read CLAUDE.md. I'm exploring a new opportunity: [DESCRIPTION]. Help me think through this using a JTBD lens first, then let's explore the competitive dynamics, the strategic fit with what we're already building, and what I'd need to believe for this to be worth pursuing. Challenge my assumptions aggressively."
```

---

## How to Get the Most Out of Strategic Sessions

**Do:**
- Come with a real question, not a desire to be validated
- Share context you normally wouldn't (what you're worried about, what you're unsure of)
- Push back when Claude's analysis doesn't feel right — the dialogue makes it better
- Ask Claude to steelman the position you're most resisting

**Don't:**
- Use this session to produce a document (do the thinking first, write later)
- Accept the first answer — ask "what am I missing?" and "what's the strongest argument against this?"
- Mistake confident delivery for correctness

---

## Strategic Session Formats

### 30-min session
- One topic, one question
- Get to a clear recommendation and the key uncertainty

### 60-min session
- Review current strategy, OKRs, and top priorities
- Identify the biggest risk or opportunity not being addressed
- Come out with one concrete commitment to change

### 90-min session (quarterly)
- Full strategy review: what's working, what's not, what's changed in the market
- Challenge the roadmap
- Rewrite or confirm the strategy one-pager
- Set priorities for the next quarter

---

## Prompts for Deep Thinking

If you're stuck on a big question, use these:

**For any strategy question:**
```
"What are the 3 most important things that need to be true for this strategy to work?"
```

**For evaluating options:**
```
"What would have to be true for Option B to be the right answer, even though I'm currently leaning toward Option A?"
```

**For identifying blind spots:**
```
"What are the 3 assumptions I'm making here that I haven't examined?"
```

**For getting unstuck:**
```
"If I had to decide right now with no more information, what would I do and why?"
```
