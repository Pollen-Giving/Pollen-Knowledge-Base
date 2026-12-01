# Pollen Handbook

How Pollen works, from Pollen's point of view. Built with [Mintlify](https://mintlify.com): pages are MDX, navigation lives in `docs.json`.

Preview locally with `npx mint dev` and open `http://localhost:3000`. Pushes to the default branch deploy automatically.

The handbook explains; it does not decide. The authorities live in the `pollen` repo: `GLOSSARY.md` for words, `docs/adr/` for decisions, `AGENTS.md` for engineering rules. Pages link to them instead of restating them. Pages under `decisions/` are synced from `pollen/docs/adr/`: edit them there.
