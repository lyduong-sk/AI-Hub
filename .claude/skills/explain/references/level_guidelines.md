# Explain Level Guidelines (Artifact Ladder)

Per-level contracts for the `explain` skill. Levels are **artifact types**, not prose length.

```
0/5 Headline → 1/5 Executive → 2/5 Understand → 3/5 Plan Summary → 4/5 Plan → 5/5 Code
```

---

## Level 0/5 — Headline

**Goal:** Fit in a Slack preview.

| Dimension | Rule |
| :--- | :--- |
| Artifact | One sentence |
| Length | Max ~40 words |
| How / steps / files / code | None |

**Template:** `[Topic] will [outcome] so that [why it matters].`

**Good:** We will add webhook retries so missed payment events recover automatically.

**Bad:** Lists steps, files, or architecture.

---

## Level 1/5 — Executive

**Goal:** Enable a decision. No how.

| Dimension | Rule |
| :--- | :--- |
| Artifact | Decision brief |
| Sections | Context → Impact → Risk → Ask |
| How / steps / files / code | None |

**Template:**
1. **Context** — one sentence
2. **Impact** — business or delivery outcome
3. **Risk** — what could go wrong if we do / don’t
4. **Ask** — approve, defer, or choose A vs B

**Anti-patterns:** Analogies about internals; implementation steps; file paths.

---

## Level 2/5 — Understand (Default for Explanations)

**Goal:** The reader can explain the idea back and see how the pieces fit — without reading the plan.

| Dimension | Rule |
| :--- | :--- |
| Artifact | Plain-language understanding |
| Length | 2–4 short paragraphs |
| Analogy | Exactly one allowed |
| Numbered implementation steps | Forbidden |
| File paths / todos / code | Forbidden |

**Template:**
1. What we are doing (plain English)
2. How the pieces fit (mental model / analogy)
3. Why this approach (one reason)
4. Optional: one concrete example in product terms

**Good signals:** "In plain terms…", "Think of it like…", "The important idea is…"

**Anti-patterns (bleed into 3/4):**
- Numbered "Step 1… Step 2…" implementation lists
- "We will edit `src/foo.ts`…"
- Milestone tables

---

## Level 3/5 — Plan Summary

**Goal:** Review the **key parts** of the plan before reading the full plan.

| Dimension | Rule |
| :--- | :--- |
| Artifact | Outline of the plan (not the full plan) |
| Required | Goal, scope in/out, milestones, main decisions, risks |
| Full todo list / every file path | Forbidden (that’s 4/5) |
| Source code | Forbidden |

**Template:**
1. **Goal** — success looks like…
2. **In scope / out of scope**
3. **Milestones** — 3–6 bullets (names only, not every task)
4. **Main decisions** — choices already locked
5. **Risks** — top 2–3

**Anti-patterns (bleed into 4/5):** Exhaustive file lists, acceptance-criteria tables, full step-by-step todos.

---

## Level 4/5 — Plan

**Goal:** An agent (or human) can implement from this document alone.

| Dimension | Rule |
| :--- | :--- |
| Artifact | Full implementable plan |
| Required | Steps, files/paths, todos, gates, acceptance criteria |
| Source code / patches | Forbidden (that’s 5/5) |

**Template:**
1. Overview (short)
2. Steps (ordered)
3. Files to touch
4. Todos / gates
5. Acceptance criteria
6. Out of scope / non-goals

Treat CreatePlan (or equivalent plan tool) output as **4/5**.

**Anti-patterns:** Pasting implementation code; line-by-line file contents.

---

## Level 5/5 — Code

**Goal:** The agent **builds** the change. The user may never read the code.

| Dimension | Rule |
| :--- | :--- |
| Artifact | Working implementation (edits, commits, tests as needed) |
| Chat output | Badge + one line of intent, then build |
| Code walkthrough | Do not produce unless asked |
| Re-explain plan | Only if blocked |

**Process:**
1. Print `**Level: 5/5 — Code**`
2. One sentence: what will be built
3. Implement immediately
4. Report briefly what changed (files / tests), not a lecture

**Anti-patterns:** Dumping full source in chat; rewriting the 4/5 plan; "here's how the code works" essays.

---

## Anti-Bleed Matrix

| From → To | Forbidden content at lower level |
| :--- | :--- |
| 2 must not include | Numbered impl steps, file paths, todos |
| 3 must not include | Exhaustive paths/todos, acceptance tables, code |
| 4 must not include | Source code, patches, full file contents |
| 5 must not include | Plan re-hash (unless blocked) |

---

## Level Shifting Mid-Conversation

| User says | Action |
| :--- | :--- |
| "simpler" / "I don't understand" | Same topic at current − 1 |
| "more detail" / "go deeper" | Same topic at current + 1 |
| "summarize the plan" | 3/5 |
| "show the full plan" | 4/5 |
| "implement" / "build it" | 5/5 (execute) |
| "give me 2/5 and 3/5" | Two labeled blocks |

Do **not** append a higher artifact into a lower response — use a separate labeled block.

---

## Calibration Example (Same Topic)

**Topic: Add webhook retries for payment events**

| Level | Artifact sketch |
| :---: | :--- |
| 0/5 | Add retries so missed payment webhooks recover automatically. |
| 1/5 | Impact: fewer lost payments. Risk: duplicate charges if not idempotent. Ask: approve retry + idempotency work this sprint? |
| 2/5 | When a payment provider calls us and we are down, the event is lost today. Retries mean the provider (or we) try again; we also remember what we already processed so we do not charge twice. Think of it like a tracked delivery slip, not just knocking again. |
| 3/5 | Goal: durable payment intake. In: retry policy + idempotency keys. Out: new payment provider. Milestones: design → handler change → tests. Risks: duplicates, poison messages. |
| 4/5 | Full plan with steps, files (`payments/webhook.ts`, etc.), todos, acceptance criteria. |
| 5/5 | Agent implements those files and tests; chat shows badge + short done summary. |

---

## Quality Checklist

- [ ] Level badge visible
- [ ] Artifact type matches the level (not just length)
- [ ] No bleed from higher levels
- [ ] Explanations without a level default to 2/5
- [ ] Plan-without-level defaults to 4/5
- [ ] 5/5 actually builds
- [ ] Navigation offer only after 0–3
