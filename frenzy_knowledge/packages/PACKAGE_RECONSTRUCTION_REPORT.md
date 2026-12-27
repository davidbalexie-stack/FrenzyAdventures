# Package Reconstruction Report

## Stage result

Reconstructed structured records for all **29 source-supported package identities** from commit `547927c`. The stage uses existing identity, fragment, itinerary-ownership, candidate-span, and price-table evidence; it does not repeat identity discovery. Source passages are retained verbatim with paragraph/table IDs, XML paths, and unverified cached-page hints. No frontend/backend or out-of-scope destination, accommodation, or activity catalogues were modified.

## Exact counts

| Measure | Count |
|---|---:|
| Package identities represented | 29 |
| Core package records complete / incomplete | 26 / 3 |
| Reconstructed package-specific confirmed itineraries | 29 |
| Confirmed source relationship rows retained (includes two repeated-title records not in the 29 identities) | 31 |
| Provisional itinerary relationships retained separately | 13 |
| Unresolved itinerary relationships retained separately | 4 |
| Packages with historical numeric pricing evidence in source spans | 29 |
| Packages with candidate historical price tables | 8 |
| Historical price-table records retained | 22 |
| Packages with explicit inclusion and exclusion sections | 26 |
| Remaining owner decision items (package price updates + nonconfirmed itinerary links) | 46 (29 + 17) |

Completeness rule: a core record is **complete** only if every title-stated itinerary day is present and both explicit inclusion and exclusion lists have source evidence. Pricing, accommodation and other field gaps are separately represented with source/missing statuses; completeness does not imply owner approval.

## Pricing and uncertainty

All historical amounts are labeled `Historical – Owner Update Required`; no values were recalculated or replaced. Numeric source pricing was found for 29 identities in paragraph text and/or linked tables. 22 original currency tables across 8 package candidates are retained with their raw cell matrices. Table associations remain **provisional or ambiguous**: 16 provisional and 6 ambiguous. The pricing register separates exact source paragraph statements from table matrices and optional extras/supplements. Currency is marked only when stated in the source context; a bare `$` is not silently normalized.

## Itinerary and completeness findings

- The 29 catalogue itineraries use only the 29 identities' confirmed source-supported relationships. Day text is verbatim source paragraph text grouped by explicit day labels.
- All **13 provisional** and **4 unresolved** relationships remain in the itinerary JSON's relationship ledger; none is attached as a confirmed day-by-day itinerary.
- All 29 identified itineraries have title-stated day-number coverage. Repeated day-label text occurring after a full schedule is retained as unassigned source text rather than attached to a day.
- Three package candidates lack at least one explicit inclusion/exclusion list in the reviewed source span; general marketing claims remain classified separately.
- The two previously identified title/itinerary conflicts, plus the two additional mismatched passages, remain unresolved in the relationship ledger.
- Accommodation wording/options are retained as source mentions. No night-to-property assignments were created.

## Deliverables

- `packages/PACKAGE_MASTER_CATALOGUE.json`
- `packages/PACKAGE_ITINERARIES.json`
- `packages/PACKAGE_PRICING_REGISTER.csv`
- `packages/PACKAGE_INCLUSIONS_EXCLUSIONS.csv`
- `packages/PACKAGE_COMPLETENESS_REGISTER.csv`
- `packages/PACKAGE_RECONSTRUCTION_REPORT.md`
- `packages/PACKAGE_RECONSTRUCTION_VALIDATION.md`
- Updated `PROJECT_PROGRESS.md`

## Next action

Stop for owner review. Do not begin destination, accommodation, activity, or website integration work until separately approved.
