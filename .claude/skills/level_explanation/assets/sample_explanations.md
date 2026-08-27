# Sample Explanations by Level

Use these as calibration anchors when generating explanations. Same topic at five depths.

---

## Topic A: OAuth Login

### 1/5
OAuth lets users sign in with an account they already have (like Microsoft or Google) instead of creating a new password for your app.

### 2/5
Think of OAuth like showing your driver's license at a hotel instead of filling out a new registration form. You prove who you are through a trusted authority (Microsoft, Google), and the hotel (our app) gets confirmation without ever seeing your password. The user clicks "Sign in with Microsoft," approves access, and they're in.

### 3/5
OAuth 2.0 is an authorization framework where a user grants our application limited access to their identity via a third-party provider. The flow: (1) redirect user to provider login, (2) user consents to scopes, (3) provider returns an authorization code, (4) our backend exchanges the code for tokens, (5) we use the access token to identify the user. We never store the user's provider password — only tokens with expiry and refresh capability.

### 4/5
**Flow**: Authorization Code with PKCE (public clients) or confidential client (server-side).

```
User → GET /auth/login → redirect to provider
Provider → callback ?code=...&state=...
Backend → POST /token (code + client_secret) → { access_token, refresh_token, id_token }
Backend → validate id_token, create session
```

**Key config**: `client_id`, `client_secret`, `redirect_uri`, scopes (`openid profile email`). Store refresh tokens encrypted. Handle token refresh before expiry.

### 5/5
Covers: PKCE code_verifier generation, state parameter CSRF protection, nonce validation in id_token, clock skew tolerance for `exp`, refresh token rotation policies, revocation endpoints, incremental consent, conditional access policies (MFA), token binding, and threat model for authorization code interception vs implicit flow deprecation.

---

## Topic B: Agent Skills

### 1/5
A skill is a reusable instruction set that teaches an AI agent how to handle a specific type of task consistently.

### 2/5
Think of a skill like a recipe card in a kitchen. Instead of the chef figuring out how to make pasta from scratch every time, they follow the card — same steps, same quality, every time. Skills give AI agents those recipe cards for tasks like writing emails or explaining things at the right depth.

### 3/5
Skills are markdown files with structured instructions (SKILL.md) that agents load when a task matches the skill's description. They contain guidelines, examples, and reference docs. When a user asks to "explain at 3/5," the agent loads the level-explanation skill and follows its depth calibration rules instead of improvising. Skills are portable across projects and version-controlled like code.

### 4/5
**Structure**: `SKILL.md` (frontmatter + body) + `references/` + `assets/`.

**Frontmatter triggers**: `description` field uses "pushy" wording so the agent auto-selects the skill.

**Invocation**: Claude Code `Skill` tool → progressive disclosure (load SKILL.md first, references on demand).

**Calibration**: Level 1–5 rules in `references/level_guidelines.md`; default 3/5.

### 5/5
Skill discovery via embedding similarity vs keyword triggers; context window budget for reference loading; skill composition (tone_adjustment layered on level_explanation); eval harness for level adherence; failure modes when skill description is too broad (over-triggering) or too narrow (under-triggering); comparison with MCP tools vs skills for knowledge vs action delegation.
