# RFP Knowledge Repo

All pipeline behaviour lives in skills — this file is intentionally minimal.

- `rfp-pipeline` skill: ingest (Raw→MD), extract cards, respond (orchestrates the
  gener8v chain), audit, harvest. Start there.
- gener8v drafting chain (collateral-analyzer → … → proposal-assembler) is invoked
  BY rfp-pipeline's respond step; working dir is always `Opportunities/<name>/Response/`.
- Raw/, RFP-Received/, Addenda-Clarifications/ are immutable — version via git.
- MD/ and RFP-MD/ are generated — never hand-edit.
- Commit after each pipeline stage; git history is the audit trail.
