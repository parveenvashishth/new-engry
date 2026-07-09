# Kent New Energy Knowledge Base

Mintlify documentation portal for Kent New Energy hybrid inverters and lithium batteries —
installer-first and field-friendly, in English and Hindi/Hinglish (हिन्दी tab), with a
certification quiz bank.

## Local preview

```bash
npm i -g mint
mint dev
```

Runs at http://localhost:3000. Requires Node 20.17 or newer.

## Structure

- `docs.json` — site configuration and navigation (13 English groups + 8 Hindi groups)
- `*.mdx` — documentation pages; `hi/` holds the Hindi mirrors
- `images/` — figures referenced by pages (paths are hard-referenced from Frames — do not rename)
- `snippets/` — shared components (applicability boxes, escalation blocks, site constants)
- `logo/`, `favicon.svg` — brand assets

## Editing rules

- Every page needs `title` and `description` frontmatter.
- New pages must be added to `docs.json` navigation to appear in the sidebar.
- English pages under mirrored groups have Hindi counterparts in `hi/` — edit both in lockstep.
