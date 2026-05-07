# Discovery — Design Doc

**Status:** Locked v1 design (2026-05-07). Pre-build.
**Owner:** Frank Punzo / VisionComp LLC
**One-line:** AI-driven, asynchronous stakeholder interviewing tool that produces a synthesized requirements document for a consulting engagement.

---

## 1. What this is, and why

VisionComp does mobile-app and IT-consulting engagements. The early "discovery phase" of every engagement involves multiple meetings driving and documenting requirements with stakeholders. Discovery automates that loop:

- VisionComp creates a **Project** (one engagement), writes a context paragraph and a goal paragraph.
- VisionComp adds **Stakeholder slots** — one per person who'll be interviewed (name, role, email, optional 1-line role brief).
- The system mints a unique URL per stakeholder slot and emails each stakeholder an invite.
- Each stakeholder visits their URL and gets interviewed by an AI for ~15 min.
- VisionComp triggers **Synthesis**: a second AI pass over all transcripts produces a structured 8-section requirements document.

### Three use cases this product serves

1. **Primary (v1 driver) — Stakeholder requirements gathering on consulting engagements.** Eliminates time spent in synchronous meetings driving and documenting requirements.
2. **Sales/discovery intake.** Pre-call qualification: prospects do the discovery before VisionComp's sales call. Implemented for free as a Project with one Stakeholder slot.
3. **AI capability demo for VisionComp.** The product itself is a sales-pitch artifact ("we built this, here's what AI consulting from us looks like"). Drives the choice to host on `*.visioncompllc.com` and to brand the email "Discovery (powered by VisionComp)".

---

## 2. Product shape

```
Project (one consulting engagement, e.g., "ACME — mobile app discovery")
├── Project context paragraph         — written by Frank, once
├── Project goal paragraph            — written by Frank, once
├── Stakeholder slot — Sarah, CEO            → unique URL → transcript when complete
├── Stakeholder slot — Mike, Head of Ops     → unique URL → transcript when complete
├── Stakeholder slot — Jen, IT               → unique URL → transcript when complete
└── Synthesis: rolled-up requirements document
   built from all transcripts + project context, re-runnable
```

**Key principle:** the synthesis is the deliverable. Transcripts are receipts. If we shipped without synthesis, we'd be a fancy survey tool and Frank would still be writing requirements docs by hand.

---

## 3. Synthesis schema (the v1 deliverable)

Synthesis always emits all 8 sections, even when thinly covered. Thin sections get an explicit "limited coverage" note with a specific recommended follow-up — that's what makes the doc actionable.

```markdown
---
project: <project name>
projectId: <ULID>
generatedAt: <ISO timestamp>
model: claude-opus-4-6
stakeholders:
  - { name, role, interviewedAt }
synthesisVersion: <int>
---

# Requirements: <project name>

## 1. Project goals & success criteria
   What "done" looks like. Measurable outcomes.

## 2. Users & primary workflows
   Who uses the system; what they do day-to-day.

## 3. Functional requirements
   What the system must DO. Capabilities, screens, features.

## 4. Non-functional requirements
   Performance, security, accessibility, scalability, compliance.

## 5. Integration points
   Existing systems the new build must talk to. APIs, data sources, auth.

## 6. Constraints
   Budget, timeline, regulatory, technical (must run on AWS, must support iOS+Android, etc.).

## 7. Stakeholder map
   Who said what. Whose buy-in matters. Whose voice was loudest.

## 8. Open questions, conflicts, gaps              ← the value-add section
   - "Sarah said X, Mike said NOT X — needs reconciliation"
   - "No one mentioned auth requirements — gap"
   - "Jen flagged 'GDPR' but didn't elaborate — follow-up needed"
```

### Synthesis voice & attribution

- **Voice:** third-person professional. Reads like a consulting deliverable.
- **Attribution:** name names with role inline ("Sarah Chen (CEO) said..."). The doc is internal-by-default; if Frank ever shares with a client, regenerate with a future "anonymized" prompt variant (v2).
- **Conflicts:** Section 8 is the explicit home. Inline elsewhere when a requirement is genuinely contested, flagged "(contested — see Section 8)".
- **Quotes:** sparse — only when exact wording matters. Paraphrase otherwise.
- **Length target:** 2,000–3,000 words; readable in 10 minutes.
- **Format:** markdown with YAML frontmatter (renders as the body in the synthesis viewer; frontmatter drives the header info).

---

## 4. Modality: text-only

Stakeholders type, AI streams text replies. **Not voice.** Reasons:
- The interview prompt is the heart of the product and will iterate ~50× during early use; text lets Frank read transcripts and tune. Voice adds another axis (how it sounded) before "what should it ask" is settled.
- Stakeholder reach is wider with text (works on phones, in shared offices, in 5-min chunks).
- The synthesis is the differentiated capability for the AI demo angle, not voice — voice has commoditized post-OpenAI Realtime.

Voice (input-only first, then full duplex) is on the v2 wishlist if real stakeholders complain about typing.

---

## 5. Architecture (AWS, all-Terraform)

```
                ┌──── CloudFront (single global distribution) ────────────┐
                │   /              → S3 (SPA static assets)               │
 Browser ──→    │   /api/*         → Lambda Function URL (streaming)      │
                │   /admin/api/*   → Lambda Function URL (admin API)      │
                │     origin group: primary (us-east-1) → DR (us-west-2)  │
                │     controlled by `failover_active` Terraform variable  │
                └─────────────────────────────────────────────────────────┘
                                       │
                                       ▼
                            ┌──────────────────────────┐
                            │ DynamoDB                 │
                            │ Projects · Stakeholders  │
                            │ (transcripts embedded)   │
                            └──────────────────────────┘
                                       │
                                       ▼
                            S3: synthesis docs (versioned)
                                       │
                                       ▼
                              Anthropic API (direct, not Bedrock)
                              · Sonnet 4.6 — interview turns
                              · Opus 4.6   — synthesis pass

                              SES: invite emails + completion notifications
                              Cognito (admin only): Hosted UI, single user (Frank)
```

### Why these choices

| Choice | Reason |
|---|---|
| **Lambda Function URL with `InvokeMode: RESPONSE_STREAM`** | Real text streaming on serverless AWS. API Gateway buffers; ECS adds new compute primitive; Vercel breaks AWS discipline. |
| **DynamoDB (not RDS)** | Serverless, zero idle cost, fits Lambda. v1 volume is trivial. |
| **Anthropic direct (not Bedrock)** | Bedrock lags model releases; full prompt-caching control; matches existing VisionComp habits. |
| **SES** | Domain `visioncompllc.com` already verified for the website; same DKIM/SPF/DMARC reused. |
| **Cognito Hosted UI** | Admin auth is a solved problem; not building login. |

---

## 6. DR / Cyber posture: Tier 2

**Warm DR + immutable cross-account backups**, mirroring the foodfinder/visioncomp pattern.

| Component | Primary | DR / Backup |
|---|---|---|
| Accounts | `053349995729` (us-east-1) | `201786699507` (us-west-2) |
| DynamoDB | Tables, PITR enabled (35-day) | AWS Backup → cross-account vault, **Vault Lock COMPLIANCE 30d** |
| S3 (Lambda zips, SPA assets, synthesis docs) | Versioned, KMS-encrypted (CMK) | CRR → cross-account replica, **Object Lock COMPLIANCE 30d** |
| Lambda functions | Live in primary | Pre-deployed warm in DR (idle until origin failover) |
| CloudFront | Single distribution; origin group: primary → DR | Failover via `failover_active` Terraform variable (manual flip) |
| Secrets Manager (Anthropic key) | Primary, KMS-encrypted | Replicated to DR account/region |
| SES | Domain verified primary | Domain verified in us-west-2 also |
| Route53 | Hosted zone: `visioncompllc.com` (primary, reused) | No DNS change at failover — CloudFront origin failover is transparent |
| Terraform state | `visioncomp-terraform-state` (primary, us-east-1) | Existing `visioncomp-terraform-state-dr-replica` in DR account/us-west-2, COMPLIANCE 30d |

### Threat-model coverage

| Threat | Defense |
|---|---|
| Region outage (us-east-1 down) | Origin group failover to us-west-2 Lambda; restore-or-prewarm DynamoDB |
| Primary account credentials compromised | Backups in DR account are write-only from primary; Vault Lock + Object Lock COMPLIANCE prevent deletion even by DR account root for retention period |
| Ransomware / accidental delete | Restore from immutable backup in DR vault |
| Insider compromise of one account | Cross-account isolation; primary IAM role can only PUT to DR replica buckets |

### Encryption

Customer-managed KMS keys (CMKs) for DynamoDB and S3 — **not** AWS-managed. Multi-region keys so DR can decrypt the same ciphertext.

### Failover procedure (codified in `discovery-infra/README.md`)

1. Verify the outage is regional (CloudWatch in DR; AWS Health Dashboard).
2. In `prod/terraform.tfvars`: set `failover_active = true`.
3. `terraform apply` (from primary; CloudFront update is global).
4. Optionally restore latest DynamoDB backup into DR table if data is needed.
5. Verify via DR URL.
6. Reverse procedure when primary is healthy.

No automated failover via Route53 health checks in v1 — manual flip is appropriate for an async-interview tool.

---

## 7. Data model

**Two DynamoDB tables + S3 for synthesis docs.** Conversations are embedded on the Stakeholder record, not stored as per-message rows.

### Table: `Projects`

```
PK (HASH):  projectId            (ULID)
Attributes:
  ownerId                        (Cognito sub for Frank)
  title                          ("ACME — mobile app discovery")
  contextParagraph               (free text)
  goalParagraph                  (free text)
  status                         ("draft" | "active" | "archived")
  latestSynthesisS3Key           ("projects/<projectId>/synthesis.md", null until first run)
  latestSynthesisGeneratedAt     (ISO timestamp)
  createdAt, updatedAt

GSI1 (ownerId-createdAt-index):
  PK: ownerId, SK: createdAt     → "list my projects, newest first"
```

### Table: `Stakeholders`

```
PK (HASH):  stakeholderId        (ULID)
Attributes:
  projectId                      (FK → Projects)
  name, role, email
  briefText                      (optional 1-line role-specific brief)
  urlToken                       (22-char nanoid — the public URL secret, ~131 bits entropy)
  status                         ("invited" | "in_progress" | "review" | "complete")
  invitedAt, lastTurnAt, completedAt
  emailStatus                    (null | "bounced" | "complained")
  progressMap                    ({ "goals": "covered", "users_workflows": "partial", ... })
  conversation                   [{
                                   role: "assistant"|"user",
                                   content,
                                   createdAt,
                                   model,
                                   tokensIn,
                                   tokensOut
                                 }, ...]

GSI1 (projectId-invitedAt-index):
  PK: projectId, SK: invitedAt   → "list stakeholders in this project"

GSI2 (urlToken-index):
  PK: urlToken                   → "resolve a public URL to a stakeholder" (the hot public path)
```

### S3: `discovery-syntheses-<env>`

- Bucket lives in primary account, replicated to DR with Object Lock COMPLIANCE 30d.
- Versioning enabled — every synthesis re-run produces a new S3 version, giving free history.
- One markdown file per project: `projects/<projectId>/synthesis.md`.
- Project record points at this key via `latestSynthesisS3Key`.

### Why embedded conversation, not per-message rows

A 30-turn interview at ~200 words/turn ≈ 30 KB. DynamoDB item limit is 400 KB — comfortable. One Get reads the whole transcript; one Put after each turn updates. Simpler than per-row, no race conditions (single writer per slot).

### URL-as-secret model

The 22-char nanoid in the URL is the only authentication for stakeholders. Anyone holding the URL can resume Sarah's interview. Acceptable for v1 — Frank trusts each stakeholder he sends a URL to. Magic-link auth is a v2 upgrade. Revocation = delete + re-issue from admin UI.

---

## 8. AI orchestration

### Two-tool design (interview pass)

The interview Lambda exposes two tools to Claude. The AI is expected to call `update_progress` after each substantive user response and `conclude_interview` when ready to wrap up.

#### Tool 1: `update_progress`

```jsonc
{
  "name": "update_progress",
  "description": "Mark coverage status of a schema section after the user has provided substantive information about it. Call this after each user turn that meaningfully advanced one or more sections.",
  "input_schema": {
    "type": "object",
    "properties": {
      "section": {
        "type": "string",
        "enum": ["goals", "users_workflows", "functional", "non_functional",
                 "integrations", "constraints", "stakeholder_perspective", "open_questions"]
      },
      "status":  { "type": "string", "enum": ["covered", "partial", "not_yet", "not_applicable"] },
      "notes":   { "type": "string", "description": "Brief: what did the user say? What's still missing?" }
    },
    "required": ["section", "status", "notes"]
  }
}
```

#### Tool 2: `conclude_interview`

```jsonc
{
  "name": "conclude_interview",
  "description": "Call when the interview should end: all relevant sections covered, user requested stop, or conversation unproductive.",
  "input_schema": {
    "type": "object",
    "properties": {
      "completion_reason": {
        "type": "string",
        "enum": ["all_sections_covered", "user_requested_end", "unable_to_continue"]
      },
      "summary": {
        "type": "string",
        "description": "1-paragraph summary of what was learned, in the AI's own words. Shown to user on the review screen."
      }
    },
    "required": ["completion_reason", "summary"]
  }
}
```

### Conversation loop (per turn, in the streaming Lambda)

```
1. Load Stakeholder record (conversation, progressMap, role brief, project context)
2. Build messages array: system prompt + project context + schema + role brief + conversation history + new user message
3. Send to Claude with both tools available
4. Stream the assistant's natural-language reply to the browser
5. After stream completes, process any tool_use blocks:
     - update_progress     → update Stakeholder.progressMap
     - conclude_interview  → mark Stakeholder.status = "review", persist summary
6. Append the new (user, assistant) pair to Stakeholder.conversation
7. Persist updated Stakeholder record (single Put)
```

### Models

| Pass | Model ID | Why |
|---|---|---|
| Interview (per turn) | `claude-sonnet-4-6` | Strong tool use, ~1-2s TTFT, ~5× cheaper than Opus per turn |
| Synthesis (per re-run) | `claude-opus-4-6` | Strongest reasoning for cross-stakeholder synthesis; 4.7's tokenizer adds ~35% verbosity without quality gain on this workload |

Both model IDs live as Terraform variables (`var.interview_model_id`, `var.synthesis_model_id`) — switchable without code changes.

### Prompt caching

Anthropic prompt cache (5-min default TTL, 10% of base input price on hits, up to 4 cache breakpoints).

**Interview pass — 4-block layout:**

```
[ Block 1: system prompt + tool defs ]                        ← cached
[ Block 2: project context + goal + schema description ]      ← cached
[ Block 3: role brief for THIS stakeholder ]                  ← cached
[ Block 4: conversation history up through last turn ]        ← cached
[ uncached: new user message ]
```

After turn 2, every subsequent turn hits Blocks 1+2+3+4 from cache → ~85-90% input-cost savings on the prefix.

**Synthesis pass — 3-block layout:**

```
[ Block 1: system prompt + schema for the doc ]               ← cached
[ Block 2: project context + goal ]                           ← cached
[ Block 3: all stakeholder transcripts (concatenated) ]       ← cached
[ uncached: synthesis instruction ]
```

Re-running synthesis within 5 minutes (e.g., Frank tweaks the prompt) hits cache → near-free re-runs while iterating.

### Cost (back-of-envelope)

- Interview (~30 turns, mostly cached): **~$0.10–0.15 / session**
- Synthesis (Opus, ~50K input + ~5K output): **~$0.38 / run**
- Typical project (5 stakeholders + 1 synthesis): **~$1**
- 100 projects/year: **~$100/year** Anthropic spend

---

## 9. Interviewer posture & guardrails

### Posture: polite-but-persistent

- Probes for specifics. "user-friendly" → "for whom?" → "what's an example of something that isn't user-friendly today?"
- Pushes back gently on contradictions and vague answers — but doesn't grind.
- Accepts "I don't know" as honest; unpacks it: *"That's fair. Who would have visibility into this?"* — feeds Sections 7 and 8.
- Respects authority dynamics — the role brief tunes depth and tone (CEO-level for buyers; technical for engineers).
- Stays in the lane the brief defines, gracefully redirects off-topic.
- Recognizes diminishing returns: 2-3 turns on a section yielding nothing new → mark covered/partial, move on.
- Honors "I'd like to stop now" immediately; doesn't argue.

### Behavioral encoding (in the system prompt)

- Open warmly, set 15-min expectation, mention pause/resume.
- One question at a time. No walls of questions.
- Use the role brief; don't drift outside it.
- Prefer specifics over generalities.
- After each substantive turn, call `update_progress`.
- When complete or user-stopped, call `conclude_interview`.

### Guardrails (Terraform variables → Lambda env vars)

| Guardrail | Default | Where enforced |
|---|---|---|
| Max turns per session | 50 | Lambda checks before each Anthropic call; on reach, sends a system message instructing AI to call `conclude_interview` |
| Max output tokens per turn | 800 | `max_tokens` on each Anthropic call |
| Per-session token budget | 100K input + 30K output | Lambda accumulator; on exceed, force conclude |
| Daily aggregate spend cap (org level) | $50/day | Anthropic org settings — runaway backstop |
| Per-IP rate limit (public URL Lambda) | 30 turns/min, 200 turns/hour | Lambda-side counter using DynamoDB TTL items |
| WAF managed rule | AWS-managed common-attacks ruleset | CloudFront → AWS WAF on public path |
| Abuse / hostile content | Trust Claude defaults (no moderation API in v1) | If Claude refuses, AI calls `conclude_interview(unable_to_continue)`; Frank reviews |

All numbers above are TF vars. Tuning = edit `terraform.tfvars`, `terraform apply`. ~3-min round-trip.

---

## 10. Admin UX (5 screens)

| # | Screen | Purpose |
|---|---|---|
| 1 | **Login** | Cognito Hosted UI. Frank-only in v1. |
| 2 | **Projects list** | Sortable table: title, status, # stakeholders, # complete, last synthesis date. |
| 3 | **New project** | Form: title, context, goal → save → land on Project detail. |
| 4 | **Project detail** | The hub. (See layout below.) Stakeholders table, add/resend, generate synthesis, view synthesis (in side panel). |
| 5 | **Transcript viewer** | Full-page chat-style render with progress-map header. |

### Project detail layout

```
┌────────────────────────────────────────────────────────────────────┐
│  ← Projects                            [Archive] [Edit context]    │
│                                                                    │
│  ACME — mobile app discovery                                       │
│  Active · Created 2026-05-04 · 3 stakeholders · 2 complete         │
│                                                                    │
│  Context  ACME currently uses a legacy desktop tool we're          │
│           modernizing. Goal: establish requirements for...         │
│  ────────────────────────────────────────────────────────────────  │
│                                                                    │
│  Stakeholders                                  [+ Add stakeholder] │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ Sarah Chen      CEO          ✅ Complete · 2026-05-04        │  │
│  │ "Sarah is the buyer..."                            [Read →]  │  │
│  ├──────────────────────────────────────────────────────────────┤  │
│  │ Mike Rao        Head of Ops  ✅ Complete · 2026-05-05        │  │
│  │                                                    [Read →]  │  │
│  ├──────────────────────────────────────────────────────────────┤  │
│  │ Jen Park        IT           ⏳ In Progress · 12 turns       │  │
│  │                                  [Copy URL] [Resend invite]  │  │
│  ├──────────────────────────────────────────────────────────────┤  │
│  │ Tom Reyes       End-user     ✉️ Invited · sent 2026-05-04    │  │
│  │                                  [Copy URL] [Resend invite]  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  Synthesis                              [⟳ Generate synthesis]     │
│  v3 · Generated 2026-05-06 · 2 of 4 stakeholders complete          │
│  [View synthesis →]  [Download .md]  [Version history (3)]         │
└────────────────────────────────────────────────────────────────────┘
```

### Stakeholder add modal

Fields: name, role, email, brief (optional). Toggle: **Send invite email now** (default ON). Submit → mints URL, optionally fires SES invite, lands back on Project detail with the new row.

### Transcript viewer

Coverage tiles at top (built from `progressMap`), full chat below. v1: static map; v2 adds click-to-filter.

### Synthesis viewer

Side panel inside Project detail. Renders markdown via `react-markdown`. Frontmatter in a togglable header. Download `.md` button.

### Stakeholder-facing URL UX

- Welcome screen: *"Frank Punzo (VisionComp) invited you to a 15-minute AI interview about \<project\>. You can pause and resume anytime."*
- Streaming chat (Claude.ai-style).
- Progress bar driven by `progressMap`: "5 of 8 sections — 2 in progress, 1 not yet started."
- "I'd like to stop now" link below the input.
- When AI calls `conclude_interview`: chat input replaced by review screen showing AI's summary + Submit button. User can also "actually I have more to add" to reopen.

### Notifications to Frank

- **Per-completion email** when a stakeholder submits — default ON, toggleable in admin profile.
- No realtime view of in-progress sessions in v1.
- No daily digest in v1.

### Frontend stack

- React 18 + Vite + react-router-dom (matches `visioncomp-website`).
- Cognito Hosted UI for admin login.
- `react-markdown` for synthesis + transcripts.
- No UI component library in v1 — hand-rolled CSS modules, matching `visioncomp-website` pattern.

---

## 11. Identity (name, domain, email)

- **Product name:** Discovery
- **Domain:** `discovery.visioncompllc.com` (prod) / `discovery-dev.visioncompllc.com` (dev)
- **Email From:** `Discovery <discovery@visioncompllc.com>`
- **Email Reply-To:** `Frank Punzo <frank@visioncompllc.com>`

### SES setup

- Verify `visioncompllc.com` as SES domain identity (DKIM CNAMEs in Route53, via Terraform).
- Reuse existing DKIM/SPF/DMARC.
- Production access: one-time AWS Support ticket from sandbox to production (~50K emails/day quota; far above v1 needs).
- Configuration set with SNS notifications for `Bounce` and `Complaint` → small Lambda subscriber updates `Stakeholders.emailStatus` and surfaces a flag on the row.

### Email templates (v1, hard-coded in Lambda)

**Invite:**

```
Subject: Frank from VisionComp — quick AI interview about <project name>

Hi <name>,

Frank Punzo from VisionComp asked me to set this up: a 15-minute AI
interview about <project name>.

You can pause and resume anytime — your link will pick up where you left off.

Start the interview:
https://discovery.visioncompllc.com/i/<urlToken>

If you have any questions, just reply to this email.

— Discovery (powered by VisionComp)
```

**Completion notification (to Frank):**

```
Subject: Discovery: <name> just completed their interview for <project>

<name> (<role>) just submitted their interview for <project>.

The session ran <N> turns and covered <K> of 8 sections.

Read the transcript:
https://discovery.visioncompllc.com/admin/projects/<projectId>/stakeholders/<stakeholderId>

Generate or refresh the synthesis:
https://discovery.visioncompllc.com/admin/projects/<projectId>
```

---

## 12. Repo layout & deploy

### Two repos

```
discovery/                         (app)              github.com/frank-punzo/discovery
├── frontend/                      React + Vite + react-router-dom + Cognito Hosted UI
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── lambda/
│   ├── interview-stream/          streaming Lambda — Sonnet 4.6 conversational turns
│   ├── synthesis/                 one-shot Lambda — Opus 4.6 synthesis pass
│   ├── admin-api/                 HTTP Lambda — projects/stakeholders CRUD, behind Cognito
│   └── ses-bounce/                SNS-triggered — bounce/complaint handler
├── shared/
│   ├── ddb/                       DynamoDB access utilities
│   ├── anthropic/                 Anthropic client wrapper (caching headers, model config)
│   └── prompts/                   interview + synthesis system prompts
├── package.json                   (npm workspaces)
└── README.md

discovery-infra/                   (Terraform)         github.com/frank-punzo/discovery-infra
├── modules/                       (only when reused across dev/prod)
│   ├── lambda-streaming/
│   ├── ddb-tables/
│   ├── cloudfront-spa/
│   ├── backup-vault/
│   └── ses-domain/
├── dev/
│   ├── main.tf
│   ├── backend.tf                 visioncomp-terraform-state, key=discovery/dev/terraform.tfstate
│   ├── providers.tf               primary 053349995729 us-east-1, DR 201786699507 us-west-2
│   ├── variables.tf
│   └── terraform.tfvars           env-specific values, IN GIT (IaC discipline)
├── prod/
│   ├── main.tf                    mirror of dev/main.tf with var differences
│   ├── backend.tf                 key=discovery/prod/terraform.tfstate
│   ├── providers.tf
│   ├── variables.tf
│   └── terraform.tfvars
└── README.md                      DEPLOY RUNBOOK
```

### State backend

Reuse existing `visioncomp-terraform-state` (us-east-1, primary account) with already-configured cross-account replica `visioncomp-terraform-state-dr-replica` (us-west-2, DR account `201786699507`, Object Lock COMPLIANCE 30d). Two new state keys:

- `discovery/dev/terraform.tfstate`
- `discovery/prod/terraform.tfstate`

No new state infrastructure.

### Build & deploy pattern

1. Lambda code is **packaged from local app-repo checkout** by Terraform via `archive_file` data source pointing at `../discovery/lambda/<fn>/dist/`.
2. `source_code_hash` from the archive — Terraform detects code changes; Frank scrutinizes the diff in `terraform plan`.
3. The `discovery` and `discovery-infra` repos are **sibling directories** on the local machine. Documented in `discovery-infra/README.md`.
4. **No remote artifact pipeline in v1.** Local-machine packaging only.

### CI

**App repo (`discovery/.github/workflows/ci.yml`)** — build verification only:

```yaml
on:
  push:
    branches: [main]
  pull_request:
jobs:
  build-and-check:
    steps:
      - checkout
      - setup-node 20
      - npm ci
      - npm run lint
      - npm run typecheck             (if TS)
      - npm test
      - npm run build                 (Vite frontend + bundle each Lambda)
      - check-bundle-sizes            (fail if any Lambda zip > 50 MB or frontend > 5 MB)
```

**Infra repo (`discovery-infra/.github/workflows/ci.yml`)** — validate only:

```yaml
on: pull_request
jobs:
  validate:
    steps:
      - terraform fmt -check
      - terraform validate            (in dev/ and prod/)
      - tflint
      - tfsec                         (free, ~30s, fail on HIGH/CRITICAL)
      - checkov                       (free, ~30s, fail on HIGH/CRITICAL)
```

No automated `apply` in CI. Apply is manual from Frank's machine. Belt-and-suspenders security scanning via tfsec + checkov (both Apache 2.0 OSS, no cost).

### Branch protection

Both repos:
- `main` protected
- Required status checks: `build-and-check` (app) / `validate` (infra)
- Require PR before merge (even self-PRs — audit trail)
- No force pushes, no deletions

### Deploy runbook (in `discovery-infra/README.md`)

```
DEV DEPLOY
1. cd ../discovery && git checkout main && git pull && git status     # clean main, pulled
2. cd ../discovery && npm ci && npm run build                          # build lambdas + frontend
3. cd ../discovery-infra && git checkout <feature-branch>              # if doing infra change
4. cd dev && terraform init -upgrade
5. terraform plan                                                      # scrutinize source_code_hash
6. terraform apply
7. SMOKE TEST: visit https://discovery-dev.visioncompllc.com
   - log in (Cognito)
   - create test project
   - add self as stakeholder; complete the interview end-to-end
   - generate synthesis; verify output
   - check CloudWatch logs for any errors
8. If clean: open PR on discovery-infra, merge to main

PROD DEPLOY (only after dev is clean and merged)
1. cd discovery-infra && git checkout main && git pull
2. cd prod && terraform init -upgrade
3. terraform plan                                                      # scrutinize again
4. terraform apply
5. SMOKE TEST (lighter): visit https://discovery.visioncompllc.com
   - log in
   - admin loads
   - existing data intact (DDB tables not recreated)
6. Done.
```

### Secrets handoff (Anthropic API key)

Terraform manages the resource; the value is seeded out-of-band via one-time CLI:

```
1. Terraform creates aws_secretsmanager_secret resource
   (name + KMS + cross-region replication config).
2. Terraform creates aws_secretsmanager_secret_version with placeholder body and
   lifecycle { ignore_changes = [secret_string] }
3. ONE-TIME (per env):
     aws secretsmanager put-secret-value \
       --secret-id discovery-anthropic-api-key-dev \
       --secret-string '<actual-key>'
4. Lambda reads at cold-start; caches in module scope.
5. Rotation: same one-time CLI command. Lambda picks up next cold-start.
```

This pattern keeps the secret value out of Terraform state in plaintext while keeping the resource itself fully IaC-managed. Same pattern for any other secret.

---

## 13. v1 explicit cuts (consolidated)

What we're explicitly NOT building, and why:

### Product
- **Reusable topic templates** ("mobile app discovery starter pack") — premature; not enough completed engagements yet to know what the templates should contain.
- **Live admin view of in-progress sessions** — Frank reads completed transcripts; live view solves a problem he doesn't have.
- **Multi-tenant** (other consultants creating their own projects) — solo-VisionComp v1.
- **Per-project schema editing** — one fixed 8-section schema. Edit output if needed.
- **Auto-synthesis trigger** ("run when N-of-M complete") — manual click is fine at v1 volume.
- **Customizable email templates per project** — hard-coded in Lambda; v2 if the templates grow.
- **Email open/click tracking** — privacy/setup tradeoff not worth it.
- **PDF/DOCX export** — markdown only. Paste into Notion/Word.
- **"Client-shareable" anonymized synthesis** — internal-by-default; anonymize manually if needed.
- **Interactive synthesis** (asking the doc questions) — Claude.ai serves that need.
- **Semantic diff between synthesis runs** — S3 versioning gives raw diff; that's enough.
- **Click-to-filter in transcript viewer** — static progress map at top, full chat below.

### AI layer
- **Voice modality** — text-only in v1; voice-input first, then full-duplex if real users complain.
- **Magic-link auth for stakeholders** — URL-as-secret is fine for trusted stakeholder flow.
- **Live admin "watch the interview" view** — post-hoc transcript review only.
- **AI-driven follow-up emails** — no autonomous follow-ups in v1.
- **Translation/multilingual** — English only; AI politely declines other languages.
- **Off-topic / hostile guardrails beyond Claude defaults** — no moderation API. If abuse appears, revisit.
- **Model fallback chain** — single model per pass; if Anthropic is down, error gracefully.
- **Extended-thinking for synthesis** — Opus 4.6 default reasoning is enough; enable later if outputs feel shallow.
- **A/B testing harness for prompts** — manual iteration in dev for v1.

### Infra / ops
- **Automated `terraform apply` in CI** — manual apply preserves the smoke-test gate.
- **Remote build artifact pipeline** (CI builds zip → S3) — local packaging is fine.
- **Staging environment** — two stacks (dev + prod), not three.
- **Automated DR drills** — manual annual exercise; runbook documented but not automated.
- **Automated failover via Route53 health checks** — `failover_active` is a TF variable Frank flips manually.
- **SLA monitoring / synthetic checks** — add CloudWatch synthetics in v2 if real users depend on uptime.
- **Multi-account isolation for Discovery** — reuse `053349995729` / `201786699507` for now.
- **Cross-region observability dashboards** — operate from primary; if primary is down, you're already failing over.

---

## 14. Pre-build checklist

Things that need verifying or doing once before development really starts:

- [ ] Confirm `claude-sonnet-4-6` and `claude-opus-4-6` model IDs return 200 from Anthropic API on day one — verify activeness (not deprecated) and exact ID strings.
- [ ] Confirm Anthropic Opus pricing on the current pricing page ($5/M input, $25/M output expected per recent search).
- [ ] Confirm SES production access in the primary AWS account (open Support ticket if still in sandbox).
- [ ] Verify DKIM/SPF/DMARC records exist in Route53 for `visioncompllc.com`; add if missing.
- [ ] Verify SES domain identity in us-west-2 (DR region) — add if missing.
- [ ] Confirm Anthropic org-level daily spend cap is set to $50/day (or chosen value).
- [ ] Confirm the existing `visioncomp-terraform-state` bucket policy allows new state keys under `discovery/`.
- [ ] Decide whether `discovery-infra` GitHub repo is public or private (recommend private — security-sensitive Terraform).

---

## 15. Open questions / future work

- Voice modality — what threshold of stakeholder feedback triggers building it?
- Reusable topic templates — when do we have enough engagements to abstract?
- Multi-tenant / external SaaS — what would change about the data model? About auth? About billing?
- Anonymized synthesis variant — when is the first time Frank wants to share with a client?
- Synthesis diffing — does semantic diff matter, or is "regenerate from scratch" always the right move?

---

*This document is the locked v1 design as of 2026-05-07. Changes to scope or architecture should update this file via PR alongside the implementation.*
