# Deep Research Roadmap: Governed Enterprise Agentic AI

**Research date:** 2026-07-15  
**Portfolio principle:** demonstrate verifiable delivery evidence, not a catalog of package names or employer-specific keywords.

## Executive conclusion

The strongest public engineering portfolio is one coherent enterprise use case implemented through a stable domain contract, with frameworks and cloud providers treated as replaceable adapters. The repository should prove five things:

1. **Problem framing:** convert an ambiguous enterprise problem into an explicit workflow, authority boundary, and measurable acceptance criteria.
2. **Hands-on delivery:** implement retrieval, tools, orchestration, approval, integration, evaluation, observability, and deployment patterns.
3. **Production judgment:** show where deterministic software is preferable to agent reasoning and where human approval is mandatory.
4. **Risk management:** provide threat models, pre-deployment tests, traceability, incident handling, and honest limitations.
5. **Executive communication:** make the architecture understandable quickly without hiding technical depth.

The research does **not** support turning the repository into a framework zoo. The project should remain small enough to inspect and deep enough to prove software-engineering judgment.

## Review paths

The repository should serve four audiences without forcing each audience to read everything:

| Audience | Time budget | Evidence surface |
|---|---:|---|
| Recruiter / hiring manager | 5–10 minutes | README, architecture, verified results, reviewer guide |
| Engineer | 20–45 minutes | one-command environment, source layout, tests, API contract, failure handling |
| Architect | 30–60 minutes | ADRs, data flow, trust boundaries, state model, tradeoffs, scaling path |
| Security / governance reviewer | 30–60 minutes | system card, threat model, approval boundaries, eval report, incident process |

## Architecture principles

### 1. Keep the domain core framework-neutral

The core workflow owns:

- domain state and data contracts;
- authorization and approval rules;
- retrieval and evidence objects;
- tool interfaces;
- evaluation events;
- audit and trace schemas.

Framework adapters should translate this contract into platform-specific execution semantics. This allows fair comparison without rewriting the business problem.

### 2. Use deterministic controls where rules are known

Policy decisions, authorization, record mutation, workflow transitions, and release gates should be deterministic or policy-driven. Model reasoning can classify, summarize, retrieve, draft, or propose, but it should not silently define its own authority.

### 3. Persist human approval as workflow state

A production-grade approval pattern should bind reviewer identity, exact proposed action, action hash, policy version, and decision time. Side effects must be idempotent and safe to retry.

### 4. Treat tool governance as a first-class subsystem

A mature tool registry should contain tool name, schema, owner, data classification, required role, risk tier, approval rule, timeout, retry policy, idempotency behavior, and audit fields.

### 5. Evaluate the workflow, not only the final text

A credible evaluation system needs multiple metric families:

- deterministic workflow gates;
- retrieval and response quality;
- tool and trajectory behavior;
- operational quality;
- human and safety quality.

The checked-in deterministic benchmark should remain the blocking baseline. Model-based judges can be supplemental because they add cost and variance.

## Current strengths

- Synthetic enterprise case and knowledge data
- Framework-neutral orchestrator
- Deterministic policy gate and approval-controlled actions
- Salesforce REST/SOQL integration pattern with safe synthetic fallback
- Golden-set and adversarial datasets
- Hash-chained audit events and structured traces
- FastAPI interface, browser demo, Docker, Kubernetes manifests, GitHub Actions, and GitLab CI configurations
- Honest technology matrix distinguishing verified, implemented, optional, and planned capabilities

## Current gaps

1. Durable approval persistence and recovery
2. Broader trajectory, tool, retrieval, and human-review metrics
3. Public observability evidence through OpenTelemetry and/or MLflow
4. One verified live integration or cloud deployment path
5. Platform-native integrations only where they provide real independent evidence
6. Short demo and architecture walkthrough for non-technical reviewers

## Prioritized delivery plan

### P0 — Preserve reproducibility and claim accuracy

**Exit criteria**

- All required files are present in GitHub.
- Repository verification succeeds on a fresh checkout.
- CI is green on supported Python versions.
- Evaluation and red-team reports remain reproducible.
- README claims match generated artifacts.
- A clean environment can install, test, evaluate, and start the app.
- Public copy distinguishes portfolio evidence from employment history and production experience.

### P1 — Durable approval and recovery

**Deliverables**

- persistent approval store;
- stable workflow/thread identifier;
- replay-safe resume path;
- action-bound approval record;
- immutable decision history;
- failure and retry tests.

### P1 — Evaluation and observability expansion

**Deliverables**

- failure taxonomy;
- citation precision and recall;
- tool-call and trajectory metrics;
- latency, retry, and recovery metrics;
- OpenTelemetry spans;
- optional MLflow evaluation evidence;
- human-review feedback schema.

### P1 — Security and governance evidence pack

**Deliverables**

- system card and authority-boundary table;
- NIST AI RMF / GenAI Profile crosswalk;
- OWASP-informed threat mapping;
- pre-deployment test report;
- incident response playbook;
- data provenance and retention statement;
- dependency review, SBOM, and provenance evidence.

### P2 — One verified deployment path

Publish one concrete, monitored deployment or sandbox integration before adding multiple cloud folders. Depth and operational evidence are more credible than shallow breadth.

### P2 — Comparable framework implementations

Implement the same scenario and shared evaluation corpus only when a framework creates independent architectural evidence. Compare workflow clarity, durability, approval semantics, observability, provider portability, code size, testability, latency, and operational burden.

### P3 — Public research and professional visibility

- publish a concise technical architecture paper;
- publish a benchmark methodology note;
- add a short recorded walkthrough;
- maintain citation and release metadata;
- keep the GitHub profile focused on completed and inspectable evidence.

## Decision rules

- Add a framework only when it implements the shared scenario and passes the shared benchmark.
- Add a technology to the CV only after there is public code, a test, or a validated deployment artifact.
- Prefer deterministic code for fixed business rules and agent reasoning for ambiguity.
- Require attributable human approval for consequential writes.
- Never expose live customer, student, government, employer, or proprietary data.
- Treat every benchmark as scoped evidence, not a production-scale claim.
- Keep public positioning capability-driven rather than tailored to a specific requisition.
