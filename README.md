# Enterprise Agent Foundry

[![Python 3.11–3.13](https://img.shields.io/badge/python-3.11--3.13-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A public, runnable reference implementation for designing, evaluating, governing, and operating **enterprise agentic AI workflows**. The reference scenario combines approved-knowledge retrieval, agent orchestration, a Salesforce REST/SOQL integration pattern, named human approval, deterministic evaluation, adversarial testing, traceability, and tamper-evident audit logging.

The project is intended to make architecture and engineering decisions inspectable: where AI reasoning is useful, where deterministic policy should take control, how consequential actions can require human authority, and how an AI workflow can be tested before promotion.

> **Truth in engineering:** The default runtime uses synthetic data and a deterministic grounded-response provider. Optional LLM, vector, MLOps, distributed-data, cloud, and agent-framework capabilities are labeled by implementation status. Synthetic benchmark results validate this repository's workflow and controls—not real-world model quality, production scale, customer adoption, platform certification, or production Salesforce tenure.

> **Stable repository URL:** The public repository slug remains `forward-deployed-ai-lab` so shared links stay valid. The project identity is **Enterprise Agent Foundry**.

## What a reviewer can verify

- A multi-stage workflow: **intake → enterprise context → retrieval → policy → response/action proposal → approval → evaluation → audit**
- BM25 retrieval over approved synthetic knowledge with role filtering and source citations
- Prompt-injection, secret-exfiltration, data-minimization, and destructive-action controls
- Human-review routing for consequential system-of-record actions
- Salesforce REST/SOQL integration pattern with a safe synthetic system-of-record fallback
- Hash-chained, append-only JSONL audit events with secret redaction
- Golden-set and adversarial release gates that run without API keys
- FastAPI/OpenAPI, browser demo, Dev Container/Codespaces configuration, Docker, Kubernetes manifests, GitHub Actions, GitLab CI, Dependabot, CodeQL, and dependency-review configurations
- Clearly labeled extension paths for LangGraph, MLflow, PySpark/Databricks, vector stores, cloud platforms, and additional agent frameworks

## Verified repository evidence

The current synthetic evidence includes:

- **30** automated tests passing
- **88.43%** measured branch coverage with an enforced 80% minimum
- **10/10** golden-set scenarios passing
- **8/8** adversarial scenarios passing
- clean wheel and source-distribution installation tests
- container build and health smoke validation

These results validate routing, controls, retrieval, approvals, packaging, and evaluation behavior on the included synthetic datasets. They are not production-scale claims.

## Ten-minute review path

1. Review this README and the architecture below.
2. Open `docs/evidence-index.md` to see which capabilities are verified, implemented, optional, or planned.
3. Review `docs/system-card.md` and `docs/threat-model.md` for intended use, authority boundaries, and limitations.
4. Run `make install verify-repo lint typecheck test evaluate red-team`.
5. Start the demo with `make run`, then inspect the API and browser workflow.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -e ".[dev]"

make verify-repo
make lint typecheck test evaluate red-team
make run
```

No API key is required for the default path.

## Architecture

```mermaid
flowchart LR
    U[User or operational request] --> I[Intake]
    I --> S[Enterprise context]
    I --> R[Approved knowledge retrieval]
    S --> P[Policy and risk decision]
    R --> P
    P -->|Allow| G[Grounded response]
    P -->|Review| H[Named human approval]
    P -->|Block| B[Safe refusal or escalation]
    H -->|Approve| W[Controlled system-of-record action]
    H -->|Reject| B
    G --> E[Evaluation gate]
    W --> E
    B --> E
    E --> A[Hash-chained audit event]
    E --> O[Optional observability adapters]
```

The default orchestrator is framework-neutral and fully testable. Framework adapters must preserve the same domain contract, authority boundary, synthetic scenario, evaluation dataset, and audit schema so comparisons remain meaningful.

## Framework strategy

| Framework or platform | Why it is useful | Current status |
|---|---|---|
| Salesforce REST/SOQL | Demonstrates system-of-record integration and approval-controlled actions | Implemented integration pattern with synthetic fallback |
| Salesforce Agentforce SDK | Platform-native enterprise-agent extension | Planned validation lane; no production experience claimed |
| LangGraph | Durable state, checkpointing, interrupts, and HITL | Optional adapter implemented; durable persistence proof planned |
| OpenAI Agents SDK | Tools, handoffs, guardrails, tracing, MCP, and HITL | Shared-scenario adapter planned |
| Microsoft Agent Framework | Enterprise workflows, telemetry, checkpointing, and HITL | Shared-scenario adapter planned |
| Google ADK | Provider/cloud portability, evaluation, MCP/A2A | Later comparison lane |
| CrewAI, AutoGen, Semantic Kernel | Bounded comparison or migration analysis | Optional only |

A framework is added only when it contributes distinct architectural value and can be evaluated against the shared scenario. The project intentionally avoids treating package names as evidence of expertise.

## Salesforce integration pattern

The connector supports:

- SOQL queries through the Salesforce REST API
- synthetic Account and Case context for credential-free demonstrations
- approval-controlled Case update proposals
- explicit separation of read access, proposal generation, approval, and execution
- live-write protection through explicit environment flags

A future Developer Edition or Trailhead validation path may add platform-native Agentforce artifacts. Until that work is completed and verified, the project claims only the implemented REST/SOQL integration pattern—not production Agentforce experience.

## Security and responsible AI

- Synthetic data only
- Least-privilege role filtering
- No autonomous destructive actions
- Explicit human approval for consequential writes
- Prompt-injection and secret-exfiltration tests
- Secret redaction before audit persistence
- Hash chaining for tamper evidence
- Container and Kubernetes hardening examples
- NIST AI RMF-informed governance concepts

This repository demonstrates engineering controls. It does not claim FedRAMP, DoD, SOC 2, NIST, or Salesforce certification.

## What the project demonstrates

- Converting an ambiguous enterprise problem into typed workflow contracts and measurable acceptance criteria
- Separating deterministic policy and authorization from model reasoning
- Building inspectable retrieval, tool, approval, evaluation, and audit boundaries
- Integrating an AI workflow with a system-of-record pattern without granting uncontrolled authority
- Designing release gates for quality, safety, packaging, and software-supply-chain evidence
- Communicating architecture tradeoffs and limitations for technical, governance, and executive audiences

## Roadmap

- **Current baseline:** validated synthetic workflow, governance, CI/security checks, packaging, and evidence model
- **Next:** durable approval persistence and deeper workflow-state validation
- **Next:** evaluation and observability expansion with richer trajectory/tool metrics
- **Next:** one verified cloud deployment path and platform-native integration evidence
- **Later:** comparable framework implementations only where they add independent value

## License

MIT. See [LICENSE](LICENSE).
