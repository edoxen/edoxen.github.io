# Edoxen documentation site

Source for [edoxen.org](https://edoxen.org) (GitHub Pages, custom
domain via `public/CNAME`).

Built with [Astro 7](https://astro.build) (Vue islands, MDX, Tailwind
CSS v4, sitemap). Deploys to GitHub Pages via GitHub Actions on push
to `main`.

## Local development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build      # outputs to dist/
npm run preview    # preview the production build locally
npm test           # vitest (run `npm run build` first — build tests read dist/)
```

## Structure

```
astro.config.mjs   Astro config (integrations, site, markdown theme)
src/
  content.config.ts  Content collections: docs (docs/*.md), blog (blog/*.mdx)
  pages/             index, about, docs/[...slug], docs/schema-explorer,
                     blog/index, blog/[...slug]
  layouts/           BaseLayout, DocsLayout
  components/        Nav, Sidebar, SchemaExplorer, PipelineDiagram, ...
  data/site.ts       Manual nav + sidebar definitions
  data/home.ts       Homepage content
  lib/               schema-parser, yaml-tokenizer, isActiveLink
  composables/       usePostFormat
docs/                Documentation pages (one .md per topic)
blog/                Posts (.mdx)
public/              Static assets: CNAME, logos, favicons, schemas/
__tests__/           Vitest suites (build/, lib/, data/, composables/)
```

## Adding a doc page

1. Create `docs/my-topic.md` with Markdown content.
2. Add a nav/sidebar entry in `src/data/site.ts`.

## Deploy

Pushing to `main` triggers `.github/workflows/build.yml`, which builds
the site and deploys `dist/` to GitHub Pages. `tests.yml` runs the
Vitest suite and `links.yml` checks links with `lychee` (see
`lychee.toml`).
