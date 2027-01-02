# Comprehensive Cross-Catalogue Audit Report

## Scope and outcome

This audit checked the completed package, pricing, inclusion/exclusion, destination, accommodation, activity, transport, and coastal catalogues and their relationships. It used the established IDs, source references, classification registers, source-order records, and preserved DOCX extraction. It did not repeat extraction or reconstruct content, resolve owner decisions, modify transport fields, or begin website work.

**Outcome:** The saved catalogues are structurally consistent. All audited entity references and source citations resolve; there are no duplicate entity IDs/names, duplicated relationship pairs, unsupported selected relationship classifications, or mismatches between embedded package links and relationship registers after a directly evidenced correction. The audit found unresolved evidence and record-grain limitations that remain documented for review.

## Catalogue inventory

| Content | Exact count | Notes |
|---|---:|---|
| Package identities and master records | 29 | Established identities retained |
| Package identity itineraries | 29 | Confirmed itinerary sequence only |
| Itinerary ownership records | 48 | 31 confirmed from source evidence; 13 provisional; 4 unresolved |
| Historical pricing register rows | 1,141 | 1,119 paragraph records and 22 source tables; all historical labels preserved |
| Packages with historical price-update decision | 29 | Owner update/revalidation remains required |
| Inclusion/exclusion records | 462 | Explicit items, optional/general claims, and missing statuses remain distinguished |
| Package completeness records | 29 | 26 complete; 3 incomplete |
| Destination records | 132 | 35 lack source location evidence |
| Accommodation records | 263 | 255 named/property candidates and 8 category/general records; 122 candidates have unresolved locations |
| Activity records | 26 | Source-supported consolidated records |
| Transport records | 1,071 | Normalized source-passage clusters, not canonical entities |
| Coastal records | 34 | Existing destination/accommodation IDs reused |

The incomplete package records remain `PKG-011` (explicit inclusion section and start point missing), `PKG-028` (explicit inclusion and exclusion sections and end point missing), and `PKG-029` (explicit inclusion and exclusion sections missing). No values were filled by assumption.

## Cross-catalogue relationship findings

| Pair | Rows | Classes |
|---|---:|---|
| Destination ↔ package | 192 | 103 explicit itinerary destination; 4 named option; 50 general geographic association; 27 mentioned but unconfirmed; 8 unresolved |
| Accommodation ↔ package | 907 | 835 mentioned but unconfirmed; 66 category/general option; 6 named accommodation option |
| Activity ↔ package | 109 | 59 explicitly included or specified; 26 mentioned but unconfirmed; 12 general; 12 optional |
| Activity ↔ destination | 344 | 97 explicitly included or specified; 215 general; 32 optional |
| Transport ↔ package | 480 | 194 explicitly specified; 285 mentioned but unconfirmed; 1 optional |
| Transport ↔ destination | 1,156 | 532 explicitly specified; 593 general; 31 optional |
| Coastal ↔ package | 40 | 9 explicitly specified; 17 mentioned but unconfirmed; 13 general; 1 optional |

Destination, accommodation, activity, and transport relationship registers cover all 29 packages. The coastal register covers 11 packages, with 23 coastal destination records lacking a package link. All relationship rows point to valid package/entity IDs, and no package/entity pair is duplicated.

The relationship class `explicitly_included_or_specified` is not a synonym for “included.” In activity links it can mean that an activity is specified in a confirmed itinerary. Eighty-three activity/package rows carry confirmed-itinerary citations; this does not assert inclusion in the quoted price. Thirty-five inclusion-heading evidence links still lack owner-confirmed package ownership. Within those 35 links, the aggregate pair classifications are 28 explicitly included/specified, 4 general, and 3 mentioned but unconfirmed because other evidence may support the overall pair. **No activity inclusion is owner-confirmed as a package inclusion.**

Likewise, transport links with explicit route or itinerary prose are not necessarily package-specific transport inclusions. Thirty-one transport/package rows have no extracted mode, vehicle, endpoints, pickup/transfer, drive/connection, or parsed route detail and require review before being treated as an arrangement.

No accommodation is assigned to a particular night. There are zero explicitly assigned properties; named property options and category/general mentions remain distinct. All 29 packages have some accommodation relationship mention, but only 28 have an accommodation mention in a confirmed itinerary, and 23 have a confirmed-itinerary property option/category or direct property mention. These counts do not represent selected stays.

## Transport: what 1,071 represents

The transport catalogue does **not** contain 1,071 deduplicated transport entities. Each `TRANS-*` ID represents a distinct normalized source-passage cluster:

- 1,071 passage clusters retain 1,373 distinct source paragraph references.
- 302 additional repeated mentions were consolidated across 110 clusters.
- A unique count of actual vehicles, routes, or arrangements is not determinable from the current schema. A shared vehicle/mode label is not sufficient evidence to merge source passages.
- The separate heuristic transport index has 1,385 unique source IDs: 1,133 overlap the curated passage clusters, 252 appear only in the index, and 240 curated evidence paragraphs are not in the index.

Five mode labels occur: road 644, air 199, watercraft 30, rail 11, and ferry 8. Eleven vehicle-type labels occur: Jeep 305, 4x4 284, Land Cruiser 111, Boat 27, Safari vehicle 25, Train 16, Ferry 8, Minibus 5, Dhow 4, Bus 2, and Aircraft or plane 1. These counts describe labels attached to passages and must not be presented as numbers of vehicles or distinct arrangements.

The parser filled both route endpoints for 122 records, producing 87 distinct endpoint pairs; 949 records have both endpoints unparsed. At least two endpoint parses are demonstrably unreliable:

- `TRANS-0024`: “Nairobi-Mombasa Highway” was interpreted as a route endpoint, despite the passage stating pickup in Nairobi and arrival at Amboseli.
- `TRANS-0078`: Masai Mara → Great Rift Valley was parsed, despite the source describing travel from Nairobi to Masai Mara and mentioning the Rift as scenery.

These are not the only fields requiring review: no assumption was made that the remaining 120 parsed routes are correct. Parsed endpoint fields were not modified in this audit.

## Owner decisions and other open evidence

The existing **46 package owner decisions were preserved**:

- **29** historical price updates.
- **17** provisional or unresolved itinerary relationships (13 provisional and 4 unresolved).

The two explicit title/itinerary conflicts and two additional mismatched passages remain unresolved. Nine possible package-variation title candidates and five possible route/duration variation fragments remain separate. No title candidate, package identity, or source record was merged or deleted.

The 22 price-table/package associations are a separate association review register: 16 provisional and 6 ambiguous due to intervening title fragments. All source table cells and historical price values remain unchanged. These are not treated as resolutions of the 29 price-update decisions.

Other source-limited items:

- 35 destination records have no source location evidence; 122 accommodation candidates have unresolved locations.
- Three coastal records lack beach-holiday descriptions. Lamu has destination-catalogue citations but no coastal-context paragraph excerpt.
- Cached page markers remain unverified. Document properties report 736 pages, while the parsed attachment labels pages through 737.
- Five inclusion/exclusion rows intentionally contain no quoted source text because they record a not-found/missing-section status. Their source IDs resolve and they are not evidence of a source contradiction.

## Audit deliverables and checks

The record-level audit ledger contains **23,290 rows**. The resulting checks report:

- **0** invalid entity IDs; **0** duplicate IDs; **0** duplicate normalized primary names.
- **0** invalid source IDs or XML paths; **0** source-text mismatches; **0** source-table cell mismatches.
- **0** duplicated relationship pairs; **0** selected-classification support mismatches; **0** embedded-array/register mismatches.
- All package historical price records retain `Historical – Owner Update Required`.
- Original DOCX SHA-256 remains `26455449F510AD608AA3D720E57E2ABBABA7904DD4B98C20702E4EAB431DB97B`.

The issue register contains **307 rows**: 2 corrections completed during this audit and 305 open review items or evidence gaps. The two completed corrections are the `PKG-026` → `DEST-009` and `PKG-026` → `DEST-013` relationship classifications, corrected from named destination option to general geographic association based on existing paragraph `paragraph-10964`. No IDs or relationships were removed.

Recommendations are not completed corrections. In particular, keep the 31 low-detail transport links and all parsed route endpoints under review; keep inclusion separate from itinerary specification; and do not resolve package ownership, table attribution, or location gaps without direct source evidence or owner approval.

## Files created or updated

- `validation/CROSS_CATALOGUE_VALIDATION.md`
- `reports/CROSS_CATALOGUE_AUDIT_REPORT.md`
- `relationships/CROSS_CATALOGUE_ISSUES_REGISTER.csv`
- `validation/CATALOGUE_ID_AND_REFERENCE_AUDIT.csv`
- Updated `PROJECT_PROGRESS.md`
- Updated destination relationship classification and the related destination report/validation counts for the two source-supported corrections.

No frontend or backend files were modified. Website integration, SEO, metadata, sitemap, and Playwright work remain out of scope.
