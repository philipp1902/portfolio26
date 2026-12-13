# Philipp Maginot — Portfolio 2026

Standalone Nuxt 4 version of the desktop portfolio. The portfolio opens at `/`.

## Run locally

Requires Node.js 22.22.3+, 24.15.0+, or 26+.

```sh
npm ci
npm run dev
```

## Build

```sh
npm run build
```

Travel photos live in `assets/photos/`; add a matching 720px preview in `assets/photos/thumbnails/` and date/location metadata in `photoMetadata` in `pages/index.vue` when adding a gallery item. The project is ready to import into Vercel from this repository's root.
