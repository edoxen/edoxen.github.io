# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Source for **edoxen.github.io** — the public documentation site for the
[Edoxen](https://github.com/edoxen/edoxen) information model, served at
`https://edoxen.org` (`public/CNAME`; `site` in `astro.config.mjs`).
Built with **Astro 7** (Vue islands, MDX, sitemap, Tailwind CSS v4 via
the `@tailwindcss/vite` plugin), deployed to GitHub Pages.

This repo does **not** contain the gem, the LutaML models, or any
resolution data. It only documents them. The neighbouring repos are:

| Repo | Purpose |
|---|---|
| `edoxen/edoxen` | Ruby gem, JSON Schema, CLI |
| `edoxen/edoxen-model` | LutaML/UML information-model definition |
| `oimlsmart/resolutions-data` | Reference YAML corpus (CIML/OIML) |
| `isotc154/resolutions-data` | Reference YAML corpus (ISO/TC 154) |
| `isotc184sc4/resolutions` | Reference YAML corpus (ISO/TC 184/SC 4) |

`CONTEXT.md` is the domain vocabulary — use its terms when naming
modules and describing behaviour.

## Commands

```sh
npm install
npm run dev          # Astro dev server
npm run build        # production build to dist/
npm run preview      # serve the production build locally
npm test             # vitest run (needs a prior `npm run build` — see Tests)
npm run test:watch
npm run test:coverage
npx vitest run __tests__/lib/schema-parser.spec.ts   # single test file
```

CI (three workflows, all on push to `main` and PRs):

- `.github/workflows/tests.yml` — `npm install`, `npm run build`, `npm test`.
- `.github/workflows/build.yml` — builds and deploys `dist/` to GitHub
  Pages on `main` (Node 24).
- `.github/workflows/links.yml` — builds, then runs `lychee` over
  `dist/**/*.html` with `lychee.toml`; comments on PRs when links fail.

## Repository layout

```
astro.config.mjs        Astro config (site, vue/mdx/sitemap integrations, Tailwind vite plugin)
lychee.toml             Link-checker config
src/
  content.config.ts     Astro content collections: docs (docs/**/*.md), blog (blog/*.mdx)
  pages/                index.astro, about.astro, docs/[...slug].astro,
                        docs/schema-explorer.astro, blog/index.astro, blog/[...slug].astro
  layouts/              BaseLayout.astro, DocsLayout.astro
  components/           Nav, Sidebar, HeroSection, PipelineDiagram, SchemaExplorer, ...
  data/site.ts          `nav` and `sidebar` definitions (manual — edit to add entries)
  data/home.ts          Homepage content
  lib/                  schema-parser.ts, yaml-tokenizer.ts, isActiveLink.ts
  composables/          usePostFormat.ts (formatDate, formatAuthors)
  scripts/              easter-eggs.ts
  styles/global.css     Global styles
docs/                   One .md per topic (47 pages) — the docs content collection
blog/                   Posts as .mdx (frontmatter: title required; description, authors, date optional)
public/                 Static assets: CNAME (edoxen.org), logos, favicons, schemas/ (published YAML)
__tests__/              Vitest suites: build/, lib/, data/, composables/
CONTEXT.md              Domain vocabulary for the Edoxen information model
```

## How the docs and blog are wired

- **Docs**: every `docs/*.md` is auto-loaded through the `docs` content
  collection (`src/content.config.ts`) and rendered by
  `src/pages/docs/[...slug].astro`. Navigation is **manual**: add an
  entry to the `nav` / `sidebar` arrays in `src/data/site.ts` when you
  add a page.
- **Schema Explorer**: `src/pages/docs/schema-explorer.astro` renders
  `SchemaExplorer.astro` from the canonical schemas bundled in the
  `@edoxen/edoxen` package (`@edoxen/edoxen/schema/meeting.json`,
  `@edoxen/edoxen/schema/edoxen.json`). `public/schemas/*.yaml` holds
  the published copies served at `/schemas/`.
- **Blog**: `blog/*.mdx` posts are loaded by the `blog` collection
  (glob `[!index]*.mdx`, so no `index.mdx` exists). `src/pages/blog/index.astro`
  lists posts newest-first (`getCollection('blog')` sorted by `date`
  descending); `src/pages/blog/[...slug].astro` renders each post.

## Tests

Vitest (`vitest.config.ts`): `happy-dom`, includes
`__tests__/**/*.spec.ts`, coverage over `src/lib/**`, `src/composables/**`,
`src/data/**`.

**`npm run build` must run before `npm test`** — `__tests__/build/`
(`integrity.spec.ts`, `edoxen-validation.spec.ts`) inspect the built
HTML in `dist/` (and validate YAML fixtures against the Edoxen schema).

## Content conventions

- **Language codes** — ISO 639-3, three lowercase letters (`eng`,
  `fra`, `deu`). See `docs/localization.md`.
- **Script codes** — ISO 15924, four letters with title-case initial
  (`Latn`, `Cyrl`, `Hant`). See `docs/localization.md`.
- **Country codes** — ISO 3166-1 alpha-2 (`FR`, `DE`, `JP`).
- **City codes** — IATA three-letter (`PAR`, `BER`, `TYO`).
- **Doc links** — link to the gem (`https://github.com/edoxen/edoxen`)
  for behaviour/objects, and to the model
  (`https://github.com/edoxen/edoxen-model`) for the model definition.
- **Brand** — primary colour `#0e7490`; logos/favicons live in
  `public/` (`edoxen-logo.svg`, `edoxen-logo-dark.svg`, ...). Theme
  colours use CSS custom properties with the legacy `--vp-c-*` names.
- When redesigning the logo, follow the **name → motif** rule: the mark
  must visually derive from the project's etymology. See `about.md`.

## Pitfalls

- **Stale VitePress artefacts** — `.vitepress` paths in old docs/config
  are leftovers from the pre-Astro site; the live paths are `src/` and
  `dist/`.
- **Blog posts must be `.mdx`** — the `blog` glob is `[!index]*.mdx`;
  a `.md` file in `blog/` is silently ignored.
- **Tests silently pass against missing HTML?** No — run `npm run build`
  first; `__tests__/build/` reads `dist/`.
- **Sidebar is not file-driven** — adding a `docs/*.md` page without a
  `src/data/site.ts` entry leaves it unreachable from the sidebar.
- **No typecheck script** — `tsc` is not wired in `package.json`;
  `tsconfig.json` covers `src/**/*.ts` and `__tests__/**/*.ts`.
