# Agent Framework Strategy

## Objective

Demonstrate architectural judgment, portability, and evidence-driven framework selection without maintaining unrelated applications or presenting package names as professional experience.

## Stable domain contract

Every implementation must consume and emit the same concepts:

- `WorkflowRequest`
- `WorkflowState`
- `PolicyDecision`
- `RetrievedEvidence`
- `ProposedAction`
- `ApprovalRecord`
- `ToolExecution`
- `EvaluationEvent`
- `AuditEvent`

The shared contract owns the business behavior. Framework adapters own execution semantics only.

## Priority lanes

| Framework/platform | Why it belongs | Required proof before calling it verified |
|---|---|---|
| Salesforce REST/SOQL | Demonstrates enterprise system-of-record integration with explicit authority boundaries | authenticated read path, proposal flow, approval-controlled write, failure handling, synthetic fallback |
| Salesforce Agentforce SDK | Provides a platform-native extension path for Salesforce-centered workflows | modular agent definition, prompt template, field mapping, validation deployment, approval-controlled action |
| LangGraph | Durable state, checkpointing, interrupts, and explicit workflow control | pause/resume test, persistent thread, idempotent approval path |
| OpenAI Agents SDK | Tools, handoffs, guardrails, tracing, MCP, and human approval patterns | tool guardrails, traced run, handoff test, workflow evaluation |
| Microsoft Agent Framework | Enterprise workflows, middleware, telemetry, checkpointing, and HITL | graph workflow, middleware, HITL, OpenTelemetry trace |
| Google ADK | Provider and cloud portability plus workflow and interoperability patterns | shared-scenario adapter and benchmark |
| CrewAI, AutoGen, Semantic Kernel | Useful for bounded comparison or migration discussion | one shared-scenario comparison or migration note |

## Guardrail against a framework zoo

A framework is not added because it is popular or appears in a job description. It is added only when:

1. it implements the same enterprise scenario;
2. it uses the shared synthetic data;
3. it honors the same authority boundary;
4. it passes the same deterministic tests;
5. it emits compatible traces or evidence;
6. its differences are documented in an ADR.

## Comparison dimensions

- workflow clarity;
- durability and recovery;
- human-in-the-loop semantics;
- tool safety controls;
- memory and state handling;
- provider portability;
- observability;
- evaluation integration;
- deployment model;
- code size and cognitive load;
- latency and cost;
- operational failure modes.

No framework receives a universal "best" label. Recommendations remain use-case-specific, and implementation claims are separated from planned research lanes.
