# Legacy Wiki Migration

Run only AFTER the pilot proves the loop end-to-end.

## Phases

1. **Baseline scan (lightweight)** — inventory the legacy wiki: file count, formats,
   apparent categories, anything resembling provenance. No conversion yet.
2. **Source recovery** — for each legacy page, locate its original source document;
   originals go into Raw/<category>/. Pages with no recoverable source are flagged —
   their future cards can never exceed `unverified`.
3. **Ingest + extract** — standard pipeline over the recovered Raw/; legacy pages used
   as hints for card boundaries, never as `derived_from`.
4. **Verification sprint** — human reviews highest-value cards first (whatever the
   next live bid needs), promoting incrementally. Don't block bids on full coverage.
5. **Full audit** — meaningful trust score only after phases 1–4.
