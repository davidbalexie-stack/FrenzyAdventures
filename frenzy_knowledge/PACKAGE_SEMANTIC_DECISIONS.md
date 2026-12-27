# Package Semantic Decisions

## Scope and interpretation

This stage curates only the existing 72 package-title candidates, 16 supplemental title/route fragments, 48 itinerary-labeled source paragraphs, and their source references. It does not reconstruct destinations, accommodation, pricing, activities, transport, or coastal catalogs. Original extraction records are unchanged.

`confirmed_source_relationship` means the source text itself supports the title-to-itinerary link through an explicit matching route/duration or a direct day-by-day sequence with matching route context. It does not mean the business owner has approved the package or its current availability. Page values are cached layout hints only, not verified page numbers.

A nearby paragraph, title fragment, or price table alone never establishes a relationship. Generic marketing and customization text remains provisional. Conflicting or mismatching evidence is unresolved.

## Identity decisions

- **29 source-supported distinct package identities established** (`PKG-001` through `PKG-029`); each has at least one confirmed source-supported itinerary relation and is not one of the repeated exact-title candidate records.
- All **72 original title candidates** remain in `PACKAGE_IDENTITY_REGISTER.csv`, including unresolved ones. No source heading or extracted record was deleted or overwritten.
- **7 candidate records in 3 exact-title groups** are retained as repeated-heading candidates: the 9-day Classic Safari pair, the 3-day Amboseli air-safari pair, and the 7-day Diani-to-six-parks group. Exact title repetition is not proof of duplicate content or equivalent packages; no records were merged.
- **9 title candidates** are grouped as possible route/mode/duration variations (Samburu fly-in, coast-to-Mara fly-in, beach-to-beach duration, and Diani-to-Tsavo headings). They remain unresolved and separately recorded.
- The 16 fragments are classified individually. Five are possible route/duration variations, two are repeated-title/subheading candidates, and nine are provisional supplemental descriptions. None is promoted to a package identity.
- Historical source wording and alternatives remain in the original JSONL records; this register adds decisions only.

## Itinerary ownership decisions

The saved ownership register retains all 48 source itinerary links, including exact paragraph IDs, XML paths, verbatim text, and cached page hints. It contains **31 confirmed source-supported relationships**, **13 provisional associations**, and **4 unresolved relationships**. The 13 provisional and 4 unresolved relationships remain ambiguous; none has been forced to a package.

## Investigated conflicts

1. **`package-title-04601` - 10-day Best of Kenya vs. 12-day itinerary.** Paragraph `paragraph-04608` begins an itinerary-highlights/day sequence under the 10-day title. Paragraph `paragraph-04827` explicitly labels a 12-day/11-night itinerary, while paragraph `paragraph-04828` introduces a 12-day/9-parks title. The 12-day passage cannot be safely assigned across the title boundary; it remains unresolved. The 10-day highlights association is provisional because of this competing evidence. The following 12-day highlights link at `paragraph-04834` is also provisional pending review of the crossing boundary.
2. **`package-title-10441` - 1-day Tsavo East vs. Shimba Hills.** The title at paragraph `paragraph-10441` is followed by `SHIMBA HILLS NATIONAL PARK DAY TRIP ITINERARY` at `paragraph-10558`. This is an explicit route conflict; ownership remains unresolved and no correction or reassignment was made.

Two additional itinerary-link mismatches remain unresolved, not counted as the two explicit title conflicts: `paragraph-11998` (Masai Mara fly-in passage under a seven-day/six-park title) and `paragraph-12786` (Wasini dhow/dolphin day itinerary under a seven-day safari title).

## Preservation safeguards

- No exact-title candidates were merged or deleted.
- No accommodation was assigned to specific overnight stays.
- Historical prices and source tables were not changed.
- No page hint was promoted to an authoritative source page.
- Owner confirmation remains outstanding for every source-only decision.
