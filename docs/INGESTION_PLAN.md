# Department-wide ingestion plan

## Scope
Target every school and every academic department/program that maintains faculty. Use the official GW Bulletin as the university-wide baseline, then school and department directories as the detail source. Deduplicate joint appointments by person ID while preserving all appointments.

## First coverage map
- Columbian College of Arts and Sciences: GW identifies 42 academic departments/programs. The public page lists programs across arts/design, humanities, quantitative fields, natural/forensic sciences, policy/public affairs, and social/behavioral sciences. The directory file currently captures its displayed academic-unit names; some are programs rather than standalone administrative departments.
- School of Engineering and Applied Science: Biomedical Engineering; Civil & Environmental Engineering; Computer Science; Electrical & Computer Engineering; Engineering Management & Systems Engineering; Mechanical & Aerospace Engineering.
- GW School of Business: Accountancy; Decision Sciences; Finance; Information Systems and Technology Management; International Business; Management; Marketing; Strategic Management & Public Policy. The official site groups these under the School's academic departments.
- Graduate School of Education and Human Development: Counseling & Human Development; Curriculum and Pedagogy; Educational Leadership; Human and Organizational Learning; Special Education and Disability Studies.
- Elliott School of International Affairs
- GW Law
- Milken Institute School of Public Health
- School of Medicine and Health Sciences
- School of Nursing
- College of Professional Studies

The remaining school-level directories must be mapped to their full department lists and ingested. The department index marks these as pending rather than implying completion.

## Faculty record workflow
1. Extract roster names and appointments from the official GW Bulletin and school/department directory.
2. Normalize names, department names, school names, title strings and duplicate/joint appointments.
3. Link each record to the official faculty profile; retain the source URL for each field.
4. Enrich education and career history only from public institutional bios, public CVs, ORCID, official company biographies or accessible public professional profiles.
5. Enrich scholarly output from Crossref, OpenAlex, PubMed and institutional repositories; match by ORCID or verified author identity when possible. Avoid name-only joins where ambiguity exists.
6. Capture research areas using the faculty member's own lab/profile language first; add normalized taxonomy tags only with evidence.
7. Mark the record's verification status and last-checked date. Keep unsupported fields null.
8. Recheck current appointments periodically and preserve historical affiliations separately.

## Free-source policy
Use open university pages, public CVs, ORCID public records, OpenAlex, Crossref and PubMed. LinkedIn may be used only through pages accessible without login and without bypassing access controls. Do not use paid enrichment, paid scraping credits, private data brokers, or gated personal data without explicit approval.

## Batch tracking
A batch is complete only when all departments in its scope have a roster source, all roster entries have been normalized and deduplicated, and each imported record has at least one attributable source. Faculty details beyond the roster are enriched in subsequent passes.
