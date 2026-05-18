# Microsoft Fabric Development Instructions

> Read `.agents/instructions.md` for full agent guidance and `.agents/skills/` for Fabric skills.

This workspace is a scaffolding template for Microsoft Fabric development.

## Architecture

- Everything is under `.agents/`: skills, agents, common references, and prompts.
- Flow: **Agents → Skills → Common**. All self-contained.

## Authentication

```bash
az login
az account get-access-token --resource https://api.fabric.microsoft.com
```

## Key Rules

- Use Delta Lake format for all Lakehouse tables
- Parameterize workspace ID, item ID, token audience — never hardcode
- Handle pagination (`continuationToken`), LRO (`Retry-After`), throttling (`429`)
- Use `notebookutils` for Fabric-specific notebook operations; preserve `mssparkutils` only for existing backward-compatible code
- Never hardcode secrets — use Key Vault or environment variables
- For SDK verification, use the `microsoft-code-reference` skill
- For architecture and workload-selection tasks, use `.agents/agents/FabricSolutionArchitect.agent.md`
- For review, release readiness, and quality gates, use `.agents/agents/FabricQualityReviewer.agent.md`
- For release engineering, Fabric ALM, CI/CD, Git integration, deployment pipelines, and Variable Libraries, use `.agents/agents/FabricReleaseEngineer.agent.md` and `.agents/skills/fabric-alm-cicd/SKILL.md`
- For Fabric Data Agent design, governance, examples, and evaluation, use `.agents/skills/fabric-data-agent/SKILL.md`

## Reference

- Fabric REST APIs: https://learn.microsoft.com/en-us/rest/api/fabric/articles/
- Fabric docs: https://learn.microsoft.com/en-us/fabric/
