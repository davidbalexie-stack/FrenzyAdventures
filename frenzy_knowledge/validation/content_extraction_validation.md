# Content Extraction Validation

## Result

**Raw source extraction passed; page-specific references remain incomplete and unverified.** The source DOCX was read without modification. All 15 package members were copied byte-for-byte, and the ordered JSONL representation accounts for all body-level paragraphs and tables.

## Verified counts

| Check | Result |
|---|---:|
| Source package members copied byte-for-byte | 15 / 15 |
| Body child records written | 15,377 |
| Top-level paragraphs represented | 15,308 |
| Paragraph nodes represented, including table content | 16,520 |
| Tables represented | 68 / 68 |
| Table rows / cells represented | 317 / 1,212 |
| Visible text characters in JSONL | 1,107,730 |
| Tracked-deletion text characters | 0 |
| Cached rendered-page-break markers retained | 704 |
| Explicit page-break elements | 0 |
| Extraction output files (15 raw parts + manifest + JSONL) | 17 |

Validation re-parsed every JSONL record, compared paragraph/table/row/cell counts with the source XML, and compared each copied package member byte-for-byte with its source member.

## Source-page references

Records retain cached layout-marker ordinals and explicitly unverified page hints. The document properties report 736 pages, which would imply 735 page boundaries, while the XML contains 704 cached rendered-page-break markers. The parsed attachment labels its pagination `1 / 737`. No Word-compatible renderer is available in this environment, so authoritative page numbers cannot be assigned from the available evidence. The raw XML retains all original break markers for later page mapping.

## Metadata discrepancy

The document properties report 1,122,323 characters with spaces. The extracted visible text contains 1,107,730 characters (including extracted tabs and line breaks), a difference of 14,593 characters. This discrepancy is recorded, not silently reconciled; the original Word XML is preserved byte-for-byte.

## Scope

This stage preserves the source package and creates ordered extraction records. It does not categorize packages, reconcile historical prices, assign accommodation to nights, or create relationships.
