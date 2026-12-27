# Package Semantic Curation Report

## Result

Package title and itinerary evidence is now registered in persistent CSV files. The process distinguishes source-supported links from provisional and unresolved relationships; it does not claim owner approval. No unrelated category reconstruction or website integration was performed.

## Validation counts

| Measure | Count |
|---|---:|
| Original package-title candidates retained | 72 |
| Supplemental title/route fragments retained | 16 |
| Source-supported distinct package identities established | 29 |
| Confirmed source-supported package-itinerary relationships | 31 |
| Provisional package-itinerary associations | 13 |
| Unresolved package-itinerary relationships | 4 |
| Remaining ambiguous relationships (provisional + unresolved) | 17 |
| Exact repeated-title candidate records / groups | 7 / 3 |
| Possible route/mode/duration variation title candidates | 9 |
| Possible variation title fragments | 5 |
| Combined duplicate/variation candidate records (across registers) | 21 |
| Unresolved explicit title/itinerary conflict cases | 2 |
| Night-specific accommodation assignments | 0 |

The combined duplicate/variation count covers distinct candidate records: seven repeated exact-title package candidates, nine possible variation package-title candidates, and five possible-variation fragments. These labels do not imply merging.

## Conflict disposition

- `package-title-04601`: 10-day title versus 12-day itinerary at `paragraph-04827`; retained unresolved. Highlights at `paragraph-04608` and the following 12-day highlights at `paragraph-04834` remain provisional.
- `package-title-10441`: 1-day Tsavo East title versus Shimba Hills itinerary at `paragraph-10558`; retained unresolved.
- Additional mismatched itinerary passages `paragraph-11998` and `paragraph-12786` remain unresolved, separate from the two explicit conflicts above.

## Deliverables

- `frenzy_knowledge/PACKAGE_IDENTITY_REGISTER.csv`
- `frenzy_knowledge/PACKAGE_TITLE_FRAGMENT_REGISTER.csv`
- `frenzy_knowledge/PACKAGE_ITINERARY_OWNERSHIP.csv`
- `frenzy_knowledge/PACKAGE_SEMANTIC_DECISIONS.md`
- `frenzy_knowledge/PACKAGE_SEMANTIC_CURATION_REPORT.md`
- `frenzy_knowledge/PACKAGE_SEMANTIC_CURATION_VALIDATION.md`
- Updated `frenzy_knowledge/PROJECT_PROGRESS.md`

## Next action

Stop for review. Do not begin destination, accommodation, pricing, or activity reconstruction until separately approved.
