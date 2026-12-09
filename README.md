# FlownGlo

A responsive business landing page built with Astro.

## Getting started

```sh
npm install
npm run dev
```

## Available scripts

- `npm run dev` starts the local development server.
- `npm run build` creates the production site in `dist/`.
- `npm run preview` serves the production build locally.

Update the page content in `src/pages/index.astro`. The current page uses `info@flongloiv.com` for contact. The redesign is being developed as a sandbox preview; confirm location-specific services, prices, terms, and contact details before any public release.

## Diagnostics

The Astro integrations for Sentry and Spotlight are installed, with Spotlight enabled during development. Sentry's client and server configurations use an empty DSN, so remote error reporting is not configured. Build-plugin telemetry and source-map upload are disabled. Configuring remote reporting or release uploads requires a separate privacy review and Sentry project credentials.

## Image sources

The lounge section uses the Flo & Glo website photo saved as `src/assets/flo-glo-lounge.png`, with an optimized copy at `public/images/flo-glo-lounge.webp`. [Original source](https://flongloiv.com/wp-content/uploads/2024/11/IMG_8465.png).

The following stock photos in the repository are not images of Flo & Glo or its treatments. They are provided under the [Pexels license](https://www.pexels.com/license/); check applicable rights and releases before public use.

- `public/images/wellness-lounge.jpg`: [Waiting Room in Spa](https://www.pexels.com/photo/waiting-room-in-spa-17640381/) by Rasul Abdurahimov.
- `public/images/beauty-ritual.jpg`: [A Person Holding Spray Bottle](https://www.pexels.com/photo/a-person-holding-spray-bottle-6168343/).
- `public/images/hero-water.jpg`: [Black and white photograph of water with sun shining](https://www.pexels.com/photo/black-and-white-photograph-of-water-with-sun-shining-27617646/).
- `public/images/hero-wellness.jpg`: [Relaxing in Modern Medical Spa Lounge](https://www.pexels.com/photo/relaxing-in-modern-medical-spa-lounge-34220329/) by Daniel & Hannah Snipes.

## Development deployment

This project uses Cloudflare Workers static assets with the separate `flowngloiv-dev` Worker configured in `wrangler.jsonc`. Run `npm run check`, `npm run build`, and `npm run preview` locally. After authenticating with Cloudflare, `npm run deploy:dev` deploys the development Worker. Set `SITE_URL` to the deployment's public URL when building its sitemap. Pages default to noindex; set `PUBLIC_ALLOW_INDEX=true` only for an explicitly approved production build. See `DEVELOPMENT_PLAN.md` for the content comparison and remaining release approvals.
