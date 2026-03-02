# Personal Blog — Hugo Project Plan

## Overview

A personal blog built with Hugo. Dark mode by default, optional light mode toggle. Home page features a GitHub link, recent post previews, and navigation. Separate about page.

---

## Tech Stack

- **Static site generator**: Hugo
- **Theme**: Custom (no third-party theme dependency)
- **Styling**: Plain CSS with CSS custom properties for theming
- **Deployment**: TBD (GitHub Pages, Netlify, or Cloudflare Pages are all compatible)

---

## Project Structure

```
personal-blog/
├── CLAUDE.md
├── hugo.toml                  # Site config (title, baseURL, params)
├── content/
│   ├── posts/                 # Blog post markdown files
│   │   └── my-first-post.md
│   └── about.md               # About page
├── layouts/
│   ├── _default/
│   │   ├── baseof.html        # Base HTML shell (head, nav, footer, theme toggle)
│   │   ├── list.html          # Posts list page
│   │   └── single.html        # Individual post page
│   ├── index.html             # Home page template
│   └── partials/
│       ├── head.html          # <head> tag content
│       ├── nav.html           # Top navigation bar
│       ├── footer.html        # Footer
│       ├── post-preview.html  # Reusable post preview card partial
│       └── theme-toggle.html  # Dark/light mode toggle button
└── static/
    ├── css/
    │   └── style.css          # All site styles
    ├── images/                # Post images (served at /images/filename.jpg)
    └── js/
        └── theme.js           # Theme toggle logic (localStorage persistence)
```

---

## Pages

### Home (`/`)
- Navigation bar with site title and links (Posts, About)
- GitHub link in nav — configured via `hugo.toml` params
- "Recent Posts" section: 2–3 most recent posts rendered as preview cards
  - Each preview card shows: title, date, summary/description, thumbnail image (if set), "Read more" link
- Posts section link to the full posts list page (`/posts/`)

### Posts (`/posts/`)
- Full list of all blog posts in reverse chronological order
- Each entry shows title, date, and summary

### Single Post (`/posts/my-post/`)
- Full post content rendered from Markdown
- Cover image displayed full-width below the post header (if `image` is set in front matter)
- Title, date, tags
- Back link to posts list

### About (`/about/`)
- Rendered from `content/about.md`
- Bio, links, and whatever personal info is desired

---

## Theming

### Strategy
- CSS custom properties (variables) on `:root` for all colors
- A `data-theme="light"` attribute on `<html>` overrides to light palette
- Default (no attribute) = dark mode
- JavaScript reads/writes `localStorage` to persist user preference across visits

### Color Palette
```
--taupe: #463f3aff;
--grey-olive: #8a817cff;
--silver: #bcb8b1ff;
--dust-grey: #d8d6d0ff;
--parchment: #f4f3eeff;
--powder-blush: #e0afa0ff;

```

### Color Tokens (example)
```css
/* Dark (default) */
:root {
  --bg:          #0f0f0f;
  --bg-surface:  #1a1a1a;
  --text:        #e8e8e8;
  --text-muted:  #888;
  --accent:      #7aa2f7;   /* links, highlights */
  --border:      #2a2a2a;
}

/* Light override */
[data-theme="light"] {
  --bg:          #ffffff;
  --bg-surface:  #f5f5f5;
  --text:        #111111;
  --text-muted:  #555;
  --accent:      #2563eb;
  --border:      #e0e0e0;
}
```

### Theme Toggle (`static/js/theme.js`)
```
1. On page load: read localStorage("theme")
   - If "light" → set data-theme="light" on <html>
   - Otherwise  → leave default (dark)
2. Toggle button click: flip between themes, persist to localStorage
```

---

## Hugo Configuration (`hugo.toml`)

```toml
baseURL      = "https://yourdomain.com/"
languageCode = "en-us"
title        = "Your Blog Title"

[params]
  githubURL   = "https://github.com/yourusername"
  description = "A personal blog about things I find interesting."

[menu]
  [[menu.main]]
    name   = "Posts"
    url    = "/posts/"
    weight = 1
  [[menu.main]]
    name   = "About"
    url    = "/about/"
    weight = 2
```

---

## Content Front Matter Convention

```yaml
---
title: "Post Title"
date: 2026-02-26
draft: false
description: "A short summary shown in previews and meta tags."
tags: ["tag1", "tag2"]
image: "/images/my-image.jpg"   # optional — enables thumbnail + cover image
---
```

## Images

All images live in `static/images/` and are referenced in front matter as `/images/filename.jpg`.

| Context           | Usage                                          | Rendered size                          | Recommended source size |
|-------------------|------------------------------------------------|----------------------------------------|-------------------------|
| Preview thumbnail | Right side of post card on home & posts pages  | 120×80px, `object-fit: cover`          | 240×160px minimum       |
| Post cover        | Full-width below post header on single pages   | 100% wide, max-height 400px, `object-fit: cover` | 1200×600px recommended  |

Both contexts use the same `image` field — one file serves both. Prefer landscape-oriented images; the `object-fit: cover` crop will center them automatically.

---

## Implementation Steps

1. **Init Hugo project** — `hugo new site personal-blog`
2. **Create `hugo.toml`** with site config and params
3. **Build base layout** — `baseof.html` with `<head>`, nav, main slot, footer
4. **Write CSS** — custom properties for both themes, typography, card styles
5. **Write theme toggle JS** — localStorage persistence, attribute switching
6. **Build home page template** — GitHub link, recent posts section using `.Site.RegularPages`
7. **Build post preview partial** — reusable card component
8. **Build posts list and single post templates**
9. **Create about page** — `content/about.md` + ensure `single.html` renders it cleanly
10. **Add sample posts** to verify layout and previews
11. **Test both themes** — verify toggle persists on reload and across pages
12. **Deploy** — configure `baseURL`, push to host of choice

---

## Notes & Constraints

- No JavaScript frameworks — plain JS only for the theme toggle
- No third-party CSS frameworks — keeps the site fast and fully custom
- Hugo's built-in `.Summary` or front matter `description` field used for post previews
- Use `limit 3` (or similar) in the home template to cap recent posts shown
- Images go in `static/images/`; the `image` front matter field is optional — posts without it render normally
