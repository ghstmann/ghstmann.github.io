# The site is at https://ghstmann.github.io/

**This page is not the site.** This is the repository, and what follows is notes for
whoever edits the pages. The site itself is <https://ghstmann.github.io/>.

Abstracts are posted there. Full texts are not, and go out by email on request.

## Layout

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Index of papers |
| `AUC_SE.html` | `/AUC_SE.html` | Mann and Lai, *Sizing a Credit Validation Sample* |
| `PIT_TTC.html` | `/PIT_TTC.html` | Mann and Zhao, *Point-in-Time or Through-the-Cycle?* |
| `404.html` | — | Not-found page |
| `robots.txt`, `sitemap.xml` | — | Crawler hints |
| `.nojekyll` | — | Serves files as-is. Without it, braces in an abstract can break the build. |

Edit the files here, commit and push. The site rebuilds in about a minute.

## Adding a blog post

Posts are Markdown. Put the file in `_posts/` named `YYYY-MM-DD-title.md`, with
front matter at the top:

```
---
layout: post
title: "The title"
summary: "One optional line shown on the Writing page."
---
```

`_drafts/` holds unfinished posts and is never published. `_drafts/example-how-a-post-works.md`
is a working template to copy. Posts appear at `/writing/<year>/<title>/` and are
listed at `/writing/`.

**The permalink setting in `_config.yml` ends in a slash, so Jekyll gives pretty URLs to
every file that has front matter.** A page called `writing.html` is served at `/writing/`,
not `/writing.html`. This is why the paper pages must stay exactly as they are, with no
front matter: Jekyll treats a file without front matter as a static file and copies it
through byte for byte, which is what keeps `/AUC_SE.html` at that address. Adding front
matter to a paper page to reuse the layout would silently move it to `/AUC_SE/` and break
any citation of the old URL.

The design lives in `_layouts/default.html`. Change it there and every page changes.

## Adding a paper

1. One self-contained `.html` file per paper, named `<SHORTNAME>.html`, modelled on
   `AUC_SE.html`. No JavaScript and no external fonts, scripts or stylesheets, so each
   page stands alone and nothing is fetched from a third party. Copy its `<style>` block
   verbatim rather than writing a new one, so the pages stay identical.
2. Put the full abstract on the page, visible without a sign-in, a click or a scroll.
3. Put the date of the version on a line of its own.
4. Google Scholar tags in `<head>`: `citation_title`, `citation_author` with
   `citation_author_institution` and `citation_author_email` for each author,
   `citation_publication_date` as `YYYY/MM/DD`, `citation_technical_report_institution`
   and `citation_keywords`.
5. No `citation_pdf_url`. These pages carry abstracts only.
6. Add `<link rel="canonical">` and the `og:` tags, both with the page's own full URL.
   GitHub Pages serves every page at two addresses, with and without the `.html`, so the
   canonical tag is what stops that counting as duplicate pages.
7. Include an email line for reaching the authors, and a citation in the footer.
8. Add the paper to the list in `index.html` and its URL to `sitemap.xml`.
9. Never rename or delete an existing `.html` file. The URLs are cited elsewhere and
   GitHub Pages cannot redirect.

Getting into Google Scholar depends far more on something linking here than on the tags.
