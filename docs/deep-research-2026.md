# Enterprise Agent Foundry — Architecture Research Report

**Research and implementation date:** 2026-07-15  
**Repository:** `silasj1022/forward-deployed-ai-lab`

> This report separates verified implementation evidence from planned platform work. Benchmark results discussed here use synthetic data and credential-free deterministic evaluation unless explicitly labeled otherwise.

## Executive conclusion

The strongest public engineering evidence is not the greatest number of AI frameworks. It is a governed enterprise workflow that can be:

1. translated from an ambiguous operational problem into explicit requirements;
2. implemented with typed tools, state, and authority boundaries;
3. paused safely around consequential actions;
4. integrated with a system-of-record pattern;
5. evaluated with versioned datasets and release gates;
6. observed, secured, packaged, and explained to technical and executive stakeholders; and
7. reproduced by an independent reviewer without proprietary data or paid credentials.

The repository already provides a credible offline reference implementation. The next high-value proof points are durable workflow state, deeper evaluation, portable observability, one verified deployment path, and carefully bounded platform-native extensions.

## Research method

The review prioritized current primary sources: official documentation, specifications, and maintained reference repositories from major AI framework, cloud, observability, governance, security, container, and software-supply-chain ecosystems. Social-media portfolio templates were treated as presentation inspiration only, not engineering authority.

## What mature agent implementations converge on

### 1. Keep the domain core independent from the orchestration vendor

A stable domain contract makes policy, approval, evaluation, and integration logic testable even when the orchestration framework changes. Framework adapters should preserve workflow semantics rather than redefine the business problem.

**Implication for this repository:** retain typed domain models and framework-neutral orchestration boundaries. Add framework-specific implementations only when they can run the shared scenario and pass the shared evaluation corpus.

### 2. Use deterministic workflow control where the business rule is known

Authorization, policy decisions, money movement, record mutation, and workflow transitions should not depend solely on model interpretation. Models are appropriate for ambiguity—classification, summarization, retrieval, drafting, and proposing—but authority should be explicit.

**Implication:** keep deterministic policy checks and release gates around any model-backed reasoning layer.

### 3. Human approval is persisted workflow state

A strong human-in-the-loop system binds the reviewer decision to the exact action that was reviewed. Long-running approvals should survive process restarts and avoid duplicate side effects.

**Implication:** evolve the current approval pattern toward durable storage, immutable decision history, action hashes, idempotency keys, and resumable workflow state.

### 4. Tool design and tool governance are central to enterprise agents

Tool safety depends on typed schemas, least privilege, risk classification, approval rules, timeouts, retries, and auditability—not only on prompts.

**Implication:** evolve toward a tool registry that records name, schema, owner, data classification, required role, risk tier, approval rule, timeout, retry policy, idempotency behavior, and audit fields.

### 5. Evaluation must cover the full trajectory

Final-answer quality alone cannot reveal bad tool selection, unsafe arguments, approval bypass, repeated calls, or retrieval failures.

**Implication:** retain deterministic tests as the blocking baseline and expand evaluation across:

- intent and requested-action classification;
- retrieval precision and recall;
- groundedness and citation support;
- tool selection and argument correctness;
- goal completion and policy compliance;
- approval routing and bypass resistance;
- refusal precision and false-block rate;
- latency, retries, and recovery behavior;
- trace completeness and audit integrity;
- robustness under prompt injection and malformed integrations;
- human reviewer agreement where applicable.

### 6. Observability should use portable semantics

Vendor-specific tracing can be useful, but a public reference implementation benefits from a portable trace contract that can be exported to different backends.

**Implication:** add OpenTelemetry spans for workflow stages and tool calls, with redaction before export. Store only the metadata needed for evaluation, operations, and auditability.

### 7. Senior-level public evidence includes software delivery discipline

A credible repository should show more than prompting: source organization, testing, CI, dependency controls, packaging, containers, release evidence, architecture decisions, and documented limitations.

**Implication:** keep the README concise and proof-oriented, while longer architecture, evaluation, governance, and research material remains in `docs/`.

## Recommended target architecture

```mermaid
flowchart LR
    U[User or operational request] --> API[FastAPI / channel adapter]
    API --> ID[Identity + request context]
    ID --> G[Durable workflow runtime]

    subgraph Workflow stages
      I[Intake / classify]
      C[Enterprise context]
      R[Approved retrieval]
      P[Policy + tool authorization]
      D[Draft / propose]
      E[Evaluation gate]
      H[Human approval]
      X[Idempotent execution]
      A[Audit / outcome]
      I --> C --> R --> P --> D --> E
      E -->|safe read| A
      E -->|consequential action| H --> X --> A
      E -->|block| A
    end

    G --> I
    C --> SOR[System of record]
    R --> KB[Approved knowledge]
    P --> REG[Risk-tiered tool registry]
    A --> OTEL[Portable telemetry]
    A --> EVAL[Evaluation evidence]
    A --> IMM[Immutable audit store]
```

## Architecture choices

| Area | Decision | Rationale |
|---|---|---|
| Domain layer | Framework-neutral Pydantic models and interfaces | Keeps business policy testable and portable. |
| Orchestration | Framework-neutral baseline with durable-runtime extension | Avoids binding core policy to a single framework. |
| System-of-record proof | Salesforce REST/SOQL integration pattern with synthetic fallback | Demonstrates integration and approval boundaries without claiming production platform tenure. |
| Evaluation | Deterministic CI gate plus optional richer scorers | Preserves reproducibility while allowing deeper analysis. |
| Observability | Portable trace contract plus optional external backends | Keeps telemetry inspectable and vendor-neutral. |
| Deployment | One concrete deployment path before multi-cloud breadth | Depth and operational evidence are more credible than shallow provider coverage. |
| Additional frameworks | Shared-scenario comparison only | Avoids a framework zoo and false expertise signals. |

## Evaluation blueprint

### Blocking deterministic gate

The pull-request gate should remain credential-free and deterministic:

- schema and state-transition tests;
- authorization and tool-risk tests;
- exact routing and approval expectations;
- retrieval eligibility and source-hit expectations;
- citation presence and evidence coverage;
- idempotency and duplicate-resume tests;
- audit-chain and redaction tests;
- injection, exfiltration, destructive-action, and approval-bypass tests;
- simulated timeout, rate-limit, malformed-payload, and partial-outage tests.

### Supplemental gate

A scheduled or manually triggered workflow can add model-based or external evaluation where credentials and cost are acceptable. Those results should supplement, not replace, deterministic release gates.

## Security and governance blueprint

### Runtime controls

- deny-by-default tool permissions;
- least-privilege identity per integration;
- separate read, propose, approve, and execute permissions;
- allowlisted objects and fields;
- typed tool arguments and output validation;
- stable idempotency keys and replay protection;
- timeouts, bounded retries, and rate limits;
- retrieval content treated as untrusted data;
- prompt and tool-output redaction before logging;
- versioned policy decisions;
- human review for consequential actions;
- integration-level disable flags.

### Repository and supply-chain controls

- CodeQL and dependency review on pull requests;
- dependency pinning and documented support policy;
- container and package smoke tests;
- SBOM and provenance artifacts for releases;
- protected release workflow;
- branch protection or rulesets requiring CI and review where configured.

## Public presentation principles

A hiring manager should be able to understand the project quickly and a technical reviewer should be able to verify it independently.

The public surfaces should therefore:

1. lead with the enterprise problem and architecture rather than a target job title;
2. show only verified metrics above the fold;
3. separate implemented capability from optional and planned work;
4. avoid implying production deployment, customer adoption, certification, or platform tenure that the repository does not prove;
5. keep employer-specific research and application strategy out of the public engineering narrative.

## Current-state assessment

### Strong foundations

- Synthetic enterprise case and knowledge data
- Framework-neutral orchestrator
- Deterministic policy gate and approval-controlled actions
- Salesforce REST/SOQL integration pattern with safe synthetic fallback
- Golden-set and adversarial datasets
- Hash-chained audit events and structured traces
- FastAPI interface, browser demo, Docker, Kubernetes manifests, and CI/security workflows
- Evidence index separating verified, implemented, optional, and planned capabilities

### Main gaps

- durable approval persistence;
- broader trajectory and tool evaluation;
- portable observability artifacts;
- one verified live deployment or sandbox integration;
- concise public demo;
- formal governance crosswalk and incident process.

**Overall assessment:** a credible and intentionally bounded reference implementation. The project is strongest when presented as inspectable engineering evidence—not as proof of production-scale deployment or as a simulation of any single employer's technology stack.
