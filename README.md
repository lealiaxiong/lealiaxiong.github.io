# lealiaxiong.github.io

Personal website for Lealia Xiong, built with [Jekyll](https://jekyllrb.com/)
and published with GitHub Pages.

## Structure

- `index.html` + `_layouts/home.html` — home page (brief about, featured
  projects, recent posts)
- `about.md` — about page
- `projects.md` + `_data/projects.yml` — project cards
- `blog.md` + `_posts/` — blog index and posts
- `assets/css/main.css` — site styles (supports light and dark mode)

## Writing a new post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-url-slug.md`:

```markdown
---
layout: post
title: "Post title"
date: 2026-12-19
tags: [project]
description: One-sentence summary shown in previews and feeds.
project_id: paper-reader # optional; links to a project in _data/projects.yml
---

Post content in Markdown.
```

The post is published at `/blog/<url-slug>/` and appears on the home page and
`/blog/`.

## Adding a project

Add an entry to `_data/projects.yml` with `id`, `title`, `tagline`,
`description`, `image`, `tags`, `post_url`, and `links`. It will appear on the
home page and `/projects/`.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.
