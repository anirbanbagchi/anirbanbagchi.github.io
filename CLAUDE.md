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
_includes/      # reusable partials (header, footer, sidebar, TOC, etc.)
_posts/         # blog posts (markdown)
css/            # blog.css (main styles), syntax.css (Rouge highlighting)
writing/        # /writing/ index page with paginator
about.md        # home page (permalink: /, layout: about)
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
- Key variables: `--color-text`, `--color-accent`, `--color-surface`, `--color-border`, `--font-body`, `--font-mono`, `--radius`, `--radius-sm`, `--shadow-sm`, `--shadow-md`.
- The about page uses the `about` layout (full-width, no sidebar). All other content pages use `default` (two-column: post column + sticky sidebar).
- Use inline SVGs with `currentColor` for all icons — no external CDN, automatic dark mode adaptation.

## About Page (`about.md`) Structure

The home page (`permalink: /`, `layout: about`) is a full-width executive dashboard with these sections in order:

1. **Hero** — avatar, name, role, location, social links, CTA
2. **Skills & Toolset** — `.skills-table` with SVG icon + category + skill tags (10 rows)
3. **About summary** — prose paragraph
4. **Featured Work** — `.works-grid` (5 cards: Global Customer Data Hub, PHI/HIPAA, MDM, SOX, Lakehouse)
5. **Bottom two-column grid** (`.about-bottom-grid`):
   - Left: `.ab-timeline` (employment) + `.edu-card` (education)
   - Right: `.cert-groups` (certifications grouped by platform)

Certifications are grouped by platform: **Databricks** (`#e8320e`), **Microsoft Azure** (`#0078D4`), **Other** (muted). Each group has a `.cert-platform-label` and a 2-column `.cert-cards` grid. Cards use a colored left border and shield-check SVG icon.

## Sidebar (`_includes/sidebar.html`) Structure

1. **Bio** — avatar + tagline
2. **Recent** — last 5 posts
3. **Archive** — `<details>/<summary>` tree grouped by Year → Month → Day. No JS. Most recent year/month open by default.
4. **Browse** — Tags link, RSS feed
5. **Connect** — GitHub, LinkedIn, Email with SVG icons

## Non-Obvious Behaviours

- **Pagination:** 5 posts per page. The writing list lives at `/writing/` and paginates to `/writing/page2/`, etc.
- **Giscus secrets:** `repo_id` and `category_id` are injected at build time via GitHub repository secrets. Comments won't load in local dev without them — this is expected.
- **Analytics / newsletter:** Disabled by default (empty strings in `_config.yml`). Set `ga_measurement_id` or `newsletter_url` to enable.
- **Theme flash prevention:** A blocking inline script in `<head>` reads `localStorage` and sets `data-theme` before first paint. Do not remove it.
- **`_site/` is git-ignored.** GitHub Actions runs the build on its own.
- **MD033 warnings** (inline HTML in `.md` files) are harmless — Jekyll processes HTML in markdown correctly.
- **Nav links** use `border-radius: 980px` (pill shape). Active state has `border: 1px solid var(--color-border)`. Do not change to rectangular.
