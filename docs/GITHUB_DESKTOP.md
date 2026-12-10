# CrustGP website publishing and maintenance

## Official infrastructure

- Project: Crustacean Genome Project (CrustGP)
- GitHub organization: https://github.com/CrustGP
- Website repository: https://github.com/CrustGP/crustgp.github.io
- Official domain: https://crustgp.org
- Domain registrar and DNS provider: Cloudflare
- Website hosting: GitHub Pages
- Deployment method: GitHub Actions

## Local development

Clone the official repository:

    git clone https://github.com/CrustGP/crustgp.github.io.git
    cd crustgp.github.io

## Build and validate

The deployment environment uses Python 3.12 and Node.js 22.

    python3 scripts/build.py
    python3 scripts/check_site.py
    node --test tests/*.test.js

The generated website is located in dist/.

Edit source files under src/ rather than generated files in dist/.

## Publishing updates

1. Create a development branch.
2. Make and document the required changes.
3. Build the website and run all automated tests.
4. Review changes in a local browser.
5. Submit a pull request to main.
6. Obtain maintainer approval.
7. Merge the approved changes.

GitHub Actions builds, validates, and deploys the website.

## Recovery and portability

The website is a static site and does not require a database.
Its pages and data use relative paths.

Preserve the complete Git history, source datasets, provenance
metadata, build scripts, tests, and generated release artifacts.

A Git bundle can be used to restore the repository independently
of GitHub.

## Security

- Require two-factor authentication for organization members.
- Restrict repository administration to authorized maintainers.
- Protect the main branch against unauthorized changes.
- Never commit credentials, access tokens, or recovery codes.
- Maintain independent backups and documented recovery procedures.

## Browser validation

Before publishing a release, verify:

- Homepage and navigation
- Desktop and mobile layouts
- Genome Explorer tabs
- Taxonomic coverage figures
- Chart navigation
- Assembly record links
- Genome comparisons
- CSV downloads
- External resource links

## Scientific reproducibility

Preserve versioned data snapshots and their provenance.
Document changes to datasets and reconciliation methods.
Archive official releases in an appropriate scientific repository.

## Infrastructure status

This document describes the intended official infrastructure.
Deployment, branch protection, domain configuration, and
scientific archiving must be verified before launch.
