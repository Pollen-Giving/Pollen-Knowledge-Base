# Pollen Handbook

How Pollen works, from Pollen's point of view. Built with [Mintlify](https://mintlify.com): pages are MDX, navigation lives in `docs.json`.

Preview locally with `npx mint dev` and open `http://localhost:3000`. Pushes to `main` deploy automatically.

Everything outside `reference/` is written here. `reference/` (the glossary, the ADRs and the engineering rules) is synced from the `pollen` repo by its `sync-handbook` workflow: edit those there, never here. The site's own [About this handbook](index.mdx), [Editing the handbook](handbook/editing.mdx) and [Keeping it in sync](handbook/keeping-in-sync.mdx) pages explain the rest.
