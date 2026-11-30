# ghstmann.github.io

Working-paper pages, served at <https://ghstmann.github.io/>.

## Layout

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Index of papers |
| `AUC_SE.html` | `/AUC_SE.html` | Mann and Lai, *Sizing a Credit Validation Sample* |

Edit the files here, commit and push. The site rebuilds in about a minute.

## Adding a paper

1. One self-contained `.html` file per paper, named `<SHORTNAME>.html`, modelled on
   `AUC_SE.html`. No JavaScript and no external fonts, scripts or stylesheets, so each
   page stands alone and nothing is fetched from a third party.
2. Put the full abstract on the page, visible without a sign-in, a click or a scroll.
3. Google Scholar tags in `<head>`: `citation_title`, `citation_author` with
   `citation_author_institution` and `citation_author_email` for each author,
   `citation_publication_date` as `YYYY/MM/DD`, `citation_keywords`, and
   `citation_abstract_html_url` set to the page's own full URL.
4. These pages carry abstracts only, so there is no `citation_pdf_url`. Full text is sent
   on request.
5. Include an email line for reaching the authors.
6. Date the page to match the version of record.
7. Add a row to the list in `index.html`.
