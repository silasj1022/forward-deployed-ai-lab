# Agent Framework Comparison Scorecard

This is a decision framework, not a universal ranking. Each implementation should use the same enterprise scenario, domain contract, authority boundary, synthetic data, and evaluation set.

| Criterion | Salesforce Agentforce | LangGraph | OpenAI Agents SDK | Microsoft Agent Framework | Google ADK |
|---|---|---|---|---|---|
| System-of-record integration | Native Salesforce advantage | Connector-defined | Connector-defined | Connector-defined | Connector-defined |
| Durable state / recovery | Platform-dependent validation required | Strong explicit checkpointing | Sessions/HITL; adapter proof required | Strong workflow/checkpointing focus | Workflow/session proof required |
| Human-in-the-loop | Platform action controls | Interrupt/pause-resume model | Built-in HITL mechanisms | Workflow HITL and checkpointing | Supported; adapter proof required |
| Tool guardrails | Platform action design | Application-defined | First-class guardrails | Middleware and application controls | Application/plugin controls |
| Tracing / observability | Salesforce platform tooling | LangSmith/OTel integration path | Built-in tracing | OpenTelemetry integration | Evaluation/observability tooling |
| MCP / interoperability | SDK MCP server | MCP integrations | MCP tools | MCP ecosystem integration | MCP and A2A |
| Provider portability | Salesforce platform model choices | High | Provider-agnostic SDK path | High | High |
| Best use in this project | Salesforce-native extension | Durable workflow control | Compact tools/guardrails comparison | Microsoft/Azure workflow comparison | Later portability comparison |

## Selection guidance

- Choose **Agentforce** when Salesforce-native data, actions, deployment, and workflow controls are central.
- Choose **LangGraph** when explicit durable state, recovery, and human interruption are the dominant concerns.
- Choose **OpenAI Agents SDK** when a compact tools, handoffs, guardrails, tracing, and approval implementation is valuable.
- Choose **Microsoft Agent Framework** when Microsoft/Azure integration, middleware, telemetry, and production workflow patterns dominate.
- Choose **Google ADK** when Google Cloud portability, A2A, or ADK deployment patterns justify a separate implementation.

A framework earns a verified implementation only after it passes the shared deterministic gate and emits comparable evidence. Merely declaring a dependency or roadmap item is not treated as implementation proof.
