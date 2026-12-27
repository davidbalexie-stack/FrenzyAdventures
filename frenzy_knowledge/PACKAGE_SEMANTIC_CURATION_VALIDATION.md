# Package Semantic Curation Validation

## Result

**Passed.** All requested registers and reports were saved and re-read from disk. Every title, fragment, and itinerary record points to the exact preserved source paragraph.

## Exact checks

- Package identity register rows: **72**; unique candidate IDs: **72/72**; each title text and XML path matches the extracted paragraph record.
- Title fragment register rows: **16**; unique fragment IDs: **16/16**; each fragment text matches the extracted paragraph record.
- Itinerary ownership rows: **48**; unique relationship IDs: **48/48**; all itinerary text, paragraph IDs, XML paths, and parent candidate IDs resolve to source records.
- Confirmed / provisional / unresolved relationship classifications: **31 / 13 / 4**.
- Distinct source-supported package identities: **29**. Exact repeated title records were not counted as distinct identities.
- Exact repeated-title candidate rows: **7** across 3 title groups. Possible variation title candidates/fragments: **9 / 5**.
- Explicit unresolved title/itinerary conflicts: **2**; additional unresolved mismatch relationships: **2**.
- Page hints remain marked unverified; no authoritative page references were asserted.
- Night-specific accommodation assignments: **0**. Original source extraction and prior candidate/review records were not modified.

## Scope note

A confirmed relationship is confirmed from source evidence only, not owner approval. Provisional and unresolved records remain available for review; no relationship was forced based only on adjacency.
