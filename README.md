# The site is at https://ghstmann.github.io/

**This page is not the site.** This is the repository, and what follows is notes for
whoever edits the pages. The site itself is <https://ghstmann.github.io/>.

Abstracts are posted there. Full texts are not, and go out by email on request.

## Layout

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Home. Short biography. |
| `research.html` | `/research.html` | Every paper, grouped by kind |
| `cv.html` | `/cv.html` | Curriculum vitae |
| `cv.pdf` | `/cv.pdf` | The same CV, for download |
| `AUC_SE.html` | `/AUC_SE.html` | Mann and Lai, *Sizing a Credit Validation Sample* |
| `PIT_TTC.html` | `/PIT_TTC.html` | Mann and Zhao, *Point-in-Time or Through-the-Cycle?* |
| `writing.html` | `/writing/` | List of blog posts |
| `style.css` | `/style.css` | The whole design, for every page |
| `404.html` | — | Not-found page |
| `robots.txt`, `sitemap.xml` | — | Crawler hints |

Edit the files here, commit and push. The site rebuilds in about a minute.

## The design

**All of it is in `style.css`.** Change it there and every page changes, including blog
posts. No page carries its own `<style>` block, and none should. The stylesheet is the
one file every page links, which is why a page can be copied without copying a design
with it.

Light background only, by request. There is deliberately no `prefers-color-scheme: dark`
block. No JavaScript, no external fonts, and nothing fetched from a third party.

The masthead and the three-item nav are repeated in each hand-written page because those
pages are static files rather than Jekyll pages. If the nav changes, change it in
`index.html`, `research.html`, `cv.html`, `AUC_SE.html`, `PIT_TTC.html`, `404.html` and
`_layouts/default.html`, all in one commit.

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
matter to a paper page would silently move it to `/AUC_SE/` and break any citation of the
old URL.

## Adding a paper

1. One `.html` file per paper, named `<SHORTNAME>.html`, modelled on `AUC_SE.html`. Link
   `/style.css` in the head. Do not write a `<style>` block.
2. No front matter. See the warning above.
3. Put the full abstract on the page, visible without a sign-in, a click or a scroll.
4. Put the date of the version on a line of its own.
5. Google Scholar tags in `<head>`: `citation_title`, `citation_author` with
   `citation_author_institution` and `citation_author_email` for each author,
   `citation_publication_date` as `YYYY/MM/DD`, `citation_technical_report_institution`
   and `citation_keywords`.
6. No `citation_pdf_url`. These pages carry abstracts only.
7. Add `<link rel="canonical">` and the `og:` tags, both with the page's own full URL.
   GitHub Pages serves every page at two addresses, with and without the `.html`, so the
   canonical tag is what stops that counting as duplicate pages.
8. Include an email line for reaching the authors, and a citation in the footer.
9. Add the paper to `research.html` and its URL to `sitemap.xml`.
10. Never rename or delete an existing `.html` file. The URLs are cited elsewhere and
    GitHub Pages cannot redirect.

Getting into Google Scholar depends far more on something linking here than on the tags.

## Rules

- `cv.html` is the CV. Do not add any other CV or résumé file to this repo.
- `cv.pdf` is generated from `cv.html`, never edited by hand. After changing the CV,
  regenerate it so the two cannot drift:

  ```
  python3 -m http.server 8000 &
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
    --no-pdf-header-footer --print-to-pdf=./cv.pdf http://127.0.0.1:8000/cv.html
  ```
- Published articles are linked by DOI. No article PDFs.
- Abstracts only for the working papers. Full texts go out by email.
- No photograph at present. The masthead leaves room for one.
