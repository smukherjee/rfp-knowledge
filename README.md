# rfp-knowledge

RFP knowledge pipeline: trusted, provenance-linked knowledge base + grounded proposal
drafting. Design doc: see `RFP-Pipeline-Recommendation.md`.

## Pilot: test one RFP end-to-end

Use a **past RFP you already responded to**, so you can compare output against what
was actually submitted.

1. **Seed knowledge**: drop 5–15 reusable source documents (brochures, capability
   statements, case studies, certifications) into `Raw/<category>/`.
2. In Claude Code, from this repo root: `ingest` (rfp-pipeline skill) → populates `MD/`.
3. `extract` → cards in `Curated/cards/`. Then **review and promote** the cards you
   trust (set verification_status, approved_by, verified_on) — the pilot is only
   meaningful with some approved cards.
4. Put the past tender's files into `Opportunities/PILOT-TestRFP/RFP-Received/`
   (and any addenda into `Addenda-Clarifications/`, dated filenames + log.md).
5. Fill `Opportunities/PILOT-TestRFP/meta.md` (copy from `templates/meta-template.md`).
6. `respond PILOT-TestRFP` → runs conversion + the six-skill gener8v chain into
   `Response/`.
7. **Compare** `Response/proposal-final.md` against the proposal you actually
   submitted. Look at: grounding ratio, missed requirements, card granularity
   (couldn't cite precisely? cards too coarse), and gaps the pipeline surfaced.
8. Fix taxonomy/granularity, then consider legacy migration
   (`.claude/skills/rfp-pipeline/references/migration.md`).

## Requirements

- `doc2md` installed (`doc2md parsers` should work) — lives at `~/code/doc2md`.
- Repo stays on local disk under git — NOT in a Drive-synced folder.
