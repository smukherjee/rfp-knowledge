# Harvest (post-submission)

Source: the **last markdown draft** in Response/ (draft-vN.md or proposal-final.md).
Never the final PDF — no lossy round-trip.

## What to harvest

- Reusable narrative (methodology descriptions, approach sections)
- Boilerplate that survived review (company overview phrasings, compliance language)
- New evidence that emerged during the bid (clarification answers that reveal
  capability facts — but their `derived_from` is the clarification document, not the draft)

## What never to harvest

- Client-specific pricing
- Tender-specific tailoring (client names, project specifics woven into narrative)
- Anything under an NDA marker

## Card settings

`status: draft`, `verification_status: unverified`, `derived_from` = the draft file,
`source_hash` of the draft at harvest time. Tag normally. Every harvested card requires
human review before promotion. Regenerate cards-index.json.
