# mapaPH Hub

[![Version](https://img.shields.io/badge/version-2.1.0-1a4d2e.svg)](https://github.com/Shiiroi/mapaph/releases/tag/v2.1.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-1a4d2e.svg)](https://github.com/Shiiroi/mapaph/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-mapaph.com-1a4d2e.svg)](https://www.mapaph.com)

mapaPH is an open-source civic cartography platform for the Philippines. This repository contains the source code for [mapaph.com](https://www.mapaph.com). The Astro build outputs **172 statically pre-rendered pages** (plus 2 static redirect routes at `/docs/to-cubao` and `/docs/pet-friendly`): 10 interactive tool suites plus `/tools`, 98 province and Metro Manila city ZIP code directories (`/tools/zip-codes/[slug]`), 51 MRT-3, LRT-1, and LRT-2 station schedule pages (`/tools/train-arrival-ph/[slug]`), 6 technical GIS guides plus `/docs`, and 5 core hub pages (`/`, `/about`, `/contact`, `/privacy`, `/terms`).

## Built-in Tools & Utilities

All utilities render static HTML at build time and run interactively in the browser:

| Tool                              | Route                                                                      | Description                                                                                                                                          |
| :-------------------------------- | :------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PSGC Lookup & Decoder**         | [`/tools/psgc-lookup`](https://www.mapaph.com/tools/psgc-lookup)           | Search 1,742 divisions (18 regions, 82 provinces, 149 cities, 1,493 municipalities) and decode 9-digit and 10-digit PSGC codes.                      |
| **PRS92 / WGS84 Converter**       | [`/tools/coordinates`](https://www.mapaph.com/tools/coordinates)           | Convert coordinates between WGS84 GPS and PRS92 / UTM Zone 51N.                                                                                      |
| **ZIP Code Lookup & Directories** | [`/tools/zip-codes`](https://www.mapaph.com/tools/zip-codes)               | Search 2,139 PHLPost codes (`0400` to `9811`) or browse 98 static province and NCR city directories (`/tools/zip-codes/[slug]`).                     |
| **Commute Fare Estimator**        | [`/tools/fare-calculator`](https://www.mapaph.com/tools/fare-calculator)   | Calculate official LTFRB fares for city and provincial buses, modern and traditional jeepneys, and UV Express with 20% student/senior/PWD discounts. |
| **Walkability Analyzer**          | [`/tools/walkability`](https://www.mapaph.com/tools/walkability)           | Measure 5-, 10-, and 15-minute walking radii and pedestrian catchment metrics.                                                                       |
| **Rail Transit Map & Fare Guide** | [`/tools/rail-transit`](https://www.mapaph.com/tools/rail-transit)         | View fare matrices across 51 stations on LRT-1, LRT-2, and MRT-3 with beep/SJT rates, 50% concessionary discounts, and transfer guides.              |
| **Train Arrival PH**              | [`/tools/train-arrival-ph`](https://www.mapaph.com/tools/train-arrival-ph) | View next-3-trains wait windows, headway cadence, corridor maps, transfer cutoffs, optional live sightings, and 51 station schedule pages.           |
| **Expressway Toll Calculator**    | [`/tools/toll-calculator`](https://www.mapaph.com/tools/toll-calculator)   | Calculate toll rates for NLEX, SLEX, Skyway Stages 1-3, SCTEX, TPLEX, CALAX, and CCLEX.                                                              |
| **EDSA Carousel Busway Guide**    | [`/tools/edsa-carousel`](https://www.mapaph.com/tools/edsa-carousel)       | Plan trips across all 24 stops from Monumento to PITX with station-to-station LTFRB fares.                                                           |
| **Kilometer Post Locator**        | [`/tools/kilometer-posts`](https://www.mapaph.com/tools/kilometer-posts)   | Locate highway milestones across 5 regional KM 0 benchmarks and 7 national highway corridors.                                                        |
| **All Tools Directory**           | [`/tools`](https://www.mapaph.com/tools)                                   | Browse the full catalog of mapping and transit utilities.                                                                                            |

## External Ecosystem Tools

| Tool     | Status          | Repository                                      | Live URL                                   |
| :------- | :-------------- | :---------------------------------------------- | :----------------------------------------- |
| **Lens** | Active (v1.1.0) | [Shiiroi/mapa](https://github.com/Shiiroi/mapa) | [lens.mapaph.com](https://lens.mapaph.com) |

## Documentation Guides

The [`/docs`](https://www.mapaph.com/docs) hub hosts six technical guides for developers and GIS analysts:

- [PSGC Reference Guide](https://www.mapaph.com/docs/psgc): Code structure and administrative hierarchy.
- [PRS92 vs WGS84 Guide](https://www.mapaph.com/docs/prs92-wgs84-guide): Datum shifts, PTM zones, and transformation parameters.
- [GeoJSON Guide](https://www.mapaph.com/docs/geojson-guide): RFC 7946 standards and coordinate order.
- [Free Philippine GIS Sources](https://www.mapaph.com/docs/philippine-gis-sources): Open spatial data catalogs.
- [Open Civic Data Sources](https://www.mapaph.com/docs/data-sources): PSA, NAMRIA, LTFRB, DOTr, TRB, DPWH, and PHLPost datasets.
- [Lens Visualizer Manual](https://www.mapaph.com/docs/lens): TopoJSON compression and choropleth metrics.

## Tech Stack

- **Framework**: [Astro 7](https://astro.build) (Static Site Generation)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com) via `@tailwindcss/vite`
- **Language**: TypeScript
- **Mapping**: Leaflet (loaded from CDN on map tool pages)
- **Build & Tooling**: `@astrojs/sitemap`, `@vercel/analytics`, `sharp`
- **Deployment**: Vercel Edge Network
- **Package Manager**: pnpm

## Project Structure

- `src/pages/`: Core pages (`index.astro`, `about.astro`, `contact.astro`, `privacy.astro`, `terms.astro`), `docs/`, and `tools/` (10 tool suites, `zip-codes/[slug].astro` for 98 directories, and `train-arrival-ph/[slug].astro` for 51 station pages).
- `src/components/`: Shared hub UI components and `docs/` guide components.
- `src/layouts/`: `BaseLayout.astro` and `DocsLayout.astro`.
- `src/data/`: `psgc-directory.json`, `philippine-zip-codes.json`, `zip-locations.ts`, `rail-lines.ts`, `rail-station-pages.ts`, and `changelog-fallback.json`.
- `src/scripts/`: Client-side interactive modules (`train-arrival-client.ts`).
- `scripts/`: `sync-psgc.mjs`, `extract-lens-data.mjs`, `build-zip-codes.mjs`, and `audit-content.mjs`.
- `supabase/migrations/`: `20261115_create_rail_sightings.sql` (table schema and RLS policies for crowdsourced train sightings).
- `.github/workflows/`: `ci.yml` (formatting, typecheck, build, content audit) and `scheduled-rebuild.yml` (12-hour Vercel deploy hook).

## Getting Started

### Prerequisites

- Node.js `>=22.12.0`
- pnpm 9 or higher

`.devcontainer/devcontainer.json` is also included for VS Code Dev Containers and GitHub Codespaces (Node 22 + pnpm).

### Installation

```bash
git clone https://github.com/Shiiroi/mapaph.git
cd mapaph
pnpm install
```

### Environment Variables

All environment variables are optional. Copy `.env.example` to `.env` if you need to configure any of them locally:

```bash
cp .env.example .env
```

| Variable                          | Required | Scope      | Purpose                                                                                                                              |
| :-------------------------------- | :------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `PUBLIC_SUPABASE_URL`             | Optional | Client     | Supabase project API URL for live crowdsourced sightings on `/tools/train-arrival-ph` (also reads `VITE_SUPABASE_URL`).              |
| `PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Optional | Client     | Public `sb_publishable_*` or `anon` key only (also reads `VITE_SUPABASE_PUBLISHABLE_KEY`). Never use `service_role`.                 |
| `GITHUB_API_TOKEN`                | Optional | Build-time | Raises the GitHub Releases API rate limit in `src/components/LatestUpdates.astro`; falls back to `src/data/changelog-fallback.json`. |
| `VITE_GEO_CDN_URL`                | Optional | Script     | Overrides the default Cloudflare R2 CDN base URL in `scripts/sync-psgc.mjs` (also reads `PUBLIC_GEO_CDN_URL`).                       |

When Supabase variables are unset, `/tools/train-arrival-ph` falls back to local browser preview storage. To enable shared live sightings, run `supabase/migrations/20261115_create_rail_sightings.sql` in your Supabase SQL Editor.

For automated scheduled rebuilds, `.github/workflows/scheduled-rebuild.yml` expects the `VERCEL_DEPLOY_HOOK_URL` secret in GitHub Actions.

### Development Server

```bash
pnpm dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

### Scripts & Verification

```bash
pnpm dev              # Start local dev server
pnpm build            # Build production bundle to dist/
pnpm preview          # Preview the production build locally
pnpm check            # Run Astro and TypeScript diagnostics
pnpm format:check     # Check Prettier formatting across the repo
pnpm format           # Format files with Prettier
pnpm run audit:content # Check prose minimums (800 primary / 600 support) and zero emdashes across dist/
```

`pnpm run audit:content` inspects the built HTML in `dist/`, so run `pnpm build` first (accepts `--min=<N>` to override the primary threshold).

### Data Sync Scripts

- `pnpm run data:sync`: Syncs `src/data/psgc-directory.json` from the Cloudflare R2 CDN (skips when the remote ETag matches; pass `pnpm run data:sync -- --force` to rebuild anyway; falls back to `../../../mapa/mapa/frontend/data-sets/geo`).
- `pnpm run data:lens`: Rebuilds `src/data/psgc-directory.json` directly from a sibling local Lens checkout at `../../../mapa/mapa/frontend/data-sets/geo`.
- `node scripts/build-zip-codes.mjs`: Rebuilds `src/data/philippine-zip-codes.json` from the `blckclov3r/use-postal-ph` dataset.

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

1. Create a feature branch from `main`. Do not push directly to `main`.
2. Format all commits using [Conventional Commits](https://www.conventionalcommits.org).
3. Verify that `pnpm format:check`, `pnpm check`, `pnpm build`, and `pnpm run audit:content` pass cleanly.

## Code of Conduct

This project follows the [Contributor Covenant](./CODE_OF_CONDUCT.md). By participating, you agree to uphold its standards.

## License

Source code is available under the [MIT License](./LICENSE). Primary statistical and transit datasets remain in the public domain under Section 176 of Republic Act No. 8293.
