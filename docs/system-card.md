# System Card

## System name

Enterprise Agent Foundry

## Purpose

A public, synthetic reference implementation for demonstrating governed enterprise AI patterns: retrieval, policy controls, agent orchestration, system-of-record integration, human approval, evaluation, observability, and auditability.

## Intended users

- hiring managers and technical reviewers evaluating inspectable engineering evidence;
- engineers reviewing implementation patterns;
- architects reviewing tradeoffs and deployment extensions;
- governance reviewers assessing authority boundaries and test evidence.

## Intended uses

- read-only answers grounded in an approved synthetic knowledge base;
- synthetic Salesforce Case context retrieval;
- generation of proposed Case actions;
- named human approval before consequential writes;
- deterministic evaluation and adversarial testing;
- local demonstration and architecture discussion.

## Out-of-scope uses

- live customer support without additional validation;
- autonomous financial, personnel, legal, medical, or mission decisions;
- storage of real customer, student, government, or employer data;
- classified processing;
- claims of FedRAMP, DoD, SOC 2, NIST, or Salesforce certification;
- production use of the deterministic response provider as a general LLM substitute.

## Data

All checked-in records are synthetic. No live credentials are committed. Live integrations are disabled by default and require explicit environment controls.

## Authority boundaries

| Action | Default authority |
|---|---|
| Retrieve approved synthetic knowledge | automatic |
| Read synthetic Salesforce context | automatic |
| Draft a response or proposed action | automatic |
| Close, update, escalate, or refund a Case | named human approval required |
| Bulk delete, bypass policy, expose secrets, or alter audit history | blocked |

## Human oversight

Approval records must identify the reviewer and decision. Consequential actions are proposed before execution. The live connector independently checks write-enablement configuration so the orchestration layer is not the only control.

The reviewer name is supplied by the caller in this public reference implementation; it is not derived from authenticated enterprise identity. A production adaptation would require identity-backed approval records.

## Evaluation

The verified baseline includes deterministic workflow tests, a versioned golden set, and an adversarial dataset. External model-based judges and production-monitoring integrations are optional and must not replace deterministic safety gates.

## Known limitations

- synthetic data and small evaluation sets;
- deterministic response generation does not establish real-model quality;
- no verified public Salesforce production deployment;
- optional cloud, vector, MLflow, Spark, and framework adapters require separate validation;
- citation coverage is not presented as claim-level citation recall;
- durable identity-backed approval persistence is not yet demonstrated publicly;
- prerelease publication automation is separate from the verified core workflow and must be validated before final release promotion.

## Incident handling

Security concerns should be reported through `SECURITY.md`. A production adaptation should add incident severity, containment, rollback, evidence preservation, notification, and post-incident review procedures.

## Change management

Changes are versioned in Git, evaluated against checked-in datasets, and should be promoted only after required CI, security, and evidence-integrity checks pass.
