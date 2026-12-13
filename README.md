# michaelmaben.com

Single-page professional landing site for [Michael Maben](https://michaelmaben.com), detection engineer.
It links to the [detection-rules](https://github.com/mabenml/detection-rules) project. Built with Jekyll and deployed by GitHub Pages.

## Structure

```
/
├── _config.yml           # Site title, description, profile links, plugins
├── _layouts/default.html # Header, footer, <head> (SEO via jekyll-seo-tag)
├── index.html            # The landing page: hero, project, experience, credentials, contact
├── 404.html              # Not-found page
├── assets/
│   ├── css/style.css     # All styles
│   └── favicon.svg
├── CNAME                 # michaelmaben.com — do not modify or delete
└── Gemfile               # github-pages gem, so local builds match the live site
```

Profile and project links live in `_config.yml` under `author:` and are used throughout the page.
Old `/about/`, `/work/` and `/blog/` URLs redirect to the home page through `redirect_from` in `index.html`.

## Editing content

All content is in `index.html`. Each section is marked with a `<!-- ─── Section ─── -->` comment.
Push to `main` and GitHub Pages rebuilds the site in about a minute.

## Local preview

Requires Ruby 3.x and Bundler.

```bash
bundle install
bundle exec jekyll serve --livereload   # http://localhost:4000
```

## Deployment

**Settings → Pages:** Source is "Deploy from a branch", `main`, `/ (root)`. Custom domain is `michaelmaben.com`, with "Enforce HTTPS" turned on.
If the site ever shows GitHub's "Site not found" page, check these settings first.
