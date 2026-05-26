# CLAUDE.md

## Tech Stack
- **Jekyll 4.3** (static site generator) with Ruby 3.2
- **Plugins:** jekyll-paginate, jekyll-feed, jekyll-seo-tag, jekyll-sitemap
- **Markdown:** kramdown + GFM, Rouge syntax highlighting
- **CSS:** custom Apple-style design system in `css/blog.css` (no framework)
- **Comments:** Giscus (GitHub Discussions), configured via `_config.yml` secrets
- **Deployment:** GitHub Actions → GitHub Pages on push to `main`

## Key Commands

```bash
bundle install                          # install gems
bundle exec jekyll serve --livereload   # dev server at localhost:4000
bundle exec jekyll build                # production build → _site/
```

## Project Structure

```
_layouts/       # page templates: default, post, about, tags
_includes/      # 23 reusable partials (header, footer, sidebar, TOC, etc.)
_posts/         # blog posts (markdown)
css/            # blog.css (main styles), syntax.css (Rouge highlighting)
writing/        # /writing/ index page with paginator
about.md        # home page (permalink: /)
_config.yml     # site-wide config: author, plugins, pagination, Giscus
_site/          # generated output — not committed
```

## Creating a New Post

Filename format: `_posts/YYYY-MM-DD-slug.md`

Required front matter:
```yaml
---
layout: post
title: "Post Title"
date: YYYY-MM-DD
categories: [tag1, tag2]
---
```

Optional front matter:
```yaml
description: "..."      # used for SEO meta and social cards
image: /assets/img.png  # overrides default OG image
toc: false              # disables table of contents (enabled by default)
```

`layout: post` and `toc: true` are set as defaults in `_config.yml` so they can be omitted.

## CSS Conventions

- All styles live in `css/blog.css`. Do not add `<style>` blocks to templates.
- Design tokens are CSS custom properties in `:root` and `[data-theme="dark"]`.
- Key variables: `--color-text`, `--color-accent`, `--color-surface`, `--color-border`, `--font-body`, `--font-mono`, `--radius`, `--shadow-sm`, `--shadow-md`.
- The about page uses the `about` layout (full-width, no sidebar). All other content pages use `default` (two-column: post column + sticky sidebar).

## Non-Obvious Behaviours

- **Pagination:** 5 posts per page. The writing list lives at `/writing/` and paginates to `/writing/page2/`, etc.
- **Giscus secrets:** `repo_id` and `category_id` are injected at build time via GitHub repository secrets. Comments won't load in local dev without them — this is expected.
- **Analytics / newsletter:** Disabled by default (empty strings in `_config.yml`). Set `ga_measurement_id` or `newsletter_url` to enable.
- **Theme flash prevention:** A blocking inline script in `<head>` reads `localStorage` and sets `data-theme` before first paint. Do not remove it.
- **`_site/` is git-ignored.** GitHub Actions runs the build on its own.
