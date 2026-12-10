# anna2313.github.io

Personal website of Anna Győrffy-Kerekes, built with [Hugo](https://gohugo.io/) and published to GitHub Pages on every push to `main`.

The design lives in `layouts/` and `assets/css/main.css`. Everything you normally edit is in `content/`, `data/` and `hugo.yaml`.

## Everyday edits

| I want to… | Edit this |
|---|---|
| Change the intro text on the home page | `content/_index.md` |
| Change the "on my desk right now" items | `desk:` list at the top of `content/_index.md` |
| Change email or the Scholar / GitHub / LinkedIn links | `params:` in `hugo.yaml` |
| Add the CV button | Save your CV as `static/uploads/cv.pdf` (the button appears by itself) |
| Add or edit a publication | `data/publications.yaml` |
| Change the research summary | `content/research/_index.md` |
| Write a new post | New folder in `content/research/` (see below) |
| Change the EGMO text or add handouts | `data/teaching.yaml` (PDFs go in `static/handouts/`) |
| Change the photo | Replace `assets/images/portrait.jpg` (square works best) |
| Change colours or fonts | The `:root` block at the top of `assets/css/main.css` |

### Adding a publication

Copy a block in `data/publications.yaml` and change it. Put `*` after a name for shared first authorship; your own name is shown in bold automatically.

```yaml
- year: 2027
  title: My New Paper
  authors:
    - First Author*
    - Anna Győrffy-Kerekes*
    - Last Author
  venue: Some Conference 2027
  note: accepted!        # optional handwritten remark
  url: https://arxiv.org/abs/0000.00000
```

### Writing a post

Create `content/research/my-post-name/index.md`:

```markdown
---
title: My Post Title
date: 2027-01-15
summary: One or two sentences shown on the Research page.
math: true
---

Text in Markdown. Inline maths like $x^2$ and display maths:

$$
\nabla_\theta L = F^{-1} g
$$
```

- `math: true` loads KaTeX on that page. Leave it out if the post has no maths.
- An image named `featured.png` (or `.jpg`) in the same folder is shown at the top of the post.
- Other images in the folder can be used with `![description](image.png)`.

### Adding a teaching handout

Put the PDF in `static/handouts/egmo/`, then list it in `data/teaching.yaml`:

```yaml
  sessions:
    - title: Session title
      meta: 2026 · Topic
      file: handouts/egmo/my-handout.pdf
```

To add another teaching section later (for example ETH courses), copy the whole EGMO block in that file.

## Previewing on your computer

Install Hugo (`brew install hugo` on a Mac), then run this in the repository folder:

```
hugo server
```

and open http://localhost:1313. The page reloads as you save files.

## Publishing

Commit and push to `main`. The workflow in `.github/workflows/publish.yaml` builds the site and deploys it, usually within a minute or two. The "Last updated" line in the footer shows the month of the latest deployment.
