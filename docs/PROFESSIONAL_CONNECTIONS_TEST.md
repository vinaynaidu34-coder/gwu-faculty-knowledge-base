# Professional Connections Test Build

Published as a separate, non-production route at `/test-build/`.

## Included
- 49 current faculty starter records
- Public professional-profile candidate matches with confidence labels
- Official GW biography enrichment for 29 faculty records
- Search and filters for past employment, education/alma mater, licenses/certifications, publicly documented interests/service, and languages
- Field-level source type labels and data-quality notes

## Data policy
- Official GW biographies and CVs take precedence for institutional facts.
- Professional-profile provider data is candidate-match data, not verified identity. Match confidence is retained.
- No private or gated LinkedIn data is used.
- The interface labels documented research/professional topics and public service separately from personal causes; it does not infer a cause, political view, or identity.
- Credentials are shown only where explicitly stated in collected sources. Current validity must be checked with the issuing authority.
- Languages are shown only where explicitly disclosed by a collected source.
- Empty fields mean not found in the collected sources, not that none exist.

## Limitations
This is a test build over a 49-record starter dataset, not a complete census of GW faculty. It is not an official GW service. A second review pass should validate candidate LinkedIn identities and credentials before moving any field into the production directory.


## Batch release — 2026-12-18 (SEAS)

Added 10 faculty profiles from the GW School of Engineering and Applied Science. Official GW profile pages are the primary source for faculty identity, title, education, and research interests. Public LinkedIn profile content was added only for Jonathan P. Deason and Payman Dehghanian after matching names and GW affiliations; the remaining eight records retain an explicit no-match status rather than inferred profile links. This release remains part of the non-production test dataset.
