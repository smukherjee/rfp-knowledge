# Tag Taxonomy (controlled vocabulary)

Every card tag must exist here. Propose additions via a PR/commit to this file —
never invent tags inline during extraction. Audit lints against this list.

## product:
- product:<slug>            # add one line per product, e.g. product:product-x

## content-type:
- content-type:technical
- content-type:compliance
- content-type:legal
- content-type:pricing
- content-type:case-study
- content-type:methodology
- content-type:company-overview
- content-type:certification

## sensitivity:
- sensitivity:public
- sensitivity:internal
- sensitivity:pricing        # excluded from evidence unless opted in per opportunity
- sensitivity:client-specific  # never general evidence; opt-in only

## domain:
- domain:<slug>              # e.g. domain:aviation, domain:transport
