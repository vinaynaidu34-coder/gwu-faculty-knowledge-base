# GW Faculty Knowledge Base

A free, open, GitHub Pages-ready academic discovery directory for George Washington University, based on the supplied mobile wireframe.

## Sections
Expertise · Alma Maters · Publications · Companies · Student Profile · Opportunities · Professor Portal

## Current status
First working static-site foundation. Included faculty records are a verified starter sample, not yet a complete census of every department. The GW Bulletin faculty listing is the primary roster source; school and department directories enrich profile-level information. Every record stores its source URL and verification status.

## Deployment

GitHub Pages deployment is configured through `.github/workflows/pages.yml`. A push to `main` triggers the deployment workflow; the workflow attempts to enable Pages automatically. If GitHub blocks initial enablement, select **Settings → Pages → Build and deployment → Source: GitHub Actions** once.

## Run locally
Open index.html through any static HTTP server. No build step, backend, API key, paid service, or framework is required.

## Deploy with GitHub Pages
Repository Settings → Pages → Deploy from a branch → main → / (root).

## Data model
See docs/DATA_MODEL.md, docs/SOURCES.md, and data/faculty.json.

## Data policy
- Use official GW sources as authoritative for appointment, department, title and contact details.
- Use public professional/research sources (ORCID, PubMed, Crossref, OpenAlex, Google Scholar pages, institutional bios, and accessible LinkedIn public pages) only for fields they support.
- LinkedIn is a discovery/verification aid, not a source to scrape behind login or bypass access controls.
- Do not infer personal details or collect private contact details.
- Preserve source URL, retrieval date, and field-level confidence.
- Mark unknown values null; never fabricate degrees, publications, employers or expertise.
- Respect source terms, robots rules, copyright and rate limits. Store bibliographic metadata and links, not full copyrighted article text.

## Experimental professional-connections test build

The latest test build is available at [`/test-build/`](test-build/). It adds searchable career history, education/alma-mater connections, explicitly documented licenses and certifications, publicly documented interests/service, and languages across the 39-record starter dataset. Official GW biographies are used as the preferred source; LinkedIn-derived matches remain confidence-labelled candidates. This test build is separate from the production directory and does not overwrite `data/faculty.json`.

Test dataset: [`data/enrichment/faculty-professional-connections-test.json`](data/enrichment/faculty-professional-connections-test.json). Methodology: [`docs/PROFESSIONAL_CONNECTIONS_TEST.md`](docs/PROFESSIONAL_CONNECTIONS_TEST.md).

## Next milestone
Complete department-by-department roster ingestion from official GW school and department directories, then enrich faculty profiles with publications, education, expertise and affiliations.


Deployment trigger check: 2026-12-10.
