# s3c0nd.github.io

Personal academic homepage of Weiliang Qi, built with [al-folio](https://github.com/alshedivat/al-folio) v1
and restyled as a dark, single-page layout.

## Where things live

| What                                   | File                                   |
| -------------------------------------- | -------------------------------------- |
| Name, URL, nav anchors, site options   | `_config.yml`                          |
| Bio, tagline, contact links, photo     | `_pages/about.md` (photo in `assets/img/`) |
| Publications                           | `_bibliography/papers.bib`             |
| Publication thumbnails                 | `assets/img/publication_preview/` + `preview = {file.png}` in the bib entry |
| News                                   | `_news/*.md` (one file per item)       |
| Experience / Education / Awards        | `_data/timeline.yml`                   |
| Colors and layout                      | `_sass/_custom.scss`                   |

Extra bibtex fields understood by the publication cards: `abbr` (venue pill), `role` (e.g. `First Author`),
`highlight` (e.g. `Oral`), `tldr` (one-line summary), `selected = {true}` (show on the home page),
plus `pdf`, `arxiv`, `html`, `doi`, `code`, `dataset`, `website`, `video`, `slides`, `poster`, `abstract`, `bibtex_show`.

## Local overrides of al-folio gem files

al-folio v1 ships its layouts and styles in the `al_folio_core` gem. This site overrides:

- `_layouts/about.liquid` – single-page home (hero, news, publications, timeline)
- `_layouts/bib.liquid` – publication cards
- `_includes/header.liquid` – adds `nav_anchors` links to the navbar
- `assets/css/main.scss` – adds `@use "custom";`

After upgrading the gem, compare these with the upstream versions (`bundle exec al-folio upgrade overrides audit`).

## Build and deploy

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and pushes it to the `gh-pages`
branch. In the repository settings, set **Pages → Source** to *Deploy from a branch*, branch `gh-pages`, folder `/`.

Local preview: `bundle install && bundle exec jekyll serve`, then open http://localhost:4000/.
