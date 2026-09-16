---
name: rfp-pipeline
description: >
  RFP knowledge pipeline: ingest source documents (doc2md → MD/), extract verbatim
  provenance-linked knowledge cards into Curated/, orchestrate the gener8v rfp-response
  chain per opportunity, audit the trust chain, and harvest reusable material after
  submission. Trigger on "ingest", "extract cards", "respond to RFP", "run the pipeline",
  "audit the wiki", "harvest", or when new documents land in Raw/ or a new opportunity
  is created.
---

# rfp-pipeline

Core invariant: **nothing becomes trusted ground truth without a traceable, verbatim
link back to its source.** Every step below implements that invariant.

Repo layout, card schema, and the grounding bridge are defined in
`references/operating-model.md`. Read it before your first run in a session.

## Commands

| Command | What it does |
|---|---|
| `ingest` | Convert Raw/ → MD/ via doc2md |
| `extract [category]` | MD/ → verbatim cards in Curated/cards/ + regenerate index |
| `respond <opportunity>` | Convert opportunity docs → RFP-MD/, assemble evidence, run gener8v chain |
| `audit` | Full trust-chain audit (see references/audit.md) |
| `harvest <opportunity>` | Pull reusable material from the last draft into new draft cards |

## ingest

```python
from doc2md.engine import Engine
eng = Engine("Raw", "MD")
reports = eng.convert_all()
```

Then complete any `needs_llm` work orders (complex Mermaid, infographic vision) exactly
as the doc2md skill specifies, splice with `eng.apply_work(...)`, and report. Treat
`engine_warnings`, parser fallbacks, and MinerU-forced runs as human-review flags on
every card later extracted from that file.

Never hand-edit MD/. To fix content, fix Raw/ and re-ingest.

## extract

For each new/changed file in MD/ (compare `source_hash` in cards-index.json):

1. Identify discrete reusable facts/claims — one card per fact.
2. Capture the **verbatim quote first**, then any paraphrase. Record `source_anchor`
   (nearest heading) and `source_hash` (sha256 of the MD file).
3. Write the card from `templates/card-template.md` into `Curated/cards/`,
   `status: draft`, `verification_status: unverified`.
4. Tags must come from `Curated/tags/taxonomy.md` — propose taxonomy additions
   separately, never invent tags inline.
5. Financial figures: if the source report had `finance_verified: false`, the card is
   blocked from promotion until a human confirms the figure.
6. Regenerate `Curated/index/cards-index.json` (see references/extraction.md for shape).

Cards without a resolvable source span → `verification_status: unverifiable`, excluded
from all retrieval.

## respond

Full procedure in `references/respond.md`. Summary:

1. Convert `RFP-Received/` and `Addenda-Clarifications/` → `RFP-MD/` via doc2md
   (two Engine runs; skip log.md).
2. Assemble the evidence set from cards-index.json:
   - include `approved` + `human-reviewed` (Grounded-eligible)
   - `unverified` may support **Assertable** claims only — never Grounded
   - exclude `deprecated` / `unverifiable` entirely
   - **sensitivity filter**: `sensitivity:pricing` and client-specific cards excluded
     unless the user explicitly opts them in for this opportunity
3. Run the gener8v chain with working directory `Opportunities/<name>/Response/`,
   in order: collateral-analyzer → requirements-mapper → section-drafter →
   empathy-reviewer → compliance-validator → proposal-assembler.
   State the **addenda precedence rule** in the material given to the analyzer:
   addenda supersede the base RFP; later addenda supersede earlier ones.
4. compliance-validator failure **halts assembly**. Report and stop.

## audit

Re-prove the whole Raw → MD → Curated chain; see `references/audit.md`. Key checks:
source_hash drift (stale cards), provenance resolvability (quote still findable),
finance flags, taxonomy conformance, sensitivity leakage into Response/ folders,
verification maturity distribution.

## harvest

After submission: read the **last markdown draft** (never final-submission.pdf),
extract reusable narrative/methodology/boilerplate as new cards
(`status: draft`, `verification_status: unverified`, `derived_from` pointing at the
draft). Never harvest client-specific pricing or tender-specific tailoring.
Every harvested card requires human review before promotion.

## Rules

- Raw/ and RFP-Received/ and Addenda-Clarifications/ are immutable. Version via git.
- MD/ and RFP-MD/ are regenerated, never edited.
- Promotion (draft → promoted, unverified → human-reviewed/approved) is a **human
  action**: record `approved_by` and `verified_on` on the card.
- Superseding a fact: mark the old card `deprecated` with `superseded_by` — never delete.
- Commit after each pipeline stage so the git history is the audit trail.
