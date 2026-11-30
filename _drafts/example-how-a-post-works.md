---
layout: post
title: "How a post works"
summary: "One line that shows under the title on the Writing page. Optional."
---

Everything above the second `---` is front matter. Jekyll needs it, and a post
without it is treated as a plain file and copied through untouched rather than
published.

To publish this, move it from `_drafts/` to `_posts/` and rename it with a date
in front:

    _posts/2026-12-01-how-a-post-works.md

The date in the filename is what Jekyll uses, and the format `YYYY-MM-DD-title.md`
is required. Anything in `_drafts/` is ignored by the build, so files can sit
there unfinished for as long as you like.

The rest is ordinary Markdown.

## A heading

Paragraphs are separated by a blank line. *Italic* and **bold** work as usual.
A link looks like [this](https://ghstmann.github.io/). A quotation:

> Credit risk is the risk that a counterparty fails to perform.

A list:

- one
- two

Code, if you ever want it:

    import numpy as np
    np.random.default_rng(42)

Then commit and push, and it is live in about a minute.
