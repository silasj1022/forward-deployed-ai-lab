# GitHub Portfolio and Discoverability Strategy

## Profile surface

Maintain the public profile repository `silasj1022/silasj1022` with a concise root `README.md` focused on durable capabilities rather than a specific employer or requisition.

The profile README should contain:

- one-sentence positioning statement;
- target domains: applied AI architecture, enterprise data platforms, responsible AI, education technology, and modernization;
- a featured-project section;
- architecture and evaluation specialties;
- links to LinkedIn, CV, and inspectable project evidence;
- a short "current engineering focus" section that distinguishes active work from completed and verified capabilities.

Pin this repository as a featured engineering project alongside other independently useful work.

## Repository metadata

Recommended description:

> Auditable enterprise agentic AI reference implementation with RAG, system-of-record integration, human approval, evaluation, red-team testing, and governed delivery patterns.

Recommended topics should reflect implemented capability first:

- `agentic-ai`
- `enterprise-ai`
- `rag`
- `salesforce`
- `human-in-the-loop`
- `llm-evaluation`
- `responsible-ai`
- `ai-governance`
- `fastapi`
- `python`
- `ci-cd`
- `security-testing`

Add framework-specific topics only after a meaningful implementation exists. Avoid using a roadmap dependency as if it were completed expertise.

## Hiring-manager presentation

The top of the README should answer, without scrolling far:

1. What enterprise problem does this reference implementation explore?
2. What can a reviewer run without credentials?
3. What is verified versus implemented versus planned?
4. What evidence exists?
5. Where are the architecture, limitations, and demo path?

Add only when ready:

- a short demo video or GIF;
- a static social-preview image;
- a green CI badge tied to current workflows;
- a release badge only after a verified release or prerelease exists;
- a concise architecture image;
- an evidence index linking claims to code, tests, and results.

## Reproducibility

- Dev Container and Codespaces support.
- `make install verify-repo lint typecheck test evaluate red-team`.
- generated release notes;
- release artifacts containing evaluation reports where configured;
- resolved CycloneDX SBOM, SHA256 checksums, clean-install tests, and artifact provenance for distributions.

Do not describe release automation as complete until the publication workflow itself has been exercised successfully.

## Research visibility

Use GitHub Releases and `CITATION.cff` for stable references. Publish architecture notes under `docs/` and ensure each benchmark identifies its version, dataset, method, limitations, and corresponding code baseline.

## Public-positioning rules

- Lead with problems solved and architecture decisions, not target employers.
- Keep portfolio evidence separate from professional employment history.
- Do not imply production deployment, customer adoption, platform certification, or tenure that the repository cannot prove.
- Prefer a smaller set of verified capabilities over a longer list of planned tools.
- Treat synthetic benchmark results as scoped engineering evidence.

## Ready-to-use assets

- Repository settings: `docs/repository-settings-checklist.md`
- Profile README draft: `docs/profile-readme-draft.md`
- Evidence map: `docs/evidence-index.md`
- Release validation: `docs/validation-report.md`
- Publication process: `docs/publishing.md`
