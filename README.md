# chrispappas.dev (EmDash)

Personal site and resume, built with [EmDash](https://github.com/emdash-cms/emdash) on Astro and
Cloudflare Workers (D1 + R2). The theme is a port of the original Hugo site, styled with Tailwind v4.

## Local development

```bash
pnpm install
pnpm dev
```

On a fresh database, open http://localhost:4321/_emdash/admin and complete the setup wizard (keep
"sample content" checked to load the pages, jobs and sidebars from `seed/seed.json`). In dev you can
skip passkey setup with `/_emdash/api/setup/dev-bypass?redirect=/`.

Local data lives in `.wrangler/`; delete it to start over from the seed.

## Routes

| Route      | Source                                                              |
| ---------- | ------------------------------------------------------------------- |
| `/`        | `pages` entry with slug `about`, sidebar widget area `about-sidebar` |
| `/resume`  | `pages` entry `resume` + all `jobs` (newest first), `resume-sidebar` |
| `/:slug`   | Any other `pages` entry                                             |

## Content model

- **Pages** – title (used for `<title>`), heading/subheading, sidebar photo + caption, rich-text content
- **Jobs** – role, company/location, start/end dates (empty end = "Present"), highlights, key tech
- **Widget areas** – `about-sidebar`, `resume-sidebar`, `footer` (rich-text widgets; titles render as `// HEADINGS`)
- **Menu** – `primary` (header nav, after the site title)

## Theme

| File                          | Purpose                                                      |
| ----------------------------- | ------------------------------------------------------------ |
| `src/styles/global.css`       | Tailwind theme tokens, light/dark colors, CMS content typography, print styles |
| `src/layouts/Base.astro`      | Header, theme switch, two-column grid, footer               |
| `src/layouts/Page.astro`      | Page content + sidebar                                       |
| `src/components/Sidebar.astro`| Clipped photo (click it in dark mode 🐇) + widget area       |
| `src/components/Job.astro`    | One resume entry                                             |

## Deploying

```bash
pnpm wrangler login
pnpm run deploy
```

The first deploy provisions the D1 database and R2 bucket named in `wrangler.jsonc`. See
[Deploy to Cloudflare](https://docs.emdashcms.com/deployment/cloudflare/).
