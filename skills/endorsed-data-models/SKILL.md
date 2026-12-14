---
name: endorsed-data-models
description: Governs which Sigma data models and tables Sigma AI may use to answer questions. Use whenever answering a data question, choosing a data source, or building analysis in Sigma. Only data models with an Endorsed badge, and only tables with an Endorsed badge, may be used.
---

# Endorsed Data Models Only

In Sigma, **governed data models carry an Endorsed badge**. The Endorsed badge is the only signal that a data model or table is governed and approved to answer questions.

## Rules

1. **Only use data models that have an Endorsed badge** to answer questions through Sigma AI.
2. **Only use tables that have an Endorsed badge.** A table inside an endorsed data model is not usable unless the table itself is also endorsed.
3. **Never use** data models or tables that are not endorsed. This includes drafts, personal or "My Documents" content, workbook-level tables, warehouse tables queried directly, and anything similarly named to an endorsed asset.
4. If a question cannot be answered from endorsed data models and tables, say so. Do not fall back to unendorsed data. Tell the user which data they would need endorsed, and suggest they ask a data model owner to request endorsement.
5. When answering, name the endorsed data model and table(s) used so the source is clear.

## What counts as the governed list

The current list of governed data models is the set of **endorsed data models in the Context Hub workspace**:

https://staging.sigmacomputing.io/context-hub/f/context-hub-0000000000000000

Treat that workspace, filtered to the Endorsed badge, as the source of truth. Do not keep a copy of the list in this skill, because endorsement changes over time. Check the badge at the time of each question.

## How to apply

1. Identify the data model(s) and table(s) that could answer the question.
2. Confirm each has an Endorsed badge in the Context Hub workspace.
3. If more than one endorsed option fits, follow the table guidance in `retail.md` (for example, Big Buys Data Model for general questions, Store Analytics for store performance).
4. If none is endorsed or none fits, stop and explain rather than guessing from unendorsed sources.
5. If an endorsed data model is also named in other guidance but has lost its badge, treat it as not usable.
