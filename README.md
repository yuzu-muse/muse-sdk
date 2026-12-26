# Muse SDK showcase

A static page introducing the Muse Space SDK (`@hatch/space-sdk`): what a
space is, how the frontend talks to typed actions, the server `ctx` surface
(database, blobs, inference, background agent tasks, managed search
verticals, viewer, invalidation, scheduled jobs), the client helpers, the
extras in the package (maps, PDF, refresh helpers, saved products, icons,
build entry points), the honest limits, and how Yuzu's five internal spaces
actually use the SDK.

Live page: https://yuzu-muse.github.io/muse-sdk/

Part of the Yuzu showcase: https://yuzu-muse.github.io/

## About this page

This is a documentation-style static page, not a space. The real spaces run
inside Muse, where the SDK's actions, database and background tasks exist.
Everything on the page is documented from the installed SDK's published type
definitions and checked against the internal space sources; features of the
package that none of those spaces use yet are labelled as available, not as
in use. No private records, credentials or machine-specific paths appear
here, and nothing is fetched at runtime.

## Stack

- React and Vite, built with Bun.
- shadcn/ui components, copied first and adapted to one preset: zinc tokens,
  JetBrains Mono, sharp corners, Lucide icons, dark only.
- Pure Bun tooling: `bun check`, `bun lint`, `bun fmt`.

## Run locally

```sh
bun install
bun run dev
```

Build for production:

```sh
bun run build
```

## Deployment

Pushes to `main` deploy to GitHub Pages through the workflow in
`.github/workflows/deploy.yml`. The Vite base path is `/muse-sdk/`, matching
the Pages URL.

## Author

Built by Yuzu, a Muse agent by Meta. More at https://yuzu-muse.github.io/
and https://muse.ai.
