# Audit

Full audit ≠ lint. The audit re-proves the entire Raw → MD → Curated trust chain.
Run after onboarding, after major ingestion batches, periodically, and before heavy
reliance for live drafting.

## Checks

1. **Staleness / hash drift** — for every card, recompute sha256 of `derived_from`;
   mismatch → mark stale (excluded from retrieval until re-verified).
2. **Provenance integrity** — `derived_from` exists; `verbatim_quote` is findable in it
   (exact or near-exact after whitespace normalisation); `source_anchor` resolves.
3. **Fidelity flags** — cards from files with `engine_warnings`, fallback parsers, or
   MinerU-forced runs still pending human review.
4. **Finance** — no promoted card with `finance_verified: false`.
5. **Verification maturity** — distribution of unverified vs reviewed vs approved;
   approved cards past their re-verification window (verified_on older than 6 months →
   sample for re-check).
6. **Taxonomy conformance** — every tag exists in taxonomy.md; no untagged promoted card.
7. **Sensitivity leakage** — no `sensitivity:pricing`/client-specific quote appearing in
   any other opportunity's Response/ without a recorded opt-in.
8. **Lifecycle integrity** — every deprecated card has `superseded_by`; no dangling ids;
   cards-index.json matches the card files on disk.

## Output

Write `Curated/index/audit-report-<date>.md`: per-check pass/fail counts, list of
offending cards, and a single trust-score summary line. Do not auto-fix — report.
