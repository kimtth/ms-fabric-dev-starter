---
mode: agent
description: Review Fabric code, definitions, agents, skills, or architecture for production readiness
tools: ["run_in_terminal"]
---

Review the current Microsoft Fabric solution, changed files, or provided artifact for correctness, security, governance, ALM readiness, and test coverage.

Use the `FabricQualityReviewer` agent stance and consult relevant endpoint skills before making findings.

Focus on:
- Fabric REST auth scopes, pagination, LRO, throttling, and request diagnostics
- Delta Lake, notebookutils, medallion separation, and idempotent pipeline behavior
- SQL/KQL/Dataflow/Eventstream/Semantic Model item-specific constraints
- Data Agent read-only behavior, source selection, examples, and Purview/RLS/CLS boundaries
- Variable Library, deployment pipeline, Git integration, and rollback readiness
- Secret handling and hardcoded workspace/item IDs

Return findings first, ordered by severity, with location, impact, and suggested fix. Then list open questions, test gaps, and release readiness summary.