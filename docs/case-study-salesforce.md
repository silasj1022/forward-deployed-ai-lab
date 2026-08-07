# Case Study: Agentic Customer Operations with a Salesforce Integration Pattern

## Customer problem

A support organization wants faster case resolution using enterprise knowledge and AI, but it cannot permit an autonomous system to expose restricted data or change the system of record without approval.

## Delivered workflow

1. Validate the request, role, case ID, and intended action.
2. Retrieve synthetic Salesforce Case context.
3. Search approved knowledge and attach source-level citations.
4. Detect prompt injection, secrets, destructive actions, and insufficient evidence.
5. Draft a grounded response.
6. Convert consequential requests into proposed Salesforce Case changes.
7. Pause for a named human decision.
8. Execute an approved synthetic or credential-gated REST update.
9. Evaluate and append a tamper-evident audit event.

## Engineering behaviors demonstrated

- Enterprise problem decomposition
- Runnable proof of concept with synthetic data
- System-of-record integration and data-contract thinking
- Technical tradeoff explanation
- Guardrails and human approval
- Measurable evaluation and operational traceability
- Explicit separation of prototype evidence from production claims

## Extension to platform-native Salesforce capabilities

A future Salesforce-native implementation could replace or supplement the framework-neutral orchestration with platform-native agent actions while preserving the same approval, evaluation, and audit boundaries.

This repository currently demonstrates a REST/SOQL integration pattern with synthetic fallback. It does not claim production Agentforce deployment, Salesforce certification, customer adoption, or enterprise platform tenure based solely on this project.
