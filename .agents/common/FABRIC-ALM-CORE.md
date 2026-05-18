# Fabric ALM and CI/CD Core

> Scope: Application lifecycle management for Microsoft Fabric items across Git integration, deployment pipelines, Variable Libraries, REST API deployment, and validation gates.

Use this reference when a task involves release planning, environment promotion, source control, deployment automation, cross-environment configuration, or CI/CD hardening for Fabric workloads.

## ALM Building Blocks

| Capability | Use For | Notes |
|---|---|---|
| Git integration | Versioning Fabric workspace items | Workspace-level sync. Unsupported items are ignored rather than deleted. |
| Deployment pipelines | Promoting content between dev/test/prod workspaces | Understand item pairing before deploying; unpaired same-name items can duplicate. |
| Variable Library | Environment-specific configuration | Prefer value sets for dev/test/prod item references, connection targets, flags, and data-volume switches. |
| Fabric REST API | Definition export/import, item creation, updates, jobs | Handle pagination, LRO, throttling, and correct token audiences. |
| `fabric-cicd` | Code-first deployment automation | Use when the repo already stores Fabric item definitions as files. |

## Recommended Release Workflow

1. Inventory workspace items, dependencies, and source-control/deployment support.
2. Define environment boundaries: development, test, production, capacity, workspace, and ownership.
3. Prefer a Git-connected development workspace plus deployment pipelines for productized solutions.
4. Parameterize environment differences with Variable Library value sets or deployment rules before copying definitions.
5. Validate definitions before deployment: notebook metadata, TMDL/TMSL, Power Query M, pipeline JSON, KQL scripts, and item references.
6. Deploy through deployment pipelines, `fabric-cicd`, or direct `updateDefinition` calls depending on item type and automation maturity.
7. Run post-deploy smoke checks: item existence, default lakehouse binding, SQL endpoint metadata refresh, semantic model refresh, pipeline run, and representative query checks.
8. Capture operation IDs, request IDs, run IDs, and release notes for traceability.

## Environment Configuration Rules

- Keep workspace IDs, item IDs, tenant IDs, SQL endpoints, KQL endpoints, and connection IDs outside notebook/business logic.
- Prefer Variable Library value sets for values that change by release stage.
- Use Key Vault, managed identity, workspace identity, or service principal configuration for secrets.
- Treat source-controlled definition files as deployable artifacts, not as a backup of portal state.
- Keep data movement and schema deployment separate unless the workload requires an integrated pipeline.

## Validation Gates

| Gate | Checks |
|---|---|
| Static | JSON validity, required definition parts, YAML/frontmatter validity for local skills, no secrets, supported item types. |
| Fabric API | `getDefinition`/`updateDefinition` shape, LRO success, item metadata, lakehouse binding metadata. |
| Data | Table row counts, schema drift, representative aggregates, Delta table availability, DirectLake table visibility. |
| Security | Least-privilege roles, sensitivity labels, Purview/DLP implications, service principal tenant settings. |
| Operations | Pipeline/job status, Spark cold-start tolerance, Warehouse query health, KQL ingestion/query status. |

## Token Audiences

| Target | Resource |
|---|---|
| Fabric REST APIs | `https://api.fabric.microsoft.com` |
| Power BI REST / XMLA / semantic model operations | `https://analysis.windows.net/powerbi/api` |
| Warehouse and SQL endpoint TDS | `https://database.windows.net/` |
| OneLake DFS/Blob | `https://storage.azure.com/` |
| KQL / Kusto | `https://kusto.kusto.windows.net` |

## Common Pitfalls

- Deployment pipeline item pairing is identity-based, not name-only. Same-name unpaired items can create duplicates.
- Some Fabric item Git/deployment support is preview or item-specific. Check support before promising automation.
- Warehouse source control and deployment pipelines deploy schema, not data.
- Variable Library definition requests omit the `format` field entirely.
- Service principals require tenant settings and consent before they can call Fabric APIs.
- Unsupported items can still exist in a Git-connected workspace; they just are not committed or synced.
- Do not use a single token audience for Fabric REST, OneLake, SQL, KQL, and Power BI operations.

## Release Plan Output

When producing an ALM plan, include:

- Current state inventory and dependencies
- Target environment model
- Supported/unsupported item matrix
- Parameterization and secret-management approach
- Deployment mechanism per item type
- Validation gates and rollback approach
- Required permissions and tenant settings
- Post-deploy smoke tests

## References

- Fabric ALM overview: https://learn.microsoft.com/en-us/fabric/cicd/cicd-overview
- Git integration: https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration
- Deployment pipelines: https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines
- Variable Library: https://learn.microsoft.com/en-us/fabric/cicd/variable-library/variable-library-overview
- Item definitions: [ITEM-DEFINITIONS-CORE.md](./ITEM-DEFINITIONS-CORE.md)
- CLI recipes: [COMMON-CLI.md](./COMMON-CLI.md)
