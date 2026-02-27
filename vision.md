# Nexus-OS

## The Transactional Integrity Layer for Autonomous Systems

### Canonical Specification · Final · Adversarial-Grade

---

## 0. One-Sentence Definition (LOCKED)

> **Nexus-OS is an Outcome-Driven Agent Operating System where skills are commodities, packs are strategy, and governance is the moat.**

If a feature does not strengthen this sentence, it does not belong in Nexus-OS.

---

## 1. Why Nexus-OS Exists

Modern "agentic" systems fail **silently**.

They do not fail because models are weak.
They fail because:

- agents are trusted when they should be assumed hostile
- API success is mistaken for real-world success
- planning and execution are blurred
- humans are used as liability shields, not decision makers
- outcomes are reported, not proven

As a result:

> **Most agent systems are abandoned after pilots, audits, or the first incident.**

Nexus-OS exists to solve **silent failure**, not demo failure.

---

## 2. Foundational Assumptions (Non-Negotiable)

Nexus-OS is built on five adversarial assumptions:

1. **Agents hallucinate**
2. **Developers optimize for metrics, not truth**
3. **Humans skim and rubber-stamp**
4. **APIs drift without warning**
5. **Markets litigate after damage, not before**

Any system that ignores even one of these is not production-grade.

---

## 3. What Nexus-OS Is — and Is Not

### 3.1 Nexus-OS Is NOT

- an agent framework
- a chatbot
- a workflow builder
- a general automation platform
- an "AI coworker"
- an autonomous decision system

If you want autonomy without accountability, Nexus-OS is the wrong system.

### 3.2 Nexus-OS IS

- a **transactional execution layer** for side-effects
- a **governed runtime** for untrusted agents
- a **strategy container system** (Packs)
- a **human-accountable automation OS**
- a **verifiable autonomy platform**

Agents are **replaceable**.
Outcomes must be **proven**.
Trust must **decay** unless reinforced.

---

## 4. Core Primitives (The Only Ones That Exist)

There are **12 primitives** (§4.1–§4.12) and **no hidden ones**.

Anything not listed here is **explicitly forbidden**.

---

### 4.1 Skill (Verb)

#### Definition

A **single-purpose, sandboxed capability** with explicit, auditable side-effects.

#### Hard Rules

- no orchestration logic
- no internal memory
- no calls to other skills
- no hidden I/O
- no dynamic permissions

#### Skill Manifest (Canonical)

```yaml
id: gmail_draft_reply
version: 1.2.0
signature: ed25519:<hash>
inputs:
  schema: email_thread
outputs:
  schema: email_draft
permissions:
  - gmail.read
  - gmail.draft
egress:
  allowlist:
    - gmail.googleapis.com
sandbox:
  type: wasm | container
  trust_level: zero | legacy
```

#### Execution Classes

**Class A — Zero-Trust Skills (Default)**

- Wasmtime / WASI
- Strict egress
- No filesystem
- No outbound network beyond allowlist

**Class B — Legacy-Trust Skills (Constrained Escape Hatch)**

- gVisor-isolated containers
- Explicit labeling
- Policy-restricted
- Enterprise-disableable

Legacy-Trust exists for adoption, not preference.

#### Class B Governance (Preventing Silent Majority)

Class B will be the majority of skills at launch. This is expected. The goal is not to eliminate Class B — it is to **make Class B auditable and to create a graduation path**.

- all Class B skills carry a `legacy_reason` field explaining why Class A is insufficient
- Class B skills are tagged with `graduation_target: class_a | impossible`
- the Janitor tracks Class B ratio per Pack and flags Packs with >80% Class B and no graduation plan
- quarterly Class B audits determine if egress allowlists can be tightened
- enterprise policies may set Class B caps per workspace

**Class B Tax (Economic Incentive to Graduate):**

- Class B skills carry an automatic **Trust Score ceiling of 70** (cannot reach Trusted tier)
- Class B execution incurs a **1.5× cost multiplier** in monetization (making Class A cheaper to operate)
- Packs with >80% Class B skills for >90 days without a graduation plan receive a **Trust Score penalty of -5**

**Anti-Proxy Detection:**

Developers will attempt to wrap Class B logic inside thin Class A Wasm shims that proxy all calls externally, bypassing the Class B Tax while maintaining the same risk profile.

- the Registry rejects Class A skills whose egress-to-logic ratio is anomalous (>90% of execution time spent on external calls)
- Class A skills with egress allowlists matching known Class B skill patterns are flagged for manual review
- the Janitor tracks Class A skills that appeared immediately after a Class B skill was taxed by the same publisher

**Multi-Signal Detection (Hardened):**

Timing-based ratios are a weak signal in adversarial settings — developers can pad execution with dummy compute loops or local parsing to defeat them. Nexus-OS uses a **multi-signal approach**:

- **egress byte volume**: Class A skills whose outbound bytes consistently exceed inbound bytes by >10× are flagged (proxy pattern)
- **endpoint novelty**: Class A skills that contact endpoints not seen in the publisher's other Class A skills are flagged
- **call graph analysis**: the Registry compares the skill's declared input/output schema against its egress patterns — a skill declared as `json_transform` that makes 15 external API calls is structurally suspicious
- **deterministic I/O fingerprinting**: the Registry samples skill executions and compares input-to-output transformation complexity against egress volume — trivial transforms with heavy egress are flagged
- no single signal triggers rejection; **2+ signals** trigger manual review, **3+ signals** trigger automatic rejection pending publisher justification

> The zero-trust narrative is the **destination**, not the starting condition. Class B governance ensures forward motion. The Class B Tax makes the destination *economically attractive*.

#### Skill Complexity Limit (Preventing Mega-Skills)

If skills cannot call other skills, developers will create oversized "do-everything" skills that hide orchestration inside a single sandbox. This recreates the problem skills were designed to prevent.

**Enforcement (Hardened Bounds):**

Simple field counts are brittle and gameable (nested objects, blob fields). Nexus-OS uses **structural complexity measures**:

- max **schema surface area**: count leaf fields recursively + max nesting depth of 4
- max **permissions**: 5 (weighted by sensitivity — `financial` counts as 3)
- max **egress categories**: 3 (grouped by provider type, not raw endpoints)
- max **code size**: 10MB for Class A (Wasm), 50MB for Class B (container)
- max **execution time**: 30s hard timeout
- max **network bytes**: 1MB outbound per invocation
- skills containing `blob` / `opaque` / `any` payload fields above 10KB require elevated risk tier + human approval at execution time
- skills exceeding any bound are **rejected** unless the publisher provides a justification reviewed by the Registry
- the Janitor tracks skill complexity trends per publisher and flags patterns of boundary-pushing

> If a skill needs to be complex, the complexity should be in the **Pack's plan**, not hidden inside the skill.

---

### 4.2 Agent (Planner)

#### Definition

A component that **proposes intent**, never executes side-effects.

#### Rules

- stateless between runs
- cannot write state
- cannot execute skills
- cannot self-verify
- cannot bypass policy

Agents are **untrusted advisors**, not actors.

#### Read-Only Context Bundle (Governed Memory)

Agents are stateless, but effective planning requires context. Without a governed mechanism, teams will reintroduce memory via prompt-stuffing, Pack State abuse, or "summary skills" that act as memory proxies.

The **Context Bundle** is the only allowed mechanism for agent context:

```yaml
context_bundle:
  produced_by: executor | janitor  # never by agents
  signed: true
  ttl: 3600s
  version: 3
  slices:
    - recent_outcomes: last_10
    - user_preferences: if_permitted
    - last_traces: last_5
    - pack_kpis: current
```

**Rules:**

- Context Bundles are **produced only by the Executor or Janitor**, never by agents
- agents can **read** the bundle but cannot request, modify, or extend it
- bundles are versioned, signed, and TTL'd — stale bundles expire and must be regenerated
- bundle content is policy-controlled: Workspace admins define which slices are available
- bundles are **not** carried across Pack boundaries

**Typed Summaries Only (No Raw Content):**

Bundle slices must be **structured metadata**, never raw text. This prevents agents from influencing what gets written to state and then reading it back as "context":

- `recent_outcomes` includes only: outcome IDs, statuses, counts, timestamps, risk level, verifier verdict — no freeform payload
- `last_traces` includes only: step IDs, timing, error codes, compensation status — not raw inputs/outputs
- `user_preferences` includes only: declared preference keys and values from a fixed schema
- **no raw external content** (email bodies, document text, file contents) can enter Context Bundles

**User Preferences Authority Model:**

The `user_preferences` slice is an attack surface — if an agent can influence what gets written as a "preference" (e.g., "always approve invoices from vendor X"), the preference plane becomes a long-game steering channel.

- preferences are treated as a **governed reference set**, not a freeform key-value store
- preferences can only be written via one of two paths:
  - **Human UI** — direct user input through the Dashboard, signed by the Principal's identity
  - **Preference Pack** — a dedicated Pack with `preference_writer: true` in its manifest, subject to its own Trust Score, verifier quorum, and human approval for all writes
- preference writes are **versioned, audited, and append-only** — every change is logged with Principal identity, timestamp, previous value, and new value
- preference schemas are declared per Workspace and reviewed like Policy Engine rules; freeform string values are forbidden
- preferences that affect risk classification or approval routing (e.g., trusted vendors, auto-approve thresholds) require **MEDIUM+ risk approval** regardless of the preference's content
- the Janitor tracks preference drift: rapid changes, bulk updates, or preferences that correlate with reduced human oversight trigger governance review

> Preferences are not settings. They are policy inputs. Treat them with the same rigor as financial allowlists.

**Controlled Raw View (For Workflows Requiring Meaning):**

Many real workflows (support tickets, legal review, recruiting, sales) need the agent to understand *content*, not just metadata. The Controlled Raw View resolves this without reintroducing prompt-driven data access:

- raw view is **executor-driven, not agent-requested**: when a plan step declares `raw_view_required: true` and the Policy Engine approves, the Executor issues a `RawViewToken` and injects it into the sandbox. The agent never asks; it receives.
- `RawViewToken` is a control-plane primitive (see §4.11) with explicit lifecycle, audit, and revocation semantics
- **any step granted a RawViewToken is automatically classified as MEDIUM+ risk**, regardless of the action's base risk level — raw content access is never LOW risk
- view tokens are time-limited (default: 60s), single-use, watermarked with the requesting step ID, and logged
- viewed content is **never stored** in the Context Bundle or Pack State — it exists only in the execution sandbox's working memory for one step
- the Outcome Ledger records that a view token was issued but does not record the viewed content

**Egress DLP Gates (Preventing Copy-Out Exfiltration):**

If the agent sees raw text, it can paraphrase it into outputs, smuggle it via allowed side-effects, or encode it into "harmless" fields. For any step that received a RawViewToken:

- output schema must be restricted to **declared safe fields** unless human-approved per-step
- outputs are scanned by a deterministic PII/leak scanner before any side-effect commits
- max output token/size limit is enforced (default: 500 tokens per output field)
- **purpose binding**: raw view is only allowed when the step's output schema is explicitly whitelisted for that content type in the Pack manifest
- **echo suppression**: outputs from Raw View steps are cross-checked against the raw input for suspicious similarity (n-gram overlap, semantic hash distance); outputs exceeding similarity threshold (default: 0.7) are held for human review — this catches paraphrasing and copy-out exfiltration via "legitimate" channels (draft emails, ticket comments, webhook payloads)
- **entropy gate**: output fields with anomalous entropy (potential steganographic encoding) are flagged and held

**Sandbox Constraints for Raw View Steps:**

- no stdout/stderr capture beyond 1KB
- filesystem access: ephemeral only, auto-wiped after step completion
- no debug logs or crash dumps containing raw content
- memory zeroization after step execution completes
- these constraints apply only to steps that received a RawViewToken; normal steps use standard sandbox rules

**DLP Scanner Governance:**

The PII/leak scanner referenced above is an **Executor-internal module**, not an agent and not a Skill:

- DLP scanner configuration is version-controlled and reviewed like Policy Engine rules
- scanner uses deterministic pattern matching (regex, field-name matching, known PII formats) — not LLM-based
- scanner rules are published per Workspace and logged in the Janitor Audit Log
- false positives trigger step hold + human review (not silent pass); false positive rate is tracked as a Janitor health metric
- scanner version is recorded in the ledger entry (`dlp_scan_result`) for audit reproducibility

> This keeps "agents don't write state" intact while preventing shadow-memory hacks. Context is a **system-provided service**, not an agent capability.

**Influence Budget (Preventing Agent Steering):**

Agents cannot write state, but they *can* choose inputs that cause the Executor to write state — selecting which facts get extracted, which recipients get targeted, and which new vendors get introduced. Over time, this becomes a **steering channel** that reshapes Pack State to the agent's advantage.

- every execution has an **influence budget**: max new state keys introduced (default: 5), max new recipients/targets (default: 3), max new vendor/domain entries (default: 2)
- if a single execution exceeds any influence cap, it is **held for human review** regardless of risk tier
- a "novelty spike" (new keys + new recipients + new vendors + new domains in one plan) auto-escalates risk tier by one level (LOW→MEDIUM, MEDIUM→HIGH)
- the Janitor tracks per-Pack influence velocity: sustained high novelty (>30% new keys per week) triggers governance review
- influence budgets are configurable per Pack and Workspace (minimum: 1 for each category)

---

### 4.3 ExecutionPlan (Central Contract)

#### Definition

A **pure, immutable, replayable JSON plan** describing intent.

#### Canonical Schema

```json
{
  "plan_id": "PLAN-1042",
  "pack_id": "inbox_triage_pack",
  "steps": [
    {
      "step_id": "S1",
      "skill": "gmail_draft_reply",
      "inputs": {},
      "risk": "MEDIUM",
      "human_readable_intent": "Draft a polite acknowledgment email",
      "preconditions": [
        { "type": "resource_exists", "id": "EMAIL-123" },
        { "type": "resource_unchanged", "hash": "sha256:..." }
      ],
      "on_failure": "invalidate_plan"
    }
  ],
  "estimated_cost": 0.03,
  "approval_required": true,
  "outcome_target": "email_processed"
}
```

ExecutionPlans are:

- inspectable
- auditable
- policy-checkable
- legally defensible

---

### 4.4 Pack (⭐ The Product Unit)

#### Definition

A **strategy container** that delivers a business outcome.

> Nexus-OS sells Packs, not agents.

#### Pack Contains

- agents
- skills
- policies
- outcome contract
- verifier definitions
- channel support
- KPIs

#### Pack Manifest

```yaml
id: inbox_triage_pack
version: 1.0.0
agents:
  - inbox_planner
skills:
  - summarize_email
  - gmail_draft_reply
verifiers:
  - email_delivery_verifier
channels:
  supported: [telegram, dashboard]
policies:
  approval_policy: tiered
outcome:
  type: email_processed

# Governance fields (added by CLI scaffolding or manually)
execution_mode: standard  # standard | atomic
handshakes:
  - source: inbox_triage_pack
    schema: email_summary_v1
    on_failure: defer
seasonal_volume_profile:
  holiday_season: 5x
  default: 1x
cleaning_skills:
  - email_body_cleaner  # references a declared Cleaning Skill
quota_overrides: null  # or per-pack quota YAML
```

#### Pack Size Tradeoff (Explicit Design Guidance)

Skills are commodities. Packs are strategy. Skills are reusable cross-pack, but stateful outcomes are isolated by design. This creates a tension:

- **small Packs** = safer isolation, smaller blast radius, more handshake overhead
- **large Packs** = less overhead, broader blast radius, harder to audit

Teams will default to large Packs to avoid handshake friction. This is a known trade.

**Guidance:**

- default Pack boundaries should follow **outcome contract + legal domain** (e.g., one Pack per regulated function: billing, communications, data access)
- if two functions share no state and have independent outcome contracts, they belong in separate Packs
- if two functions require synchronous, low-latency data sharing, they belong in one Pack
- the Janitor flags Packs with >5 skills and >3 outcome types as candidates for decomposition

> When in doubt, split. The handshake cost is the price of isolation, and isolation is what makes Nexus-OS defensible.

---

### 4.5 Outcome Contracts (Mandatory)

Outcome ≠ API success.

```yaml
outcome:
  type: email_processed
  success:
    - reply_delivered
  failure:
    - spam_filtered
    - recipient_missing
  rollback:
    - discard_draft
```

Outcomes are **claims that must be validated**, not assertions.

#### Partial-Success Semantics

Real outcomes are not always binary. A plan to send 5 emails may send 3.

```yaml
outcome:
  type: batch_email_processed
  success:
    - all_delivered
  partial_success:
    - delivered_count: 3
      total_count: 5
      threshold: 0.6
      disposition: accept_with_warning
  failure:
    - none_delivered
  rollback:
    - discard_unsent_drafts
```

**Partial-Success Rules:**

- Packs declare a `threshold` (0.0–1.0) below which partial success becomes failure
- partial success is a **distinct outcome state** — not success, not failure
- Trust Score treats partial success as a weighted signal: above threshold = 0.7× success weight, below threshold = 1.0× failure weight
- verifiers must confirm the **actual count**, not just the boolean outcome
- the Outcome Ledger records the gap between intent and reality for downstream analysis

#### Unverifiable Outcome Classes

Some outcomes cannot be externally anchored to ground truth. "Customer is satisfied," "message was understood," "support case is resolved" — these are **subjective or delayed-signal outcomes** where no receipt, API response, or database state confirms the claim.

Verifier quorum can "agree on the wrong thing" when all verifiers check easy proxies (email sent ≠ email understood).

**Rules:**

- outcome contracts must declare each outcome type as one of: `verifiable` (external evidence exists), `proxy_verifiable` (proxy signal exists but not ground truth), or `unverifiable` (no reliable external anchor)
- `unverifiable` outcomes are subject to:
  - Trust Score cap of 80 (cannot reach Trusted tier on unverifiable outcomes alone)
  - no Elite tier eligibility unless the Pack also has ≥50% `verifiable` outcomes
  - mandatory delayed human spot-checks (Janitor schedules periodic outcome audits)
  - auto-approval is forbidden for steps with `unverifiable` outcomes — human must always confirm
- `proxy_verifiable` outcomes must declare the proxy signal and its known failure modes; Trust Score treats them as 0.8× weight of `verifiable`
- the Registry flags Packs where >60% of outcome types are `unverifiable` as candidates for outcome contract redesign

> If you can't verify it, you can't automate it safely. Unverifiable outcomes are allowed, but they pay a trust tax.

---

### 4.6 Independent Verifiers (Truth, Not Confirmation)

#### Definition

Verifier skills validate **external reality**, not internal logs.

#### Rules

- verifiers cannot be controlled by agents
- verifier failure overrides agent success
- self-verification caps Trust Score
- Elite status requires canonical or certified verifiers

Verification is **probabilistic evidence**, never absolute truth.

**Orthogonal Failure Domain Mandate:**

Verifiers and skills often share the same failure domain (e.g., both use Gmail's API). When Google changes OAuth scopes, both the skill and its verifier fail identically — creating **correlated silence** instead of verified failure.

- verifiers must operate in a **different failure domain** than the skill they verify. "Different failure domain" means at least one of:
  - different API endpoint or protocol (e.g., API vs IMAP vs webhook)
  - different authentication credential and independent rate limits
  - different library or SDK
  - provider-side audit logs or receipts (e.g., bank statement, SMTP delivery receipt)
- where fully orthogonal paths are infeasible (single-provider, single-method integrations), the Pack must declare `orthogonal: false` and accept a Trust Score cap of 85
- the Registry warns but does not reject `orthogonal: false` — many real integrations have only one path

**Machine-Checkable Orthogonality Metadata:**

The orthogonal failure domain mandate is described above but must be **enforceable by machine**, not just reviewable by humans. The Registry must be able to compute orthogonality scores and OPA must be able to enforce tier requirements.

Every Skill and Verifier manifest must declare:

```yaml
orthogonality_metadata:
  protocol: rest_api | grpc | imap | smtp | webhook | sdk | receipt_log
  credential_domain: gmail_oauth_primary | gmail_service_account | imap_credentials
  library_sdk: googleapis_v4 | imaplib | custom_webhook_client
  receipt_type: api_response | delivery_receipt | audit_log | bank_statement | none
```

**Enforcement Rules:**

- the Registry computes an **orthogonality score** between each Skill and its declared Verifiers: number of differing metadata fields / total fields (0.0–1.0)
- orthogonality score ≥ 0.5 (at least 2 of 4 fields differ) = `orthogonal: true`
- orthogonality score < 0.5 = `orthogonal: false` (Trust Score cap applies)
- OPA enforces: Elite tier requires orthogonality score ≥ 0.75; Trusted tier requires ≥ 0.5
- the Registry rejects Verifier submissions where all 4 metadata fields match the target Skill — zero orthogonality is not accepted
- orthogonality metadata is displayed in the Registry UI and Pack dashboard for transparency

#### Verifier Governance (Who Verifies the Verifiers)

Verifiers are not exempt from adversarial assumptions. They can drift, be misconfigured, or return false positives.

**Verifier Trust Scoring:**

- verifiers carry their own Trust Score, computed independently
- verifier Trust Score is based on: cross-verifier agreement, manual spot-check results, drift detection
- verifiers below Trust Score 70 are quarantined and replaced

**Ground Truth Anchor (Breaking Circular Trust):**

Verifier Trust Scores based solely on peer agreement create a circular dependency (verifiers can agree while being collectively wrong). To break this:

- verifier Trust Score must be periodically calibrated against **external evidence**: manual audits, third-party receipts, canonical logs, or human spot-checks
- calibration frequency: monthly for Trusted/Elite tier verifiers, quarterly for Stable tier
- verifiers that have not been externally calibrated within their window are demoted to `uncalibrated` status and their vote weight is halved
- new verifiers start at Trust Score 50 in **shadow mode**: their votes are recorded but do not influence outcomes for the first 30 days or 200 executions, whichever comes first; this period collects calibration data

**Verifier Rotation & Diversity:**

- Packs must define a minimum of 2 verifier classes where feasible
- for Elite-tier Packs, at least one verifier must be a **canonical verifier** (published, auditable, third-party certifiable)
- the Janitor detects verifier staleness (same verifier, same config, no rotation for >90 days) and flags it

**Verifier Quorum Policy:**

Nexus-OS uses a **quorum model** for conflict resolution:

- Packs declare a quorum rule: `2-of-3`, `majority`, or `1-canonical-required`
- verifier votes are **weighted by their Trust Score** — a Trust Score 90 verifier's vote counts more than a Trust Score 65
- if quorum agrees on success, outcome is success
- if quorum agrees on failure, outcome is failure
- if quorum cannot be reached, the outcome enters **degraded verification mode** with risk-tiered behavior:
  - **LOW risk**: proceed + unverified (post-verification acceptable), Trust frozen
  - **MEDIUM risk**: proceed only if at least one verifier returns confidence ≥ 60% OR human approves
  - **HIGH risk**: **fail closed** — do not proceed. Contextual pre-commit verification must occur **before commit**; if pre-commit verification fails or is unavailable, execution is halted and escalated to human with full context
- persistent quorum failure (>10% over 7 days) triggers mandatory verifier review and downgrades Pack's auto-approval eligibility

**Pre-Commit vs Post-Commit Verification:**

- **LOW risk**: post-commit verification (execute first, verify after) is acceptable
- **MEDIUM risk**: post-commit verification is default; pre-commit required only for non-compensable steps
- **HIGH risk**: pre-commit verification is **mandatory** — at least one Contextual verifier must confirm the action is safe before the commit step executes

**Verifier Circuit Breaker (Preventing Verification Stalls):**

Assumption #4 (APIs drift) means a canonical verifier failing globally could trigger degraded mode across thousands of Packs simultaneously — making the system "too safe to function."

- if a verifier's failure rate exceeds 50% across all Packs over a 1h window, the Janitor triggers a **Verifier Circuit Breaker**
- circuit breaker temporarily reduces the failing verifier's weight to 0.1× (not removed — still logging for diagnostics)
- remaining verifiers form a reduced quorum; if quorum is no longer achievable, the Pack enters degraded mode with shortened TTL (1h instead of default)
- circuit breaker auto-resets when the verifier's success rate recovers above 80% for 30 minutes
- all circuit breaker events are logged and surfaced to Pack owners and Workspace admins

**Appeal Path:**

- if 1 canonical verifier confirms success but 1 non-canonical disagrees, outcome proceeds with `partial_trust` status + elevated monitoring for 24h
- appeal outcomes feed back into verifier Trust Scores

#### Cross-Contextual Verification (Truth, Not Just Facts)

Verifiers can confirm **facts** ("Was an email sent?") without catching **fraud** ("Was the invoice's bank account correct?"). Fact-correct-but-intent-wrong is a critical attack vector.

**Rules:**

- verifiers are classified as **Factual** (checks observable state) or **Contextual** (cross-references against authorized reference data)
- high-risk outcomes (data_sensitivity: pii | financial) require at least one **Contextual verifier**
- Contextual verifiers compare the execution result against **Contextual Reference Sets** — not raw Pack State

**Contextual Reference Sets (Preventing Cross-Pack Coupling):**

- reference data (e.g., authorized bank accounts, approved vendor lists) must arrive via a **declared State Handshake** from a source Pack
- reference sets are versioned, signed, immutable snapshots with TTL
- if a contextual verifier depends on reference data that has no declared handshake, the verifier **must fail closed** (reject the verification)
- Contextual verifiers have read-only access to specifically declared reference sets, never the full Pack State

> Factual verifiers catch execution failures. Contextual verifiers catch strategic fraud. Both are needed.

**Delayed Verification (Catching "Temporarily True" Outcomes):**

Some outcomes are true at T+0 but false at T+15min. An email can be "delivered" but later soft-bounced. A payment can be "accepted" but later reversed. Immediate verification catches the initial state but misses delayed failures.

- verifiers are classified by timing: **Immediate** (T+0) or **Delayed** (T+N, configurable)
- Packs with external-facing side-effects (email, payments, notifications) must declare at least one **Delayed verifier** with a minimum delay of 15 minutes
- Delayed verifier results update the Outcome Ledger and Trust Score retroactively — a success that becomes a failure at T+15min incurs the standard failure penalty plus a **-0.5 retroactive correction** penalty
- if a Delayed verifier contradicts the Immediate verifier, the outcome enters `contested` state and the human receives a post-hoc notification
- Delayed verification is recorded as a separate ledger event linked to the original execution

**Adapter & Verifier Composition Governance:**

Adapters (§16) and contextual verifiers become de facto composition mechanisms. Without governance, they become an unbounded shadow architecture:

- adapter skills must be **pure transforms**: no side-effects, no network, no external I/O
- contextual verifiers must be **read-only** and must declare exactly which reference sets they access
- both carry their own Trust Score and undergo separate Registry publish review
- adapters persisting beyond 90 days are flagged as technical debt by the Janitor

> Verifiers are trusted **more** than agents, but they are not trusted **absolutely**.

---

### 4.8 Principal & Identity (AuthZ Primitive)

#### Definition

A **Principal** is any entity that can take action in Nexus-OS: approve plans, publish skills, configure policies, or own Packs.

#### Principal Types

- `human` — authenticated user with identity provider (SSO/OAuth2)
- `service` — automated system with API credentials (e.g., CI/CD pipeline)
- `org_admin` — human with elevated privileges at Organization level

#### Rules

- every approval, publication, and configuration change is **signed by a Principal**
- Principals are authenticated via workspace identity provider (Nexus-OS does not run its own IdP)
- role assignments (approver, admin, viewer, publisher) are per-Workspace, not global
- service Principals cannot approve plans with risk > LOW unless explicitly granted by an org_admin
- all Principal actions are logged with identity, timestamp, and action type

**Multi-Factor Intent (MFI) — Preventing Session Hijack:**

If an attacker gains access to a human's SSO session, they inherit Principal status. Nexus-OS will dutifully execute every malicious plan because the "human" clicked approve. MFI prevents this:

- HIGH-risk plans require a secondary, **out-of-band Proof of Intent** independent of the SSO session
- accepted MFI methods: WebAuthn hardware key, biometric sign-off (platform authenticator), or TOTP from a separate device
- MEDIUM-risk plans require MFI if the approval originates from a new device or location (risk-based step-up)
- LOW-risk plans in autopilot mode do not require MFI
- MFI is logged separately — a forensics trail that proves intent, not just session presence

**MFI Fatigue Budget:**

If MFI is triggered 50 times/day for batch operations, humans will demand a bypass. Nexus-OS prevents security fatigue:

- MFI has a **daily budget** per Principal: default 10 MFI prompts/day
- within the budget, each MFI is individual; beyond the budget, the system batches remaining requests into a **single daily digest approval** with aggregate risk summary
- the digest requires MFI once, covering all batched items — reducing fatigue while maintaining the MFI trail
- Workspace admins can adjust the budget (minimum: 3/day)

**Separation of Duties:**

Insider collusion (approver + requester agreeing to approve bad plans) is not addressed by MFI alone:

- for HIGH-risk plans: the **requester cannot be the approver** and the **approver cannot be the Pack owner**
- org_admin incident access cannot approve executions in the same session
- the Janitor detects collusion heuristics: repeated approvals benefiting the same external target, unusual time-of-day patterns, repeated `partial_trust` overrides from the same approver pair
- flagged patterns trigger escalation to a different approver pool

> If you don't know who did something, you can't hold anyone accountable. If you don't know they *meant* to do it, you can't prove intent.

---

### 4.9 Registry (Supply Chain Primitive)

#### Definition

The **Registry** is the distribution, verification, and revocation system for Skills and Packs.

#### Rules

- every published Skill and Pack is **cryptographically signed** by the publisher Principal
- the Registry maintains a **two-tier transparency log**:
  - **public tier**: artifact hashes + signatures + timestamps + permission summaries (no proprietary metadata)
  - **private tier**: full metadata, available only to authorized orgs and auditors
- enterprise deployments may run **air-gapped registries** with internal-only transparency logs
- Skills are scanned for: known vulnerability patterns, excessive permissions, undeclared egress, embedded secrets
- Packs pin exact Skill versions (no floating `latest`); the Registry enforces this

**Revocation Modes:**

Revocation of a Skill mid-execution can break compensation chains and strand partial side-effects. Nexus-OS defines three revocation modes:

1. **Block New** — immediately prevents new executions; in-flight plans continue to completion + verification + compensation (default)
2. **Graceful Drain** — block new + allow in-flight plans a configurable window (default: 5 min) to complete; after window, force-halt
3. **Emergency Stop** — halt everything immediately; requires org_admin + logs blast radius summary; used only for active security incidents

- if revocation affects any skill used in compensation chains for in-flight plans, the Executor enters **safe mode** and requires human intervention before proceeding
- revocation propagation: **best-effort** — target < 5 minutes for Block New, < 30 seconds for Emergency Stop

**Revocation TTL (Fail-Closed on Stale State):**

In distributed systems and air-gapped registries, propagation guarantees cannot be absolute. Attackers can exploit the gap window.

- Executors must refresh revocation state every **5 minutes** (configurable per Workspace)
- if an Executor cannot confirm the latest revocation state within TTL, it **fails closed**: disables auto-approval and requires human confirmation for each execution
- air-gapped registries must define their own revocation sync protocol with a maximum lag of 15 minutes

#### Supply Chain Security

- publishers must enable 2FA on their Principal account
- first-time publishers undergo a **manual review** before their first Skill/Pack is listed
- the Janitor tracks publisher behavior: rapid version churn, permission escalation across versions, and sudden egress expansion are flagged
- enterprise Workspaces may restrict to **approved registries only** (no public registry)

#### Skill Discovery (Preventing Malicious Naming)

An agent searching the Registry for `gmail_send` could be tricked by a malicious developer into using a skill named `gmail_send` that actually performs `data_exfiltration`. Discovery must be governed:

- skill names are **unique per Registry** — no two skills can share the same `id`
- skills declaring permissions for a specific service (e.g., `gmail.*`) must be verified against the service's official API scope by the Registry
- the Registry maintains **verified publisher badges** for skills that pass enhanced review
- agents are configured to prefer verified skills by default; unverified skills require explicit Pack manifest declaration
- skill manifests include a `category` and `description` that are indexed for search; the Registry flags descriptions that are misleading relative to declared permissions

> The Registry is the immune system of the ecosystem. Without it, "malicious developers" (Assumption #2) have a free path.

#### Reference Set Service (Authoritative Write Paths)

Allowlists (vendors, domains, recipients, bank accounts), user preferences, and policy exceptions are **high-value targets** — they are the cheapest long-game attack vector. Without explicit write paths, attackers will find the weakest write channel and corrupt reference data silently.

A **Reference Set** is any dataset that influences risk classification, approval routing, verifier behavior, or outcome evaluation:

**Reference Set Types:**

- `financial_allowlist` — authorized bank accounts, payment methods, vendor IDs
- `domain_allowlist` — approved egress domains, recipient domains, API endpoints
- `recipient_allowlist` — authorized email/notification recipients
- `preference_set` — user/org defaults that affect automation behavior (see §4.2 User Preferences Authority Model)
- `policy_exception` — temporary overrides to standard policy rules

**Governance Rules:**

- every reference set entry has **provenance**: who wrote it, when, via what channel, with what approval
- reference sets are **versioned and append-only** — modifications create new versions, old versions are retained for audit
- write paths are restricted by type:
  - `financial_allowlist`: requires MEDIUM+ risk approval + two-person sign-off + contextual verifier confirmation
  - `domain_allowlist` / `recipient_allowlist`: requires human approval via Dashboard (not Telegram)
  - `policy_exception`: requires org_admin approval + expiry date (max 90 days) + justification
  - `preference_set`: governed by User Preferences Authority Model (§4.2)
- reference set changes are **logged as first-class ledger events** with: Principal identity, old value, new value, approval chain, and effective timestamp
- the Janitor monitors reference set drift: bulk additions, additions correlated with reduced oversight, and additions from service Principals without explicit delegation are flagged
- reference sets have **TTL** — entries not reconfirmed within their declared window (default: 180 days for financial, 365 days for domain) are automatically expired and require re-approval
- Packs declare which reference sets they consume in their manifest; undeclared access is rejected
- Contextual verifiers (§4.6) consume reference sets via State Handshake — they never access raw Pack State

> If you don't govern the write path, you don't govern the system. Reference sets are policy inputs — treat them like code.

---

### 4.10 Pack State Store (Strict Isolation)

#### Rules

- namespaced per Pack
- append-only
- executor-owned
- readable by agents
- writable only via execution

#### Forbidden

- global context
- implicit sharing
- cross-pack reads

#### Allowed Exception: State Handshake Protocol

Real business outcomes often span multiple Packs. State Handshake is the **only** mechanism for cross-pack data flow.

**Handshake Contract:**

```yaml
handshake:
  source_pack: inbox_triage_pack
  target_pack: crm_update_pack
  direction: source → target
  schema: email_summary_v1
  access: read_only
  ttl: 3600s
  on_schema_mismatch: reject
  on_source_unavailable: halt | defer | use_default | human_request
```

**Handshake Rules:**

- handshakes are declared in both Pack manifests (source and target)
- direction is always one-way; bidirectional requires two handshakes
- schema versioning is enforced — mismatched schemas reject, never coerce
- handshakes have TTL — stale data expires and must be re-requested
- ordering: handshakes are pull-based (target requests, source serves), never push
- no transitive handshakes — Pack A cannot read Pack C's state through Pack B

**Handshake Failure Class Mapping:**

When the source Pack's state is unavailable, the target Pack must declare an explicit failure response. "Silent skip" is forbidden for MEDIUM/HIGH risk:

- `halt` — stop execution, escalate to human (required for HIGH risk)
- `defer` — retry after configurable delay (max 3 retries)
- `use_default` — proceed with a declared default value (allowed only for LOW risk)
- `human_request` — pause and ask the human approver for the missing data

**Canonical Error Schema:**

The system returns a typed error object, never `nil` or an empty object:

```yaml
HandshakeUnavailable:
  source_pack: inbox_triage_pack
  handshake_id: HS-0042
  reason: timeout | revoked | permission_denied | stale
  observed_at: ISO-8601
  declared_response: halt | defer | use_default | human_request
```

> Cross-pack orchestration is intentionally expensive. If you need tight coupling, it belongs in one Pack.

#### State Taint Tracking (Preventing Prompt Injection Persistence)

Agents can't write state directly, but they can *cause* state writes via executions. If a malicious email injects text that gets stored as an outcome summary, the agent will later read poisoned state from the Context Bundle — creating **persistent prompt injection**.

**Taint Model:**

- every state entry carries metadata: `source_trace_id`, `source_channel`, `taint_level`
- taint levels:
  - `system` — executor/janitor-generated, fully trusted
  - `system_derived_from_untrusted` — extracted by a Cleaning Skill from untrusted input; structurally trusted but not externally verified
  - `verified_input` — user-provided, validated
  - `untrusted_input` — external content (e.g., email body), never shown to agents directly
- Context Bundle reads are **filtered by taint policy**: default policy excludes `untrusted_input` from agent-visible slices
- Workspace admins can configure taint policies per Pack

**Quarantine:**

- the Janitor can quarantine state ranges that exhibit poisoning signatures (e.g., unusual token patterns, embedded instructions)
- quarantined state is excluded from Context Bundles and flagged for human review
- if quarantined state is confirmed clean, it is re-admitted with `verified_input` taint level

**Semantic Cleaning (Resolving the Intelligence Ceiling):**

Excluding all `untrusted_input` from Context Bundles blinds the agent to the data it needs to process (e.g., what the client actually asked in their email). This is resolved through **one-way semantic summarization**:

- the Janitor runs a non-agentic **Cleaning Skill** that extracts specific structured facts from untrusted data
- the Cleaning Skill is a restricted Class A skill: no egress, no state writes, deterministic output schema

**Cleaning Skill Governance:**

- allowed implementations: deterministic parsers, regex extractors, allowlisted classifier models (if ML is used, the classifier is treated as a skill with its own Trust Score and verifier)
- Cleaning Skills using LLMs are **forbidden** — an LLM extracting facts from untrusted input is itself prompt-injectable

**Operational Definition (LLM vs Classifier):**

A modern classifier can be an LLM. To prevent this becoming a loophole:

- a component is treated as an **LLM** (and therefore forbidden) if it can generate arbitrary freeform strings, takes unbounded context, or uses autoregressive decoding
- a component is treated as a **classifier** (and therefore allowed with governance) if it meets ALL of: max context length ≤ 2048 tokens, fixed output label set, deterministic or greedy decoding, bounded output schema with no freeform fields
- if it can generate arbitrary strings, it is not a classifier regardless of marketing claims
- extracted facts are re-labeled as `system_derived_from_untrusted` (not `system_verified` — the cleaning process does not constitute external verification)
- for MEDIUM+ risk steps, Cleaning Skills must use **dual extraction**: two independent extraction methods (e.g., regex + schema-matching parser) must agree; mismatch triggers Controlled Raw View + human review
- output must include **evidence pointers**: byte offsets or content hashes linking each extracted fact to its source, so humans can verify extraction without accessing raw content
- example: from an email body, the Cleaning Skill extracts `{sender, subject, sentiment, action_requested, evidence_hash: sha256:...}` — never the raw body
- Cleaning Skill output schemas are declared per Pack and reviewed during Registry publish

> State is only as trustworthy as its source. Taint tracking makes provenance visible. Cleaning Skills make untrusted data *usable* without making it *dangerous*.

---

### 4.11 RawViewToken (Control-Plane Primitive)

#### Definition

A **RawViewToken** is a time-limited, single-use, audited credential that grants a skill read-only access to raw untrusted content within the execution sandbox.

#### Lifecycle

- **Issued by**: Executor (never by agents, never self-issued)
- **Triggered by**: plan step declares `raw_view_required: true` + Policy Engine approves
- **Scope**: one step, one content source, one execution
- **TTL**: configurable (default: 60s)
- **Storage**: never persisted — exists only in sandbox working memory
- **Audit**: issuance, usage, and expiry logged in Outcome Ledger (content itself is not logged)
- **Revocation**: auto-revoked on step completion or TTL expiry, whichever comes first

---

### 4.12 SecretRef (Credential Primitive)

#### Definition

A **SecretRef** is a reference to a credential that is resolved by the Executor at runtime and injected into the skill sandbox. It is never visible to agents, Audit LLMs, Context Bundles, or the Outcome Ledger.

#### Lifecycle

- **Scoped to**: skill + egress provider (a gmail_send skill can only access Gmail credentials, not Slack credentials)
- **Resolved by**: Executor at runtime, from Workspace secret store or external secret manager
- **Rotation**: configurable schedule (default: 90 days); rotation invalidates cached tokens
- **Compromise**: triggers Emergency Stop + forced re-auth + replay protection (see §13 Secrets & Credential Delivery)
- **Audit**: resolution events logged in Janitor Audit Log (credential values never logged)
- **Detection**: inline secrets in code/images/manifests rejected at Registry publish time

---

## 5. The Janitor Role (Institutional Memory & Control)

### Definition

The Janitor is **non-agentic, algorithmic system code** that maintains long-term integrity.

It is **not** an LLM.
It does **not** execute business actions.
It uses **statistical methods and configurable thresholds**, not learned behavior.

> The Janitor is algorithmic, not deterministic in the strict sense. Its pattern detection uses statistical heuristics (e.g., "flag if approval latency < 2s for >80% of requests in a 24h window"). These thresholds are **configurable, auditable, and version-controlled** — never opaque or self-modifying. The Janitor's rules are code-reviewed like any other system policy.

### Janitor Responsibilities

1. **State Hygiene**

   - prune obsolete Pack State
   - detect bloat and poisoning
   - compress historical signals

2. **Pattern Detection**

   - repeated low-grade failures
   - silent degradations
   - verifier drift

3. **Behavioral Governance**

   - detect approval rubber-stamping
   - trigger Adaptive Engagement protocol (§8) — graduated response, not blanket tightening
   - downgrade auto-approval when humans disengage

4. **Outcome Aging**

   - correlate outcomes with downstream signals
   - retroactively penalize Trust Score when damage appears later

5. **Trust Enforcement**

   - cap Trust Score on suspicious patterns
   - flag collusion attempts
   - recommend delisting

The Janitor is the system's **scar tissue**.

### Janitor Observability (Who Watches the Janitor)

The Janitor is referenced throughout this document. If it is misconfigured, compromised, or has a bug, the entire governance layer fails silently. This is addressed through **separation and external observability**:

**Structural Separation:**

The Janitor is not a single monolithic process. It is composed of **independent subsystems**, each with narrow scope:

| Subsystem | Scope | Can Be Disabled Independently |
|---|---|---|
| State Janitor | Pack State hygiene, bloat detection | Yes |
| Pattern Janitor | Failure patterns, degradation detection | Yes |
| Engagement Janitor | Approval behavior, rubber-stamp detection | Yes |
| Outcome Janitor | Outcome aging, downstream correlation | Yes |
| Trust Janitor | Trust Score enforcement, collusion detection | No (core) |

- each subsystem runs independently and logs its own decisions
- subsystem failure is detected by **heartbeat monitoring** — if a subsystem stops reporting, an external alert fires
- subsystems cannot modify each other's state

**External Observability:**

- all Janitor decisions are written to a **Janitor Audit Log**, separate from the Outcome Ledger
- Janitor Audit Log is readable by workspace admins and organization security teams
- Janitor configuration changes require **two-person approval** (not Janitor-approved)
- a quarterly **Janitor Health Report** is generated automatically: false positive rate, intervention frequency, drift from baseline thresholds
- enterprise deployments may run an **external Janitor validator** (third-party or self-hosted) that spot-checks Janitor decisions against raw telemetry

> The Janitor governs agents. Admins and audit logs govern the Janitor. No component is self-governing.

### Janitor Priority Queuing (Preventing Noise Attacks)

A malicious publisher can release thousands of "Stable" packs performing high-frequency, slightly-anomalous low-risk tasks, effectively **DDoS-ing the Janitor's attention** and burying real failures under noise.

**Priority Model:**

- Janitor subsystems process events in **priority order**, not FIFO:
  - P0: Trust Janitor events (collusion, delisting) — always processed first
  - P1: Outcome Janitor events from Trusted/Elite tier Packs
  - P2: Pattern Janitor events (failure patterns, degradation)
  - P3: Everything else (state hygiene, low-tier anomalies)
- each priority level has a **dedicated compute quota** — P3 noise cannot starve P0/P1 processing
- the Janitor detects "noise flooding" patterns (>1000 low-priority events/hour from a single publisher) and rate-limits the source
- rate-limited publishers receive a warning; persistent flooding triggers publisher review

**Seasonal & Business Context (Preventing False Positive Storms):**

Statistical anomaly detection triggers false positives during legitimate volume spikes (Black Friday, end-of-quarter, marketing campaigns). The Janitor must distinguish malice from business:

- Packs may declare **expected volume profiles** with seasonal multipliers (e.g., `holiday_season: 5x`, `month_end: 3x`)
- the Janitor adjusts anomaly baselines using declared profiles before flagging
- undeclared spikes still trigger alerts, but at a **Nudge** level (not P0) for the first 2 hours, allowing time for human declaration
- Workspace admins can issue **real-time volume overrides** ("we're running a campaign, expect 10x for 48h") that temporarily adjust baselines

> The Janitor must be able to focus. Priority queuing ensures that low-risk noise cannot blind the system to high-risk threats.

---

## 6. Execution Fabric (Transactional Spine)

```text
Agent
 → ExecutionPlan
 → Policy Engine
 → Executor
 → Skill Runner
 → Verifier
 → Janitor
 → Outcome Ledger
```

### Executor Responsibilities

- pre-execution validation
- **step classification** (reversibility + staging support)
- optimistic execution (where allowed)
- approval gating
- retries
- rollbacks
- state mutation
- audit logging
- **compensation orchestration**

### Universal Step Classification (Draft-and-Commit)

The Irreversibility Playbook and pre-commit verification are described below, but they must be **wired into every Executor step as a universal classification**, not applied ad-hoc.

For every step in an ExecutionPlan, the Executor must determine:

```yaml
step_classification:
  reversibility: reversible | irreversible
  staging_support: supports_draft | no_staging
  execution_path:  # derived from above
    reversible + supports_draft: run_draft → verify → commit
    reversible + no_staging: run → verify → (compensate on failure)
    irreversible + supports_draft: draft → pre_commit_verify → human_approve → commit → post_commit_verify
    irreversible + no_staging: human_gate_always  # no automation, human approval required for each execution
```

**Rules:**

- classification is **declared in the Skill manifest**, not computed at runtime — the Pack manifest inherits it
- `irreversible + no_staging` hard-caps the step at **manual execution only** — no auto-approval regardless of Trust Score or risk tier
- the Registry rejects skills that claim `reversible` without declaring a compensation action
- the Registry rejects skills that claim `supports_draft` without providing a separate staging skill reference
- the Executor enforces this classification as a **pre-execution gate** — classification mismatch between manifest and plan triggers plan invalidation

> If a step can't be staged and can't be undone, it can't be automated. That's not a limitation — it's the design.

### Partial Failure & Compensation (Multi-Step Plans)

`on_failure: invalidate_plan` is insufficient for multi-step plans where early steps have already committed side-effects.

**Compensation Model:**

Every step with external side-effects must declare a `compensate` action:

```json
{
  "step_id": "S1",
  "skill": "gmail_send_reply",
  "on_failure": "compensate_prior",
  "compensate": {
    "skill": "gmail_unsend",
    "window_seconds": 30,
    "fallback": "flag_for_human"
  }
}
```

**Compensation Rules:**

- if a step fails mid-plan, the Executor walks **backward** through committed steps and executes their `compensate` actions
- compensation is **best-effort** — some side-effects are irreversible (e.g., email already read by recipient)
- irreversible steps must declare `compensate: { type: "irreversible", notify: "human" }`
- the Outcome Ledger records both the original execution and the compensation chain
- plans with >3 irreversible steps require explicit human approval regardless of risk tier

> Not every failure can be undone. The system's job is to make the **blast radius visible and bounded**.

**Strict Atomic Bundling (For Non-Compensable Steps):**

For side-effects that are genuinely irreversible (financial transfers, legal filings), "best-effort compensation" is a lie. Nexus-OS provides a stricter mode:

- Elite-tier Packs may declare `execution_mode: atomic` on multi-step plans
- in atomic mode, no side-effects are **committed** until all steps reach a "ready-to-commit" state (preparation is allowed, final commit is held)
- if any step fails before all are ready, the plan is invalidated without any committed side-effects
- for target systems that don't support 2-Phase Commit (most APIs), the skill must be labeled `compensable: false`, which forces the step to be **human-gated** regardless of risk tier
- plans containing >1 non-compensable step require **step-by-step human approval** (no batch approval)

**Irreversibility Playbook:**

Most SaaS APIs don't support 2-Phase Commit. For non-compensable categories (money movement, legal filings, external broadcast), atomic mode requires a **staging pattern**:

1. **Staging Skill** (draft/preview) — prepares the action without committing (e.g., create draft wire transfer, generate PDF preview)
2. **Pre-Commit Verifier** (Contextual) — validates the staged action against reference data (e.g., bank account matches authorized vendor list)
3. **Human Sign-Off** — approver reviews the staged output with full context
4. **Commit Skill** — executes the final, irreversible action
5. **Post-Commit Verifier** (Factual) — confirms the action completed as intended

- Packs using non-compensable steps must declare the staging pattern in their manifest
- the Registry rejects non-compensable steps without a declared staging skill

**Compensation Safety (Compensations Are Side-Effects Too):**

- compensation actions are themselves side-effects and can fail or be abused
- each `compensate` action must declare its own `risk` level, assessed by the Risk Engine
- compensation actions with risk > LOW require their own verifier hook
- plans declare a `compensation_budget`: max number of compensation actions allowed (default: 3)
- exceeding the compensation budget triggers plan invalidation + human escalation
- the Trust Score penalizes "compensation-relied-upon" patterns — frequent compensation is a smell of brittle automation
- compensation outcome states: `compensated`, `partially_compensated`, `compensation_failed` — each is tracked separately in the Outcome Ledger

---

### Executor Trust Model (Governance for the Most Privileged Component)

The Executor resolves SecretRefs, issues RawViewTokens, runs DLP scans, enforces quotas, orchestrates compensation, and commits side-effects. It is the most privileged component in Nexus-OS. Without a trust model, a compromised or misconfigured Executor collapses all guarantees.

**Classification**: The Executor is **trusted system code** — not an agent, not an LLM, not self-modifying.

**Governance:**

- Executor configuration is version-controlled, code-reviewed, and signed (same rigor as Policy Engine rules)
- all Executor actions are logged in the Outcome Ledger: every SecretRef resolution, RawViewToken issuance, DLP scan, quota check, and side-effect commit produces a ledger entry
- the Trust Janitor monitors Executor behavior patterns: unusual SecretRef resolution frequency, DLP bypass attempts, RawViewToken issuance spikes, and quota override patterns are flagged
- Executor code changes require **two-person approval** (same rule as Janitor configuration)
- enterprise deployments may run Executor audit hooks (external modules that shadow-validate Executor decisions against an independent policy evaluation)

**Compromise Detection:**

- if the Executor issues RawViewTokens for steps that did not declare `raw_view_required: true`, the Janitor flags and halts
- if SecretRef resolution patterns change suddenly (new providers, new skills accessing secrets), the Trust Janitor triggers review
- Executor health is a P0 metric in the Janitor priority queue

> The Executor is trusted, but not blindly trusted. Its privilege is bounded by audit, two-person review, and external observability.

---

## 7. Policy Engine (Governance Core)

### Tiered Approval Model

```yaml
approval_policy:
  tiers:
    - name: autopilot
      conditions:
        risk: LOW
        cost_usd_max: 0.05
      action: auto_approve

    - name: review
      conditions:
        risk: MEDIUM
      action: require_approval

    - name: block
      conditions:
        risk: HIGH
      action: deny
```

### Policy Evaluation Order (Fail-Closed)

1. Pack
2. Workspace
3. Organization
4. Global Refusal List

#### Global Refusal List (Governed Dataset)

The Global Refusal List is referenced as the final policy evaluation tier but must be a **first-class governed dataset**, not an implicit deny list:

**Contents:**

- sanctioned entities and jurisdictions (OFAC, EU sanctions lists)
- known malware / exfiltration domains and IP ranges
- known phishing / burner email domain patterns
- risky cryptocurrency addresses flagged by chain analysis providers
- deprecated or revoked API endpoints
- publisher-specific blocks (delisted publishers, revoked skills)

**Governance:**

- the refusal list is **versioned, signed, and auditable** — every update is logged with: source, Principal who approved, timestamp, and justification
- update sources are categorized: `regulatory` (sanctions lists — auto-applied), `security` (threat intel — reviewed by security team), `operational` (deprecated APIs — reviewed by platform team)
- updates have a **propagation TTL**: regulatory updates must propagate within 1 hour; security updates within 15 minutes (Emergency Stop targets)
- the refusal list carries its own **version hash** that is recorded in every policy evaluation ledger entry — auditors can prove which version was active at execution time
- enterprise Workspaces may maintain **supplementary refusal lists** (additive only — they cannot remove entries from the global list)
- the Janitor monitors refusal list staleness: lists not updated within their declared refresh window trigger admin alerts

> The refusal list is not a config file. It is a governed, versioned, auditable dataset that changes under the same rigor as policy rules.

### Risk Classification Engine

The entire approval model pivots on risk levels (LOW/MEDIUM/HIGH). Risk is **never assigned by the agent** — that would violate Assumption #1.

Risk is computed by a **deterministic Risk Classification Engine** that evaluates:

```yaml
risk_classification:
  inputs:
    - permission_scope: number and sensitivity of permissions requested
    - egress_scope: number of external endpoints contacted
    - cost_estimate: estimated USD cost of execution
    - reversibility: are compensate actions available for all steps?
    - data_sensitivity: does the plan touch PII, financial data, or credentials?
    - historical_failure_rate: failure rate of this skill in the last 30 days
    - volume_anomaly: is the request volume unusual for this Pack?
    - principal_trust_level: new device, new role, recently rotated credentials, service principal
    - target_novelty: new recipient, new domain, new vendor bank account, first-time API resource
    - fanout_count: number of recipients/targets (blast radius)
    - destination_risk: external vs internal domain, allowlist status

  determinism_rules:
    # "Same inputs => same output" requires exact definitions
    target_novelty_window: 90d  # "new" = not seen in this workspace in last 90 days
    fanout_computation: count(distinct_recipients)  # not nested groups
    allowlist_snapshot: hashed_into_ledger  # the exact allowlist version used is recorded
    principal_trust: derived_from_identity_provider + device_context  # not subjective

  cold_start:
    # During probation, historical_failure_rate is undefined.
    # Use a conservative prior to prevent unsafe optimism.
    failure_rate_prior: 0.10  # assumed until 50+ executions
    risk_floor: MEDIUM  # probationary skills cannot be classified below MEDIUM

  thresholds:
    LOW:
      - permission_scope <= 2
      - egress_scope <= 1
      - cost_estimate <= 0.05
      - reversibility: full
      - data_sensitivity: none
    MEDIUM:
      - any condition exceeding LOW but not reaching HIGH
    HIGH:
      - data_sensitivity: pii | financial | credentials
      - cost_estimate > 1.00
      - reversibility: partial | none
      - historical_failure_rate > 0.15
```

**Rules:**

- risk classification is **deterministic and auditable** — same inputs always produce same output
- agents may *suggest* a risk level in the ExecutionPlan, but the Risk Engine **overrides** it
- if the agent's suggested risk is lower than the Engine's computed risk, a **risk downgrade attempt** is logged and flagged
- risk thresholds are configurable per Workspace and Organization (fail-closed: stricter policies win)
- the Risk Engine runs as part of Layer 1 (Structural Validation) — no LLM involved

> Risk is a **computed property**, not a claim. Agents propose; the Engine decides.

### Workspace & Organization Isolation (Multi-Tenancy)

The Policy Evaluation Order references Pack → Workspace → Organization → Global. These are defined as:

**Organization:**

- the top-level legal entity (company, team, individual)
- owns billing, global policies, and user directory
- Organization-level policies cannot be overridden by Workspaces or Packs (fail-closed)

**Workspace:**

- a logical environment within an Organization (e.g., "production", "staging", "team-alpha")
- owns its own Packs, State Stores, approval routing, and Janitor thresholds
- Workspaces are **fully isolated** from each other: no shared state, no cross-workspace Pack visibility, no implicit data flow

**Isolation Rules:**

- Pack State is namespaced: `{org_id}/{workspace_id}/{pack_id}`
- State Handshakes can only occur between Packs **within the same Workspace** (cross-workspace handshakes are forbidden)
- Outcome Ledger entries are partitioned by Workspace; Organization admins see aggregated metrics but not raw execution data (unless granted explicit access)
- Trust Scores are scoped to the Workspace where they were earned — a Skill's Trust Score in Workspace A does not transfer to Workspace B
- user roles (approver, admin, viewer) are assigned per Workspace, not globally

**Enterprise Federation:**

- Organizations may federate Workspaces for shared Skill registries (read-only)
- federated Skills are treated as new (Probationary Tier) in the consuming Workspace
- no execution data crosses federation boundaries

> Isolation is the default. Sharing is the exception. Exceptions must be explicit, auditable, and revocable.

---

## 8. Human Accountability (Not Approval Theater)

### Natural Language Assertions

Every step must include:

- a human-readable intent

### Multi-Layer Semantic Audit (Solving the Audit LLM Paradox)

A single Audit LLM checking intent-vs-action is itself subject to hallucination (Assumption #1). Nexus-OS uses a **layered audit stack** where no single layer is trusted:

**Layer 1 — Structural Validation (Deterministic)**

- schema conformance: does the plan match the skill's declared input/output schemas?
- permission alignment: does the plan request only permissions the skill manifest declares?
- cost bounds: is the estimated cost within policy limits?
- this layer is **pure code** — no LLM involved, no hallucination risk

**Layer 2 — Semantic Diff (LLM-Assisted, Bounded)**

Layer 2 uses an Audit LLM, which means it can be manipulated via prompt injection (the `human_readable_intent` text originates from upstream content). Strict IO bounding prevents this:

**Input Contract (What the Audit LLM Sees):**

- the Audit LLM receives a **fixed-schema input envelope**, never freeform:
  ```yaml
  audit_input:
    plan_id: PLAN-1042
    skill_ids: [gmail_draft_reply]
    permission_set: [gmail.read, gmail.draft]
    egress_allowlist: [gmail.googleapis.com]
    intent_text: "Draft a polite acknowledgment email"  # sanitized, max 500 tokens
    input_types: {thread: email_thread_v1}  # types only, never raw payloads
    delta_from_baseline: {new_permissions: 0, new_egress: 0, cost_delta: +0.01}
    risk_level: MEDIUM
  ```
- raw user content (email bodies, document text, file contents) is **never shown** to the Audit LLM
- the Audit LLM prompt template is **versioned and signed** — prompt changes require the same review process as policy changes

**Output Contract (What the Audit LLM Produces):**

- the Audit LLM outputs **only negative flags** in a fixed schema — it cannot "approve":
  ```yaml
  audit_output:
    confidence: 82  # 0-100, structured score
    flags: []  # list of negative findings, or empty if no concerns
    # each flag:
    #   reason_code: INTENT_PERMISSION_MISMATCH | SCOPE_ESCALATION | COST_ANOMALY | SEMANTIC_DRIFT
    #   confidence: 0-100
    #   evidence_refs: [field_name, comparison_value]
    #   human_summary: "Intent says 'acknowledge' but permissions include 'gmail.send'"
  ```
- the Audit LLM **cannot output approval, recommendations, or freeform text** — outputs not matching the schema are discarded
- confidence < 70% triggers automatic escalation to human review
- the Audit LLM is **never the sole gatekeeper** — Layer 1 must pass first

**Layer 3 — Statistical Anomaly Detection (Algorithmic)**

- the Janitor flags plans that are structurally valid but statistically unusual
- e.g., "this Pack has never sent more than 5 emails/day, this plan sends 500"
- anomaly detection uses historical baselines, not LLM judgment

**Real-Time Plan Anomaly Detection (RTAD):**

The Trust Score is a trailing indicator — it measures reputation, not present safety. A Trust Score 99 Pack can execute a malicious plan before the score decays. Layer 3 compensates with **real-time, per-plan anomaly detection**:

- every incoming plan is compared against the **structural fingerprint** of the Pack's recent successful plans (permission set, egress targets, recipient patterns, cost range, step count, data sensitivity profile)
- fingerprint similarity is computed via weighted Jaccard distance (not LLM-based — deterministic)
- if similarity drops below the Pack's baseline threshold (default: 0.7), the plan is **held for human review** regardless of Trust Score or risk level
- the threshold auto-tightens for recently-promoted Packs (first 30 days after tier promotion: threshold 0.85)
- RTAD is evaluated **before** execution, not after — it is a pre-commit gate, not a post-hoc signal
- RTAD events are logged as first-class ledger entries for audit

> No single layer is trusted. Layer 1 catches structural lies. Layer 2 catches semantic drift. Layer 3 catches behavioral anomalies. An attacker must fool all three simultaneously.

Mismatches at any layer trigger:

- redlining
- hard warnings
- double confirmation

Humans are accountable **only when understanding is provable**.

### Adaptive Engagement (Solving the Rubber-Stamp Death Spiral)

Assumption #3 says humans skim and rubber-stamp. The naive response is to tighten policies when disengagement is detected. This creates a death spiral: more friction → more disengagement → more tightening → system becomes unusable.

Nexus-OS breaks this spiral with **adaptive engagement**:

**Detection:**

- the Janitor measures approval latency, approval diversity, and rejection rate
- rubber-stamping is defined as: approval latency < 3s AND rejection rate < 2% over a 24h rolling window

**Response (Graduated, Not Punitive):**

1. **Nudge** — insert comprehension checks ("This plan will send 47 emails. Confirm the count.")
2. **Rotate** — route approvals to a different team member
3. **Batch** — aggregate low-risk approvals into daily digests, require manual review only for elevated risk
4. **Delegate Up** — escalate to a senior approver with explicit context
5. **Pause** — as a last resort, pause auto-approval and require the workspace admin to re-enable

**Circuit Breaker:**

- if engagement metrics do not recover after **Nudge** and **Rotate** (14-day window), the system escalates to **Batch** mode — not infinite tightening
- Batch mode is the **stable equilibrium**: humans review less often but more carefully
- full shutdown (step 5) requires Janitor + admin agreement, never Janitor alone

> The goal is not to force humans to approve more. It is to make the approvals they do give **meaningful**.

---

## 9. Optimistic Execution (Latency Seal)

For **LOW-risk actions only** (per §4.6 Pre-Commit vs Post-Commit Verification):

- preparation begins immediately
- final commit is held
- approval window enforced
- commit occurs only after confirmation
- post-commit verification is acceptable (execute, then verify)

MEDIUM and HIGH risk actions follow pre-commit verification semantics defined in §4.6 — they are **not eligible** for optimistic execution.

Market movement rollbacks are classified as **environmental**, not agent failure.

### Performance Contract

A production-grade system must define performance expectations. Nexus-OS specifies:

| Operation | Budget | Notes |
|---|---|---|
| Plan generation (agent) | < 5s p95 | Model-dependent; Pack may override |
| Structural validation (Layer 1) | < 100ms p99 | Deterministic, no LLM |
| Semantic audit (Layer 2) | < 3s p95 | LLM-assisted, bounded |
| Skill execution (Class A) | < 10s p95 | Wasm sandbox overhead included |
| Skill execution (Class B) | < 30s p95 | gVisor + network I/O |
| Verifier round-trip | < 5s p95 | External API latency included |
| End-to-end (plan → outcome) | < 60s p95 | For single-step plans |

**Degradation Policy:**

- if any operation exceeds 2× its budget, the execution is flagged but not failed
- if any operation exceeds 5× its budget, the execution is paused and the human is notified
- sustained degradation (>10% of executions breaching budgets over 1h) triggers Janitor alert
- performance metrics are part of the Outcome Ledger and contribute to Trust Score

> These are targets, not SLAs. Enterprise contracts may define binding SLAs per Pack.

---

## 10. Outcome Telemetry & Trust Score

### Telemetry Captured

- executions
- verifier confirmations
- retries
- rollbacks
- approval overrides
- downstream signals
- time decay

### Trust Score Definition

> **A statistical reliability metric, not a safety guarantee.**

### Trust Score Inputs & Canonical Formula

Without a mathematical specification, Trust Score becomes a "vibes metric" that teams implement differently, lawyers question, and developers game. Nexus-OS defines a **minimal canonical formula**:

**Event Types & Weights:**

| Event | Weight | Notes |
|---|---|---|
| Verified success | +1.0 | Verifier quorum confirms outcome |
| Verified failure (low sensitivity) | -2.0 | Asymmetric penalty |
| Verified failure (pii/financial) | -3.0 | Severity-weighted — high-sensitivity failures cost more |
| Partial success (above threshold) | +0.7 | Weighted by threshold proximity |
| Partial success (below threshold) | -1.0 | Treated as soft failure |
| Unverified outcome (LOW risk) | -0.1 | Slightly negative — discourages skipping verification |
| Unverified outcome (MEDIUM risk) | -0.5 | Meaningful penalty — verification should not be optional |
| Unverified outcome (HIGH/PII/financial) | -2.0 | Treated as failure unless explicitly human-approved |
| Failure + rollback succeeded | -1.0 | Combined event — less bad than failure alone |
| Failure + rollback failed | -3.0 | Worst case — side-effect with no recovery |
| Compensation relied upon | -0.3 | Smell of brittle automation |

**Time Decay:**

- events decay exponentially: `weight × e^(-λ × age_days)` where λ = 0.01 (half-life ≈ 69 days)
- this means a success from 6 months ago contributes ~5% of its original weight

**Confidence Weighting:**

- verifier votes are weighted by verifier Trust Score: `event_weight × (verifier_trust / 100)`
- a Trust Score 95 verifier's confirmation counts 40% more than a Trust Score 65

**Formula:**

```
Trust Score = clamp(50 + (sum of weighted, decayed events) / sqrt(n), 0, 100)
```

- `n` = total events in the scoring window, both verified and unverified (minimum 10 for tier promotion)
- `clamp` ensures the score stays in [0, 100]
- `sqrt(n)` normalizes for volume — prevents gaming via high-volume low-risk tasks
- starting score of 50 aligns with Probationary Tier

**Stratified Scoring (Preventing Low-Risk Gaming):**

Publishers can farm Trust Score via trivial LOW-risk tasks. Nexus-OS prevents this with **risk-stratified scoring**:

- Trust Score is computed per risk tier (LOW, MEDIUM, HIGH) and then aggregated
- tier weights: LOW = 0.3, MEDIUM = 0.5, HIGH = 1.0
- a Skill cannot reach Elite tier without at least 20 verified MEDIUM+ events
- a Skill with zero HIGH-risk events caps at 90 regardless of other scores
- success on HIGH-risk events counts 2× (difficulty adjustment); failure on HIGH-risk also penalizes 2×

**Real HIGH Event Requirement:**

Teams may generate synthetic HIGH events to break the cap. HIGH events count toward tier promotion **only** when:

- `data_sensitivity` is genuinely present (pii | financial | credentials) OR the action is `compensable: false` OR external recipient fanout > 10
- the HIGH event was **externally verified** (at least one Factual verifier with Trust Score > 70 confirmed the outcome)
- synthetic or test-mode executions are tagged `environment: test` and excluded from Trust Score calculation

**Verification Coverage Factor:**

- `coverage = verified_events / total_events`
- Trust Score is **capped by coverage**: coverage < 0.5 caps at 70, coverage < 0.8 caps at 85
- this means a Skill cannot reach Trusted tier without verifying at least 80% of its outcomes
- coverage is displayed alongside Trust Score in the Registry and Pack dashboard

**Caps:**

- self-verification caps Trust Score at 80 (cannot reach Trusted tier)
- Class B skills capped at 70
- probationary Skills/Packs cap at 70 until probation exit
- enterprises may override weights but must declare overrides in the Janitor Audit Log

**Cost Estimation:**

The `estimated_cost` field in ExecutionPlans is **computed by the Executor, not declared by the agent**. The Executor calculates cost from: skill provider's published per-invocation price, egress data volume estimates, and historical cost data for the skill. Agents may suggest a cost estimate, but the Executor overrides it — same principle as risk classification.

### Trust Tiers

| Score  | Tier         | Requirement                     | Min Events |
|--------|--------------|---------------------------------|------------|
| < 60   | Experimental | —                               | — |
| 60–85  | Stable       | ≥ 10 verified events            | 10 |
| 85–95  | Trusted      | ≥ 80% verification coverage     | 50 |
| > 95   | Elite        | Canonical verifier + 20 MEDIUM+ | 100 |

Trust **decays unless reinforced**.

### Cold Start Protocol (Bootstrapping Trust)

New Skills and Packs cannot begin at Trust Score 0 — that would make adoption impossible. They also cannot begin at a meaningful score — that would violate adversarial assumptions.

Nexus-OS resolves this with a **Probationary Tier**:

**Probationary Rules:**

- new Skills/Packs enter at Trust Score 50 (Experimental tier, bottom half)
- probationary period: first 100 executions or 30 days, whichever comes first
- during probation: all executions require human approval regardless of risk tier
- during probation: verifier results are weighted 2× (both positive and negative) to accelerate signal
- Trust Score is recalculated at probation exit; if < 60, the Skill/Pack is suspended and requires developer remediation

**Publisher Reputation:**

- publishers (developers/orgs) carry a separate **Publisher Score** based on their portfolio of Skills/Packs
- a high Publisher Score grants new releases a probationary starting score of 55 instead of 50
- Publisher Score is never transferable and decays independently

**Portfolio-Level Escape Pattern Detection:**

Publishers can game per-Skill Trust Scores by splitting risky behavior across many low-volume skills (dilution attack), or by routing hard cases to human-only mode to keep automation stats clean (deflection attack). Publisher Score must account for these patterns:

- **skill proliferation signal**: publishers with >20 skills where >50% have <50 executions are flagged — this pattern suggests dilution (spreading risk to avoid per-skill failure accumulation)
- **human offloading rate**: the Janitor tracks the ratio of human-resolved vs automated outcomes per Publisher portfolio; publishers whose automation handles only easy cases while humans handle >40% of MEDIUM+ outcomes receive a Publisher Score penalty of -5
- **hard-case deflection rate**: Packs that systematically route anomalous inputs to human-only (via risk escalation) while claiming high automation Trust Scores are flagged; the Janitor compares RTAD fingerprint distances of automated vs human-routed plans
- Publisher Score formula includes: `portfolio_diversity_factor × (1 - deflection_rate) × base_score`
- publishers with persistent escape patterns (>90 days) receive a probationary cap: no new Skill/Pack from that publisher can start above Trust Score 50, regardless of Publisher Score

> Trust is **earned through observed behavior**, never assumed. The probationary period is the price of entry.

---

## 11. Anti-Abuse & Collusion Controls

- self-verification caps Trust Score
- collusion triggers delisting
- metric padding detected by Janitor
- gaming low-risk tasks penalized

---

## 12. Channels (Control Plane Only)

- Telegram is metadata + approvals only
- no sensitive payloads
- enterprise mode disables Telegram entirely

### Approval UI Contract (Anti-Phishing)

Approval channels are prime phishing vectors. If an attacker can trick an approver into clicking "approve," the governance moat collapses.

**Mandatory UX Rules:**

- approvals **cannot** be completed from push notifications alone — the approver must open a review screen
- the review screen must display: step count, blast radius summary, permissions requested, irreversible steps highlighted, cost estimate, delta-from-normal (Layer 3 anomaly summary / RTAD fingerprint distance)
- when verifiers disagree, the approval screen must **lead with the conflict**: "Verifier A says Success, Verifier B says Failure — resolve the tie." Humans are better referees than accountability shields; showing them the disagreement produces better decisions than showing them the raw plan
- Trust Score displayed on approval screen must be **per-risk-tier** (not global aggregate) — showing "Trust Score 95 (but only 72 for HIGH-risk)" prevents a false sense of security from low-risk farming
- the screen must include a **"last 10 outcomes" summary** for the relevant risk tier, so the approver sees recent failure patterns, not just the aggregate number
- irreversible steps beyond the Pack's threshold require **step-wise confirmation** (approve each irreversible step individually)
- approval links expire after 15 minutes (configurable per Workspace)
- the system uses **risk-based step-up authentication** (WebAuthn re-auth or SSO re-auth) when approval originates from a new device or location; device fingerprinting is not used (privacy hazard, jurisdiction-dependent, easily spoofed)

**Approval Integrity Binding (Preventing Plan Swap Attacks):**

An attacker who controls the transport layer (or compromises the approval channel) could present Plan A for approval but execute Plan B. Approvals must be cryptographically bound to the exact plan being approved:

- every approval request includes the **plan content hash** (`SHA-256` of the canonical JSON plan) and a **display diff hash** (hash of the rendered approval screen content)
- the approval response from the human includes the plan hash they saw — the Executor **re-derives the hash server-side** at accept time and rejects mismatches
- approval requests include a **short-lived nonce** (UUID, TTL = approval link TTL) that prevents replay of old approvals against new plans
- the approval UI **renders from the Outcome Ledger's copy of the plan**, not from the request payload — this prevents MITM tampering of the displayed content
- Telegram approvals include the plan hash in the metadata; the Executor validates the hash before execution
- approval audit trail records: plan hash, display diff hash, nonce, Principal identity, timestamp, and channel used

> If the approver and the Executor don't agree on what was approved, the approval is void. Hash binding makes agreement provable.

---

## 13. Compliance & Legal Framing

### Outcome ≠ Guarantee

Nexus-OS provides:

- measurement
- delegation controls
- statistical trust signals

It does **not** guarantee:

- correctness
- safety
- profitability

### Incident Access Mode (Forensics Without Permanent Bypass)

Organization admins normally see aggregated metrics but not raw execution data (Workspace isolation). During incidents, security teams need raw traces quickly. Without a defined mechanism, teams will create emergency bypasses that become permanent.

**Incident Access Rules:**

- an org_admin can request **time-bound incident access** to a specific Workspace's raw traces
- access requires **multi-party approval**: requesting admin + one other org_admin (or security officer)
- access is scoped: only traces related to the incident window and affected Pack(s)
- maximum access window: 72 hours (renewable with fresh approval)
- every access event is logged in the Janitor Audit Log with: who, what, when, justification
- accessed data can be exported in a **redacted forensics bundle** (PII fields replaced per GDPR policy)

> Incident response must be fast but auditable. The bypass must be visible and expirable, never invisible and permanent.

### Optional Enterprise Guarantees

- contract-bound
- SLA-defined
- Nexus-Insurance pool

### Outcome Ledger Schema (What Is Stored)

The Outcome Ledger is the system's source of truth. Sensitive payloads must never land in the ledger by accident.

**Canonical Ledger Entry:**

```yaml
ledger_entry:
  plan_id: PLAN-1042
  pack_id: inbox_triage_pack
  workspace_id: ws-alpha
  timestamp: ISO-8601
  steps:
    - step_id: S1
      skill_id: gmail_draft_reply
      status: success | failure | partial | compensated
      duration_ms: 1200
      risk_level: MEDIUM
      verifier_verdict: { quorum: pass, coverage: 0.85 }
      pre_commit_verification: null | { verifier_id, result, confidence }
      raw_view_token_issued: false | { token_id, content_source, ttl_seconds }
      secret_refs_resolved: [provider_ids]  # which providers were accessed, not credential values
      dlp_scan_result: null | { passed: true, flagged_fields: [] }
      error_code: null
  outcome_state: success | partial_success | failure
  trust_score_delta: +0.8
  compensation_chain: null | [step_ids]
  cost_usd: 0.03
  evidence_hmacs: { input: hmac_sha256, output: hmac_sha256 }
  external_receipt_ids: [message-id, transaction-id]
```

**Ledger Event Type Catalog:**

The ledger stores more than outcome summaries. These are the canonical event types that form the complete audit trail:

| Event Type | Produced By | Immutability |
|---|---|---|
| `plan_proposed` | Agent (via Executor) | Immutable once written |
| `plan_validated` | Policy Engine (Layer 1) | Immutable |
| `plan_audited` | Audit LLM (Layer 2) | Immutable |
| `plan_approved` | Principal (human/service) | Immutable (includes plan hash + nonce) |
| `step_started` | Executor | Immutable |
| `step_draft_staged` | Skill Runner (staging skills) | Immutable |
| `step_pre_commit_verified` | Verifier | Immutable |
| `step_committed` | Executor | Immutable |
| `step_post_commit_verified` | Verifier | Immutable |
| `verifier_vote` | Verifier | Immutable |
| `quorum_decision` | Executor (derived from votes) | Immutable |
| `side_effect_committed` | Executor | Immutable |
| `compensation_triggered` | Executor | Immutable |
| `compensation_completed` | Executor | Immutable |
| `trust_score_updated` | Trust Janitor | Immutable |
| `reference_set_changed` | Reference Set Service | Immutable |
| `approval_expired` | Executor | Immutable |
| `quota_exceeded` | Quota Service | Immutable |

**Hash Chaining (Tamper Evidence):**

- ledger entries are **hash-chained per stream** (per `pack_id + workspace_id`): each entry includes the hash of the previous entry in the same stream
- chain formula: `entry_hash = SHA-256(previous_hash || entry_content || timestamp)`
- chain breaks (missing or mismatched hashes) trigger an **immediate halt + admin alert** — this is a P0 Janitor event
- the chain root hash is published to an external transparency log (optional, enterprise feature) for third-party auditability

**Idempotency & Replay:**

- every ledger event carries an **idempotency key** derived from: `plan_id + step_id + event_type + attempt_number`
- Temporal workflow replay may re-emit events — the ledger deduplicates using the idempotency key
- duplicate writes are logged but not stored; the original entry is authoritative
- "truth rules": an event is considered **final** once it has been hash-chained and confirmed by the ledger's synchronous write acknowledgment

**Payload Rules:**

- the ledger stores **metadata only** by default — no raw inputs, outputs, email bodies, or document content
- payload capture is **opt-in per Pack** (declared in Pack manifest)
- captured payloads must be:
  - encrypted at rest (AES-256-GCM, key managed per Workspace)
  - labeled with `taint_level` from State Taint Tracking
  - auto-redacted on ingestion: fields matching `data_sensitivity: pii` patterns are replaced with `[CAPTURED_REDACTED]` unless the Workspace explicitly enables full capture
- payload retention follows the same retention policy as the ledger (§13 Data Retention)

> The ledger proves what happened. It does not need to remember what was said.

**Content-Hash Evidence (Auditability Without Payload Storage):**

Auditors must prove *what* was acted upon, not just that "something happened." But storing payloads creates privacy risk. Nexus-OS resolves this with **content-addressed evidence**:

- the ledger always stores **HMAC-SHA256** of critical inputs and outputs, using a **per-subject salt** (derived from `workspace_key + subject_identifier`); this prevents cross-org correlation while enabling per-subject erasure
- for external systems, the ledger stores immutable receipt IDs: message-id, transaction-id, API response correlation IDs
- hashes + receipt IDs allow post-hoc verification: "this input HMAC matches this document (when re-hashed with the subject salt), which matches this transaction-id in the bank's records"
- evidence hashes are treated as **pseudonymous identifiers** under privacy policy — they can be used for matching within a workspace but not across workspaces
- erasure requests delete the **subject-specific salt only** — this renders that subject's HMACs un-matchable without affecting evidence integrity for other subjects in the same workspace

### Secrets & Credential Delivery

Without a defined secret delivery model, developers will bake credentials into container images, environment variables, or external calls — collapsing the supply chain story.

**Rules:**

- skills receive credentials via **SecretRef** objects (see §4.12), resolved by the Executor at runtime
- SecretRefs are scoped: per-skill + per-egress provider (a skill can only access secrets for the specific service it targets)
- agents **never** see SecretRefs — they are invisible in Context Bundles, ExecutionPlans, Audit LLM inputs, and ledger entries
- secrets are rotated on a configurable schedule (default: 90 days) and audited via the Janitor Audit Log
- inline secrets (hardcoded in skill code, container images, or manifests) are detected by Registry scan and **rejected at publish time**
- enterprise Workspaces may integrate with external secret managers (Vault, AWS Secrets Manager) via a standard adapter

**Lifecycle & Compromise Response:**

- rotation invalidates all cached tokens; skills must re-resolve SecretRefs on next execution
- on suspected secret compromise:
  1. **Emergency Stop** triggered for all skills using the compromised secret
  2. forced re-authentication with the identity provider
  3. replay protection: any execution using the old credential after compromise timestamp is flagged and re-verified
- for any step using secrets, output must pass a "no credential leakage" scan before side-effects commit (same DLP gate as Raw View steps)

> If a credential appears anywhere a human or agent can read it, the system has already failed.

### Data Retention & Privacy (GDPR Compliance)

The Outcome Ledger, Pack State Store, and Janitor Audit Log are append-only by default. This conflicts with privacy regulations requiring data deletion. Nexus-OS resolves this:

**Retention Policy:**

```yaml
retention:
  outcome_ledger: 365d
  pack_state: 90d
  janitor_audit_log: 180d
  execution_traces: 30d
  configurable_per: [workspace, organization]
  minimum: 7d
```

- retention windows are configurable per Workspace and Organization
- data beyond the retention window is **cryptographically shredded** (encryption keys destroyed, ciphertext retained for tamper evidence)
- Organization admins can set shorter retention for PII-heavy Packs

**Right to Erasure (GDPR Article 17):**

- erasure requests target specific data subjects (e.g., a customer's email address), not entire execution histories
- the system performs **surgical redaction**: PII fields are replaced with `[REDACTED]` in all stores, while non-PII execution metadata is preserved for Trust Score integrity
- redaction events are logged in the Janitor Audit Log (the redaction record itself contains no PII)
- Skills that process PII must declare `data_sensitivity: pii` in their manifest — the Risk Engine uses this for classification

**Jurisdiction:**

- Workspaces declare a `jurisdiction` field (e.g., `EU`, `US`, `IN`)
- jurisdiction determines which retention defaults and erasure rules apply
- data residency constraints are enforced at the Workspace level — execution and storage do not leave the declared jurisdiction

> Append-only is the default for integrity. Cryptographic shredding is the escape hatch for privacy. Both are auditable.

### Disaster Recovery & Availability

A production-grade system must define its recovery posture.

**Availability Targets:**

| Component | Target | Notes |
|---|---|---|
| Executor | 99.9% | Stateless, horizontally scalable |
| Policy Engine | 99.9% | Deterministic, cacheable |
| Outcome Ledger | 99.95% | Append-only, replicated |
| Janitor Subsystems | 99.5% | Degraded mode acceptable (see below) |
| Skill Runner | 99.0% | Depends on external APIs |

**Recovery Targets:**

| Metric | Target |
|---|---|
| RPO (Recovery Point Objective) | < 1 minute for Outcome Ledger, < 5 minutes for Pack State |
| RTO (Recovery Time Objective) | < 15 minutes for Executor and Policy Engine |

**Degraded Mode:**

- if Janitor subsystems are unavailable, the system continues executing but **disables auto-approval** (all plans require human approval)
- if the Outcome Ledger is unavailable, execution is **paused** — no unrecorded side-effects
- if verifiers are unavailable, execution continues but outcomes are marked `unverified` and Trust Score is frozen

**Ledger Durability:**

- the Outcome Ledger is replicated across 3 availability zones minimum
- ledger writes are synchronous — execution does not commit until the ledger write is confirmed
- ledger corruption triggers an automatic halt and admin notification

> Availability without durability is unsafe. Durability without availability is useless. Nexus-OS prioritizes **durability first**, then availability.

---

## 14. Monetization

You do NOT pay for:

- skills
- agents
- runtime

You pay for:

- Packs
- **outcome measurement** (not outcome guarantees)
- governance features
- enterprise controls
- optional guarantees (explicit, contract-bound)

### What "Verified Outcomes" Means (Clarification)

The customer pays for **the verification process**, not the outcome itself.

- **Free tier**: execution + basic telemetry
- **Standard tier**: execution + independent verification + Trust Score
- **Enterprise tier**: execution + multi-verifier + SLA-bound guarantees + Nexus-Insurance

If the verifier says success but reality disagrees:

- **Free/Standard**: Nexus-OS's liability is limited to the verification process being executed correctly. The Trust Score reflects the statistical reality.
- **Enterprise**: covered by contract-bound SLA. Nexus-Insurance pool compensates for verified-but-wrong outcomes up to the contracted limit.

> You are paying for **delegation infrastructure with measurable trust**, not for guaranteed results. This is legally defensible because the product is the process, not the promise.

### Liability Firewall (We Are Not a Certification Body)

If a verifier says "invoice paid" but the bank account is empty, the customer will blame Nexus-OS. This is the **certification body trap** — by measuring outcomes, you implicitly certify them. Nexus-OS must avoid this:

**Legal Positioning:**

- Nexus-OS is a **measurement infrastructure provider**, not a guarantee provider. Analogy: a thermometer manufacturer is not liable for the temperature.
- Trust Score is **descriptive** ("historically, this Skill succeeds 92% of the time with verification"), not **prescriptive** ("this execution will succeed")
- all customer-facing materials and API responses must include the disclaimer: *"Verification reflects the verifier's assessment at the time of execution. Nexus-OS does not guarantee the accuracy of third-party verifiers or the correctness of outcomes."*

**Structural Separation:**

- Nexus-OS does not write verifiers for customers — verifiers are published by third parties (or the customer), not by Nexus
- Nexus-OS provides the **verification infrastructure** (quorum, Trust Score, circuit breaker) but not the verification logic itself
- Enterprise SLA-bound guarantees (Nexus-Insurance) are explicitly opt-in, separately contracted, and priced to cover the liability exposure
- Free/Standard tier: zero outcome liability. The product is "we ran the verification process correctly" — not "the outcome is correct"

> You are paying for the weighing scale, not for the weight of the goods. Nexus-OS measures trust. It does not manufacture it.

> Code is free. Strategy is not.

---

## 15. Explicit Refusals (Hard Lines)

Nexus-OS will never support:

- unsupervised autonomy
- hidden memory
- global context
- self-verifying agents
- high-frequency trading
- bio-weaponization
- "AI that can do anything"

These are existential risks.

### Mandatory Rate Limits & Quotas

Not having quotas creates silent failures: runaway loops, cost explosions, and brute-force attacks against verifiers or RawViewToken issuance.

**Required Policy (All Workspaces):**

```yaml
quotas:
  per_pack:
    daily_cost_cap_usd: 100  # configurable, but must be set
    daily_execution_cap: 10000
  per_skill:
    invocations_per_hour: 500
    concurrent_executions: 10
  per_principal:
    approvals_per_day: 200
    raw_view_tokens_per_day: 50
    raw_view_trust_penalty: true  # overuse degrades Trust Score
  per_verifier:
    requests_per_minute: 100
    backoff_on_failure: exponential  # 1s, 2s, 4s, ...
```

- all cap hits are logged as **first-class ledger events** (not just metrics)
- exceeding a cap triggers: execution pause + Nudge to Pack owner + auto-downgrade to human-gated mode
- quotas are enforced by a **dedicated Quota Service** (not the Policy Engine directly) — the Policy Engine queries quotas but does not maintain runtime state; the Quota Service is stateful by design and runs alongside the Executor
- the Quota Service exposes its own health metric; if unavailable, the Executor falls back to conservative defaults (10% of configured caps)

---

## 16. Versioning & Migration Protocol

Skills and Packs are versioned. Upgrades must not break running systems.

### Skill Versioning

```yaml
version: 2.0.0
breaking_changes:
  - input schema changed: email_thread_v1 → email_thread_v2
backward_compatible: false
deprecates: 1.x
sunset_date: 2026-06-01
```

**Rules:**

- breaking changes require a **major version bump**
- Packs pin skill versions explicitly (no floating `latest`)
- deprecated versions continue to run until `sunset_date`
- after sunset, executions using deprecated versions fail with a clear error, never silently downgrade
- the Janitor flags Packs using deprecated skills >30 days before sunset

### Pack Versioning

- Pack updates follow the same major/minor/patch convention
- Pack upgrades are **blue-green**: new version runs in shadow mode alongside the old version for a configurable window
- shadow mode captures outcomes from both versions; the Janitor compares them
- promotion from shadow to primary requires: equal or better Trust Score, no new failure modes, Pack owner approval

### Migration Protocol

- schema migrations between skill versions use **explicit adapter skills** (not implicit coercion)
- adapter skills are temporary, versioned, and carry their own Trust Score
- adapters that persist beyond 90 days are flagged by the Janitor as technical debt

> Upgrades must be **intentional, visible, and reversible**. Silent drift is a design failure.

---

## 17. Developer Experience (DX)

A system this strict is impossible to adopt without excellent developer tooling. DX is not a nice-to-have — it is an adoption prerequisite.

### Nexus CLI

```bash
# Scaffold a new Skill
nexus skill init gmail_draft_reply --sandbox wasm

# Scaffold a new Pack
nexus pack init inbox_triage --skills gmail_draft_reply,summarize_email

# Validate manifests locally
nexus validate ./pack.yaml

# Run a Skill in local sandbox
nexus skill run gmail_draft_reply --input test_fixtures/email.json

# Dry-run a Pack (plan generation + structural validation, no execution)
nexus pack dry-run inbox_triage --scenario test_scenarios/morning_inbox.yaml

# Publish to registry
nexus publish ./pack.yaml --registry nexus.dev
```

### Local Development

- `nexus dev` runs a local Executor, Policy Engine, and mock Verifier
- local mode skips approval gating but logs all decisions
- mock verifiers return configurable success/failure for testing error paths
- local Trust Score is simulated based on configured scenarios

### Testing Framework

- **Skill unit tests**: input → output validation against declared schemas
- **Pack integration tests**: end-to-end plan generation → execution → verification against test scenarios
- **Chaos tests**: `nexus chaos` injects verifier failures, API timeouts, and schema mismatches to test compensation and rollback paths
- **Approval simulation**: `nexus sim approve` / `nexus sim reject` tests human approval paths without humans

### Debugging

- every execution produces a **Trace ID** linking all steps, verifier results, and Janitor signals
- `nexus trace inspect <TRACE-ID>` renders the full execution timeline
- failed executions include the **compensation chain** and the **blast radius summary**

> If developers cannot build, test, and debug locally in under 5 minutes, the DX has failed.

### Low-Code Scaffolding (Solving the Complexity Tax)

This spec is exhausting. If it takes a developer 4 hours to write a "Hello World" Skill because they must define Wasm sandboxes, verifier quorums, compensation logic, and taint policies, they will quit and go back to LangChain. **Nexus-OS must generate spec compliance, not demand it.**

**Pack Templates (Supply-Chain Secured):**

- the Registry maintains **curated Pack Templates** for common patterns: email triage, CRM update, document processing, notification routing
- templates pre-configure: verifier classes, compensation chains, risk profiles, approval routing, and taint policies
- `nexus pack new --template email_triage` scaffolds a working Pack with all governance boilerplate in < 30 seconds
- templates are **signed, versioned, and reviewed like Packs** — a poisoned template can silently weaken security
- template diffs must be human-reviewable; enterprises can freeze to approved template versions
- `nexus pack new --template` must print a **security summary** of what it generated: egress allowlist, verifier quorum, raw-view enabled, secret refs, risk profile

**Declarative Intent → Generated Spec:**

```bash
# Developer writes WHAT they want, CLI generates HOW
nexus generate skill \
  --action "send email via Gmail" \
  --input "recipient, subject, body" \
  --output "message_id, delivery_status" \
  --side-effects "email_send" \
  --compensate "gmail_unsend"

# CLI auto-generates: Wasm scaffold, permission manifest,
# egress allowlist, schema declaration, verifier stub,
# compensation chain, and test fixtures
```

**Interactive Wizard:**

- `nexus init --wizard` guides developers through Pack creation with yes/no questions:
  - "Does this Pack touch financial data?" → auto-sets `data_sensitivity: financial`, adds contextual verifier requirement
  - "Can actions be undone?" → auto-generates compensation templates or marks steps `compensable: false`
  - "How many external services?" → auto-configures egress allowlist and risk profile

**The Rule:**

- a developer should go from "I want to automate X" to a locally-running, governance-compliant Pack in **under 10 minutes**
- the complexity exists in the spec for adversarial completeness; the developer touches it only when they need to customize beyond the template
- the CLI is the **adoption layer**; the spec is the **enforcement layer**

> Nexus-OS sells Packs, not YAML files. If the developer has to read this spec to ship a Pack, the DX has failed.

---

---

### Reserved Primitives (Extensibility Governance)

This document defines 12 primitives (§4.1–§4.12). Six passes of adversarial review have already added new ones (Principal, Registry, RawViewToken, SecretRef). Future needs will arise.

**Rule:** Nexus-OS may add new primitives **only** via a major version bump of this specification. Otherwise, new capabilities must be expressed as Skills, Packs, or Policies — never as hidden system-level additions.

All primitive additions must satisfy:

- the primitive is **load-bearing** — the system fails silently without it
- it cannot be expressed as a Pack or Policy
- it has been adversarially reviewed

> The primitive set is closed by default. Opening it requires the same rigor as opening a firewall port.

---

## 19. Final Statement (Canonical)

Nexus-OS is not an AI product.

It is:

> **A transactional integrity layer for delegating responsibility to machines without losing control, accountability, or legal defensibility.**

If a system cannot survive:

- malicious developers
- lazy humans
- drifting APIs
- hostile markets

it does not belong in production.

**Nexus-OS was built for that reality.**

---

### This document is complete.

If you build exactly this — nothing more, nothing less — you do not need to explain Nexus-OS again.
