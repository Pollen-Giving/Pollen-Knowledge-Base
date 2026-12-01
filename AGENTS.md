# Pollen Handbook: agent guide

Run `npx mint@latest instructions` before any Mintlify task (automations, publishing, access, AI features).

## What this is

Pollen's internal handbook, built with Mintlify. Pages are MDX with `title` and `description` frontmatter. Navigation lives in `docs.json`: six tabs (Company, Product, Operations, Engineering, Glossary, Decisions), each with sidebar groups. A new page needs an entry there. The Decisions tab's sidebar comes from `reference/navigation.json` through `$ref`.

## Two kinds of page

- **Handbook pages** (everything outside `reference/`) are written and edited here, in the Mintlify web editor or in this repo. Write them in full, in plain language, and link to the reference page that holds the exact rule.
- **Reference pages** (`reference/`) are synced from the private `Pollen-Giving/pollen` repo by its `sync-handbook` workflow, which commits as `pollen-sync`: the glossary (`GLOSSARY.md`), the decisions (`docs/adr/`) and the engineering rules (`AGENTS.md`, `docs/agents/`). Never edit them here: the next sync overwrites the change, and the `guard-reference` check fails any commit to `reference/` not made by `pollen-sync`. Change the source in `pollen` instead.

When a handbook page and a reference page disagree, the reference page is right.

## Content boundaries

- Customer conversations are out of scope for now.
- Team syncs and recruiting calls stay out. A decision from a sync goes into the page it changes, or into an ADR in `pollen`.
- Partner and vendor calls become evaluation notes under Engineering, Partners & vendors.
- Investor conversations contribute only market and competitor insight, on Company, Market & competitors.

## Style

- Use the glossary's terms, and avoid the ones it lists under _Avoid_.
- Active voice, short sentences, sentence case headings.
- Code formatting for file names, commands and paths.
