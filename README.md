# ghstmann.github.io

Working-paper landing pages, served at <https://ghstmann.github.io/>.

**This repo is the canonical copy of these pages.** Edit here, commit, push. Pages
rebuilds in about a minute. Do not keep a second master copy in a project folder,
because more than one session writes to this repo.

## Layout

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Navigation page listing the papers. No `citation_*` tags. |
| `AUC_SE.html` | `/AUC_SE.html` | Mann and Lai, *Sizing a Credit Validation Sample* |

## Convention for adding a paper

1. One self-contained `.html` file per paper, named `<SHORTNAME>.html`. No JavaScript,
   no external fonts, scripts or stylesheets, so each page stands alone and nothing is
   fetched from a third party. Copy the structure of `AUC_SE.html`.
2. Put the full author-written abstract on the page, visible with no sign-in, no click
   and no scrolling. Google Scholar's content guidelines accept
   "the full text of the articles or their complete author-written abstracts", and list
   pre-prints and drafts as acceptable, so an abstract-only page qualifies. A page of
   bare bibliographic data without an abstract will not be considered.
3. Scholar tags in `<head>`: `citation_title`, `citation_author` plus
   `citation_author_institution` and `citation_author_email` for each author,
   `citation_publication_date` as `YYYY/MM/DD`, `citation_keywords`, and
   `citation_abstract_html_url` set to this page's own full URL.
4. **No `citation_pdf_url`,** because no PDF is hosted here. That is deliberate. Posting
   full text would collide with the publisher's warranty that the work "has not been
   published previously in any format or any territory of the world". An abstract
   publishes no part of the work.
5. Give the paper a "email the authors for a copy" line with real addresses.
6. Date the page to match whatever the journal has, not the build date.
7. Add a row to the list in `index.html`.
