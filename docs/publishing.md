# Publishing Guide

The project belongs in the dedicated public repository `silasj1022/forward-deployed-ai-lab`. Do not embed it in an unrelated repository or preserve unrelated project history.

## Release-candidate publication path

Create a reviewed branch from current `main`; never replace published history:

```bash
git switch main
git pull --ff-only origin main
git switch -c agent/v1.0-release-candidate
git add .
git commit -m "Prepare Enterprise Agent Foundry release candidate"
git push -u origin agent/v1.0-release-candidate
```

When the remote repository already has an initialization commit, reconcile deliberately rather than force-pushing without review. Confirm the intended history and inspect the remote tree before replacing any branch reference.

## Required validation before describing the project on a CV

1. Confirm `.env`, credentials, real records, and private architecture are absent.
2. Run `make validate` and `make build` from a fresh virtual environment.
3. Confirm `pyproject.toml`, `requirements.txt`, `src/`, `tests/`, `data/`, `docs/`, and workflows are retrievable on GitHub.
4. Confirm GitHub Actions is green across the supported Python matrix.
5. Inspect the uploaded evaluation, red-team, and coverage artifacts.
6. Confirm the container-build job passes.
7. Confirm clean wheel and source-distribution installs, SBOM generation, checksums, and container health.
8. Apply the settings in `docs/repository-settings-checklist.md`.
9. Confirm public language distinguishes portfolio evidence from employment history and production experience.

Open a draft pull request. Do not describe an unreleased build as a final production release. After merge and prerelease publication, verify the release assets and provenance attestation produced by the release workflow.

## GitHub portfolio path

- Maintain the public profile README repository `silasj1022/silasj1022`.
- Pin `forward-deployed-ai-lab` as a featured engineering project.
- Use focused repository topics based on implemented capabilities rather than target employers.
- Add a social-preview image and short demo only after the UI and architecture are final.

## Public demo path

Keep the deterministic provider for the default public demo. Add provider or Salesforce credentials only through secrets management, never through committed files.

## Recommended public links

After release verification, link directly to:

- `docs/recruiter-guide.md`
- `docs/evidence-index.md`
- `docs/case-study-salesforce.md`
- `docs/case-study-regulated-ai.md`
- `docs/system-card.md`
- `docs/validation-report.md`
- the verified prerelease or release when available

Never publish employer data, student data, government data, real Salesforce tokens, internal architecture, or sensitive security findings.
