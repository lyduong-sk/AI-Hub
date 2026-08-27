---
name: explain
description: >
  Explain or deliver work on a 0/5–5/5 artifact ladder: Headline → Executive →
  Understand → Plan Summary → Plan → Code. Use whenever the user asks to explain
  at a level, says "2/5", "3/5", "go deeper", "I don't understand", "summarize
  the plan", "full plan", "implement", or "build it". Default explanation level
  is 2/5. Level 5/5 means implement (write code), not explain code. Always label
  the level in the response.
compatibility: Requires LLM for reasoning. Level 5/5 requires write/edit tools.
---

# Explain Skill (Artifact Ladder)

## Overview

Levels are **what artifact you get**, not how long the prose is. Match the
requested level and **always show the level badge** at the top of the response.

```
0/5 Headline → 1/5 Executive → 2/5 Understand → 3/5 Plan Summary → 4/5 Plan → 5/5 Code
```

Read `references/level_guidelines.md` for per-level contracts and anti-bleed rules.

## Quick Reference

| Level | Name | Artifact | What to Include |
| :---: | :--- | :--- | :--- |
| **0/5** | Headline | One sentence | What + why. No how. |
| **1/5** | Executive | Decision brief | Impact, risk, ask — no how. |
| **2/5** | Understand | Plain-language understanding (default) | How it works; one analogy OK; no file lists or step dumps. |
| **3/5** | Plan Summary | Key parts of the plan | Goal, scope in/out, milestones, main decisions, risks. |
| **4/5** | Plan | Full implementable plan | Steps, files, todos, gates, acceptance criteria. No source code. |
| **5/5** | Code | Implementation | Agent **builds** — brief badge then write/commit code. Not a walkthrough. |

---

## Process

### Step 1: Detect the Requested Level

| Signal | Level |
| :--- | :---: |
| `0/5`, `headline`, `tldr`, `in one sentence` | 0 |
| `1/5`, `executive`, `for leadership`, `decision brief`, `non-technical stakeholder` | 1 |
| `2/5`, `I don't understand`, `how does this work`, `explain simply`, `high level` | 2 |
| `3/5`, `summarize the plan`, `key parts`, `plan summary` | 3 |
| `4/5`, `full plan`, `show the plan`, `detailed plan`, ask for a plan with no level | 4 |
| `5/5`, `implement`, `build it`, `write the code`, `ship it` | 5 |

**Defaults (locked):**
- Explanation request with no level → **2/5**
- Ask for a plan with no level → **4/5**
- If they first ask to understand a proposed plan → start at **2/5**

**Relative adjustments** (from last level in the conversation):
- "simpler", "less detail", "I don't understand" → decrease by 1 (min 0)
- "more detail", "go deeper", "elaborate" → increase by 1 (max 5)

**Audience map:**
- Executive / leadership / business → 1/5
- "I don't understand" / "how does this work" → 2/5
- "key parts" / "summarize" → 3/5
- Implementer reviewing before build → 4/5
- "just build it" → 5/5

### Step 2: Deliver the Artifact

Apply the level contract from the table. Hard boundaries:

1. **2/5** must not become a mini-plan (no numbered implementation steps).
2. **3/5** must not dump full file paths or every todo (that’s 4/5).
3. **4/5** must not include source code (that’s 5/5).
4. **5/5** must not re-explain the plan unless something blocked implementation.

### Step 3: Format the Response

```
**Level: {N}/5 — {Name}**

{artifact calibrated to level}
```

**Level 5/5 special case:**
1. Print `**Level: 5/5 — Code**` and one short line: what you are about to build.
2. Immediately implement (edit/create files, run tests as needed, commit if that is the session workflow).
3. Do **not** produce a code walkthrough or paste the whole codebase in chat unless the user asks.

### Step 4: Offer Navigation (0–3 only)

After 0–3, add one line pointing to the next useful steps on the ladder:

> Want **3/5** plan summary or **4/5** full plan? Say the level.

Skip this offer at 4–5 unless the user seems unsure.

---

## Anti-Patterns (Do Not)

| Mistake | Fix |
| :--- | :--- |
| Treating levels as word-count only | Deliver the correct **artifact type** |
| Mini-plan at 2/5 | Stay on how-it-works; no step dumps |
| Full file list at 3/5 | Keep key parts only; move paths to 4/5 |
| Code blocks at 4/5 | Plan only; implement at 5/5 |
| Explaining code at 5/5 | Build it; user may never read the code |
| Hiding the level | Always show `**Level: N/5 — {Name}**` |
| Defaulting explanations to 3/5 | Default explanations to **2/5** |

---

## When to Combine with Other Skills

- **tone_adjustment**: If the user also asks for a tone (e.g. formal executive brief at 1/5).
- **feedback_collector**: If the user says the level was wrong ("too much plan", "too shallow"), note the mismatch.

---

## Input Schema

See `references/level_schema.json` for optional structured input.

**Key fields:**
- `topic` — What to explain or build
- `level` — Integer 0–5 (default 2 for explain; 4 for plan requests)
- `audience` — Optional hint
- `context` — Optional project/domain background
- `prior_level` / `shift` — For relative deeper/simpler moves
