# Bergfield Research Group website

Hugo + [Hugo Blox](https://docs.hugoblox.com/) (academic-cv template, Tailwind v4). Deploys to GitHub Pages.

## Run locally

```bash
hugo server            # http://localhost:1313
```

Requires Hugo extended ≥ 0.156 and Go (for Hugo modules). Node/pnpm are only needed for `pnpm build` (adds Pagefind search).

## Where things live

| What | File |
|---|---|
| Homepage (carousel + headline, three research areas, recent work, news, contact line) | `content/_index.md` |
| Research program | `content/research/_index.md` |
| Outreach page and its browser activities | `content/outreach/_index.md`, `static/outreach/<name>/index.html` (standalone pages), previews in `static/media/outreach/` |
| Group members | `content/members/_index.md` |
| About + bio block | `content/about/_index.md`, `data/authors/me.yaml` |
| Publications list | `content/publications/_index.md` (regenerate from `cite.bib` with `bib_to_publications_v2.py`) |
| Featured papers (homepage cards) | `content/featured_publications/<slug>/index.md` + `featured.jpg` |
| News items | `data/news.yaml` (newest first; homepage shows 2, `/news-archive/` shows all) |
| Navigation | `config/_default/menus.yaml` |
| Colors (Oxford blue `#002147`), navbar title, footer, SEO | `config/_default/params.yaml`, top of `assets/css/custom.css` |
| Custom styling | `assets/css/custom.css` |
| Banner and research images | `static/media/hero/`, `static/media/research/` |
| CV | `static/uploads/bergfield-cv.pdf` |

## Adding a news item

Prepend to `data/news.yaml`:

```yaml
- date: "September 2026"
  sortdate: "2026-09-18"
  text: "Paper accepted in ..."
  image: ""
```

## Adding a featured paper

Create `content/featured_publications/<slug>/index.md` with `title`, `date`, `authors`, `publication`, `image.filename: featured.jpg`, and a `links` entry with the DOI; drop a `featured.jpg` beside it.

## Deploy

Push to `main`; `.github/workflows/deploy.yml` builds and publishes to GitHub Pages. Set the repo's Pages source to "GitHub Actions". `baseURL` is set in `config/_default/hugo.yaml` (currently `https://bergfieldlab.github.io/`, served from the `bergfieldlab/bergfieldlab.github.io` repo); when `bergfieldlab.org` goes live, change it there and set the custom domain in the repo's Pages settings.

## TODO

- Member photos (see the comment in `content/members/_index.md`).
- A group photo for the homepage carousel, and more hero photos for page banners in `static/media/hero/`.
- Buy `bergfieldlab.org`, set it as the custom domain in Pages settings, and update `baseURL`.
