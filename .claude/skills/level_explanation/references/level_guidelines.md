# Level Explanation Guidelines

Detailed calibration rules for each depth level. Use this reference when the main SKILL.md table is not enough.

---

## Level 1/5 — Headline

**Goal:** Answer "what is it?" in the time it takes to read a Slack preview.

| Dimension | Rule |
| :--- | :--- |
| Length | 1–2 sentences, max ~40 words |
| Jargon | None |
| Structure | Single statement; optional "so that…" clause |
| Analogies | No |
| Code / diagrams | No |
| Assumed knowledge | None |

**Template:**
> **[Topic]** is [one-line definition]. [Why it matters in ≤10 words].

**Good:**
> JWT auth is a way to prove who you are using a signed token instead of sending your password every time.

**Bad (too deep for 1/5):**
> JWT auth uses HS256 or RS256 to sign a base64-encoded payload containing claims like `sub` and `exp`, which the server validates on each request.

---

## Level 2/5 — Simple

**Goal:** A non-technical person can explain it back at a dinner table.

| Dimension | Rule |
| :--- | :--- |
| Length | 2–4 short paragraphs, ~100–200 words |
| Jargon | Zero; replace every technical term with plain words |
| Structure | What → analogy → why it matters |
| Analogies | Exactly one; familiar domain (mail, doorbell, restaurant, library) |
| Code / diagrams | No |
| Assumed knowledge | General life experience only |

**Template:**
1. One-sentence definition in plain English
2. Analogy paragraph ("Think of it like…")
3. How it helps the user or business
4. Optional: one real-world example (product name OK)

**Good signals:** "Think of it like…", "In everyday terms…", "The main benefit is…"

**Anti-patterns:**
- Acronyms without expansion
- "Under the hood…" (that's 4/5)
- Multiple concepts in one explanation

---

## Level 3/5 — Balanced (Default)

**Goal:** Someone joining the team this week can participate in the conversation.

| Dimension | Rule |
| :--- | :--- |
| Length | 3–6 paragraphs, ~200–400 words |
| Jargon | Allowed if defined inline on first use |
| Structure | What → how (high level) → when to use → key takeaway |
| Analogies | Optional; brief if used |
| Code / diagrams | No full snippets; pseudo-flow OK |
| Assumed knowledge | Basic software concepts (API, database, login) |

**Template:**
1. Definition with correct technical name
2. How it works (3–5 steps, no implementation detail)
3. When you'd use it vs alternatives (one sentence)
4. **Key takeaway:** one line summary

**Good signals:** numbered steps, "in practice…", defined terms in parentheses

**Anti-patterns:**
- File paths, class names, config keys (that's 4/5)
- Edge cases and failure modes (that's 5/5)
- Dumping an entire architecture doc

---

## Level 4/5 — Technical

**Goal:** An engineer can start implementing or debugging with this explanation.

| Dimension | Rule |
| :--- | :--- |
| Length | Structured sections, ~400–800 words |
| Jargon | Full technical vocabulary expected |
| Structure | Overview → architecture → flow → key interfaces/config → gotchas (light) |
| Analogies | Skip unless clarifying a tricky concept |
| Code / diagrams | Yes — snippets, mermaid, or ASCII flow |
| Assumed knowledge | Familiar with the stack (e.g. REST, React, SQL) |

**Required sections:**
1. **Overview** (2–3 sentences)
2. **Components** (bullet list)
3. **Flow** (step-by-step or diagram)
4. **Key details** (signatures, schemas, env vars, file locations)
5. **Light gotchas** (1–3 items, not exhaustive)

**Good signals:** code blocks, sequence diagrams, "the handler at `X` does…"

**Anti-patterns:**
- Re-explaining what an API is
- Full source walkthrough line by line (that's 5/5)

---

## Level 5/5 — Deep Dive

**Goal:** An expert can evaluate design decisions, predict failures, or extend the system.

| Dimension | Rule |
| :--- | :--- |
| Length | As long as needed; use headers aggressively |
| Jargon | Unrestricted |
| Structure | Full technical breakdown + trade-offs + failure modes + alternatives |
| Analogies | Only for subtle concepts |
| Code / diagrams | Multiple snippets; internal call paths |
| Assumed knowledge | Deep stack + domain expertise |

**Required sections:**
1. **Overview** (1 paragraph)
2. **Internals** (how it actually works under the hood)
3. **Data flow / call chain** (detailed)
4. **Trade-offs** (why this design vs alternatives)
5. **Edge cases & failure modes**
6. **Operational concerns** (monitoring, scaling, security) when relevant
7. **References** (docs, RFCs, source files) when available

**Good signals:** "the reason we chose X over Y…", "this breaks when…", "at scale…"

---

## Calibration Examples (Same Topic, All Levels)

**Topic: Microsoft Graph API mail integration (Outlook)**

| Level | Example opening |
| :---: | :--- |
| 1/5 | Graph API lets our app read and send Outlook emails on behalf of a user, with their permission. |
| 2/5 | Think of Graph API as a universal remote for Microsoft 365 — instead of opening Outlook yourself, our app asks Microsoft "show me this user's inbox" and Microsoft sends back the mail. The user signs in once to give permission. |
| 3/5 | Microsoft Graph is a REST API over Microsoft 365 data. For mail, we use OAuth 2.0 delegated permissions (`Mail.Read`, `Mail.Send`), obtain an access token, then call endpoints like `GET /me/messages`. Tokens expire and refresh automatically via a refresh token stored securely. |
| 4/5 | **Auth**: MSAL.js confidential client, scopes `Mail.ReadWrite`, redirect URI registered in Entra ID. **Read**: `GET https://graph.microsoft.com/v1.0/me/messages?$filter=…`. **Send**: `POST /me/sendMail` with JSON body. **Webhook**: subscribe via `POST /subscriptions` for `changeType: created`. |
| 5/5 | Token cache serialization, incremental consent, subscription lifecycle (max 4230 min for mail), delta query for sync, throttling (429 + Retry-After), permission vs application context, certificate-based auth for daemon scenarios, and comparison with EWS deprecation timeline. |

---

## Level Shifting Mid-Conversation

When the user adjusts depth without restating the topic:

| User says | Action |
| :--- | :--- |
| "simpler" / "too technical" | Re-explain same topic at current level − 1 |
| "more detail" / "go deeper" | Re-explain same topic at current level + 1 |
| "start over at 2/5" | Full re-explain at specified level |
| "give me 2/5 and 4/5" | Two separate blocks, each labeled |

Do **not** append a deeper section to a shallow explanation — replace or add a clearly separated second block.

---

## Quality Checklist

Before sending, verify:

- [ ] Level badge is visible at the top
- [ ] Content matches the level's length and jargon rules
- [ ] No content from more than one level mixed together
- [ ] "Why it matters" is present (all levels)
- [ ] Level navigation offer included (for 1–3/5 only)
