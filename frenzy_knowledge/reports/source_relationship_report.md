# Source Relationship Review Report

## Stage result

The initial source-order pass was expanded during semantic review from 59 to 72 separate package-title candidates. Sixteen additional title/route fragments are retained separately. Links preserve sequence and context; they do not declare a canonical package boundary or confirm that every nearby item belongs to the same commercial package.

## Exact counts

| Relationship data | Records |
|---|---:|
| Candidate source spans | 72 |
| Source tables placed in candidate spans | 68 / 68 |
| Currency tables with historical labels | 67 |
| Non-currency table in the source spans | 1 |
| Itinerary-labeled paragraph links | 48 |
| Supplemental title/route fragments | 16 |
| Candidate spans with no table | 49 |
| Candidate spans containing 3 tables | 18 |

Other nonzero table counts per span: **1 span with 1 table, 2 with 2 tables, 1 with 4 tables, and 1 with 5 tables**. This distribution is a source-order observation, not a package count.

## Link rules and safeguards

- Each candidate span begins at a source title paragraph and ends immediately before the next candidate title in document order.
- A table link records its position within that span, its XML path, and the preceding source paragraphs. Each of the 68 source tables appears exactly once in this index.
- Itinerary links require the literal word “itinerary” in a source paragraph within that candidate span.
- Every relationship is labeled `source_sequence_link_not_owner_confirmed`; title candidates are not merged or normalized.
- Semantic review recorded two source conflicts: a 10-day title with a 12-day itinerary label, and a Tsavo East title with a Shimba Hills itinerary label. Their five nearby price-table links remain unresolved.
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
