---
mode: agent
description: Design a governed Microsoft Fabric Data Agent with instructions, sources, examples, and evaluation plan
tools: ["run_in_terminal"]
---

Design a Microsoft Fabric Data Agent for the provided business domain and data sources.

Use the `fabric-data-agent` skill and shared `.agents/common/FABRIC-DATA-AGENT-CORE.md` guidance.

Inputs to collect or infer:
- Business domain and target users
- Candidate Lakehouse, Warehouse, Semantic Model, KQL Database, mirrored database, ontology, or Graph sources
- Official metric definitions and source precedence
- Questions the agent should answer and questions it should refuse or escalate
- Governance requirements: RLS, CLS, DLP, sensitivity labels, Purview, workspace roles

Return:
1. Data Agent purpose and scope
2. Selected sources and excluded sources
3. Draft data-agent instructions
4. Example SQL/KQL question-query pairs where supported
5. Evaluation matrix with expected source/tool per test question
6. ALM and periodic review plan

Call out unsupported requests, read-only behavior, row/column output limits, and Purview/RLS/CLS considerations.