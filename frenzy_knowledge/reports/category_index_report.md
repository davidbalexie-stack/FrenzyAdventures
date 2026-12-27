# Content Category Index Report

## Stage result

Source-linked candidate indexes have been generated for packages, destinations, accommodation, activities, transport, and coastal content. These are review indexes, not final owner-approved catalogs. The canonical source records remain in `extracted_data/source_blocks.jsonl` and the raw OOXML parts.

## Exact counts

| Output | Records |
|---|---:|
| Package title candidates | 59 |
| Package-related source mentions | 3,258 (3,212 paragraphs; 46 tables) |
| Price tables | 67 |
| Destination mentions | 3,224 |
| Accommodation mentions | 4,503 (4,463 paragraphs; 40 tables) |
| Activity mentions | 1,272 |
| Transport mentions | 1,385 |
| Coastal mentions | 533 |
| Source price values retained | 665 |
| Dash/empty price placeholders retained for review | 26 across 9 tables |

Category indexes overlap by design. Mention-type counts across indexed records are **13,047 general mentions**, **1,065 source-stated option signals**, and **63 unresolved-in-source signals**. These are preliminary text-pattern classifications, not unique source records or verified facts.

## Preservation and accuracy decisions

- Every indexed record points to its source paragraph or table. Exact source text or table rows are retained; the source itself remains unchanged.
- All 59 title candidates remain separate, including repeated or malformed source headings. No package variants were merged.
- All 67 tables containing currency values are labeled `Historical – Owner Update Required`; their source values and dash placeholders are retained without correcting or interpreting them.
- Accommodation records are mentions only. No accommodation is assigned to a specific overnight stay by this stage.
- No source statement is treated as an independently confirmed fact. All remain marked `source_only_not_independently_confirmed`.
- Option, general-mention, and unresolved labels are heuristic phrase matches and require review. Category membership is based on literal source terms and can include false positives.
- Page references continue to be unverified cached layout hints, not authoritative rendered page numbers.

## Files

- `packages/package_candidates.jsonl`
- `packages/package_source_mentions.jsonl`
- `packages/price_tables.jsonl`
- `destinations/destination_mentions.jsonl`
- `accommodation/accommodation_mentions.jsonl`
- `activities/activity_mentions.jsonl`
- `transport/transport_mentions.jsonl`
- `coastal/coastal_mentions.jsonl`
- `reports/category_index_manifest.json`
- `validation/category_index_validation.md`

## Pending work

Review candidate titles and category matches, resolve source ambiguities, link price tables and itinerary blocks to package variants only where the source supports the relationship, and independently validate page references if a compatible renderer becomes available. Do not treat these candidate indexes as website-ready content.
