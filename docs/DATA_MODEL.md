# Data model

JSON files use stable IDs and normalized relationships. A database can replace the JSON layer later without changing the wireframe.

## Faculty record
id, name, title, department, school, appointment_type, profile_url, email_public, phone_public, office, education[], expertise[], publications[], companies[], opportunities[], alma_matters[], sources[], verification_status, last_verified.

## Normalized entities
- Departments: name, school ID, official URL.
- Schools: official name, abbreviation, website.
- Expertise: controlled vocabulary plus original source phrasing; do not silently assign inferred tags.
- Education: institution, credential, field, year (nullable), source.
- Publications: title, year, type, DOI/URL, authors, venue, source. Metadata only.
- Companies: organization, relationship type, dates (nullable), source.
- Opportunities: title, type, host faculty/department, deadline, status, official URL, source.
- Students: opt-in profile fields only; interests and goals are user-supplied, not scraped.
- Sources: URL, publisher, source type, retrieval date, field coverage, notes.

## Verification states
- official_roster: appears in current official GW roster.
- official_profile: details confirmed on an official GW profile.
- cross_verified: important claims corroborated by an independent authoritative source.
- needs_review: candidate record or incomplete evidence.
- inactive_or_historical: historical reference; not presented as current faculty.

## Matching
Student-to-faculty matching should be explainable: exact expertise overlap, department relevance, publication topic overlap, and opportunity fit. Do not use protected traits or sensitive personal data.
