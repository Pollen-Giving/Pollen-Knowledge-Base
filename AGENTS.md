# Pollen Handbook: agent guide

Run `npx mint@latest instructions` before any Mintlify task (automations, publishing, access, AI features).

## What this is

Pollen's internal handbook, built with Mintlify. Pages are MDX with `title` and `description` frontmatter. Navigation lives in `docs.json`: five tabs (Company, Product, Operations, Engineering, Decisions), each with sidebar groups. A new page needs an entry there.

## Sources of truth

The handbook explains in plain language and links out; it never restates a rule. The authorities live in the private `Pollen-Giving/pollen` repo:

- `GLOSSARY.md`: the words. Use its terms and avoid the ones it lists under _Avoid_.
- `docs/adr/`: the decisions. `decisions/` here is synced from there; never edit it here.
- `AGENTS.md` and `docs/agents/`: the engineering rules.

## Content boundaries

- Customer conversations are out of scope for now.
- Team syncs and recruiting calls stay out. A decision from a sync goes into the page it changes, or into an ADR.
- Partner and vendor calls become evaluation notes under Engineering, Partners & vendors.
- Investor conversations contribute only market and competitor insight, on Company, Market & competitors.

## Style

- Active voice, short sentences, sentence case headings.
- Code formatting for file names, commands and paths.
