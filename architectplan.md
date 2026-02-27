# Nexus-OS — Architecture Plan

## How to Build It, What to Use, How to Ship Fast

---

## 1. System Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     CONTROL PLANE                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ API      │  │ Policy   │  │ Quota    │  │ Identity│ │
│  │ Gateway  │  │ Engine   │  │ Service  │  │ (OIDC)  │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘ │
│       │              │              │              │      │
│  ┌────┴──────────────┴──────────────┴──────────────┴────┐│
│  │                    EXECUTOR                           ││
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ ││
│  │  │ Plan     │ │ Skill    │ │ Secret   │ │ DLP     │ ││
│  │  │ Runner   │ │ Runner   │ │ Resolver │ │ Scanner │ ││
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘ ││
│  └──────────────────────────────────────────────────────┘│
│       │              │              │                     │
│  ┌────┴────┐  ┌──────┴────┐  ┌─────┴──────┐             │
│  │Verifier │  │ Outcome   │  │ Pack State │             │
│  │ Quorum  │  │ Ledger    │  │ Store      │             │
│  └─────────┘  └───────────┘  └────────────┘             │
│       │                                                  │
│  ┌────┴──────────────────────────────────────┐           │
│  │              JANITOR (5 Subsystems)        │           │
│  │  State | Pattern | Engagement | Outcome | Trust       │
│  └────────────────────────────────────────────┘           │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ Registry │  │ Channels │  │ Audit    │               │
│  │          │  │ (TG/Web) │  │ LLM (L2)│               │
│  └──────────┘  └──────────┘  └──────────┘               │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack — Component Mapping

### 2.1 Core Runtime

| Component | Technology | Why This | License |
|---|---|---|---|
| **API Gateway** | [Traefik](https://traefik.io/) | Native gRPC + REST, automatic TLS, middleware chains, lighter than Kong | Apache 2.0 |
| **Executor** | [Temporal.io](https://temporal.io/) | Durable workflow orchestration, built-in retries, compensation (saga), replay, visibility | MIT |
| **Skill Runner (Class A)** | [Wasmtime](https://wasmtime.dev/) | Production-grade Wasm runtime, WASI support, sandbox isolation, fastest in class | Apache 2.0 |
| **Skill Runner (Class B)** | [gVisor](https://gvisor.dev/) + containerd | Kernel-level container sandbox, better isolation than raw Docker | Apache 2.0 |
| **Policy Engine** | [OPA (Open Policy Agent)](https://www.openpolicyagent.org/) | Deterministic Rego policies, sub-ms evaluation, widely adopted, great tooling | Apache 2.0 |
| **Identity & AuthZ** | [Keycloak](https://www.keycloak.org/) | OIDC/OAuth2 provider, MFA support (WebAuthn, TOTP), federation, free | Apache 2.0 |
| **Egress Proxy** | [Envoy](https://www.envoyproxy.io/) | L7 proxy, per-skill egress allowlist enforcement, integrates with OPA for policy | Apache 2.0 |
| **Network Enforcement** | [K8s NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) + [Cilium CNI](https://cilium.io/) | Kernel-level network isolation, DNS allowlisting, prevents raw socket bypass of Envoy | Apache 2.0 |

**Why Temporal for the Executor:**
- Temporal's workflow model maps 1:1 to Nexus-OS ExecutionPlans
- Built-in saga pattern = our compensation model
- Workflow replay = our audit trail
- Activity heartbeats = our Janitor health checks
- Signal/query = our approval gating
- Temporal visibility API = our Outcome Ledger queries

### 2.2 Data Layer

| Component | Technology | Why This | License |
|---|---|---|---|
| **Outcome Ledger** | [PostgreSQL 16](https://www.postgresql.org/) (Phase 0–2) → [CockroachDB](https://www.cockroachlabs.com/) (Phase 3+) | Start simple, migrate when multi-AZ is needed | PostgreSQL → BSL |
| **Pack State Store** | [PostgreSQL 16](https://www.postgresql.org/) + namespaced schemas | Mature, JSONB for flexible state, row-level security for isolation | PostgreSQL License |
| **Janitor Audit Log** | [ClickHouse](https://clickhouse.com/) | Columnar, blazing fast for time-series anomaly queries, append-only by nature | Apache 2.0 |
| **Evidence HMACs / Hashing** | Go `crypto/hmac` + per-subject salt table in PostgreSQL | Standard library, no external dependency | — |
| **Trust Score Cache** | [Valkey 8](https://valkey.io/) + [RedisTimeSeries-compatible module](https://valkey.io/) | Sub-ms reads for hot path; Valkey is the BSD-licensed Redis fork after Redis 7.4 switched to RSALv2/SSPL | BSD 3-Clause |
| **Quota Service** | [Valkey](https://valkey.io/) + Lua rate-limit scripts | Atomic counters, sliding window rate limiting, API-compatible with Redis | BSD 3-Clause |

**Why PostgreSQL First (Not CockroachDB):**
- The spec demands 99.95% availability + 3 AZ replication — but not on day one
- Phase 0–2: PostgreSQL handles Ledger, State, and Audit in one system with partitioned tables
- Phase 3: migrate Ledger to CockroachDB when multi-AZ and geo-partitioning are needed
- This avoids the "distributed system nightmare" critique — you don't need 9 technologies in week 1
- Rule: **don't introduce a new database until the current one is a proven bottleneck**

### 2.3 Security & Secrets

| Component | Technology | Why This | License |
|---|---|---|---|
| **SecretRef Resolution** | [HashiCorp Vault](https://www.vaultproject.io/) | Dynamic secrets, per-skill scoping via policies, rotation, audit log, enterprise-grade | BSL (Community free) |
| **Registry Signing** | [Sigstore / Cosign](https://www.sigstore.dev/) | Keyless signing, transparency log (Rekor), OCI-compatible, industry standard | Apache 2.0 |
| **Wasm Skill Signing** | [Notation](https://notaryproject.dev/) | OCI artifact signing, integrates with registries | Apache 2.0 |
| **DLP Scanner** | [Microsoft Presidio](https://microsoft.github.io/presidio/) | Open-source PII detection, regex + NLP, extensible analyzers, Python | MIT |

**DLP Deployment:** Presidio runs as an **Executor-owned sidecar** (in the Executor pod, not the Skill Runner pod), inspecting outputs after they leave the sandbox boundary but before side-effects commit. This ensures a compromised Class B container cannot interfere with its own DLP inspection. For Class A (Wasm) steps, a lightweight **Wasm-native DLP micro-engine** handles common PII patterns inline; Presidio is reserved for Class B and complex detection. Raw content never enters the control plane — only redaction decisions + hashes are forwarded.

| Component | Technology | Why This | License |
|---|---|---|---|
| **Inline Secret Detection** | [TruffleHog](https://trufflesecurity.com/trufflehog) | Detect hardcoded secrets in code/images during Registry publish scan | AGPL 3.0 |

### 2.4 Messaging & Events

| Component | Technology | Why This | License |
|---|---|---|---|
| **Internal Events** | [NATS JetStream](https://nats.io/) | Lightweight, at-least-once delivery, stream replay, lower ops burden than Kafka | Apache 2.0 |
| **Janitor Signals** | NATS subjects per subsystem | Priority routing via subject filtering | Apache 2.0 |
| **Verifier Coordination** | NATS JetStream (durable streams) | Quorum votes must be durable and replayable — request-reply is insufficient; votes are persisted to a JetStream stream for transport. **The Outcome Ledger (PostgreSQL) remains the sole authoritative commit point** — JetStream is delivery infrastructure, not truth; the quorum decision is finalized only when written to the ledger via a transactional outbox pattern | Apache 2.0 |

**Why NATS over Kafka:**
- Nexus-OS isn't a data pipeline — it's a coordination system
- NATS is operationally simpler (single binary), supports request-reply natively (for verifier quorum), and JetStream provides durability where needed
- Kafka is overkill for event volumes we'll see in the first 2 years

### 2.5 Observability

| Component | Technology | Why This | License |
|---|---|---|---|
| **Metrics** | [Prometheus](https://prometheus.io/) + [Grafana](https://grafana.com/) | Industry standard, Temporal has native Prometheus metrics | Apache 2.0 |
| **Tracing** | [OpenTelemetry](https://opentelemetry.io/) + [Jaeger](https://www.jaegertracing.io/) | Trace IDs across Executor → Skill → Verifier → Ledger | Apache 2.0 |
| **Logs** | [Loki](https://grafana.com/oss/loki/) | Structured logs, integrates with Grafana, lightweight | AGPL 3.0 |
| **Alerting** | Grafana Alerting + PagerDuty/Slack | Janitor health, Executor health, Ledger write failures | — |

### 2.6 Developer Tooling & Channels

| Component | Technology | Why This | License |
|---|---|---|---|
| **Nexus CLI** | [Go](https://go.dev/) + [Cobra](https://github.com/spf13/cobra) | Single binary, fast, cross-platform, Cobra is the standard for CLI tools | MIT |
| **Dashboard** | [Next.js 14](https://nextjs.org/) + [shadcn/ui](https://ui.shadcn.com/) | Server components for real-time, beautiful UI components, TypeScript | MIT |
| **Telegram Channel** | [python-telegram-bot](https://python-telegram-bot.org/) | Mature, async, well-documented | LGPL 3.0 |
| **Audit LLM (Layer 2)** | Self-hosted [Ollama](https://ollama.com/) + [Llama 3.1 8B](https://llama.meta.com/) | Bounded context, fast inference, no external API dependency for audit path | MIT / Llama License |
| **Template Engine** | [CUE](https://cuelang.org/) | Type-safe configuration language, validates schemas, generates YAML | Apache 2.0 |

### 2.7 Wasm Standard Library (Solving Developer Friction)

Writing Rust/Wasm for I/O tasks is hard. If the SDK makes developers fight with memory and types, they'll default to Class B containers 100% of the time. The Class B Tax becomes a "tax on productivity."

**Pre-Baked Wasm Modules (nexus-stdlib):**

| Module | What It Does | Developer Writes |
|---|---|---|
| `nexus-http` | HTTP client (GET/POST/PUT/DELETE) with egress filtering | Request config YAML |
| `nexus-sql` | SQL query execution via SecretRef-resolved connection | SQL string + params |
| `nexus-json` | JSON parse/transform/validate against schema | Transform rules |
| `nexus-smtp` | Email send/draft via SMTP/Gmail API | Recipient + body |
| `nexus-csv` | CSV/spreadsheet read/write | Column mapping |
| `nexus-webhook` | Webhook receive/send with signature verification | Endpoint + payload |

- These modules are pre-compiled, signed Wasm components maintained by the Nexus-OS team
- Developers compose them declaratively (config + glue) rather than writing raw Rust
- 90% of common Skills (email, CRM, database, webhook) can be built using only stdlib modules
- Custom Wasm is only needed for proprietary logic or unsupported protocols
- This makes Class A the path of least resistance, not the path of most pain

**Capability Enforcement:** Stdlib module configs must compile to a **static capability manifest** at build time. The Registry validates that a config-driven skill's effective permissions/egress do not exceed what the underlying stdlib module declares. Config cannot expand capabilities — only select from pre-approved bounds.

---

## 3. Primary Language Choices

| Layer | Language | Rationale |
|---|---|---|
| **Executor, API Gateway, CLI** | **Go** | Performance, concurrency, single binary deployment, Temporal SDK is Go-native |
| **Policy Engine** | **Rego** (OPA) | Declarative, deterministic, purpose-built for policy evaluation |
| **Skill Runner (Class A SDK)** | **Rust → Wasm** | Skills compile to Wasm; Rust has the best Wasm toolchain |
| **Skill Runner (Class B SDK)** | **Python / TypeScript** | Containerized skills can use any language; Python/TS have the largest developer pool |
| **Janitor Subsystems** | **Go** | Same runtime as Executor, shared libraries, consistent ops |
| **Dashboard** | **TypeScript** | Next.js ecosystem, type safety for complex UI state |
| **DLP Scanner** | **Python** | Presidio is Python-native; performance is acceptable for per-step scans |

---

## 4. Phased Build Plan

### Phase 0 — Foundation (Weeks 1–4) · 2 Engineers

**Goal:** Executor runs a single skill, records outcome, shows trace.

| Task | Tech | Output |
|---|---|---|
| Temporal cluster setup (dev) | Temporal + Docker Compose | Working orchestration |
| Single Wasm skill execution | Wasmtime SDK in Go | `gmail_draft` skill runs in sandbox |
| Basic OPA policy check | OPA sidecar | LOW/MEDIUM/HIGH classification |
| PostgreSQL state store | PostgreSQL + schema | Per-pack namespace |
| Outcome Ledger table | PostgreSQL (append-only partition) | Append-only ledger writes — same DB as state store in Phase 0 |
| Egress proxy | Envoy sidecar | Network-level enforcement of egress allowlists (not just application) |
| CLI scaffold (`nexus skill init`) | Go + Cobra | Developer scaffold tool |
| Basic trace output | OpenTelemetry | `nexus trace inspect` works |

**Deliverable:** `nexus skill run gmail_draft --input test.json` → executes in Wasm → writes ledger entry → shows trace.

---

### Phase 1 — Governance Loop (Weeks 5–10) · 3 Engineers

**Goal:** Full plan → approve → execute → verify → record loop.

| Task | Tech | Output |
|---|---|---|
| ExecutionPlan schema + validation | Go + JSON Schema | Layer 1 structural validation |
| Approval gating via Temporal signals | Temporal signals | Human-in-the-loop approval |
| Verifier framework | Go + NATS JetStream (durable) | Single verifier runs post-execution; votes persisted |
| Trust Score formula (basic) | Go + Valkey | Score computed, stored, decayed |
| Context Bundle service | Go + PostgreSQL | Read-only bundles served to agents |
| Risk Classification Engine | OPA + structured inputs | Deterministic risk from plan inputs |
| Keycloak integration | Keycloak + OIDC | Principal authentication |
| Influence Budget enforcement | OPA + Go (Executor pre-commit) | Caps on new state keys, recipients, vendors per execution |
| Cost estimation module | Go (Executor) + PostgreSQL | Computes cost from Registry prices + historical data |
| Approval integrity binding | Go (Executor) + SHA-256 | Plan hash + nonce + server-side re-derivation |

**Deliverable:** Full E2E: agent proposes plan → human approves on dashboard → skill executes → verifier confirms → Trust Score updates. Approvals are hash-bound to exact plans.

---

### Phase 2 — Safety & Compensation (Weeks 11–16) · 4 Engineers

**Goal:** Multi-step plans with compensation, Class B skills, verifier quorum.

| Task | Tech | Output |
|---|---|---|
| Multi-step plan execution | Temporal saga pattern | Compensation chains work |
| Class B runner (gVisor) | gVisor + containerd | Container skills run sandboxed |
| Verifier quorum + voting | NATS JetStream + Go | 2-of-3, majority, 1-canonical; votes durable, ledger is commit point |
| Vault integration (SecretRef) | HashiCorp Vault | Secrets resolved at runtime |
| DLP scanner integration | Presidio (Executor sidecar) + Wasm-native micro-engine | Output scanning; Presidio for Class B, micro-engine for Class A |
| Janitor v1 (Trust + Pattern) | Go + ClickHouse | Anomaly detection, collusion flagging |
| Registry v1 (publish + sign) | OCI registry + Cosign | Skills signed, stored, discoverable |
| State Handshake Protocol | Go + PostgreSQL + OPA | Cross-pack data flow with TTL, typed errors, pull-based model |
| Cleaning Skill framework | Go + Wasm (deterministic) | Dual extraction (regex + parser), evidence pointers |
| RTAD fingerprinting | Go + Valkey (fingerprint cache) | Per-plan structural fingerprint, pre-commit gate |
| Verifier orthogonality metadata | Registry + OPA | Machine-checkable orthogonality scores enforced at publish time |
| Reference Set Service v1 | Go + PostgreSQL | Governed write paths for allowlists/preferences with provenance |

**Deliverable:** A Pack with 3 skills, compensation, quorum verification, and secrets — running end-to-end.

---

### Phase 3 — Enterprise & Scale (Weeks 17–24) · 5 Engineers

**Goal:** Multi-workspace, dashboards, Telegram, templates, production readiness.

| Task | Tech | Output |
|---|---|---|
| Multi-workspace isolation | PostgreSQL RLS + Keycloak (identity) + **internal AuthZ engine** (Go, OPA-backed) | Full tenant isolation; Keycloak handles identity/MFA, internal engine handles roles, SoD constraints, incident access, and cross-workspace approver pools |
| Dashboard v1 | Next.js + shadcn/ui | Approval UI, trace viewer, Trust Score |
| Telegram channel | python-telegram-bot | Metadata-only approvals |
| MFI (WebAuthn) | Keycloak WebAuthn authenticator | Hardware key approval for HIGH risk |
| Audit LLM (Layer 2) | Ollama + Llama 3.1 8B | Semantic diff, confidence scoring |
| Pack Templates | CUE templates + CLI | `nexus pack new --template` works |
| `nexus generate skill` | Go CLI + template engine | Declarative intent → generated spec |
| Taint tracking | Go + Wasm | State taint propagation |
| Pre-commit verification | Temporal activity | HIGH-risk pre-commit gating |
| Universal step classification | Go (Executor) | reversible/irreversible × staging/no-staging → execution path |
| Adaptive Engagement (5-step) | Go (Engagement Janitor) + Dashboard | Nudge → Rotate → Batch → Delegate → Pause; comprehension checks |
| Separation of Duties | Go (AuthZ engine) + OPA | Requester ≠ approver, collusion heuristics |
| Chaos testing framework | Go + NATS fault injection | `nexus chaos` injects failures |
| GDPR: cryptographic shredding | Per-subject salt + key rotation | Surgical erasure works |
| Seasonal volume profiles | Go (Pattern Janitor) | Pack-declared volume multipliers, false positive suppression |

**Deliverable:** Enterprise-ready system with multi-tenant isolation, proper DX, compliance, and adaptive human engagement.

---

### Phase 4 — Hardening & Launch (Weeks 25–30) · 5 Engineers

**Goal:** Production deployment, SLAs, monitoring, documentation.

| Task | Tech | Output |
|---|---|---|
| CockroachDB 3-AZ production | CockroachDB cluster | Ledger durability SLA |
| Temporal production cluster | Temporal Cloud or self-hosted | Executor availability SLA |
| Grafana dashboards | Prometheus + Grafana | Janitor health, system metrics |
| Load testing | k6 + custom scenarios | Verify performance contracts |
| Security audit | External pen test | Validate attack surface |
| Documentation | Docusaurus + MDX | Developer docs, API reference |
| Irreversibility Playbook impl | Temporal + staging activities | Staging pattern for non-compensable |
| Stratified Trust Score | Go + Valkey | Risk-tier weighted scoring |
| Circuit breakers (all) | Go | Verifier, Janitor, Engagement |
| Shadow-mode Pack upgrades | Go + Temporal | Blue-green Pack versioning with Janitor comparison |
| Publisher escape pattern detection | Go (Trust Janitor) | Skill proliferation, human offloading, deflection rate |
| Enterprise federation (Registry) | Go + OCI | Read-only cross-org Skill sharing, probationary on import |
| Incident Access Mode | Go (AuthZ engine) + Janitor | Time-bound, multi-party, scoped raw trace access |

**Deliverable:** Production launch with SLAs, monitoring, and developer docs.

---

## 5. Repository Structure

```
nexus-os/
├── cmd/
│   ├── executor/          # Main Executor service (Go)
│   ├── gateway/           # API Gateway (Go + Traefik middleware)
│   ├── janitor/           # Janitor subsystems (Go)
│   ├── registry/          # Registry service (Go)
│   └── cli/               # nexus CLI (Go + Cobra)
├── pkg/
│   ├── executor/          # Executor core logic
│   ├── policy/            # OPA integration, risk engine
│   ├── verifier/          # Verifier framework, quorum
│   ├── trust/             # Trust Score computation
│   ├── ledger/            # Outcome Ledger client
│   ├── state/             # Pack State Store client
│   ├── secret/            # Vault integration (SecretRef)
│   ├── taint/             # Taint tracking & Cleaning Skills
│   ├── dlp/               # DLP scanner (Presidio wrapper)
│   ├── quota/             # Quota Service (Valkey)
│   ├── identity/          # Keycloak OIDC integration
│   └── wasm/              # Wasmtime runtime wrapper
├── policies/
│   ├── risk.rego           # Risk Classification rules
│   ├── approval.rego       # Approval tier rules
│   ├── quotas.rego         # Quota policy rules
│   └── taint.rego          # Taint filtering rules
├── dashboard/              # Next.js dashboard
├── channels/
│   └── telegram/           # Telegram bot (Python)
├── templates/              # Pack Templates (CUE)
├── sdk/
│   ├── rust/               # Skill SDK for Rust → Wasm
│   ├── python/             # Skill SDK for Python (Class B)
│   └── typescript/         # Skill SDK for TypeScript (Class B)
├── deploy/
│   ├── docker-compose.yml  # Local dev environment
│   ├── k8s/                # Kubernetes manifests
│   └── terraform/          # Infrastructure as code
└── docs/                   # Docusaurus documentation
```

---

## 6. Infrastructure (Production)

```
┌──────────────────── Kubernetes Cluster ────────────────────┐
│                                                            │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐              │
│  │ Executor  │  │ Executor  │  │ Executor  │  (HPA)       │
│  │ Pod       │  │ Pod       │  │ Pod       │              │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘              │
│        │               │               │                   │
│  ┌─────┴───────────────┴───────────────┴─────┐             │
│  │           Temporal Cluster (3 nodes)       │             │
│  └───────────────────────────────────────────┘             │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │
│  │ OPA      │  │ Vault    │  │ Valkey   │  (StatefulSet)  │
│  │ Sidecar  │  │ (HA)     │  │ Sentinel │                 │
│  └──────────┘  └──────────┘  └──────────┘                 │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │
│  │ Keycloak │  │ NATS     │  │ Registry │                 │
│  │ (HA)     │  │ Cluster  │  │ Service  │                 │
│  └──────────┘  └──────────┘  └──────────┘                 │
│                                                            │
│  ┌──────────┐  ┌──────────┐                                │
│  │ Envoy    │  │ Cilium   │  (Egress enforcement)         │
│  │ Sidecar  │  │ CNI      │                                │
│  └──────────┘  └──────────┘                                │
└────────────────────────────────────────────────────────────┘

┌──────────── Managed Data Layer ────────────┐
│  PostgreSQL (Phase 0–2) → CockroachDB (3 AZ)  — Outcome Ledger     │
│  PostgreSQL (RDS)    — Pack State Store    │
│  ClickHouse Cloud    — Janitor Audit Log   │
│  Valkey (Cluster)    — Trust Score + Quota │
└────────────────────────────────────────────┘
```

**Cloud Provider:** AWS (primary) or GCP.
Deploy with **Terraform** + **Helm charts**. Local dev uses **Docker Compose**.

---

## 7. Speed Multipliers — How to Ship Faster

### 7.1 What Temporal Gives Us For Free

| Spec Requirement | Temporal Feature | Build Cost |
|---|---|---|
| ExecutionPlan orchestration | Workflows | **Free** |
| Compensation / rollback | Saga pattern | **Free** |
| Approval gating (human-in-loop) | Signals + queries | **Free** |
| Retry with backoff | Activity retry policies | **Free** |
| Trace ID linking | Workflow run ID | **Free** |
| Plan replay / audit | Workflow replay | **Free** |
| Performance budgets | Activity timeouts | **Free** |
| State persistence across failures | Workflow state | **Free** |

**Temporal eliminates ~40% of the Executor build.** Without it, you'd spend 8–12 weeks building a custom durable orchestration engine.

### 7.2 What OPA Gives Us For Free

| Spec Requirement | OPA Feature | Build Cost |
|---|---|---|
| Deterministic risk classification | Rego rules | **Free** |
| Policy evaluation order (Pack→Workspace→Org→Global) | OPA bundles + data hierarchy | **Free** |
| Fail-closed policy defaults | Rego default rules | **Free** |
| Policy version control | OPA bundle versioning | **Free** |
| Sub-ms evaluation | OPA's Wasm-compiled policies | **Free** |

### 7.3 What We Must Build Custom

| Component | Why No OSS Exists | Est. Effort |
|---|---|---|
| Trust Score engine | Novel formula with stratified tiers, decay, caps | 3 weeks |
| Verifier quorum coordinator | Custom voting + circuit breaker logic | 2 weeks |
| Taint tracking system | Novel concept (taint propagation for AI state) | 2 weeks |
| Cleaning Skill framework | Constrained extraction pipeline | 2 weeks |
| RawViewToken lifecycle | Token issuance + sandbox injection + DLP gate | 2 weeks |
| Janitor subsystems (5) | Custom anomaly detection + behavioral governance | 4 weeks |
| Pack Template engine | CUE templates + security summary generation | 2 weeks |
| Anti-proxy detection | Multi-signal: egress bytes, endpoint novelty, call graph, I/O fingerprints | 1 week |
| `nexus generate skill` CLI | Intent → manifest generation | 2 weeks |
| RTAD fingerprint engine | Per-plan structural fingerprint comparison (Jaccard distance) | 1.5 weeks |
| Approval integrity binding | Plan hash + nonce + server-side re-derivation | 1 week |
| Reference Set Service | Governed write paths with provenance, versioning, TTL | 2 weeks |
| Ledger hash chaining | Per-stream hash chain with tamper detection | 1 week |
| Adaptive Engagement engine | 5-step graduated response with detection thresholds | 2 weeks |
| Universal Step Classification | Reversibility × staging matrix → execution path | 1 week |

**Custom build total: ~30 weeks of engineering time** (parallelizable across team).

---

## 8. Team Sizing & Timeline

| Phase | Duration | Team Size | Cumulative |
|---|---|---|---|
| Phase 0: Foundation | 4 weeks | 2 engineers | Month 1 |
| Phase 1: Governance Loop | 6 weeks | 3 engineers | Month 2.5 |
| Phase 2: Safety & Compensation | 6 weeks | 4 engineers | Month 4 |
| Phase 3: Enterprise & Scale | 8 weeks | 5 engineers | Month 6 |
| Phase 4: Hardening & Launch | 6 weeks | 5 engineers | Month 7.5 |

**Total: ~7.5 months with a team ramping from 2 → 5 engineers.**

**Cost estimate (engineering only):**
- Average fully-loaded cost: $15k/month/engineer
- Total: ~$450k over 7.5 months

**Infrastructure cost (production, steady-state):**
- Temporal Cloud: ~$2k/month
- CockroachDB (3-node): ~$1.5k/month
- AWS (K8s + managed services): ~$3k/month
- **Total: ~$7k/month** at launch scale

---

## 9. Key Architecture Decisions

| Decision | Choice | Alternative Considered | Why |
|---|---|---|---|
| Orchestration | Temporal | Custom + Valkey Streams | Temporal gives saga, replay, signals for free; custom = 3 months extra |
| Policy Engine | OPA | Cedar (AWS), Casbin | OPA is the industry standard, Rego is purpose-built, largest community |
| Ledger DB | PostgreSQL → CockroachDB | PostgreSQL + Patroni | PG-first simplicity; CRDB when multi-AZ needed |
| Wasm Runtime | Wasmtime | WasmEdge, Wasmer | Bytecode Alliance backed, fastest, best WASI support |
| Container Sandbox | gVisor | Firecracker, kata | gVisor integrates with containerd natively; Firecracker needs custom orchestration |
| Secrets | Vault | AWS Secrets Manager | Cloud-agnostic, dynamic secrets, per-skill policies |
| Events | NATS | Kafka, RabbitMQ | Simpler ops, request-reply for verifiers, JetStream for durability |
| Identity | Keycloak | Auth0, Clerk | Self-hosted, WebAuthn/TOTP native, no vendor lock-in, free |
| DLP | Presidio | Custom regex | Pre-built PII detectors, extensible, active maintenance |
| CLI Language | Go | Rust, Python | Single binary, fast, Temporal SDK native, Cobra ecosystem |
| Executor Governance | Version-controlled + 2-person approval + Janitor monitoring | Self-managed workflows | Temporal is most-privileged; workflow definitions must be signed, deploy-gated, and audit-hooked |
| Ledger Truth | PostgreSQL (sole commit point) + transactional outbox | JetStream as commit point | NATS is delivery infrastructure; only the ledger write is final |

---

## 10. Risk Mitigation

| Risk | Mitigation |
|---|---|
| Temporal vendor lock-in | Temporal is OSS (MIT), self-hostable. Workflow definitions are our code. |
| CockroachDB BSL license | Deferred to Phase 3+. Core features are free. Fallback: TiDB or YugabyteDB. |
| Redis licensing (RSALv2/SSPL) | **Replaced with Valkey** (BSD-3 fork). API-compatible, no procurement risk. |
| Wasmtime breaking changes | Pin Wasmtime version per release. WASI preview 2 is stabilizing. |
| OPA Rego learning curve | Rego is simpler than it looks. 90% of our policies are 10-line rules. |
| Vault complexity | Start with dev mode. Production Vault is well-documented. Cloud option (HCP Vault) exists. |
| Team ramp-up | Go + Temporal is a common stack. Hire for Go experience, train on Temporal (2 days). |
| AGPL in core ops (Loki, TruffleHog) | **Architecture decision required.** If distributing on-prem binaries, AGPL components must be isolated or replaced. Alternatives: Loki → [Vector](https://vector.dev/) (MPL 2.0) + ClickHouse for logs; TruffleHog → [detect-secrets](https://github.com/Yelp/detect-secrets) (Apache 2.0). For SaaS-only distribution, AGPL is acceptable. Decision must be made before Phase 2 procurement. |

---

## 11. Local Development Setup

```bash
# Clone and start everything
git clone https://github.com/nexus-os/nexus-os.git
cd nexus-os

# Start all services (Temporal, PostgreSQL, Valkey,
# NATS, Vault, Keycloak, OPA, Envoy) — single command
docker compose up -d

# Install CLI
go install ./cmd/cli

# Create your first skill
nexus skill init hello_world --sandbox wasm

# Run it
nexus skill run hello_world --input fixtures/test.json

# Create a Pack from template
nexus pack new --template email_triage

# Dry-run the Pack
nexus pack dry-run email_triage --scenario scenarios/morning.yaml

# Full dev server (Executor + Policy + mock Verifier + dashboard)
nexus dev
```

**Developer gets a running system in < 5 minutes** (spec requirement from §17).

---

> **This plan maps every line of the spec to a concrete technology choice, build phase, and delivery date. The open-source stack eliminates ~60% of the build effort. The remaining 40% is Nexus-OS's actual moat: Trust Score, taint tracking, verifier governance, and the governance UX.**

---

## 12. Cross-Reference: "But What About X?" → Vision Spec Answers

This architecture plan is a **technology selection and build plan**, not a re-statement of the vision spec's governance logic. Reviewers critiquing the arch plan in isolation will re-raise concerns already solved in `vision.md`. This table prevents that:

| Common Concern | Already Solved In | Key Mechanism |
|---|---|---|
| "Trust Score is trailing / not real-time" | §8 Layer 3 — RTAD | Structural fingerprint comparison (Jaccard distance) per-plan, pre-commit gate |
| "OPA only checks schema, not intent" | §8 Layer 2 — Audit LLM | Bounded LLM semantic diff with sanitized inputs + confidence scoring |
| "Verifier uses same API as Skill" | §4.6 — Orthogonal Failure Domain Mandate | Different protocol / credential / library / receipts required |
| "What if Janitor is down?" | §13 — Degraded Mode | Auto-approval disabled, all plans require human approval |
| "Saga can't undo real-world effects" | §6 — Irreversibility Playbook | Staging → Pre-Commit Verify → Human → Commit → Post-Commit Verify |
| "No pre-commit verification" | §4.6 — Pre-Commit vs Post-Commit | HIGH risk: pre-commit mandatory. MEDIUM: pre-commit for non-compensable |
| "Humans will rubber-stamp" | §8 — Adaptive Engagement | 5-step graduated response: Nudge → Rotate → Batch → Delegate → Pause |
| "Approval UI can be phished" | §12 — Approval UI Contract | No push-notification approval, review screen, expiring links, step-up auth |
| "How do you handle secrets?" | §4.12 — SecretRef + §13 Secrets | Executor-resolved, agent-invisible, rotation, compromise → Emergency Stop |
| "What about GDPR?" | §13 — Data Retention & Privacy | Per-subject HMAC salts, cryptographic shredding, surgical redaction |
| "Cleaning Skills are brittle" | §4.10 — LLM vs Classifier Definition | Schema-constrained models (≤2048 tokens, fixed labels, no freeform) are allowed |
| "Class B will be the majority" | §4.1 — Class B Tax + §17 nexus-stdlib | Economic incentive + pre-baked Wasm modules for 90% of use cases |
| "Preferences can be gamed" | §4.2 — User Preferences Authority Model + §4.9 — Reference Set Service | Governed write paths, versioned, approval-tiered, provenance-tracked |
| "Raw View leaks data" | §4.2 — Egress DLP Gates + Echo Suppression + Entropy Gate | Auto-MEDIUM+ escalation, n-gram similarity check, entropy detection |
| "Approval can be swapped" | §12 — Approval Integrity Binding | Plan hash + nonce + server-side re-derivation, UI renders from ledger |
| "Some outcomes can't be verified" | §4.5 — Unverifiable Outcome Classes | `verifiable` / `proxy_verifiable` / `unverifiable` with Trust caps |
| "Anti-proxy detection is fragile" | §4.1 — Multi-Signal Detection (Hardened) | Egress bytes, endpoint novelty, call graph, I/O fingerprints — 2+ signals trigger review |

> **Rule for reviewers:** If your critique is in this table, read the vision spec section first. If your critique is NOT in this table, it's a genuine gap — raise it.

---

## 13. Pending Artifacts (Required Before Build)

These artifacts don't exist yet but are required to move from "plan" to "buildable." They are not code — they are design documents that must be produced before Phase 0 begins or during its first week.

| Artifact | Description | Blocks |
|---|---|---|
| **Ledger v0 Schema** | PostgreSQL DDL for all 18 event types, partitioning strategy, hash-chain columns, idempotency key index | Phase 0 |
| **Threat Model + Attack Playbooks** | Prompt injection paths, approval phishing, supply chain compromise, data exfil via legitimate channels, verifier corruption | Phase 1 |
| **Key Management Design** | KMS/HSM strategy, cryptographic shredding mechanism (which keys, rotation, per-tenant isolation), incident vs ops keys | Phase 2 |
| **Build & Supply-Chain Pipeline** | SBOM (CycloneDX/SPDX), SLSA posture, signing flow for OCI artifacts (Wasm + containers), vulnerability scanning gates | Phase 2 |
| **Reference Set Governance** | How allowlists are authored, versioned, approved, and served to Packs — covers financial, domain, recipient, and preference types | Phase 1 |
| **Operational Runbooks** | Janitor degraded mode, verifier circuit breaker procedures, Emergency Stop + recovery, PG → CRDB migration playbook | Phase 3 |
| **First Pack Spec (email_triage)** | Exact skills, verifiers (orthogonal path), outcome contract, taint rules, approval UX, step classifications, reference sets consumed | Phase 0 |

> **Rule:** No Phase starts until its blocking artifacts exist. The First Pack Spec is the "steel thread" — if you can't fully specify one Pack, the system isn't concrete enough to build.
