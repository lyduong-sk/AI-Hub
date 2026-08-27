# Sample Artifacts by Level

Calibration anchors for the `explain` skill. Same topic at every ladder step.

---

## Topic A: Add webhook retries for payment events

### 0/5 — Headline

Add retries so missed payment webhooks recover automatically.

### 1/5 — Executive

**Context:** Payment provider calls can fail when our service is briefly down; those events are lost today.  
**Impact:** Fewer lost payments and less manual cleanup.  
**Risk:** Without idempotency, retries can double-charge.  
**Ask:** Approve retry + idempotency work this sprint?

### 2/5 — Understand

When a payment provider notifies us and we are down, the message disappears today. Retries mean the system tries again later. We also remember what we already handled so the same payment is not applied twice. Think of it like a tracked delivery slip: knocking again is useless unless you know whether the package was already signed for.

### 3/5 — Plan Summary

- **Goal:** Durable payment intake with safe retries.  
- **In scope:** Retry policy, idempotency keys, basic monitoring.  
- **Out of scope:** New payment provider, UI changes.  
- **Milestones:** Design contract → update webhook handler → add tests → verify in staging.  
- **Main decisions:** Provider-side retries + our idempotent handler; short dead-letter after N failures.  
- **Risks:** Duplicate charges if keys are wrong; poison messages blocking the queue.

### 4/5 — Plan (excerpt)

1. Document retry/idempotency contract with the provider.  
2. Update `payments/webhook.ts` to accept idempotency key and reject duplicates.  
3. Add retry/DLQ config in `payments/queue.ts`.  
4. Tests: duplicate delivery, success after transient 500, exhausted retries.  
5. **Acceptance:** Staging replay of a failed event succeeds once; metrics show retry count.  
6. **Out of scope:** Migrating historical failed events.

### 5/5 — Code

**Level: 5/5 — Code**  
Implementing webhook idempotency + retry wiring in `payments/webhook.ts` and `payments/queue.ts`, plus tests.  
*(Agent edits files and runs tests; chat gets a short done summary — not a code lecture.)*

---

## Topic B: Introduce the `explain` skill

### 0/5 — Headline

Add an `explain` skill so agents answer at a clear 0–5 depth ladder.

### 1/5 — Executive

**Impact:** Consistent explanations and less re-asking “what does this plan mean?”  
**Risk:** Wrong defaults confuse users (e.g. dumping plans when they wanted understanding).  
**Ask:** Adopt `explain` as the shared skill for X/5 requests?

### 2/5 — Understand

Agents often mix “simple explanation,” “plan,” and “code” in one blob. This skill forces a ladder: first understand the idea, then see a plan summary, then the full plan, then the agent builds. Level is the *type* of deliverable, not just how many words.

### 3/5 — Plan Summary

- **Goal:** Replace the old depth-only skill with an artifact ladder named `explain`.  
- **In scope:** SKILL.md, guidelines, schema, samples, catalog.  
- **Out of scope:** New agent wrapper; Level 6.  
- **Milestones:** Write skill → references → samples → remove old folder → catalog.  
- **Risks:** Trigger collisions with generic “explain”; 5/5 misused as code dump.

### 4/5 — Plan (excerpt)

1. Create `.claude/skills/explain/SKILL.md` (0–5, default 2/5, 5/5 = implement).  
2. Rewrite `references/level_guidelines.md` and `level_schema.json`.  
3. Update `assets/sample_explanations.md`.  
4. Delete `.claude/skills/level_explanation/`.  
5. Update Skill and Tools Catalog entry to `explain`.

### 5/5 — Code

**Level: 5/5 — Code**  
Creating the `explain` skill files, removing `level_explanation`, and updating the catalog.  
*(Agent performs the file operations.)*
