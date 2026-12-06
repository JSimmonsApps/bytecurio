# BYTECURIO

**FEED YOUR CURIOSITY.** A digital playground for curious tech enthusiasts. A JSimmons Apps project.

## V1 architecture
BYTECURIO is a static React + Vite application. It has no backend, database, accounts, analytics, or required runtime API calls. Search, favourites, tools, and script generation run in the browser. External links are intentional outbound destinations.

## Local development
1. Install Node.js 20 or later.
2. Run `npm install` (creates a local lockfile).
3. Run `npm run dev`.
4. Open the local URL shown by Vite.

## Production build
Run `npm run build`. The deployable site is generated in `dist/`.

## GitHub Pages
Create a repository named `bytecurio`, push this project to its `main` branch, then in Settings → Pages select **GitHub Actions** as the build and deployment source. The included workflow installs dependencies, builds with `BASE_PATH=/bytecurio/` and publishes `dist`. Hash-based routing avoids refresh 404s on GitHub Pages.

If you use a different repository name, update `BASE_PATH` in `.github/workflows/deploy.yml`.

## Content maintenance
- `src/data/applications.json`: App Vault catalogue.
- `src/data/discoveries.json`: Discovery catalogue.
- `src/data/resources.json`: PC Lab and Tech Underground resources.
- `src/data/tools.json`: Toolbox metadata.
- `src/data/scripts.json`: PowerShell workshop scripts.

Entries are local data. External destinations should be checked periodically and should point to official project websites or repositories. Do not invent package IDs. Build My Setup intentionally uses a visible `PACKAGE_ID_REQUIRES_VERIFICATION` marker until a package identifier is confirmed against an official winget manifest.

## Safety
Generated PowerShell is displayed for review and is never executed by the website. Inspect scripts before running them. BYTECURIO does not host third-party software.

## Branding
Place approved logo and favicon exports in `public/branding/` and update the `Brand` component in `src/App.tsx` to use the final approved assets.

A JSimmons Apps Project.  
**JSimmons Apps © 2026. All rights reserved.**

## Catalogue size and release status
The current local catalogue contains 92 applications, 71 discoveries and 268 technical resources. These are curated starting points, not endorsements. Check destination URLs, project ownership, licensing, platform support and maintenance status before relying on or recommending an entry. Some projects have changed names, ownership, pricing or support status over time.

This remains a V1 source build, not a verified production release. QR generation is not implemented and remains visibly marked as planned. Run a clean dependency install and production build before publishing; this environment has not completed that verification.

## Privacy note
Browser localStorage is not encrypted storage. Do not treat My Curios as a secure vault or store sensitive information in it.


## V1 interaction updates
- Home search results are clickable and route to the relevant catalogue section.
- Curio of the Day rotates deterministically from the local Discovery catalogue each day; it requires no API or network lookup until a visitor chooses to open the destination.
- Surprise Me continues to choose a random Discovery entry.
- Catalogue IDs are unique across App Vault, Discovery and Tech Resources, preventing bookmark collisions.

## Build verification
A local dependency installation was attempted during this update but timed out. The global TypeScript compiler is present, but React, Vite and their project dependencies are not installed in this environment, so a meaningful application type-check and production build could not be completed. Run `npm install` and `npm run build` locally or let the GitHub Actions workflow build the site before treating this package as a release.


## Brand assets

The approved BYTECURIO logo and cube emblem are included in `public/branding/`. The header/footer use the horizontal logo, the hero uses the cube emblem, and the favicon uses the same cube. Homepage concept images are retained as design references only; the interface itself remains real, responsive React components rather than a flattened screenshot. Asset paths respect Vite `BASE_URL` for GitHub Pages.


## Expanded resource library
The technical resource catalogue now includes 268 entries across 45 categories, including Windows administration, PC diagnostics, storage recovery, network engineering, DNS, security hardening, privacy and identity, Linux, developer education, package management, databases, observability, mobile security, maker electronics, geospatial data, local AI, self-hosting, backup, media servers, offline knowledge and research resources. PC Lab routing includes hardware, Windows, repair, storage, diagnostics, monitoring and package-management references. Resource links are curated references; verify project status and suitability before use.
