---
name: framer-template-audit
description: Audit a Framer website template against marketplace approval criteria — audience, buttons, color tokens, alt text, layer naming, text balance, metadata — and fix findings before submission. Use before submitting any Framer template to the Marketplace or listing it for sale.
license: MIT
---

# Framer template audit

Template review is slow (first approvals can take months), so a rejection
for a mechanical issue is the most expensive kind. This audit catches the
mechanical failures before submission. It is built from a published
approval post-mortem (seven checks) plus what our own audits of four
templates actually found.

## The seven checks

1. **Clear audience** — one sentence: who is this for, what do they do with
   it? If the homepage could be for anyone, it reads as a template for no
   one. Name the niche in the hero, not just the listing.
2. **Consistent buttons** — one primary button style (shape, color, padding)
   across every page, and **every button links somewhere real**. Dead CTAs
   are the most common find: audit found 7 of 20 primary buttons unlinked
   on a "finished" template. Pricing buttons must not link to themselves;
   route them to contact/checkout.
3. **Manual component/color/code audit** — click through every page like a
   reviewer: broken components, error nodes, placeholder text, lorem,
   "My Framer Site" leftovers. An error node in the editor is a rejection
   with extra steps.
4. **Alt text on every image** — including cover frames and decorative
   placeholders. Empty alt on a placeholder still counts as missing.
5. **All colors in the color library** — zero raw hex values scattered in
   nodes. Real audits found 489–1,104 raw colors per template with an
   empty library. Create tokens (brand, surface, text, muted, accent),
   replace globally, and do not forget form focus states — the default
   blue focus ring is a tell.
6. **Layer naming** — semantic names a buyer can navigate (`Hero / CTA`,
   not `Frame 214`). Reviewers read the layer tree as a quality signal.
7. **Text Balance on headings** — enable Balance so headings do not leave
   orphan words. Audits found 0 of ~30 headings balanced on every template
   checked; it is a one-click fix reviewers notice.

## Plus the metadata pass

- [ ] Site title + description set (root and per page), not defaults
- [ ] Favicon and social/OG image set
- [ ] Responsive breakpoints checked: desktop, tablet, phone — no overflow,
      no overlapping text, tap targets usable
- [ ] Forms actually submit or are clearly wired to the buyer's endpoint

## Audit method

- [ ] Count, do not eyeball: buttons total vs linked, headings total vs
      balanced, images total vs alt-covered, raw colors total vs tokens.
      Report as `20/20`, `32/32`, `0 raw` — a vibe is not an audit.
- [ ] Fix in bulk where possible (token replacement, balance toggle) and
      re-count after fixing; the re-count is the evidence.
- [ ] Rich-text color overrides may resist bulk replacement; check the
      survivors individually and note any that remain.

## Submission discipline

- [ ] Respect marketplace cadence (e.g. one template per week, account-age
      gates). Submitting early into a gate wastes the slot; queue instead.
- [ ] Publish/refresh the preview and remix link right before submitting,
      so reviewers see the audited version, not last week's.
- [ ] Storefront copy (Gumroad etc.) matches: price, page count, features.
      Concept/showcase work is labeled as concept work — never dressed as
      client case studies.

## Report format

```
Template: <name>
Buttons: <linked>/<total>   Headings balanced: <n>/<total>
Alt text: <n>/<total>       Raw colors: <n> (tokens: <n>)
Metadata: complete / missing: <list>
Verdict: READY | FIX FIRST: <blocking items>
```
