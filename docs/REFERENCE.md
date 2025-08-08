## Cayman Theme Reference

### What this covers
- **Installation and usage**: how to enable the theme in a site
- **Configuration**: `_config.yml` keys respected by the theme
- **Layouts**: public placeholders and site/page variables consumed
- **Components (CSS classes)**: structural classes and how to use them
- **Sass API**: variables you can override and mixins you can use
- **Local preview & maintainer scripts**: helper commands

---

## Installation and usage

- **Enable the theme** in your site’s `_config.yml`:
  ```yml
theme: jekyll-theme-cayman
```
- *(Optional)* **Local preview** via GitHub Pages gem in your site `Gemfile`:
  ```ruby
gem "github-pages", group: :jekyll_plugins
```
- **Create pages** with front matter and the theme’s default layout:
  ```md
---
layout: default
title: My page title
description: One‑line summary for meta description
---

# Hello
Your content here.
```

---

## Configuration (site-wide)
The theme reads these keys from your site’s `_config.yml` (see `README.md`):

- **title**: Shown in the header and the `<title>` element
- **description**: Shown as the tagline under the title and used as meta description fallback
- **show_downloads**: When `true`, renders “Download .zip” and “Download .tar.gz” buttons in the header
- **google_analytics**: Tracking ID (e.g., `UA-XXXXX-Y`). When set, embeds GA in the footer

Example `_config.yml`:
```yml
title: My Project
description: Short description
show_downloads: true
google_analytics: UA-123456-7
theme: jekyll-theme-cayman
```

Notes:
- On GitHub Pages, `site.github` metadata is automatically populated and used for repository links.

---

## Layouts

### `default` layout (`_layouts/default.html`)
Public placeholders and variables used:
- **`{{ page.title }}`** and **`{{ site.title }}`** for the `<title>` and header
- **`{{ page.description }}`** with fallbacks to **`site.description`** and **`site.github.project_tagline`** for meta and tagline
- **`site.github.is_project_page`**, **`site.github.repository_url`**, **`site.github.owner_name`** to render “View on GitHub” and footer attribution when available
- **`site.show_downloads`** toggles download buttons
- **`{{ content }}`** main page content injection point
- **`site.google_analytics`** toggles GA snippet

Usage on a page:
```md
---
layout: default
title: Getting Started
description: Quick start guide
---

Your Markdown content…
```

Overriding the layout:
- Copy `_layouts/default.html` into your site at the same path and customize.

---

## Components (CSS classes)
The theme provides structural and utility classes compiled to `/assets/css/style.css`.

- **Buttons**: `.btn`
  - Example:
    ```html
<a class="btn" href="https://example.com">Primary action</a>
```

- **Header**: `.page-header`
  - Contains `.project-name` and `.project-tagline`
  - Example: automatically rendered by layout using site config

- **Main content**: `.main-content`
  - Styles headings, paragraphs, code, tables, lists, blockquotes, and images
  - Code blocks use Rouge-based highlighting styles

- **Footer**: `.site-footer`, `.site-footer-owner`, `.site-footer-credits`

Responsive behavior uses three breakpoints:
- `large`: `min-width: $large-breakpoint` (default 64em)
- `medium`: between `$medium-breakpoint` (42em) and `$large-breakpoint`
- `small`: `max-width: $medium-breakpoint`

---

## Sass API
You can override variables and use mixins by creating `/assets/css/style.scss` in your site:
```scss
---
---
// Optional overrides BEFORE the import
$section-headings-color: #0086b3;
$header-bg-color: #0fa474;

@import "{{ site.theme }}"; // brings in the theme

// Your custom styles below
```

### Variables (`_sass/variables.scss` defaults)
- Breakpoints
  - `$large-breakpoint: 64em !default;`
  - `$medium-breakpoint: 42em !default;`
- Header
  - `$header-heading-color: #fff !default;`
  - `$header-bg-color: #159957 !default;`
  - `$header-bg-color-secondary: #155799 !default;`
- Text
  - `$section-headings-color: #159957 !default;`
  - `$body-text-color: #606c71 !default;`
  - `$body-link-color: #1e6bb8 !default;`
  - `$blockquote-text-color: #819198 !default;`
- Code
  - `$code-bg-color: #f3f6fa !default;`
  - `$code-text-color: #567482 !default;`
- Borders
  - `$border-color: #dce6f0 !default;`
  - `$table-border-color: #e9ebec !default;`
  - `$hr-border-color: #eff0f1 !default;`

Override any of these before importing the theme to change appearance.

### Mixins (`_sass/jekyll-theme-cayman.scss`)
- `@mixin large { ... }` — Applies content when viewport ≥ `$large-breakpoint`
- `@mixin medium { ... }` — Applies content between `$medium-breakpoint` and `$large-breakpoint`
- `@mixin small { ... }` — Applies content when viewport ≤ `$medium-breakpoint`

Example:
```scss
@import "{{ site.theme }}";

.custom-hero {
  @include large { padding: 4rem; }
  @include medium { padding: 3rem; }
  @include small { padding: 2rem; }
}
```

---

## Examples

### Minimal site
```yml
# _config.yml
title: My Docs
description: Product documentation
show_downloads: false
theme: jekyll-theme-cayman
```
```md
<!-- index.md -->
---
layout: default
title: Home
---

Welcome to the docs.
```

### Page with code and tables
```md
---
layout: default
title: API Reference
---

```js
function hello(name){ return `Hello ${name}` }
```

| Name | Type |
|------|------|
| id   | str  |
```

### Custom styling with Sass
```scss
---
---
$section-headings-color: #0a7;
@import "{{ site.theme }}";

.btn.primary { background: #0a7; color: #fff; }
```

---

## Local preview & maintainer scripts
From the theme repository (for contributors):
- `script/bootstrap` — install Ruby/Bundler deps
- `script/server` — start local Jekyll server
- `script/cibuild` — run CI build locally
- `script/release` — build and tag a gem release (maintainers only)

For site authors, prefer:
- `bundle exec jekyll serve` — preview your site locally at `http://localhost:4000`

---

## Notes on GitHub Pages
- When hosted on GitHub Pages, repository metadata under `site.github` is available and used by the layout to display repo links and owner attribution.
- Download buttons rely on `site.github.zip_url` and `site.github.tar_url` when `show_downloads: true`.