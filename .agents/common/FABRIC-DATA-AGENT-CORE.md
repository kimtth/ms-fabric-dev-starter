# Fabric Data Agent Core

> Scope: Design, configure, evaluate, and govern Microsoft Fabric Data Agents for read-only conversational analytics over governed Fabric data.

Use this reference when a task involves Fabric Data Agents, natural-language Q&A over Fabric data, NL2SQL, NL2DAX, NL2KQL, data-agent instructions, example queries, or agent lifecycle management.

## What Fabric Data Agents Do

Fabric Data Agents answer natural-language questions against configured data sources by generating and validating read-only queries.

| Source Type | Query Route | Best Fit |
|---|---|---|
| Lakehouse tables | NL2SQL | Curated Delta tables and exploratory relational data. |
| Warehouse | NL2SQL | Governed relational marts and operational analytics. |
| Power BI semantic model | NL2DAX | Certified business metrics, measures, and governed semantic logic. |
| KQL database | NL2KQL | Logs, telemetry, real-time analytics, and time-series questions. |
| Mirrored database | NL2SQL | Operational-source analytics exposed through Fabric. |
| Ontology | Semantic/graph context | Preview/gated scenarios where ontology support is available. |
| Microsoft Graph | Graph queries | Organizational context available through Microsoft Graph. |

## Prerequisites

- Fabric capacity: F2+ or P1+ with Fabric enabled.
- Tenant settings: AI-related cross-geo processing/storing settings configured when required.
- Data access: users need read access to configured sources. Power BI semantic models require Read permission for agent query use.
- Governance: Purview sensitivity labels, DLP, access restriction policies, audit, and workspace outbound access rules still apply.

## Design Workflow

1. Define the target audience and the top business questions the data agent must answer.
2. Select no more than the relevant data sources and tables; avoid exposing whole estates by default.
3. Route questions deliberately: use semantic models for certified KPIs, warehouse/lakehouse tables for relational detail, and KQL databases for telemetry/log patterns.
4. Write data-agent instructions with glossary terms, source-routing rules, metric definitions, date/calendar rules, and refusal/escalation guidance.
5. Add validated SQL/KQL example query pairs for common questions where supported.
6. Build an evaluation set with expected source, expected query shape, expected answer, permissions scenario, and edge cases.
7. Test generated queries, intermediate steps, and row/column limits with realistic users.
8. Publish only after validation, then promote through Git integration and deployment pipelines where supported.

## Instruction Authoring Pattern

Use concise plain English instructions. Include:

- Business glossary and synonyms.
- Source-selection rules, such as "Use the semantic model for finance KPIs" or "Use KQL for operational telemetry."
- Metric definitions and grain rules.
- Time-zone, fiscal-calendar, and currency rules.
- Safe handling for ambiguous questions: ask a clarifying question instead of guessing.
- Refusal rules for unsupported requests, such as write operations or requests for complete dataset dumps.

## Evaluation Checklist

| Area | Checks |
|---|---|
| Accuracy | Correct source selected, query syntax valid, result matches known baseline. |
| Security | RLS/CLS, workspace roles, semantic model Read access, Purview policies, DLP behavior. |
| Scope | Agent only queries selected data sources/tables and remains read-only. |
| Usability | Answers include enough context, use business terminology, and handle ambiguity. |
| Operations | Diagnostics reviewed, failed query patterns documented, examples updated after schema changes. |

## Limitations to Surface

- Fabric Data Agents are read-only. They do not create, update, or delete data.
- They do not directly read standalone unstructured files such as PDFs, DOCX, TXT, CSV, or JSON unless those files are exposed as tables.
- Power BI semantic model sources do not support adding sample SQL/KQL example query pairs.
- Responses are designed for conversational answers, not complete dataset export.
- Model choice is not configurable.
- Cross-region source/capacity constraints can prevent execution.
- Conversation history can be reset by service changes.

## Deliverable Format

When designing a Fabric Data Agent, produce:

- Audience and use cases
- Data source and table selection
- Permission and governance model
- Data-agent instructions draft
- Example query inventory
- Evaluation test set
- Publish/share plan
- ALM and operational review plan

## References

- Data Agent concepts: https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent
- Create a Data Agent: https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent
- Fabric ALM: [FABRIC-ALM-CORE.md](./FABRIC-ALM-CORE.md)
- Governance overview: https://learn.microsoft.com/en-us/fabric/governance/governance-compliance-overview