# Destination and Accommodation Reconstruction Validation

## Result

**Passed.** The destination and accommodation catalogues and package relationship registers were re-read and checked against the preserved extraction. Every emitted paragraph citation resolves with a matching XML path and exact source text. Package and entity IDs, duplicate pairs, relationship classifications, and unconfirmed source-span associations were checked.

## Exact counts

- Destination catalogue records: **132**; duplicate IDs: **0**; duplicate normalized primary names: **0**; source name variants retained within records: **79**.
- Destination records with source location evidence: **97**; missing/unresolved location evidence: **35**.
- Named accommodation/property candidates: **255** (**6** explicitly named in headings, **125** named options, **17** unverified property mentions); general/category records: **8**.
- Duplicate accommodation IDs: **0**; duplicate normalized primary names: **0**; source name variants retained within candidates: **20**.
- Named property candidates with source location evidence: **133**; unresolved locations: **122**.
- Destination/package relationships: **192** across **29/29** packages; unlinked packages: **0** (none); duplicate package/entity pairs: **0**.
- Destination relationship classifications after the cross-catalogue audit correction: **{'explicit_itinerary_destination': 103, 'named_destination_option': 4, 'general_geographic_association': 50, 'unresolved': 8, 'mentioned_but_unconfirmed': 27}**.
- Accommodation/package relationships: **907** across **29/29** packages; packages without any cited accommodation mention: **0** (none); duplicate package/entity pairs: **0**.
- Accommodation relationship classifications: **{'mentioned_but_unconfirmed': 835, 'category_or_general_accommodation_option': 66, 'named_accommodation_option': 6}**.
- Packages with an accommodation mention in a confirmed itinerary passage: **28/29**; packages without one: **1**.
- Packages with a confirmed-itinerary property option/category or direct property mention: **23/29**; packages without one: **6**.
- Explicit property mentions with direct stay/overnight wording: **0**; general/category option links in confirmed itinerary text: **66**.
- Night-specific property assignments created: **0**.
- Invalid/mismatched source citations: **0**; unsupported package/entity relationships: **0**.

## Interpretation and unresolved issues

- Destination links from package source spans remain low-confidence and not owner-confirmed. Accommodation links from source spans alone are classified as mentioned-but-unconfirmed even when the passage contains stay/option wording; higher package-specific classifications require a passage in the confirmed identity itinerary.
- Destination location, description, wildlife, attraction, activity, and access claims are quoted source evidence, not independently validated facts or current travel advice.
- Destination locations not stated in the reviewed source excerpts remain unresolved; no external geography was added.
- Property candidates marked unverified retain the exact cited source text and are not represented as confirmed or currently available properties.
- Property locations are retained only when source language and a destination co-mention occur together. These are source co-mentions, not independently verified geocoding; missing/ambiguous property locations remain unresolved.
- Named property relationships do not imply a specific stay or night. **No overnight assignments were made.**
- `PKG-011`, `PKG-028`, and `PKG-029` were not completed by inference. The established package catalogue and its **46 owner decisions** (29 historical price updates and 17 provisional/unresolved itinerary relationships) were not edited.
- The two explicit itinerary conflicts and two additional mismatches remain untouched in the existing itinerary ownership register.
- All cached page hints remain unverified.

## Cross-catalogue audit correction

Two `PKG-026` destination relationship rows (`DEST-009` and `DEST-013`) had a selected `named_destination_option` classification but zero supporting references. The related evidence in source paragraph `paragraph-10964` explicitly supports only `general_geographic_association` (Mombasa and Nairobi occur in the Mombasa-Nairobi highway description). The two classifications and supporting citation fields were corrected from that existing evidence. No relationship was removed and no IDs changed.

## Saved deliverables

- `destinations/DESTINATION_MASTER_CATALOGUE.json`
- `accommodation/ACCOMMODATION_MASTER_CATALOGUE.json`
- `relationships/DESTINATION_PACKAGE_RELATIONSHIPS.csv`
- `relationships/ACCOMMODATION_PACKAGE_RELATIONSHIPS.csv`
- `destinations/DESTINATION_CURATION_REPORT.md`
- `accommodation/ACCOMMODATION_CURATION_REPORT.md`
- `validation/DESTINATION_ACCOMMODATION_VALIDATION.md`
- Updated `PROJECT_PROGRESS.md`
