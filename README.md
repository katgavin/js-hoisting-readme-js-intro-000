# Field Office — Site

Source assets, copy, tokens, and reference material for [fieldoffice.solutions](https://fieldoffice.solutions).

## What Field Office is

Small operations practice based in Richmond, Virginia. Field Office helps small organizations reduce administrative friction, improve workflows, organize information, document processes, and use technology intelligently. Not AI consulting — the product is improved operations.

Two arms under one brand:

- **Field Office** — commercial practice
- **FOMO** — Field Office Mutual Operations, bounded pro bono operations for small community-serving orgs in metro Richmond

## What this repo is

A minimal source-and-copy repository, not a build pipeline. The actual site is a Porkbun-hosted WordPress install; this repo holds the material that feeds it.

## Layout

- `docs/` — canonical briefs (brand, positioning, FOMO, site MVP, open items) and the original ChatGPT handoff memo preserved as origin document
- `content/` — working copy (homepage sections, About, FOMO)
- `assets/` — logo, icons, images, and reference material (mostly empty until GPT exports or vector recreations exist)
- `styles/` — design tokens and custom CSS to eventually paste into the WordPress child theme
- `wordpress/` — deployment notes for the Porkbun WordPress install

## How to update

Copy edits go into `content/`. Brand or scope decisions go into `docs/`. Style tokens live in `styles/tokens.css` as CSS custom properties. When a value in the tokens changes, update the site's child-theme CSS by copying `styles/custom.css` in whole or in relevant part.

## Intentionally manual

- WordPress edits happen in WordPress, not this repo
- Domain email routing happens in Porkbun
- Reference asset placement into `assets/references/` is manual (drag files in as they're exported from ChatGPT)
