# Antoine Baena — personal website

This is a one-page portfolio built with GitHub Pages and Jekyll. Markdown files in `_writing` generate individual article pages and appear as links in the homepage Writing section. Files in `_research` are shown inline on the homepage and do not generate separate pages.

## Add a blog post

Create a Markdown file in `_writing`, for example `_writing/2026-12-21-market-liquidity.md`:

```markdown
---
title: "A short title"
date: 2026-12-21
permalink: /writing/market-liquidity/
summary: "A one-sentence summary shown on the homepage."
tags:
  - financial stability
layout: writing
---

Write the post in Markdown. Use headings, links, lists, and code blocks as needed.
```

The homepage shows the title, summary, date, and tags. Clicking the title or “Read post” opens the full article at its permalink. Use `layout: writing` and assign each post a unique permalink under `/writing/`.

## Add a research article

Create a Markdown file in `_research`, for example `_research/new-paper.md`:

```markdown
---
title: "Paper title"
date: 2026-12-21
year: 2026
status: Working paper
authors:
  - name: Co-author Name
    url: https://example.com
paper_url: /assets/papers/paper.pdf
publication_url: https://example.com/official-paper
poster_url: /assets/papers/poster.pdf
figure: /assets/images/figure.png
figure_alt: Short description of the figure
conferences:
  - name: Conference name
    url: https://example.com
---

Add the abstract or article details here in Markdown.
```

Only `title` and `date` are required. The paper, official publication link, poster, figure, authors, and presentations are optional. Put PDFs in `assets/papers/` and images in `assets/images/`; use paths beginning with `/`. Research entries appear inline in the homepage Research section.

## Preview locally

Install Ruby and Jekyll, then run `jekyll serve` from the repository root. GitHub Pages builds the same Jekyll site when changes are pushed.
