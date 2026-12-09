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

Update the page content in `src/pages/index.astro`. The contact links currently use `hello@flownglo.com` as a placeholder.

## Development deployment

This project uses Cloudflare Workers static assets with the separate `flowngloiv-dev` Worker configured in `wrangler.jsonc`. Run `npm run check`, `npm run build`, and `npm run preview` locally. After authenticating with Cloudflare, `npm run deploy:dev` deploys the development Worker. Set `SITE_URL` to the deployment's public URL when building its sitemap. Pages default to noindex; set `PUBLIC_ALLOW_INDEX=true` only for a production build after review. See `DEVELOPMENT_PLAN.md` for the outstanding source content and brand information.
