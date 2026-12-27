# Source Relationship Review Report

## Stage result

Source-order relationship candidates have been recorded between the 59 package-title candidates and the following source content. These links preserve sequence and context; they do not declare a canonical package boundary or confirm that every nearby item belongs to the same commercial package.

## Exact counts

| Relationship data | Records |
|---|---:|
| Candidate source spans | 59 |
| Source tables placed in candidate spans | 68 / 68 |
| Currency tables with historical labels | 67 |
| Non-currency table in the source spans | 1 |
| Itinerary-labeled paragraph links | 48 |
| Candidate spans with no table | 41 |
| Candidate spans containing 3 tables | 13 |
| Candidate spans containing 11 tables | 2 |

Other nonzero table counts per span: **1 span with 1 table, 1 with 2 tables, and 1 with 4 tables**. This distribution is a source-order observation, not a package count.

## Link rules and safeguards

- Each candidate span begins at a source title paragraph and ends immediately before the next candidate title in document order.
- A table link records its position within that span, its XML path, and the preceding source paragraphs. Each of the 68 source tables appears exactly once in this index.
- Itinerary links require the literal word “itinerary” in a source paragraph within that candidate span.
- Every relationship is labeled `source_sequence_link_not_owner_confirmed`; title candidates are not merged or normalized.
- Accommodation remains mention-only. No accommodation is assigned to an overnight or itinerary day.
- Price values retain `Historical – Owner Update Required`; the index does not correct or calculate prices.

## Unresolved issues

- Source-order spans are candidate boundaries, not proof of package ownership. In particular, repeated or malformed source titles need owner review before a curated package catalog is published.
- A compatible renderer is still unavailable, so page hints cannot be promoted to authoritative page references.
- The source property character-count discrepancy remains unresolved.

## Files

- `relationships/package_source_spans.jsonl`
- `relationships/price_table_candidate_links.jsonl`
- `relationships/itinerary_candidate_links.jsonl`
- `validation/source_relationship_validation.md`
