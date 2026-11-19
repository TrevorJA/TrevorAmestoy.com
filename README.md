# trevoramestoy.com

Source for my personal website, [trevoramestoy.com](https://trevoramestoy.com). It is a Jekyll site served by GitHub Pages.

## Where things live

| Content | Location |
|---|---|
| Home page | `_pages/about.md` |
| Publications | one file per paper in `_publications/`; manuscripts in review in `_data/manuscripts.yml` |
| Software page | `_pages/projects.md` |
| Talks and posters | one file per talk in `_talks/` |
| Teaching | one file per course in `_teaching/` |
| Blog posts | `_posts/` |
| CV | `_pages/cv.html` (publications, talks and teaching are pulled in automatically) |
| Navigation | `_data/navigation.yml` |
| Site-specific styles | `_sass/_custom.scss`; colours and fonts in `_sass/_variables.scss` |

## Local preview

GitHub Pages builds the site on push. To preview locally, install Ruby and the gems GitHub Pages uses, then serve the site with the development config:

```bash
gem install jekyll -v "~> 3.10" kramdown-parser-gfm jekyll-feed jekyll-sitemap jekyll-redirect-from jekyll-gist jekyll-paginate jemoji webrick
jekyll serve --config _config.yml,_config.dev.yml
```

The site is then at `http://localhost:4000`. On Windows, also install the `tzinfo-data` gem.

## Credits

The theme is adapted from [Academic Pages](https://github.com/academicpages/academicpages.github.io), a fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) by Michael Rose (MIT license; see `LICENSE`).
