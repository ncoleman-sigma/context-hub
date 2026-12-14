---
title: Endorsed Data Models
owner: ncoleman-sigma
last_reviewed: 2026-12-14
related:
  - retail.md
  - big_buys_context.md
---

# Endorsed Data Models

## Governed data models

In Sigma, **governed data models have an Endorsed badge**. The badge is the only signal that a data model or table is approved to answer questions.

The current list of governed data models is the set of **endorsed data models in the Context Hub workspace**:

https://staging.sigmacomputing.io/context-hub/f/context-hub-0000000000000000

Treat that workspace, filtered to the Endorsed badge, as the source of truth. Endorsement changes over time, so check the badge at the time of each question instead of relying on a copied list.

## Rules for Sigma AI

1. **Only use data models that have an Endorsed badge** to answer questions through Sigma AI.
2. **Only use tables that have an Endorsed badge.** A table inside an endorsed data model is not usable unless the table itself is also endorsed.
3. **Never use** data models or tables that are not endorsed, including drafts, personal or "My Documents" content, workbook-level tables, and warehouse tables queried directly.
4. If a question cannot be answered from endorsed data models and tables, say so. Do not fall back to unendorsed data. Suggest the user ask a data model owner to request endorsement.
5. Name the endorsed data model and table(s) used in the answer so the source is clear.
6. If an endorsed data model referenced elsewhere in this repo has lost its badge, treat it as not usable.
