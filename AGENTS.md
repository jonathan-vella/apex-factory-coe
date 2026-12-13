# APEX Factory CoE

Repository instructions for the Center of Excellence workspace used to build the `university` archetype for the Partner Modernization Factory hackathon.

## Plugin runtime

This repository uses the `apex@apex-plugins` Copilot plugin instead of embedded agents, skills, or local validator scripts.

- Check environment readiness with `/apex-health`.
- Start new workflow runs with `/apex-start` or the `APEX` agent.
- Resume existing work in `agent-output/university/` with `/apex-resume`.
- Repository defaults live in `.apex/defaults.json`.

## Workflow boundaries

- Run APEX Steps 1 to 5 in this repository (`agent-output/university/` and `infra/bicep/university/`).
- Do not run Step 6 deployment from this repository. Members deploy the packaged `archetype/` copy with standalone `azd provision` (Challenge 5), which runs preflight, post-deployment readiness tests, and `write-deployment-summary.ps1` to generate `agent-output/university/06-deployment-summary.md`.
- Step 7 runs evidence-led through `APEX` (`/apex-resume` -> `apex:as-built`) after deployment.

## Validation

```bash
az bicep build --file infra/bicep/university/main.bicep --stdout >/dev/null
az bicep lint --file infra/bicep/university/main.bicep
```

See [infra/bicep/AGENTS.md](infra/bicep/AGENTS.md) for Bicep-specific conventions.
