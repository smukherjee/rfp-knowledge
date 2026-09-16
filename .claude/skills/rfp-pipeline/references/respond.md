# Respond Orchestration (per opportunity)

Working directory for the whole chain: `Opportunities/<name>/Response/`.

## 1. Convert opportunity documents

```python
from doc2md.engine import Engine
base = "Opportunities/<name>"
Engine(f"{base}/RFP-Received", f"{base}/RFP-MD").convert_all()
Engine(f"{base}/Addenda-Clarifications", f"{base}/RFP-MD/addenda").convert_all()
```

Complete needs_llm work orders as usual. XLSX (compliance matrices) convert too.
log.md in Addenda-Clarifications/ is metadata, not tender content — exclude it from
what the analyzer treats as buyer-issued text.

## 2. Assemble evidence set

Filter `Curated/index/cards-index.json`:

- include `verification_status` in {approved, human-reviewed} → Grounded-eligible
- include `unverified` only as Assertable support (tell the mapper this explicitly)
- exclude `deprecated`, `unverifiable`, and stale cards (source_hash drift)
- **sensitivity filter**: exclude `sensitivity:pricing` and client-specific cards
  unless the user explicitly opted them in for this opportunity — ask once, up front

Load only the selected card files. Hand the chain a manifest listing each card's id,
verbatim quote, source, and its Grounded/Assertable eligibility.

## 3. Addenda precedence

State in the material given to collateral-analyzer, verbatim:

> Addenda legally modify the RFP. Where an addendum conflicts with the base RFP, the
> addendum wins. Where addenda conflict with each other, the later date wins.
> Extract requirements from the effective (post-addenda) text.

## 4. Run the gener8v chain, strictly sequential

1. collateral-analyzer → brief.md, gap-report.md
2. requirements-mapper → coverage-matrix.md (evidence = the assembled card set ONLY;
   no claim may be marked Grounded on a card that is merely Assertable-eligible)
3. section-drafter → sections/*.md with [GROUNDED:]/[ASSERTION:] markers
4. empathy-reviewer → reviewed sections + review-notes.md
5. compliance-validator → compliance-report.md; **on mandatory failure: halt, report, stop**
6. proposal-assembler → proposal-final.md + pre-flight checklist

## 5. After the chain

Human edits land as draft-vN.md in Response/. Final PDF is produced by the human and
locked (`chmod 444 final-submission.pdf`). Update meta.md. Commit.
