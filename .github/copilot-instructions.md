# Microsoft Fabric Development Instructions

This workspace is a scaffolding template for Microsoft Fabric development with AI coding agents.

## Setup

Read `.agents/instructions.md` for complete guidance. Skills are in `.agents/skills/`. Prompts are in `.agents/prompts/`.

All skills, agents, and shared references are consolidated under `.agents/`.

## Routing

1. Fabric questions → read relevant skill from `.agents/skills/` first
2. Cross-workload orchestration → `.agents/agents/FabricDataEngineer.agent.md`
3. Architecture/trade-offs → `.agents/agents/FabricSolutionArchitect.agent.md`
4. Review/release readiness → `.agents/agents/FabricQualityReviewer.agent.md`
5. Fabric ALM/CI-CD → `.agents/agents/FabricReleaseEngineer.agent.md` and `.agents/skills/fabric-alm-cicd/SKILL.md`
6. Fabric Data Agents → `.agents/skills/fabric-data-agent/SKILL.md`
7. Shared API patterns → `.agents/common/COMMON-CORE.md`
8. SDK verification → use `microsoft-code-reference` skill
9. Always use correct auth scopes (see `.agents/skills/fabric-core/SKILL.md`)
10. Official `microsoft/skills-for-fabric` skills are ground truth. Do not overwrite an official skill name locally; put starter-specific behavior in a separate custom skill, agent, prompt, or common reference.

## Authentication

```bash
az login
az account get-access-token --resource https://api.fabric.microsoft.com
```

## Primary Reference

- Fabric REST APIs: https://learn.microsoft.com/en-us/rest/api/fabric/articles/
- Fabric docs: https://learn.microsoft.com/en-us/fabric/

## Code Rules

- Delta Lake format for all Lakehouse tables
- Parameterize workspace ID, item ID, token audience
- Handle pagination (`continuationToken`), LRO (`Retry-After`), throttling (`429`)
- Use `notebookutils` in Fabric notebooks; preserve `mssparkutils` only for existing backward-compatible code
- Never hardcode secrets — use Key Vault or environment variables
- Use Git integration, deployment pipelines, and Variable Libraries for promoted dev/test/prod solutions when available
- Treat Fabric Data Agents as read-only governed analytics artifacts; validate source routing and Purview/RLS/CLS boundaries
