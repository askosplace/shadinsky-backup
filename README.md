# Shadinsky website — Tilda source package

Canonical source repository: https://github.com/askosplace/shadinsky-backup

## Current page map

- `/glavnaya` — viewer-facing home page. Current clean full-page Tilda export: `tilda-ready/root/glavnaya.html`.
- `/shadinsky` — studio and author homepage. Current full-page export: `tilda-ready/studio/shadinsky.html`.
- `/chicago_fire` — Chicago Fire page.
- `/chicago_pd` — Chicago P.D. page.

The Chicago Fire and Chicago P.D. pages cross-link to each other in both the top navigation and the footer, making the two current series easy to discover from either page.
- `/donate` — payment methods and final payment instructions.
- `/` — the earlier standalone viewer T123 implementation is retained separately in `tilda-ready/root/root-viewer-tilda-package.zip`; do not confuse it with the current `/glavnaya` export.

## Unified header typography

All current navigation headers use Roboto with Arial/Helvetica fallback. The main hero headings on `/shadinsky` and `/glavnaya` both use Impact with Arial Narrow/Arial fallback. The studio and `/glavnaya` full-page exports load Roboto in their page head. The Chicago Fire and Chicago P.D. custom HTML blocks now load the same Roboto family using a CSS `@import` at the beginning of their first style block. This was necessary because their standalone Tilda blocks previously named Roboto in CSS but did not actually load the font, so browsers fell back to Arial.

Navigation typography values are consistent: brand 13px/800, subtitle 9px/700, navigation 12px/700, CTA and theme controls 12px/800. The hero heading font family is unified separately: Impact, followed by Arial Narrow/Arial fallbacks. The `/glavnaya` hero title uses positive letter spacing of 0.015em on both lines to keep the condensed glyphs visually separated; font sizes, responsive clamps and line heights remain unchanged.

## Tilda-ready files

### Viewer home page `/glavnaya`
- `tilda-ready/root/glavnaya.html` — clean full-page export of the current Tilda page. This is a source/reference export, not a single T123 block to paste as-is into one block.
- `tilda-ready/root/glavnaya-t123-block.html` — complete code for the existing T123 block `rec7144610001`; replace the entire contents of that block with this file. The Impact heading uses `letter-spacing:0.03em` on both lines. The two introductory paragraphs use darker, stronger text specifically in light mode.
- `tilda-ready/root/glavnaya-hero-impact-override.html` — small CSS fragment for the existing T123 block `rec7144610001`; add it inside that block if updating only the hero heading font.
- `tilda-ready/root/header-typography-override.html` — standalone typography override retained for the older root T123 implementation only.
- `tilda-ready/root/root-viewer-tilda-package.zip` — earlier standalone root-viewer T123 implementation; retained for rollback/reference.

The original upload named `tilda-ready/studio/glavnaya.html` accidentally contained a truncated copy of the studio page followed by the complete Glavnaya page and a leftover studio tail. It has been split: the clean Glavnaya document now lives at `tilda-ready/root/glavnaya.html`. Git history preserves the original upload.

### Studio page `/shadinsky`
- `tilda-ready/studio/shadinsky.html` — current full-page Tilda export and canonical source for future edits to the published studio page.
- The five Tilda block excerpts remain available for targeted changes to the existing custom blocks, in this exact order:
  1. `tilda-ready/studio/01-global-css-part-a.html` — `rec2981947901`
  2. `tilda-ready/studio/02-global-css-part-b.html` — `rec7107799201`
  3. `tilda-ready/studio/03-main-page-content.html` — `rec7107802001`
  4. `tilda-ready/studio/04-video-library.html` — `rec7111879201`
  5. `tilda-ready/studio/05-theme-overrides-and-interactions.html` — `rec7107809501`

Use the full-page export as the current reference. Use the five excerpts only when changing the corresponding existing Tilda blocks; do not paste the whole full-page export into a single T123 block.

### Chicago Fire `/chicago_fire`
- `tilda-ready/chicago-fire/chicago-fire.html` — complete code for the page's custom HTML/T123 block. It now imports Roboto itself.

### Chicago P.D. `/chicago_pd`
- `tilda-ready/chicago-pd/chicago-pd.html` — complete code for the page's custom HTML/T123 block. It now imports Roboto itself.

The Chicago exports do not include their Tilda record IDs. Locate the corresponding custom HTML/T123 block by matching its existing contents in Tilda; do not infer a record ID.


### Wayans Bros. series page — Tilda draft
- `tilda-ready/wayans/wayans.html` — complete code for a standalone custom HTML/T123 block for the planned `/bratya-wayans` page.
- `assets/wayans/светлый.jpg` and `assets/wayans/темный.jpg` — current photographic backdrops for light and dark themes respectively; both depict the Brooklyn Bridge, Manhattan skyline and `ШАДИНСКИЙ` graffiti.
- `assets/wayans/logo-bv-cropped.svg` — the uploaded «лого БВ» with the complete yellow-red border retained; overlaid inside the original hero photo to cover the English show title.
- `assets/wayans/BV.jpg` — source portrait poster; `assets/wayans/Лого БВ чистый.jpg` — source clean Russian logo; `assets/wayans/BV-poster-rus-v2.svg` — the assembled poster with the English title plate replaced by the Russian logo inside the original frame.
- `assets/wayans/wayans-brooklyn-urban-shadinsky-v1.svg` and `assets/wayans/wayans-nyc-90s-backdrop-v6.svg` — earlier vector concepts, retained as rollback options.
- The page loads the matching photographic asset per theme via raw GitHub URLs; the standalone Tilda block stays compact and both modes retain their separate floating-panel treatments.
- The upper-right hero card displays one finished 2:3 poster image. The original brothers-and-father photo is preserved; only the top title plate is replaced by the clean Russian «Братья Вайанс» logo, aligned to the sign frame. The caption below reads «Озвучено по версии Шадинского». The main heading retains its original white/yellow dark-theme and dark-blue light-theme colors.
- Background visibility was increased by removing duplicate dark overlays and reducing glass-panel opacity/blur, while preserving readable text and both themes.
- The layout retains the Shadinsky floating-panel system, staggered section elevation, and mobile overrides.
- The project is not subscription-based: it credits sponsor Артём Пальчиков; an optional donation CTA links to `https://shadinsky.ru/donate` and is not described as payment for access.

## Source and rollback

- `tilda-ready/studio/shadinsky.html` and `tilda-ready/root/glavnaya.html` are the current full-page source exports for their respective pages.
- `website 2.0_1.html` is an earlier studio source snapshot; use `tilda-ready/studio/shadinsky.html` as the current baseline.
- `chicago-fire-15-homepage-style-v6.html` mirrors the current Chicago Fire block source.
- `chicago-pd-14-homepage-style-v2-logo-link.html` mirrors the current Chicago P.D. block source.
- Pre-unified-header snapshot branch: `backup/pre-unified-header-2026-12-22`.

Git history preserves previous versions. A GitHub commit does not publish to Tilda; page changes must still be copied into Tilda and published there.

## Important links

- Viewer home: https://shadinsky.ru/glavnaya
- Studio: https://shadinsky.ru/shadinsky
- Chicago Fire: https://shadinsky.ru/chicago_fire
- Chicago P.D.: https://shadinsky.ru/chicago_pd
- Payments: https://shadinsky.ru/donate
- Support Telegram: https://t.me/shadinsky_podpiska

## Verification

Source-level checks include page boundaries, page-specific root IDs, current internal routes and header typography. After deploying changed files, verify the published pages on desktop and mobile, in both light and dark themes.
