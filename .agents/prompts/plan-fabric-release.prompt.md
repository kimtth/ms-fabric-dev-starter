---
mode: agent
description: Plan a Microsoft Fabric release across dev/test/prod with validation gates
---

Create a release plan for the specified Microsoft Fabric solution.

Use `.agents/skills/fabric-alm-cicd/SKILL.md` and `.agents/common/FABRIC-ALM-CORE.md`.

Include:
- Workspace and environment map
- Fabric item inventory and dependency order
- Git integration, deployment pipeline, `fabric-cicd`, or REST deployment recommendation per item type
- Variable Library or deployment-rule strategy for environment-specific values
- Required permissions and token audiences
- Pre-deploy validation gates
- Post-deploy smoke tests
- Rollback or recovery steps

Ask for missing workspace names, environment names, or release scope before executing any mutating command.