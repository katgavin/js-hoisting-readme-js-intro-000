# WordPress deployment notes

## Hosting

Porkbun-hosted WordPress on `fieldoffice.solutions`.

## Setup checklist (not yet done)

- [ ] SSL configured (should be automatic on Porkbun)
- [ ] Domain email inbox created (`kat@fieldoffice.solutions` or similar) — see docs/open-items.md
- [ ] Child theme created and named `field-office`
- [ ] Google Fonts embed added to header (Fraunces, Newsreader, Source Sans 3) — until font license decided
- [ ] `styles/tokens.css` and `styles/custom.css` pasted into child theme
- [ ] One-page layout built using WordPress block editor or a minimal page builder
- [ ] Contact form set to email (no CRM integration)
- [ ] Analytics: reserved for later; not MVP

## Explicit constraints

- Minimal plugin footprint. Do not install anything that's not required to publish the page.
- No HubSpot, no Mailchimp, no Calendly, no CRM
- No comments section
- No blog until there's a first post to publish
- Site is one page. Do not add pages.
