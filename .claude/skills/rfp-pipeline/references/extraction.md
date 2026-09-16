# Extraction Details

## Card granularity

One fact/claim per card. Too coarse (whole sections) → can't cite precisely; too fine
(sentence fragments) → retrieval noise. Rule of thumb: a card should back exactly one
proposal claim ("supports 1,200 pax/hr", "ISO 27001 certified since 2023", "delivered
project X for client Y in 2024").

## cards-index.json shape

Regenerate on every extraction batch. Array of:

```json
{
  "id": "product-x-throughput-001",
  "file": "Curated/cards/product-x-throughput-001.md",
  "status": "promoted",
  "verification_status": "approved",
  "derived_from": "MD/02-Products/Product-X-Brochure.pdf.md",
  "source_hash": "sha256:9f2c…",
  "tags": ["product:product-x", "content-type:technical", "sensitivity:internal"],
  "verified_on": "2026-07-05",
  "summary": "Product X throughput: 1,200 passengers/hour standard config"
}
```

The index is the retrieval surface — evidence assembly filters this file, then loads
only the selected card files. Never load all cards wholesale.

## Computing source_hash

```bash
shasum -a 256 "MD/02-Products/Product-X-Brochure.pdf.md"
```

## Promotion gate (WIP/ or draft → Curated promoted)

Blocked unless: tagged from taxonomy.md, verbatim quote resolvable in `derived_from`,
`finance_verified` not false, human recorded as `approved_by` + `verified_on`.
