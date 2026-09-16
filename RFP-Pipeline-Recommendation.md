# RFP Knowledge Pipeline — Final Recommendation (v2)

## Overview

This document consolidates the complete recommendation: repository structure, the rfp-pipeline skill (doc2md as ingest engine), the gener8v rfp-response toolkit as the drafting chain, per-opportunity record-keeping, and operating rules.

Core invariant: nothing becomes trusted ground truth without a traceable, verbatim link back to its source. Every workflow rule below is an implementation of that invariant.

### Changes from v1

1. **Opportunity documents get converted too.** The gener8v drafting toolkit is markdown-only; RFP PDFs/XLSX must pass through doc2md into `RFP-MD/` before drafting. v1 omitted this stage entirely.
2. **The drafting side is the gener8v six-skill chain**, not a single custom "rfp-analysis-and-response" skill. rfp-pipeline gains a `respond` orchestration step that runs the chain with the right working directory and evidence rules.
3. **Explicit mapping between card verification lifecycle and gener8v grounding taxonomy** (approved/human-reviewed → Grounded-eligible; unverified → Assertable at most; deprecated/unverifiable → excluded).
4. **Cards pin provenance to a content hash** (`source_hash`), not just a path, so audits can prove staleness.
5. **Harvest reads the last markdown draft**, not final-submission.pdf (no lossy PDF round-trip).
6. **Addenda precedence rule** stated and enforced at analysis time.
7. **Sensitivity enforcement** as a retrieval filter, not just a tag.
8. **Machine-readable `cards-index.json`** and a single controlled-vocabulary `taxonomy.md`.
9. **Approval provenance** on cards (`approved_by`, `verified_on`).
10. **Repository lives in a local git repo, not Google Drive.** Git provides the immutable/versioned Raw/ semantics; Drive sync fights the pipeline (hash churn, lock conflicts).
11. **`meta.md` and `log.md` schemas defined** as templates.
12. **Pilot-first**: one past RFP end-to-end before any legacy migration.

---

## 1. Full Directory Structure

```text
rfp-knowledge/                      # local git repo (NOT in Google Drive)
├── CLAUDE.md                       # minimal pointer to skills
├── .claude/skills/
│   ├── rfp-pipeline/               # ingest, extract, respond-orchestration, audit, harvest, migrate
│   └── (gener8v toolkit)           # collateral-analyzer, requirements-mapper, section-drafter,
│                                   # empathy-reviewer, compliance-validator, proposal-assembler
├── WIP/
│   ├── 01-Company/
│   ├── 02-Products/
│   └── ...
├── Raw/                            # immutable; version via git, never overwrite silently
│   ├── 01-Company/
│   ├── 02-Products/
│   ├── 03-Projects/
│   ├── 04-Legal/
│   ├── 05-Pricing/
│   └── ...
├── MD/                             # doc2md output, mirrors Raw/ subfolders; never hand-edited
│   └── (same subfolders as Raw/)
├── Curated/
│   ├── cards/                      # one fact/claim per card file
│   ├── tags/taxonomy.md            # controlled vocabulary; audit lints against it
│   └── index/cards-index.json     # generated; id, tags, statuses, source_hash, summary
├── templates/
│   ├── card-template.md
│   ├── meta-template.md
│   └── log-template.md
└── Opportunities/
    └── 2026-07-ClientName-AirportProject/
        ├── RFP-Received/           # tender as issued; immutable
        │   ├── RFP-Main.pdf
        │   ├── Appendix-A-TechSpecs.pdf
        │   └── Compliance-Matrix-Original.xlsx
        ├── Addenda-Clarifications/ # buyer-issued changes; immutable; dated filenames
        │   ├── 2026-07-10-Addendum-01.pdf
        │   └── log.md
        ├── RFP-MD/                 # doc2md conversion of RFP-Received/ + Addenda/ (NEW in v2)
        ├── Response/               # gener8v working directory
        │   ├── brief.md
        │   ├── gap-report.md
        │   ├── coverage-matrix.md
        │   ├── sections/
        │   ├── compliance-report.md
        │   ├── proposal-final.md
        │   ├── draft-v1.md … draft-vN.md
        │   └── final-submission.pdf   # read-only once sent
        └── meta.md
```

### Layer purposes

| Folder | Purpose | Mutability |
|---|---|---|
| WIP/ | Drafting new reusable content before promotion | Fully editable |
| Raw/ | Source of truth for reusable knowledge | Immutable; new version = new commit |
| MD/ | doc2md-generated derivative of Raw/ | Regenerated only; never hand-edited |
| Curated/cards/ | Reusable, tagged, provenance-linked knowledge | Editable via status lifecycle |
| Opportunities/*/RFP-Received/ | Tender as issued by buyer | Immutable |
| Opportunities/*/Addenda-Clarifications/ | Buyer-issued changes/answers, dated | Immutable |
| Opportunities/*/RFP-MD/ | doc2md derivative of the two above | Regenerated only |
| Opportunities/*/Response/ | gener8v artifacts + drafts + final | Drafts mutable; final read-only once sent |

---

## 2. Operating Model

### Purpose

Humans maintain source documents; the doc2md engine generates LLM-friendly markdown; curated layers store reusable trusted knowledge; the gener8v chain drafts grounded responses from it. The goal is continuous trust preservation across source, derivative, and reusable knowledge layers.

### Core invariant

Nothing becomes trusted ground truth without a traceable, verbatim link back to its source.

### Location

The repo lives on the local filesystem under git — not in a Drive-synced folder. Git supplies: immutable Raw/ history, card-promotion audit trail, and safe versioning ("version, don't overwrite" for free). Export finals to Drive if the business needs them there.

---

## 3. Skills Involved

### rfp-pipeline (ingest, extract, respond, audit, harvest, migrate)

Owns:

- **Ingest**: `Engine("Raw", "MD").convert_all()` — doc2md handles parsing, OCR, content-hash delta-skip, Mermaid, finance verification, MinerU fallback. Output mirrors Raw/ subfolders.
- **Extract**: verbatim-first knowledge cards from MD/ into Curated/cards/, each carrying `derived_from`, `source_hash`, `source_anchor`, `verbatim_quote`, statuses. Regenerates `cards-index.json`.
- **Respond (orchestration)**: converts opportunity documents to RFP-MD/, assembles the evidence set from eligible cards, then runs the gener8v chain in Response/ (see §5).
- **Audit**: full trust-chain check — staleness via `source_hash` drift, provenance integrity, diagram/table fidelity, verification maturity, taxonomy conformance, sensitivity leakage.
- **Harvest**: pulls reusable material from the final markdown draft back into Curated/cards/ as draft+unverified cards.
- **Migrate**: retrofits a legacy wiki, in phases, after the pilot.

### gener8v rfp-response toolkit (drafting chain, six skills, strictly sequential)

1. **collateral-analyzer** → `brief.md`, `gap-report.md`
2. **requirements-mapper** → `coverage-matrix.md` (claims classified Grounded / Assertable / Gap)
3. **section-drafter** → `sections/*.md` with `[GROUNDED: source]` / `[ASSERTION: rationale]` markers
4. **empathy-reviewer** → reviewed sections + `review-notes.md`
5. **compliance-validator** → `compliance-report.md`; **blocks assembly** on mandatory failures
6. **proposal-assembler** → `proposal-final.md` + pre-flight checklist

Markdown-only in and out. Working directory = `Opportunities/<name>/Response/`.

---

## 4. Metadata Model (every Curated card)

```yaml
id: product-x-throughput-001
status: draft                # draft | promoted | deprecated
verification_status: unverified   # unverified | human-reviewed | approved | unverifiable
derived_from: MD/02-Products/Product-X-Brochure.pdf.md
source_hash: sha256:9f2c…        # content hash of the MD file at extraction time
source_anchor: "Capacity and throughput"
verbatim_quote: "The system supports up to 1,200 passengers per hour in standard configuration."
engine_parser: pdftotext
engine_warnings: []
finance_verified: true
verified_on: 2026-07-05          # date of last human verification
approved_by: sujoy               # who promoted it
superseded_by: null              # card id, when deprecated
tags:
  - product:product-x
  - content-type:technical
  - sensitivity:internal
```

### Grounding bridge (card lifecycle → gener8v taxonomy)

| Card verification_status | gener8v eligibility |
|---|---|
| approved | Grounded evidence |
| human-reviewed | Grounded evidence |
| unverified | Assertable at most — never cited as Grounded |
| unverifiable / deprecated | Excluded; never loaded into the evidence set |

---

## 5. Respond Orchestration (per opportunity)

1. **Convert**: `Engine("Opportunities/<n>/RFP-Received", "Opportunities/<n>/RFP-MD")` and likewise for `Addenda-Clarifications/` (skip log.md). XLSX compliance matrices convert too.
2. **Assemble evidence set**: filter `cards-index.json` — include approved + human-reviewed; include unverified only flagged as assertable; exclude deprecated/unverifiable; apply the sensitivity filter (pricing and client-specific cards require explicit per-opportunity opt-in).
3. **State addenda precedence** in the material handed to collateral-analyzer: addenda supersede the base RFP; later addenda supersede earlier ones. Requirements are extracted from the effective (post-addenda) text.
4. **Run the chain** in `Response/`: analyzer → mapper (evidence = the assembled card set only) → drafter → reviewer → validator → assembler. Compliance failure halts assembly.
5. Human edits land as `draft-vN.md`; final PDF is produced outside the pipeline and locked.

---

## 6. Best Practices

### Ingestion
- Raw/ immutable; edit Raw/ via new git commits, never MD/ — regenerate instead.
- Let doc2md's content-hash delta-skip handle staleness; don't reimplement.
- `engine_warnings`, fallback parsers, MinerU-forced runs → automatic human-review flags.
- Block promotion of any financial figure with `verified=false`.

### Extraction
- Verbatim-first: exact quoted span before paraphrase. One fact/claim per card.
- No untagged card promotes from WIP/ to Curated/; tags must exist in taxonomy.md.
- Cards without a resolvable source span → `unverifiable`, excluded from retrieval.
- Regenerate `cards-index.json` after every extraction batch.

### Verification & Retrieval
- Retrieval order: approved > human-reviewed > unverified; deprecated/stale excluded.
- Periodically re-verify a random sample of approved cards (use `verified_on` to pick what's due).
- Superseding a fact: mark old card deprecated with `superseded_by` — never silent deletion.

### Audit (on demand)
- Audit re-proves the whole Raw → MD → Curated chain, including `source_hash` drift (card extracted from an MD file that has since changed = stale until re-verified).
- Run after onboarding, after major ingestion batches, periodically, before heavy drafting reliance.

### Per-Opportunity Record-Keeping
- RFP-Received/ and Addenda-Clarifications/ stay separate — addenda legally modify the RFP.
- Maintain `log.md` (template: date, document, type, impact) and `meta.md` (template: buyer, deadline, value, outcome, final pointer).
- Final submission read-only once sent.

### Harvest (post-submission)
- Harvest from the **last markdown draft**, not the final PDF.
- Never promote client-specific pricing or tender-specific tailoring as general knowledge.
- Every harvested card: draft + unverified; human review before promotion.

### Pilot & Migration
- **Pilot first**: run one past RFP end-to-end and compare the output against the proposal actually submitted. Fix card granularity and grounding-ratio issues before migrating any legacy wiki.
- Migration of a legacy wiki comes after the pilot proves the loop.

---

## 7. End-to-End Workflow Summary

1. Drop source documents into Raw/<category>/; run rfp-pipeline ingest → MD/.
2. Extract verbatim-first cards into Curated/cards/; regenerate index; verify/promote.
3. New RFP: create Opportunities/<name>/, tender into RFP-Received/, addenda logged as they arrive.
4. Run rfp-pipeline **respond**: convert to RFP-MD/, assemble evidence, run the gener8v chain in Response/.
5. Human-edit drafts; compliance gate; lock final-submission.pdf; update meta.md with outcome.
6. Harvest from the last draft into new draft cards; review; promote.
7. Periodic full audit (hash drift, provenance, taxonomy, sensitivity).
