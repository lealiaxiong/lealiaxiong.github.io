---
layout: post
title: "Paper Reader: figures next to the text"
date: 2026-12-19
project_id: paper-reader
tags: [project, reading]
description: An arXiv reader that keeps the figure a paragraph is talking about in view while you read.
---

Reading a paper on arXiv usually means a lot of scrolling back and forth.
The text mentions Figure 3, and Figure 3 is four pages away, or in a PDF
viewer that resets its zoom every time you open a link. Paper Reader started
from a simple idea: put the paper in a comfortable reading column and keep the
figure being discussed right next to it.

## How it works

Paste any arXiv link. Paper Reader fetches the arXiv HTML (falling back to
ar5iv), extracts the title, authors, paragraphs, figures, and tables, and gives
the paper a canonical URL like `/read/arxiv/2401.12345` so reloads, bookmarks,
and shared links reopen the same paper.

The reading view is a 650px column. On wide screens, a figure rail sits beside
it and the pair is centered together; below that width, the figures move into a
bottom drawer. As you scroll, the figure cited by the visible paragraph
surfaces in the rail. Figure and table references are matched with a
deterministic pattern that keeps `Figure 6` and `Table 6` distinct. Multi-figure
paragraphs get a carousel, and any figure opens in a lightbox.

Papers are long, so the details matter:

- **Clean text.** Extracted math renders with KaTeX, citations resolve to arXiv,
  DOI, or Google Scholar with the full entry in a tooltip, and footnotes are
  stripped to a marker.
- **PDF support.** When arXiv has no HTML, ar5iv is tried. An in-app PDF pane
  can dock beside the text, follow the mapped page while scrolling, and open
  full screen.
- **Plain-English notes.** Figures can carry a short “In short” note. Notes
  come either from an optional server-side model or from your own agent
  through Agent Assist.

## Agent Assist

Agent Assist lets a reader use their own AI agent and quota for the parts that
benefit from a model. An agent can read a PDF-only paper and publish a
validated payload, or write “In short” notes for figures in a paper Paper
Reader already parsed. The contract is four MCP tools — `paper_format`,
`find_library_paper`, `publish_paper`, and `publish_explanations` — so the
workflow works from an agent session rather than a special UI.

## Design choices

Paper Reader is deterministic first. HTML extraction, paragraph-to-figure
mapping, PDF page mapping, and sanitization never depend on a model. All
extracted paper markup is sanitized against an allowlist because arXiv HTML
originates in author-controlled LaTeX. The server-side model path is optional
and fails closed; with no keys configured the app runs on deterministic
extraction and an in-memory cache.

The stack is Next.js 16, React 19, TypeScript, and Tailwind CSS v4, with
Cheerio for parsing, KaTeX for math, and optional Upstash Redis for caching and
rate limiting.

You can try it at [paper-reader-omega.vercel.app](https://paper-reader-omega.vercel.app/read/arxiv/1706.03762)
or read the source on [GitHub](https://github.com/lealiaxiong/paper-reader).
