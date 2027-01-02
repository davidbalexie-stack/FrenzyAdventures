# Cross-Catalogue Consistency Validation

## Result

**Passed with documented review items.** The current catalogue files and relationship registers were audited against the preserved source extraction. No invalid entity IDs, duplicate primary IDs or normalized names, broken source references, relationship support mismatches, or package-array/register mismatches were found. Findings that need owner review or additional source interpretation remain open and are not represented as resolved.

## Catalogue counts

| Catalogue or register | Records |
|---|---:|
| Package identities / master records | 29 |
| Confirmed identity itinerary records | 29 |
| Original itinerary ownership relationships | 48 |
| Historical pricing register | 1,141 (1,119 paragraph records; 22 source tables) |
| Inclusion/exclusion register | 462 |
| Package completeness register | 29 (26 complete; 3 incomplete) |
| Destinations | 132 |
| Accommodation records | 263 (255 named/property candidates; 8 category/general) |
| Activities and experiences | 26 |
| Transport source-passage clusters | 1,071 |
| Coastal content records | 34 |

The three incomplete package records are `PKG-011`, `PKG-028`, and `PKG-029`. Their missing fields remain explicit in the completeness register.

## Relationship counts and classifications

| Relationship register | Rows | Classification counts |
|---|---:|---|
| Destination/package | 192 | 103 explicit itinerary destination; 4 named destination option; 50 general geographic association; 27 mentioned but unconfirmed; 8 unresolved |
| Accommodation/package | 907 | 835 mentioned but unconfirmed; 66 category/general accommodation option; 6 named accommodation option |
| Activity/package | 109 | 59 explicitly included or specified; 26 mentioned but unconfirmed; 12 general association; 12 optional |
| Activity/destination | 344 | 97 explicitly included or specified; 215 general association; 32 optional |
| Transport/package | 480 | 194 explicitly included or specified; 285 mentioned but unconfirmed; 1 optional |
| Transport/destination | 1,156 | 532 explicitly included or specified; 593 general association; 31 optional |
| Coastal/package | 40 | 9 explicitly included or specified; 17 mentioned but unconfirmed; 13 general association; 1 optional |

Every package has at least one destination, accommodation, activity, and transport relationship row. Coastal/package links cover 11 packages; 23 coastal destination records have no package link. An accommodation relationship does not establish a booked or selected stay: zero accommodations are assigned to a specific night, and zero properties are classified as an explicit package stay.

The activity and transport relationship labels `explicitly_included_or_specified` combine different kinds of evidence. They must not be interpreted as package inclusions without checking the source evidence and validation status. Eighty-three activity/package rows have confirmed-itinerary activity citations, but itinerary mention is not proof of inclusion. No package-specific activity inclusion is owner-confirmed.

## ID, source-reference, and duplication checks

- Record-level audit rows: **23,290**.
- Invalid or duplicate primary IDs: **0**.
- Invalid related entity IDs: **0**.
- Duplicate normalized primary names: **0** across the six entity catalogues.
- Duplicate package/entity relationship pairs: **0** in all seven relationship sets.
- Relationship support mismatches: **0** after the two documented destination-classification corrections.
- Catalogue-embedded relationship-array mismatches: **0**.
- Source-ID, source-path, source-text, and source-table validation errors: **0**.
- All preserved source-index paragraph/table locators resolve to the extraction. Indexed title text was compared after boundary-whitespace normalization; citations in the curated catalogues retain their source text.

Five inclusion/exclusion entries intentionally have no quoted `source_text`: they record a not-found/missing-section review status, not a source claim. Their stored source IDs resolve, and blank text was not treated as a citation mismatch.

All historical pricing entries retain the exact label `Historical – Owner Update Required`. The 29 package-level price updates remain open. The 22 source currency-table/package links remain separate candidate attributions: 16 provisional and 6 ambiguous. Values and raw table cells were not changed or recalculated.

## Transport record-grain validation

The 1,071 `TRANS-*` records are **unique normalized source-passage clusters**, not 1,071 resolved vehicles, routes, or canonical transport arrangements. They retain 1,373 distinct source paragraph references: 302 repeated mentions were collapsed across 110 clusters. The current model does not support a defensible count of unique transport entities or arrangements; no records were merged or deleted.

The separate heuristic transport index contains 1,385 unique source IDs: 1,133 overlap the curated catalogue, 252 are index-only, and 240 curated transport paragraphs are not in that index. The index is not an authoritative entity catalogue.

The records use five mode labels (road 644, air 199, watercraft 30, rail 11, ferry 8) and eleven vehicle-type labels (4x4 284, Jeep 305, Land Cruiser 111, Safari vehicle 25, Boat 27, Aircraft or plane 1, Train 16, Minibus 5, Ferry 8, Bus 2, Dhow 4). These are source-passage labels, not unique vehicle or arrangement counts.

Endpoint parsing produced 122 records with both endpoints, 87 distinct parsed pairs, and 949 records with both endpoints unparsed. At least two parsed routes are demonstrably wrong and all parsed endpoints remain unverified:

- `TRANS-0024` misreads Mombasa in “Nairobi-Mombasa Highway” as a route endpoint; the source says pickup is in Nairobi and arrival is at Amboseli.
- `TRANS-0078` parses Masai Mara to Great Rift Valley, although the source describes travel from Nairobi to Masai Mara and mentions the Rift as scenery.

Thirty-one transport/package rows lack extracted mode, vehicle, endpoint, pickup/transfer, drive/connection, or parsed-route detail. These are review candidates, not confirmed transport arrangements. No route, duration, capacity, or inclusion has been inferred.

## Preserved decisions and unresolved evidence

- The existing **46 package owner decisions** remain intact: 29 historical pricing updates and 17 provisional/unresolved itinerary relationships.
- The itinerary register remains 31 confirmed from source evidence, 13 provisional, and 4 unresolved. Two explicit title/itinerary conflicts and two additional mismatched passages remain unresolved.
- Nine possible package-variation title candidates and five possible route/duration variation fragments remain separate; no identities were merged or deleted.
- Thirty-five activity inclusion-heading links still lack owner-confirmed package ownership. Their aggregate relationship classes are 28 explicitly included/specified, 4 general, and 3 mentioned but unconfirmed; those classes do not settle package ownership.
- Source location evidence is absent or unresolved for 35 destination records and 122 accommodation candidates.
- Three coastal records lack beach-holiday descriptions. Lamu has destination-catalogue citations but no coastal-context paragraph excerpt.
- Cached page hints are unverified. Document properties report 736 pages while the parsed attachment labels pages through 737; authoritative page mapping remains pending.

## Completed correction and recommended review

**Completed:** Two `PKG-026` destination links (`DEST-009` and `DEST-013`) had a selected `named_destination_option` class without selected-class support. Existing paragraph `paragraph-10964` supports only a general geographic association. Both links were reclassified to `general_geographic_association` using that retained citation. No record or ID was removed or changed.

**Recommended, not performed:** Review the 31 low-detail transport/package links and all parsed endpoint fields; keep activity inclusion separate from itinerary specification; resolve package title/itinerary and price-table associations only with direct source evidence or owner approval; obtain location evidence for unresolved destination/accommodation candidates; and supply authoritative page mapping.

## Source preservation

- Original DOCX SHA-256: `26455449F510AD608AA3D720E57E2ABBABA7904DD4B98C20702E4EAB431DB97B`.
- The source document was not modified.
- No frontend or backend files were changed.
