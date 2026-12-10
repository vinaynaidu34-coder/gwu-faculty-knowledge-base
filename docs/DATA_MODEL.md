# Database and directory information architecture

## Product navigation

The landing page is intentionally minimal: a global search that searches the entire directory and a three-bar navigation menu with four primary discovery areas.

1. **Opportunities** — search opportunities and connect each result to its host faculty member, department, GW school, and external organization.
2. **Faculty** — search all faculty, then filter by school, sub-school/department, and subject or expertise.
3. **Research** — search research topics, projects, publications, methods, and keywords; every research record should resolve to the faculty and academic units associated with it.
4. **Endorsements** — discover evidence-backed faculty affiliations with companies, universities, and other organizations. Relationship evidence may include research collaboration, conference participation, lectures/talks, teaching, consulting, or direct employment/work.

“Endorsements” is a discovery label, not a claim that a professor personally recommends an institution. The database should call these records **affiliations and professional connections** and preserve the relationship type and evidence.

## Recommended normalized entities

Use stable IDs and many-to-many join records rather than storing organization names as unstructured strings.

### Faculty
`id, name, title, appointment_type, school_id, department_id, profile_url, email_public, phone_public, office, education[], expertise_ids[], verification_status, last_verified`

### Schools and academic units
- **School:** `id, name, abbreviation, official_url`
- **Department / sub-school:** `id, school_id, parent_unit_id, name, unit_type, official_url`
- **Subject / expertise:** `id, canonical_label, broader_subject_id`
- **Faculty expertise:** `faculty_id, subject_id, source_id, confidence, source_wording`

### Research
- **Research record:** `id, title, abstract_or_summary, research_type, topics[], methods[], date, DOI/URL, status`
- **Research participation:** `research_id, faculty_id, role, school_id, department_id, source_id`
- **Publication:** `id, title, year, DOI, venue, publication_type, URL, authors[]`
- **Publication authorship:** `publication_id, faculty_id, author_position, source_id`

This makes a research search return both the work and the faculty behind it. A topic can connect to multiple faculty, departments, and schools.

### Opportunities
- **Opportunity:** `id, title, description, opportunity_type, eligibility, location_or_mode, deadline, status, official_url, source_id, last_checked`
- **Opportunity host:** `opportunity_id, school_id, department_id, faculty_id, organization_id, host_role`
- **Opportunity topic:** `opportunity_id, subject_id`

Opportunity types can include research assistantships, internships, fellowships, grants, labs seeking collaborators, mentorship programs, events, and external partner opportunities. Store dates and active/expired status; do not imply an opportunity is active without a recent check.

### Organizations and affiliations
- **Organization:** `id, name, organization_type, website, location`
- **Affiliation:** `id, faculty_id, organization_id, relationship_type, role_or_description, start_date, end_date, current_status, evidence_summary, source_id, verification_status`
- **Affiliation context:** `affiliation_id, research_id, event_id, publication_id, opportunity_id`
- **Event:** `id, name, event_type, host_organization_id, date, official_url, source_id`

Controlled relationship types should distinguish: employment, consulting, research collaboration, grant/project partnership, visiting appointment, education/alumni, conference participation, invited lecture/talk, advisory/board role, teaching, and publication co-authorship. Never collapse these into a generic “endorsed by” relationship.

### Sources and provenance
`id, url, publisher, source_type, retrieved_at, supports_fields[], evidence_excerpt_or_summary, verification_status`

Every non-trivial claim should have a source. Preserve whether a relationship is current, historical, or date-unknown. Null means unknown/not yet collected, not “none”.

## Search behavior

- **Global search:** federated search over faculty, schools, departments, subjects, research, publications, opportunities, organizations, events, and affiliations.
- **Faculty search:** name/title/expertise/subject/school/department; cascading school → department/sub-school → subject filters.
- **Research search:** match title, abstract/summary, topics, methods, publication metadata; return associated faculty and academic units.
- **Opportunities search:** match title, description, type, topics, host school/department/faculty, and partner organization.
- **Endorsements search:** match organization, faculty, school, relationship type, event/research context, and dates; display evidence and source.

## Matching and quality controls

- Use stable entity IDs and explicit join records for every cross-link.
- Keep current and historical appointments/affiliations distinct.
- Show source, retrieval date, and verification status on detail views.
- Do not infer expertise, affiliation, or endorsement from a name match alone.
- Do not scrape gated/private LinkedIn data or store sensitive personal information.
- Do not represent a missing record as proof that no relationship exists.
- Keep publication metadata and links; do not reproduce full copyrighted publication text.
- The current JSON dataset is a starter sample. The interface and schema are prepared for expansion, but a complete GW census and populated research/opportunity/affiliation datasets remain future ingestion work.
