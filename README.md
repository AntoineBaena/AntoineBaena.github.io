# Antoine Baena — personal website

This is a one-page site built with GitHub Pages and Jekyll. The homepage reads Markdown files from `_writing` and `_research`; those collections do not generate separate pages.

## Add a blog post

Create a Markdown file in `_writing`, for example `_writing/2026-12-21-market-liquidity.md`:

```markdown
---
title: "A short title"
date: 2026-12-21
summary: "A one-sentence summary shown on the homepage."
tags:
  - financial stability
---

Write the post in Markdown. Use headings, links, lists, and code blocks as needed.
```

The post appears inline in the Writing section. The optional excerpt and tags are shown with it; the article body is available in an expandable panel. No separate post page is created.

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
poster_url: /assets/papers/poster.pdf
figure: /assets/images/figure.png
figure_alt: Short description of the figure
conferences:
  - name: Conference name
    url: https://example.com
---

Add the abstract or article details here in Markdown.
```

Only `title` and `date` are required. The paper, poster, figure, authors, and presentations are optional. Put PDFs in `assets/papers/` and images in `assets/images/`; use paths beginning with `/`. Research entries appear inline in the homepage Research section.

## Preview locally

Install Ruby and Jekyll, then run `jekyll serve` from the repository root. GitHub Pages builds the same Jekyll site when changes are pushed.
