# Iker Caballero Bragagnini

This repository contains my personal website, where I share my research interests, projects, teaching activities and CV.

Visit **[ikercb2000.github.io](https://ikercb2000.github.io/)**.

Built with Jekyll and hosted on GitHub Pages, using the Academic Pages template. Every push to `master` redeploys the site.

## Where to edit what

| I want to change...                      | Edit                                               |
| ---------------------------------------- | -------------------------------------------------- |
| Home page text, news & events            | `_pages/about.md`                                  |
| Research page layout and intro           | `_pages/research.html`                             |
| Teaching page                            | `_pages/teaching.html`                             |
| CV                                       | `_pages/cv.md`                                     |
| Sidebar: name, bio, photo, links, social | `_config.yml` (the `author:` block)                |
| Profile photo                            | Replace `images/profile.png`                       |
| Top menu links                           | `_data/navigation.yml`                             |
| Site colours theme                       | `site_theme` in `_config.yml`                      |
| Custom styles                            | `_sass/layout/` (`_research.scss`, `_teaching.scss`, `_cv.scss`, `_timeline.scss`, `_sidebar.scss`) |

## Adding research content

Publications, talks and projects are listed automatically on `/research/`.
Copy the matching file from `templates/`, fill it in, and save it in:

| Type        | Template                   | Save as                                  |
| ----------- | -------------------------- | ---------------------------------------- |
| Publication | `templates/publication.md` | `_publications/YYYY-MM-DD-short-name.md` |
| Talk        | `templates/talk.md`        | `_talks/YYYY-MM-DD-short-name.md`        |
| Project     | `templates/project.md`     | `_portfolio/short-name.md`               |

PDFs (papers, slides) go in `files/` and images in `images/`. `templates/` is not published.

## Repository map

```
_pages/        Site pages (home, research, teaching, CV, 404, sitemap)
_portfolio/    Projects shown on /research/
_publications/ Publications shown on /research/ (created when you add the first one)
_talks/        Talks shown on /research/ (created when you add the first one)
_data/         Top menu (navigation.yml) and interface text (ui-text.yml)
_config.yml    Site settings and sidebar profile
images/        Profile photo and favicons
files/         Downloadable PDFs
templates/     Starting points for new publications, talks and projects

_layouts/, _includes/, _sass/, assets/   Theme internals (rarely need changes)
Dockerfile, docker-compose.yaml, .devcontainer/   Local preview setup
```

## Local preview

With Docker: `docker compose up`, then open http://localhost:4000.

Without Docker (needs Ruby 3+): `bundle install && bundle exec jekyll serve`.
