# Shadinsky website — Tilda deployment package

Canonical source repository: https://github.com/askosplace/shadinsky-backup

## Four-page architecture

- `/` — viewer hub: current series, support packages, viewing steps, payment guidance and FAQ.
- `/shadinsky` — studio and author homepage.
- `/chicago_fire` — Chicago Fire page.
- `/chicago_pd` — Chicago P.D. page.
- `/donate` — payment methods and final payment instructions.

## Unified header typography

All four pages use Roboto (with Arial / Helvetica fallback) for header typography. The Tilda project head already loads Roboto, so this update does not add another external font dependency.

Typography values remain consistent: brand 13px/800, subtitle 9px/700, navigation 12px/700, CTA and theme controls 12px/800.
- Brand name: 13px, weight 800, tracking 0.02em.
- Brand subtitle: 9px, weight 700, tracking 0.10em.
- Navigation: 12px, weight 700.
- Header CTA and theme control: 12px, weight 800.

The shared Roboto standard is applied to the studio, Chicago Fire, Chicago P.D. and root viewer headers. Logo dimensions, header height, menu arrangement, responsive breakpoints, page content and visual systems are preserved.

## Tilda-ready files

### Root viewer page `/`
- `tilda-ready/root/root-viewer-tilda-package.zip` — contains the complete `root-viewer-tilda-t123.html` T123 code file. Download and extract before pasting into Tilda.
- A direct HTML download is also provided in this ChatGPT conversation.

For this typography update, keep the current root viewer block and add the separate T123 block `tilda-ready/root/header-typography-override.html` after it. This small override changes only the root header typography; it does not replace the viewer page or its ZIP package. Do not remove page SEO settings, Tilda counters, analytics or unrelated global blocks.

### Studio page `/shadinsky`
Paste these five files in this exact order, replacing the contents of the five existing T123 blocks:
1. `tilda-ready/studio/01-global-css-part-a.html` — `rec2981947901`
2. `tilda-ready/studio/02-global-css-part-b.html` — `rec7107799201`
3. `tilda-ready/studio/03-main-page-content.html` — `rec7107802001`
4. `tilda-ready/studio/04-video-library.html` — `rec7111879201`
5. `tilda-ready/studio/05-theme-overrides-and-interactions.html` — `rec7107809501`

### Chicago Fire `/chicago_fire`
- `tilda-ready/chicago-fire/chicago-fire.html` — full HTML/CSS/JS for the page's custom Tilda HTML block.

### Chicago P.D. `/chicago_pd`
- `tilda-ready/chicago-pd/chicago-pd.html` — full HTML/CSS/JS for the page's custom Tilda HTML block.

The exported Chicago HTML files do not contain their Tilda record IDs. Locate the corresponding custom HTML/T123 code block by comparing its existing content in Tilda; do not infer a record ID.

## Source and rollback

Full page source files remain at the repository root:
- `website 2.0_1.html`
- `chicago-fire-15-homepage-style-v6.html`
- `chicago-pd-14-homepage-style-v2-logo-link.html`

A pre-update snapshot branch is preserved:
`backup/pre-unified-header-2026-12-22`

Git history keeps all prior commits. A GitHub commit does not publish to Tilda: copy the matching code into Tilda and publish manually.

## Important links

- Studio: https://shadinsky.ru/shadinsky
- Viewer hub: https://shadinsky.ru/
- Chicago Fire: https://shadinsky.ru/chicago_fire
- Chicago P.D.: https://shadinsky.ru/chicago_pd
- Payments: https://shadinsky.ru/donate
- Support Telegram: https://t.me/shadinsky_podpiska

## Verification

Source-level checks include page structure, page-specific IDs, unchanged scripts, current internal routes and the unified header typography. Recheck published Tilda pages on desktop and mobile in both themes after installation.
