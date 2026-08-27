---
name: level-explanation
description: >
  Explain concepts, systems, or decisions at a calibrated depth level (1/5 to 5/5).
  Use this skill whenever the user asks to explain something at a specific level,
  requests graduated detail, or signals audience constraints. Triggers: "explain at 2/5",
  "level 3", "keep it simple", "go deeper", "ELI5", "for executives", "technical deep dive",
  "what does X mean", "break it down", "more detail", "less detail", or any X/5 depth request.
  Default to 3/5 when no level is specified. Always label the chosen level in the response.
compatibility: Requires LLM for reasoning. No external tools required.
---

# Level Explanation Skill

## Overview

Delivers explanations calibrated to a **1–5 depth scale**. The same topic can be explained at different levels depending on audience, time, and intent. Match the level the user requests — or infer it from context — and **always show the level** at the top of the response.

## Quick Reference

| Level | Name | Audience | Length | What to Include |
| :---: | :--- | :--- | :--- | :--- |
| **1/5** | Headline | Anyone in a hurry | 1–2 sentences | What it is + why it matters. No how. |
| **2/5** | Simple | Non-technical stakeholders | 2–4 short paragraphs | Plain language, one analogy, zero jargon. |
| **3/5** | Balanced | Working knowledge (default) | 3–6 paragraphs | How it works at a high level; define key terms inline. |
| **4/5** | Technical | Engineers / implementers | Structured sections | Architecture, components, data flow, code or config snippets. |
| **5/5** | Deep Dive | Experts / reviewers | Full breakdown | Internals, edge cases, trade-offs, alternatives, failure modes. |

Read `references/level_guidelines.md` for per-level rules, anti-patterns, and calibration examples.

---

## Process

### Step 1: Detect the Requested Level

Parse the user's message for an explicit or implicit level:

| Signal | Level |
| :--- | :---: |
| `1/5`, `level 1`, `one-liner`, `tldr`, `in one sentence` | 1 |
| `2/5`, `level 2`, `simple`, `ELI5`, `for executives`, `non-technical`, `plain English` | 2 |
| `3/5`, `level 3`, `balanced`, `overview`, no level specified | 3 |
| `4/5`, `level 4`, `technical`, `how does it work`, `for developers`, `implementation` | 4 |
| `5/5`, `level 5`, `deep dive`, `internals`, `expert`, `edge cases`, `full detail` | 5 |

**Relative adjustments** (apply to the last level used in the conversation):
- "simpler", "less detail", "dumb it down" → decrease by 1 (minimum 1)
- "more detail", "go deeper", "elaborate" → increase by 1 (maximum 5)

If the user names an audience ("for my PM", "for the security team"), map to a level:
- PM / executive / business → 2/5
- New team member / cross-functional → 3/5
- Engineer implementing the feature → 4/5
- Architect / reviewer / on-call debugging → 5/5

### Step 2: Calibrate the Explanation

Apply the level rules from the table above. For every level:

1. **Stay at the level** — do not sneak in content from higher levels unless the user asks to go deeper.
2. **Define terms inline** at 3/5+; avoid terms entirely at 1–2/5.
3. **Use analogies** at 2/5; use diagrams or code at 4–5/5.
4. **End with a level-appropriate takeaway** — not always "next steps"; at 1/5 it may be a single implication.

### Step 3: Format the Response

Always start with a level badge, then deliver content:

```
**Explanation Level: {N}/5 — {Name}**

{content calibrated to level}
```

Optional additions by level:
- **2/5**: one everyday analogy
- **3/5**: "Key takeaway" line at the end
- **4/5**: component list or simple diagram (mermaid or ASCII)
- **5/5**: "Trade-offs" and "When it breaks" sections

### Step 4: Offer Level Navigation (3/5 and below only)

After 1–3/5 explanations, add one line:

> Want more detail? Say **4/5** for technical depth or **5/5** for a deep dive.
> Want it simpler? Say **2/5** or **1/5**.

Skip this offer at 4–5/5 unless the user seems uncertain.

---

## Level Examples (Same Topic)

Topic: *"How does a webhook work?"*

### 1/5 — Headline
> A webhook is a way for one app to automatically notify another app when something happens, instead of the other app having to keep checking.

### 2/5 — Simple
> Think of a webhook like a doorbell. Instead of you walking to the window every few minutes to see if a package arrived, you install a doorbell — when the package comes, the delivery person rings it and you know immediately. Apps work the same way: when an event happens (e.g. a payment completes), the source app "rings the doorbell" by sending a message to a URL you gave it.

### 3/5 — Balanced
> A webhook is an HTTP callback. You register a URL with a service; when an event occurs, that service sends an HTTP POST to your URL with a payload describing the event. This is "push" delivery — your system receives updates in near real time without polling. You typically verify the request (signature or secret), process the payload, and return a 2xx response quickly; heavy work should be queued asynchronously.

### 4/5 — Technical
> **Flow**: Provider event → outbound POST to your endpoint → signature verification → idempotent handler → 200 OK.
> **Components**: registration API, signing secret, retry policy, dead-letter queue.
> **Payload**: JSON body + headers (`X-Signature`, `X-Event-Type`). Handler must be idempotent because providers retry on non-2xx or timeout.

### 5/5 — Deep Dive
> Covers HMAC verification schemes, replay-attack windows, exponential backoff tables per provider, idempotency key strategies, ordering guarantees (or lack thereof), circuit breakers when downstream is down, and comparison: webhooks vs SSE vs message queues for event delivery.

---

## Anti-Patterns (Do Not)

| Mistake | Fix |
| :--- | :--- |
| Explaining at 4/5 when user asked for 2/5 | Strip jargon and implementation; keep the analogy |
| Hiding the level | Always show `**Explanation Level: N/5**` |
| Mixing levels in one response | One level per response unless user asks for a range |
| Using code blocks at 1–2/5 | Use plain prose only |
| Skipping "why it matters" at 1–3/5 | Every level needs a purpose hook |
| Wall of text at 1/5 | Hard limit: 2 sentences |

---

## When to Combine with Other Skills

- **tone_adjustment**: After generating the explanation, if the user also specifies a tone (e.g. "explain at 2/5 for executives, formal tone"), apply tone rules on top of level rules.
- **feedback_collector**: If the user says the level was wrong ("too technical", "too shallow"), note the mismatch in session feedback.

---

## Input Schema

See `references/level_schema.json` for optional structured input when the skill is invoked programmatically.

**Key fields:**
- `topic` — What to explain
- `level` — Integer 1–5 (default 3)
- `audience` — Optional hint (e.g. "PM", "engineer")
- `context` — Optional domain or project background
