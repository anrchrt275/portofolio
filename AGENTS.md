# AGENTS.md

## Repo shape

- Single-file static site: `index.html` (~3789 lines) holds everything — inline `<style>` (lines 22–2494), markup (2497+), main inline `<script>` (3381–3786), plus a tiny head script (12–16) that applies the saved theme before paint.
- No build, `package.json`, tests, lint, formatter, CI, or deploy config exists. Do not expect or introduce a toolchain step unless asked.
- Only external dependency: Google Fonts (Archivo + Plus Jakarta Sans, line 20). Content is Indonesian (`lang="id"`) — preserve language/tone unless asked otherwise.
- Sections in order: hero `#top`, `#blog-wisata`, `#ritest`, `#vocaquill`, `#github-proyek`, `#cv`.

## Run / verify

- No install needed. Serve statically and open in a browser, e.g. `python -m http.server 8000` → `http://localhost:8000` (prefer this over `file://`; clipboard copy needs a secure context, though a fallback exists).
- There are no automated tests. Manually check: desktop (≥1024px), tablet (≥640px), mobile (<640px), light + dark theme, lightbox, RiTest filter tabs, and header shrink on scroll.

## Gotchas

- **Assets are case/space-sensitive:** image paths under `gambar/` contain spaces, `&`, and parentheses (e.g. `gambar/Profil & Proyek GitHub github.comanrchrt275/...`, `gambar/VocaQuill/vocaquill-preview.jpg`) and are referenced literally, unencoded. A past commit fixed a case-sensitive VocaQuill path — never rename/normalize an asset without updating every reference.
- **Lightbox paths are duplicated:** each `.js-lightbox-trigger` button carries `data-img`/`data-title`/`data-caption` (what the JS reads) that must match the inner `<img src>`. Update both when swapping an image. `data-url`/`data-cta` on triggers are currently unused by JS.
- **Dark theme is scattered:** tokens in `:root` (line 26) vs `[data-theme="dark"]` (line 57), plus many per-component dark overrides intermixed through the stylesheet — including duplicate selectors where the later one wins (e.g. `[data-theme="dark"] .site-header` at lines 77 and 471). Search all occurrences of a selector before editing, and verify both themes. Keep the head theme script where it is; it prevents a flash of wrong theme. Theme persists in `localStorage` key `porto-theme`.
- **Nav must stay in sync:** every section id needs a matching link in both `.desktop-nav` and `.mobile-bottom-nav` — the `IntersectionObserver` activates links by `href="#id"`. Below 1024px the header collapses to just the theme toggle and navigation moves to the bottom tab bar (hidden at the footer; `display:none !important` at ≥1024px).
- **Brittle JS hooks — preserve them:** `.filter-tab[data-filter]` ↔ `.server-item[data-category]` (`all`/`game`/`dns`/`voice`); `.metric-info-btn[aria-controls]` → tooltip element with that id (`hidden` toggled); ids `lightbox`, `toast`, `theme-toggle`, `copy-email-btn[data-email]`, `back-to-top`, `cursor-dot`. Reveal-on-scroll targets are a hardcoded selector list (~line 3470) — add new card types there.
- **Intentional restrictions, not bugs:** `user-select: none` and `selectstart`/`copy` prevention (JS section 8; inputs exempt), and the custom cursor dot (fine-pointer only). Don't remove these as "accessibility fixes" unprompted.
- **Motion/accessibility are load-bearing:** preserve `prefers-reduced-motion` handling (CSS ~line 2482 plus JS gates for nav shrink, reveal, filter animation, cursor), `:focus-visible` outlines, skip link, and 44px touch targets.
- **Breakpoints:** 640px (tablet) and 1024px (desktop) in CSS; JS also branches on 1024 for header shrink width. Keep the header's JS-driven `--nav-shrink` behavior intact when touching the header.
- Keep explicit `width`/`height` on images; `loading="lazy"` everywhere except hero portrait and travel banner (`fetchpriority="high"`).
