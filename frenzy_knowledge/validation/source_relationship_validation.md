# Source Relationship Validation

## Result

**Passed for source-order integrity; semantic package ownership remains unconfirmed.**

## Checks

- Confirmed 59 candidate spans point to the exact source title paragraphs and follow source order.
- Confirmed all 68 source tables are represented exactly once in a candidate span and table-link file.
- Confirmed 67 linked currency tables retain `Historical – Owner Update Required`; the remaining table is separately typed as non-currency.
- Confirmed all 48 itinerary-labeled paragraph links resolve to source paragraphs inside their referenced candidate spans.
- Confirmed price-table and itinerary links include their source XML paths and are marked `source_sequence_link_not_owner_confirmed`.
- Confirmed no night-specific accommodation assignment was generated.

## Caveat

Adjacency in the DOCX establishes document sequence only. It does not by itself prove package ownership, current availability, or that a title variant should be merged with another. Human review is required before these links become curated relationships.
