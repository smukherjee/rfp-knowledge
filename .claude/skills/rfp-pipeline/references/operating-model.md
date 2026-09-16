# Operating Model

## Purpose

Humans maintain source documents; doc2md generates LLM-friendly markdown; Curated/
stores reusable trusted knowledge; the gener8v chain drafts grounded responses from it.
The goal is continuous trust preservation across source, derivative, and reusable layers.

## Core invariant

Nothing becomes trusted ground truth without a traceable, verbatim link back to its source.

## Layers

| Folder | Purpose | Mutability |
|---|---|---|
| WIP/ | Draft reusable content before promotion | Fully editable |
| Raw/ | Source of truth for reusable knowledge | Immutable; new version = new commit |
| MD/ | doc2md derivative of Raw/ (mirrors subfolders) | Regenerated only |
| Curated/cards/ | Tagged, provenance-linked knowledge | Editable via status lifecycle |
| Opportunities/*/RFP-Received/ | Tender as issued | Immutable |
| Opportunities/*/Addenda-Clarifications/ | Buyer-issued changes, dated | Immutable |
| Opportunities/*/RFP-MD/ | doc2md derivative of the two above | Regenerated only |
| Opportunities/*/Response/ | gener8v artifacts, drafts, final | Drafts mutable; final locked |

## Card schema

```yaml
id: product-x-throughput-001
status: draft                # draft | promoted | deprecated
verification_status: unverified   # unverified | human-reviewed | approved | unverifiable
derived_from: MD/02-Products/Product-X-Brochure.pdf.md
source_hash: sha256:9f2c…    # hash of the MD file at extraction time
source_anchor: "Capacity and throughput"
verbatim_quote: "The system supports up to 1,200 passengers per hour in standard configuration."
engine_parser: pdftotext
engine_warnings: []
finance_verified: true
verified_on: 2026-07-05
approved_by: sujoy
superseded_by: null
tags:
  - product:product-x
  - content-type:technical
  - sensitivity:internal
```

## Grounding bridge (card lifecycle → gener8v taxonomy)

| verification_status | gener8v eligibility |
|---|---|
| approved | Grounded evidence |
| human-reviewed | Grounded evidence |
| unverified | Assertable at most |
| unverifiable / deprecated | Excluded — never loaded |

## Retrieval order

approved > human-reviewed > unverified. Deprecated/stale excluded. Stale = card whose
`source_hash` no longer matches its `derived_from` file (re-verify to clear).
