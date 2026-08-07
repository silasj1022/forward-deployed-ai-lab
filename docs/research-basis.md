# Research and Reference Basis

**Research baseline:** 2026-07-15

The architecture and implementation were shaped by current official documentation and maintained reference repositories. Social-media project templates were treated only as layout inspiration, not as authority for architecture, security, evaluation, or platform claims.

## Research method

The research prioritized:

1. official product documentation;
2. maintained first-party GitHub repositories and samples;
3. current risk and governance publications;
4. reproducible repository and software-supply-chain guidance;
5. enterprise integration, evaluation, observability, and governance capabilities that are broadly useful across regulated environments.

Claims that can change over time—framework positioning, action versions, SDK capabilities, evaluation interfaces, and governance updates—must be rechecked before a major release.

## Agent architecture and orchestration

### Salesforce Agentforce and REST APIs

Salesforce provides both system-of-record APIs and platform-native agent capabilities. In this repository, the verified public evidence is the REST/SOQL integration pattern plus synthetic fallback and approval boundaries. Agentforce remains a separate validation lane until platform-native artifacts are implemented and tested.

- https://github.com/salesforce/agent-sdk
- https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_rest.htm

### LangGraph

LangGraph is a low-level framework for long-running, stateful agents. Its documented concerns—durable execution, persistence, interrupts, memory, and human-in-the-loop control—map directly to the repository's approval-gated workflow.

- https://github.com/langchain-ai/langgraph
- https://docs.langchain.com/oss/python/langgraph/persistence
- https://docs.langchain.com/oss/python/langgraph/interrupts
- https://docs.langchain.com/oss/python/langgraph/application-structure

### OpenAI Agents SDK

The OpenAI Agents SDK uses a small set of primitives including agents, tools, handoffs, guardrails, sessions, human-in-the-loop workflows, and tracing. It is treated as a comparison and extension path rather than evidence of implementation until a shared-scenario adapter is verified.

- https://github.com/openai/openai-agents-python
- https://openai.github.io/openai-agents-python/
- https://openai.github.io/openai-agents-python/guardrails/
- https://openai.github.io/openai-agents-python/tracing/

### Microsoft Agent Framework

Microsoft Agent Framework is Microsoft's production-focused agent and workflow framework for Python and .NET. Its documented workflow, checkpointing, middleware, telemetry, provider-flexibility, and HITL features make it a relevant comparison lane for enterprise architectures.

- https://github.com/microsoft/agent-framework
- https://learn.microsoft.com/agent-framework/

### Google Agent Development Kit

Google ADK is retained as a portability comparison lane because its official materials cover agent composition, graph and multi-agent workflows, evaluation, observability, safety, deployment, MCP, A2A, and multiple model providers.

- https://google.github.io/adk-docs/

## Evaluation and observability

### Deterministic release gates

The default gate remains credential-free and deterministic so behavior can be reproduced in CI. LLM judges are supplemental rather than replacements for schema, policy, approval, tool, and audit contract tests.

### Ragas

Ragas documents metrics for retrieval and agent behavior, including context precision/recall, faithfulness, tool-call accuracy/F1, and agent-goal accuracy. Those metrics inform future evaluation expansion but are not presented as current verified output unless artifacts exist.

- https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/

### MLflow

MLflow provides evaluation datasets, scorers, traces, experiment comparisons, human feedback, and production monitoring. The repository includes an extension path and plans fuller evidence before making stronger MLOps claims.

- https://mlflow.org/docs/latest/ml/tracking/
- https://mlflow.org/docs/latest/genai/eval-monitor/

### OpenAI evaluation guidance

OpenAI's evaluation guidance emphasizes measuring behavior as models, prompts, or system components change.

- https://platform.openai.com/docs/guides/evals

### OpenTelemetry

OpenTelemetry's Generative AI semantic conventions inform the planned vendor-neutral trace schema for model, retrieval, tool, approval, and workflow stages.

- https://opentelemetry.io/docs/specs/semconv/gen-ai/

## Application and delivery structure

- FastAPI's multi-file guidance supports separation of routers, dependencies, schemas, and application setup.
- Pydantic Settings validates configuration and environment inputs.
- Docker's Python guidance informs the multi-stage, non-root container pattern.
- GitHub Actions guidance informs the CI matrix, dependency review, artifacts, and provenance workflow.

Official references:

- https://fastapi.tiangolo.com/tutorial/bigger-applications/
- https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- https://docs.docker.com/guides/python/
- https://docs.github.com/actions/tutorials/build-and-test-code/python
- https://github.com/actions/checkout
- https://github.com/actions/setup-python
- https://github.com/actions/upload-artifact
- https://github.com/actions/dependency-review-action
- https://github.com/actions/attest

## Governance and security

### NIST

NIST AI RMF 1.0 and the Generative AI Profile provide governance vocabulary and risk-treatment concepts used in the repository. These sources inform controls and documentation; they do not establish certification or formal conformance.

- https://www.nist.gov/itl/ai-risk-management-framework
- https://doi.org/10.6028/NIST.AI.600-1
- https://airc.nist.gov/airmf-resources/playbook/

### OWASP

OWASP's LLM and agentic security materials inform red-team categories such as prompt injection, sensitive-information disclosure, excessive agency, unsafe tool use, and control bypass.

- https://genai.owasp.org/llm-top-10/
- https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/

## Portfolio and supply-chain research

GitHub's official guidance informed the profile README, focused repository topics, Codespaces/Dev Container path, releases, dependency graph, SBOM planning, and artifact provenance. Public positioning is intentionally capability-driven rather than tailored to any one employer or requisition.

- https://docs.github.com/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme
- https://docs.github.com/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/pinning-items-to-your-profile
- https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics
- https://docs.github.com/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph
- https://docs.github.com/repositories/releasing-projects-on-github/about-releases
- https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds
