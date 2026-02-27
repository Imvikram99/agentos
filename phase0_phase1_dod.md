# Phase 0 & Phase 1 — Definition of Done

Concrete acceptance tests for each deliverable. **A phase is done when every test passes.**

---

## Phase 0 — Foundation (Weeks 1–4)

### 0.1 Ledger v0 Schema
- [ ] PostgreSQL DDL exists for all 18 event types (see vision §13 catalog)
- [ ] Hash-chain columns (`previous_hash`, `entry_hash`) present on every event table
- [ ] Idempotency key index exists: `(plan_id, step_id, event_type, attempt_number)` is UNIQUE
- [ ] **Test:** Insert 100 events, then tamper with one → hash chain break is detected within 1 ledger read

### 0.2 Executor Loop
- [ ] Executor runs the full cycle: propose → structural validate → classify step → execute → verify → ledger write
- [ ] Step classification works: Executor reads `reversibility` + `staging_support` from skill manifest and routes to correct execution path
- [ ] **Test:** Submit a plan with `reversible + supports_draft` → verify draft-then-commit path executes
- [ ] **Test:** Submit a plan with `irreversible + no_staging` → verify Executor blocks unless human approves

### 0.3 Egress Enforcement
- [ ] Envoy sidecar deployed alongside Skill Runner in Docker Compose
- [ ] Cilium CNI (or equivalent NetworkPolicy) active in dev K8s
- [ ] DNS allowlisting configured: skills can only resolve declared egress domains
- [ ] **Test:** Skill with allowlist `[gmail.googleapis.com]` attempts to call `evil.com` → request is blocked at network level (not just application)
- [ ] **Test:** Raw socket attempt from gVisor container is rejected by CNI

### 0.4 Reference Set Service (Stub)
- [ ] PostgreSQL table for reference sets with columns: `type`, `key`, `value`, `version`, `created_by`, `approved_by`, `created_at`, `expires_at`
- [ ] Write path requires Principal identity (manual via CLI in Phase 0)
- [ ] Every write produces a `reference_set_changed` ledger event
- [ ] **Test:** Insert a `domain_allowlist` entry → verify ledger event with provenance exists
- [ ] **Test:** Expired entry is not returned by read queries

### 0.5 Approval Integrity Binding
- [ ] ExecutionPlan approval flow includes `plan_hash` (SHA-256 of canonical JSON)
- [ ] Approval response includes the hash the approver saw
- [ ] Executor re-derives hash server-side at accept time; mismatch → rejection
- [ ] **Test:** Approve a plan, then modify the plan before Executor accepts → Executor rejects with `PLAN_HASH_MISMATCH`
- [ ] **Test:** Replay an old approval nonce → Executor rejects with `NONCE_EXPIRED`

### 0.6 First Pack Spec (email_triage)
- [ ] Document exists specifying: exact skills (≥2), verifier (orthogonal path defined), outcome contract, taint rules, approval UX, step classifications
- [ ] Skills have manifests with `orthogonality_metadata`, `reversibility`, `staging_support`
- [ ] At least one verifier uses a different protocol than the skill it verifies
- [ ] **Test:** `nexus skill run gmail_draft --input test.json` → executes in Wasm → writes ledger entry → shows trace
- [ ] **Test:** `nexus trace inspect <TRACE-ID>` renders the full execution timeline including step classification

### 0.7 Basic Infrastructure
- [ ] Docker Compose starts all services: Temporal, PostgreSQL, Valkey, NATS, Vault, Keycloak, OPA, Envoy
- [ ] CLI scaffold: `nexus skill init hello_world --sandbox wasm` works
- [ ] OpenTelemetry tracing connects Executor → Skill → Verifier → Ledger
- [ ] **Test:** `docker compose up -d && nexus skill run hello_world --input fixtures/test.json` completes in < 60s on a fresh clone

---

## Phase 1 — Governance Loop (Weeks 5–10)

### 1.1 Full E2E Governance
- [ ] Agent proposes plan → Layer 1 validates → human approves → skill executes → verifier confirms → Trust Score updates → ledger records all events
- [ ] **Test:** Full cycle completes; ledger contains: `plan_proposed`, `plan_validated`, `plan_approved`, `step_started`, `step_committed`, `verifier_vote`, `quorum_decision`, `trust_score_updated`

### 1.2 Trust Score
- [ ] Trust Score formula implemented with time decay (`λ = 0.01`), confidence weighting, and `sqrt(n)` normalization
- [ ] Score stored in Valkey with TTL refresh
- [ ] **Test:** 10 verified successes → score rises above 60 (Stable tier)
- [ ] **Test:** Score decays toward 50 after 90 days of inactivity

### 1.3 Risk Classification Engine
- [ ] OPA evaluates: permission_scope, egress_scope, cost_estimate, reversibility, data_sensitivity, historical_failure_rate, volume_anomaly, principal_trust_level, target_novelty, fanout_count, destination_risk
- [ ] **Test:** Agent suggests `risk: LOW` for a PII-touching plan → Engine overrides to `HIGH` and logs `risk_downgrade_attempt`

### 1.4 Influence Budget
- [ ] OPA policy enforces per-execution caps: max new state keys (5), recipients (3), vendors (2)
- [ ] Exceeding any cap → held for human review
- [ ] **Test:** Plan introduces 4 new recipients → execution paused, human review required

### 1.5 Cost Estimation
- [ ] Executor computes cost from Registry published prices + historical data
- [ ] Agent-suggested cost is overridden by Executor computation
- [ ] **Test:** Agent claims `cost: 0.01` for a skill with historical avg of `0.15` → Executor logs override and uses `0.15`

### 1.6 RTAD Fingerprinting
- [ ] Structural fingerprints (permission set, egress targets, recipient patterns, cost range, step count) computed for each plan
- [ ] Weighted Jaccard distance compared against Pack's baseline
- [ ] **Test:** Pack normally sends 5 emails → plan sends 500 → RTAD flags with `similarity < 0.7` → held for human review

### 1.7 Approval Binding (Full)
- [ ] Dashboard renders approval from ledger-stored plan (not request payload)
- [ ] Plan hash + display diff hash + nonce visible in approval audit trail
- [ ] **Test:** Inspect a completed approval in ledger → all three hashes present and match re-derived values

### 1.8 Context Bundles
- [ ] Executor/Janitor produce bundles with typed summaries only (no raw content)
- [ ] Bundles are signed, versioned, TTL'd
- [ ] **Test:** Bundle expires after TTL → agent receives `BUNDLE_STALE` error, not stale data

### 1.9 Reference Set Governance (Full)
- [ ] Financial allowlist writes require MEDIUM+ approval + 2-person sign-off
- [ ] Domain/recipient allowlist writes require Dashboard approval
- [ ] Policy exceptions require org_admin + expiry date
- [ ] **Test:** Service Principal attempts to write `financial_allowlist` → rejected unless org_admin granted explicit delegation

---

> **Bottom line:** Phase 0 proves the machinery works. Phase 1 proves the governance works. If both pass, "pending" becomes scaling + hardening — not existential gaps.
