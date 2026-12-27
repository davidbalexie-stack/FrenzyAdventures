# Package Semantic Review Report

## Stage result

Candidate package boundaries and source-order links were reviewed against explicit title fragments, itinerary labels, route terms, and price-section wording. This stage improves the candidate map; it does **not** create a canonical or website-ready package catalog.

## Exact counts

| Review data | Records |
|---|---:|
| Separate package-title candidates | 72 |
| Supplemental title/route fragments retained separately | 16 |
| Candidate source spans | 72 |
| Source tables represented in spans | 68 / 68 |
| Currency tables with historical labels | 67 |
| Itinerary-labeled paragraph links | 48 |
| Candidate records with explicit source conflict signals | 2 |
| Independently confirmed facts | 0 |
| Night-specific accommodation assignments | 0 |

Semantic review labels: **22 source-route-term overlaps (unconfirmed), 25 ambiguous spans, 14 title-only candidates without itinerary/table evidence, 8 source-order/price-context candidates not owner-confirmed, 2 explicit source conflicts, and 1 other unresolved case**.

Table-link review labels: **47** have a preceding price-section signal, **15** are ambiguous because another title fragment intervenes, **5** remain unresolved due to conflicting title/itinerary evidence, and **1** is a non-currency table.

## Explicit source conflicts

- `package-title-04601`: source title says **10-Day Best of Kenya Safari**; paragraph `paragraph-04827` is labeled as a **12-day** safari itinerary. Three nearby currency tables remain unresolved against this conflict.
- `package-title-10441`: source title says **1-Day Tsavo East**; paragraph `paragraph-10558` is labeled **Shimba Hills National Park Day Trip Itinerary**. Two nearby currency tables remain unresolved against this conflict.

These are preserved as conflicting source records, not corrected or reassigned.

## Safeguards and limitations

- Exact duplicate titles and all candidate variations remain separate. The 16 title/route fragments are retained separately and are not automatically treated as package boundaries.
- Source-order, title/route overlap, and nearby price wording are evidence pointers only; no package ownership relationship is owner-confirmed.
- 47 tables have explicit nearby price-section wording, but this alone does not establish a definitive package association.
- Accommodation content remains mention-only; no night-specific assignments were made.
- Historical table values remain unchanged and labeled `Historical – Owner Update Required`.
- Page hints remain unverified; the 736-versus-737 discrepancy and the character-count difference remain open.

## Files

- `packages/package_candidates.jsonl`
- `packages/title_fragment_candidates.jsonl`
- `packages/package_semantic_review.jsonl`
- `relationships/package_source_spans.jsonl`
- `relationships/price_table_candidate_links.jsonl`
- `relationships/itinerary_candidate_links.jsonl`
- `reports/package_semantic_review_manifest.json`
- `validation/package_semantic_review_validation.md`
