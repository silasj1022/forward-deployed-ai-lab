# Reviewer and Hiring-Manager Guide

## What this project demonstrates

This repository is not a collection of screenshots or package names. A reviewer can run the workflow, inspect the source, reproduce the synthetic evaluation reports, and see where deterministic policy and named human approval constrain consequential actions.

The goal is to make engineering judgment inspectable: how the system separates retrieval, reasoning, policy, approval, execution, evaluation, and auditability.

## Five-minute scan

1. Read the top of `README.md` and the architecture diagram.
2. Open `docs/evidence-index.md` to distinguish verified, implemented, optional, and planned work.
3. Review `docs/case-study-salesforce.md` for an enterprise system-of-record integration pattern.
4. Review `docs/case-study-regulated-ai.md` for a regulated-environment architecture pattern.
5. Review `docs/system-card.md` for intended use, authority boundaries, and limitations.

## Ten-to-thirty-minute technical review

1. Inspect `src/forward_deployed_ai_lab/agents/orchestrator.py` for end-to-end workflow ownership.
2. Inspect `tools/policy.py`, `tools/salesforce.py`, and `tools/approvals.py` for governance and integration boundaries.
3. Inspect `evaluation/benchmark.py`, `data/eval/golden_set.json`, and `data/red_team/prompts.json` for measurable gates.
4. Inspect `observability/audit.py` and `observability/tracing.py` for evidence and traceability.
5. Inspect `.github/workflows/`, `Dockerfile`, `.devcontainer/`, and `infra/kubernetes/` for delivery discipline.
6. Run the UI and submit the built-in safe read, approval-gated action, and prompt-injection scenarios.

## Architecture review

- `docs/architecture.md`
- `docs/adr/`
- `docs/framework-strategy.md`
- `docs/framework-comparison-scorecard.md`
- `docs/evaluation-strategy.md`
- `docs/threat-model.md`
- `docs/system-card.md`

## Interview discussion prompts

- Why keep deterministic policy and evaluation gates even when LLM adapters are available?
- Where should policy checks happen relative to retrieval, generation, approval, and execution?
- How should a system-of-record integration separate read, proposal, approval, and execution permissions?
- Which evaluation metrics should block a release, and which should alert?
- How should interrupted workflows and reviewer decisions be persisted and recovered?
- What evidence is sufficient before moving a capability from planned to implemented to verified?
- How would the architecture change for disconnected, zero-trust, or otherwise sensitive environments?

## Honest limitations

- The benchmark is synthetic and intentionally small.
- The default response provider is deterministic rather than a production LLM deployment.
- Durable approval persistence, broader model-based evaluation, live cloud deployment, and some framework adapters remain optional or planned.
- The Salesforce REST path is an integration pattern with credential-gated live mode; production Salesforce or Agentforce tenure is not claimed by this repository.
- No compliance certification or production scale is claimed.
- Repository evidence should be read together with the professional CV; portfolio code does not replace employment history.
