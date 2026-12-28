# IBS Documentation and Manual

A focused operational manual for **IBSWeb**, covering the Accounts Receivable, Accounts Payable and Treasury, and
General Ledger workflows. Read the [introduction](src/introduction.md) or browse the
[table of contents](src/SUMMARY.md).

## Preview locally

Install [mdBook](https://rust-lang.github.io/mdBook/guide/installation.html) (**v0.5.4**), then run from the
repository root:

```powershell
mdbook serve --open
```

To build static HTML into `book/` (ignored by Git):

```powershell
mdbook build
```

## Deploy to GitHub Pages

This repository includes [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), which builds the
book with **mdBook v0.5.4** and deploys `book/` via GitHub Actions on every push to `main` (or manual dispatch).

To enable deployment in GitHub:

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main` or run **Actions → Deploy mdBook to GitHub Pages → Run workflow**.

> **Privacy note:** Review repository visibility and your GitHub plan's Pages access controls before enabling GitHub
> Pages so internal operational documentation is not exposed publicly unintentionally.

## File organization

```text
IBSWeb-Docs/
    .github/workflows/
        deploy-pages.yml            GitHub Actions workflow for GitHub Pages
    README.md                       Build and deployment instructions
    SOURCES.md                      IBSWeb implementation references for content review
    IMAGES.md                       Flowchart and diagram register
    book.toml                       mdBook configuration
    .gitignore                      Ignores generated book/ output
    theme/
        diagrams.css                Wider layout, clean tables, and dark-mode diagram support
    src/
        SUMMARY.md                  Chapter order and navigation
        introduction.md
        accounts-receivable/
        accounts-payable/
        accounting-and-reports/
```

## Content status

This edition mirrors the scope of IBSWeb's AR/AP/GL operational manual (Figures 1–8 plus General Ledger), verified
against **IBSWeb v5.7.4** on **28 December 2026**. See [SOURCES.md](SOURCES.md) for implementation references and
[IMAGES.md](IMAGES.md) for the embedded flowcharts.
