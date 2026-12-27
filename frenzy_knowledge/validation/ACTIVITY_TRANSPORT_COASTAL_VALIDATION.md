# Activities, Transport and Coastal Reconstruction Validation

## Result

**Passed.** All three catalogues and four relationship registers were re-read. Source references resolve to the preserved paragraph extraction with matching XML paths and exact cited text. Package and entity IDs were checked against the established catalogues; relationship classifications have selected supporting citations.

## Exact counts

- Activity and experience records: **26**; duplicate normalized activity names: **0**.
- Activity/package relationships: **109**; classifications: **{'explicitly_included_or_specified': 59, 'mentioned_but_unconfirmed': 26, 'general_association': 12, 'optional': 12}**.
- Activity/destination relationships: **344**; classifications: **{'optional': 32, 'general_association': 215, 'explicitly_included_or_specified': 97}**.
- Activity/package relationships supported by confirmed itinerary activity text: **83**; these are itinerary-specified, not automatically package inclusions.
- Owner-confirmed package inclusions: **0**; explicit inclusion-heading mentions with unconfirmed package ownership: **35**; optional: **12**; general association: **12**; mentioned but unconfirmed: **26**.
- Activity records with optional/conditional source-language evidence: **14**.
- Unique activity categories represented: **8** (Adventure and outdoor activities, Bird watching, Cultural experiences, Hiking and walking, Nature and conservation, Other documented experiences, Water and marine activities, Wildlife viewing and game drives).
- Transport/logistics records after exact normalized-passage consolidation: **1071**; duplicate source passages consolidated: **302**.
- Source-documented transport modes: **air, ferry, rail, road, watercraft**.
- Source-documented vehicle types: **4x4, Aircraft or plane, Boat, Bus, Dhow, Ferry, Jeep, Land Cruiser, Minibus, Safari vehicle, Train**.
- Transport record detail classifications: **{'explicitly_specified_in_source': 729, 'general': 52, 'unconfirmed': 223, 'optional': 67}**.
- Transport/package relationships: **480**; classifications: **{'mentioned_but_unconfirmed': 285, 'explicitly_included_or_specified': 194, 'optional': 1}**.
- Transport/destination relationships: **1156**; classifications: **{'general_association': 593, 'explicitly_included_or_specified': 532, 'optional': 31}**.
- Packages with transport explicitly specified by confirmed itinerary evidence: **29/29**.
- Transport records whose start point is not stated or cannot be unambiguously parsed: **949**; raw source text remains available.
- Coastal content records reusing existing destination IDs: **34**; duplicate coastal destination records: **0**.
- Coastal records using existing destination citations without a coastal-context paragraph: **1**; no beach-specific content is inferred for those records.
- Coastal destinations with source-supported beach-to-beach package references: **2**.
- Coastal/package relationships: **40** across **11** packages; classifications: **{'general_association': 13, 'explicitly_included_or_specified': 9, 'mentioned_but_unconfirmed': 17, 'optional': 1}**.
- Mentioned-but-unconfirmed package relationships: **328**; unresolved relationship rows: **0**.
- Unsupported relationships: **0**; invalid/mismatched source citations: **0**.
- Validation scope: unsupported means an invalid entity/package ID, duplicate relationship key, or selected relationship class without supporting citation evidence; source owners have not confirmed catalogued claims.
- Night-specific accommodation assignments: **0**; existing package owner decisions preserved: **46**.

## Decisions and unresolved issues

- Candidate package spans alone do not establish ownership. Their activity, transport, and coastal links remain `mentioned_but_unconfirmed` unless a confirmed identity itinerary supports the package link.
- An activity stated in an itinerary is itinerary-specified, not automatically a package inclusion. The activity/package register distinguishes itinerary text, optional wording, general association, and unconfirmed mentions. Inclusion-heading mentions whose package ownership is unconfirmed remain unconfirmed; no package-specific inclusion is owner-confirmed in this stage.
- Coastal destination and accommodation IDs are reused. Accommodation co-mentions are general source associations, not proof of package stay or property assignment.
- Lamu has destination-catalogue citations but no coastal-context paragraph excerpt; its beach-specific content remains unstated.
- Route endpoints are populated only when source text provides an unambiguous route connector. Distances, durations, vehicle capacities, and other specifications were not calculated or supplied from outside the source.
- Exact source distinctions, optional conditions, and unresolved relationships remain visible with citations. Cached page hints are unverified.
- The prior **46 package owner decisions** (29 historical pricing updates and 17 provisional/unresolved itinerary relationships) remain unchanged. No package, destination, or accommodation catalogue was rewritten.
- **35** inclusion-heading relationship rows remain unconfirmed as to package ownership; these were not promoted to confirmed package inclusions.

## Saved deliverables

- `activities/ACTIVITY_EXPERIENCE_MASTER_CATALOGUE.json`
- `transport/TRANSPORT_LOGISTICS_MASTER_CATALOGUE.json`
- `coastal/COASTAL_CONTENT_CATALOGUE.json`
- `relationships/ACTIVITY_PACKAGE_RELATIONSHIPS.csv`
- `relationships/ACTIVITY_DESTINATION_RELATIONSHIPS.csv`
- `relationships/TRANSPORT_PACKAGE_RELATIONSHIPS.csv`
- `relationships/COASTAL_PACKAGE_RELATIONSHIPS.csv`
- `validation/ACTIVITY_TRANSPORT_COASTAL_VALIDATION.md`
- `reports/ACTIVITY_TRANSPORT_COASTAL_REPORT.md`
- Updated `PROJECT_PROGRESS.md`
