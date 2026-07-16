---
version: 0.1
name: Lumina-design-system
description: "Lumina — Matt's default white-first, evidence-led presentation and UI design system: generous Figma-style whitespace, Notion-derived pastel tiles, Cursor's oversized title and accented full stop, Linear-style pill layouts, Cal.com proportion discipline, Apple-like motion restraint, and occasional ElevenLabs-style frosted atmosphere. Designed for HTML slide decks first, then reusable for polished one-pagers and lightweight UI mockups."

colors:
  primary: "#2563EB"
  primary-deep: "#1D4ED8"
  primary-soft: "#DBEAFE"
  ink: "#1E293B"
  ink-strong: "#0F172A"
  body: "#334155"
  muted: "#64748B"
  muted-soft: "#94A3B8"
  canvas: "#FFFFFF"
  canvas-warm: "#FAFAF7"
  surface: "#F8FAFC"
  surface-raised: "#FFFFFF"
  hairline: "#E2E8F0"
  hairline-soft: "#EEF2F7"
  dark-panel: "#0F172A"
  on-dark: "#FFFFFF"
  on-dark-muted: "#CBD5E1"
  pastel-peach: "#FFE8D4"
  pastel-rose: "#FDE0EC"
  pastel-mint: "#D9F3E1"
  pastel-lavender: "#E6E0F5"
  pastel-sky: "#DCECFA"
  pastel-yellow: "#FEF7D6"
  pastel-cream: "#F8F5E8"
  frosted-mint: "#A7E5D3"
  frosted-peach: "#F4C5A8"
  frosted-lavender: "#C8B8E0"
  semantic-success: "#22C55E"
  semantic-warning: "#F59E0B"
  semantic-error: "#EF4444"

typography:
  display-mega:
    fontFamily: "Geist"
    fontSize: 152px
    fontWeight: 470
    lineHeight: 0.96
    letterSpacing: "-4px"
  display-lg:
    fontFamily: "Geist"
    fontSize: 88px
    fontWeight: 560
    lineHeight: 1.06
    letterSpacing: "-2px"
  heading:
    fontFamily: "Geist"
    fontSize: 56px
    fontWeight: 560
    lineHeight: 1.14
    letterSpacing: "-0.8px"
  card-title:
    fontFamily: "Geist"
    fontSize: 30px
    fontWeight: 560
    lineHeight: 1.22
  body-lg:
    fontFamily: "Geist"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Geist"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.48
  body-sm:
    fontFamily: "Geist"
    fontSize: 19px
    fontWeight: 430
    lineHeight: 1.45
  pill:
    fontFamily: "Geist"
    fontSize: 18px
    fontWeight: 620
    lineHeight: 1.1
    letterSpacing: "0.7px"
    textTransform: uppercase
  mono:
    fontFamily: "JetBrains Mono"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35

rounded:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 18px
  xl: 28px
  pill: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px
  stage-pad: 128px
  report-section-top: 82px
  report-section-top-mobile: 62px
  report-footer-gap: 112px

layout:
  page-shell:
    rule: "Standalone HTML must include <!doctype html>, <html lang>, <head>, viewport meta, title, and <body>. Standards mode is part of the design system, not boilerplate."
  report-section-rhythm:
    rule: "For long scrolling reports, leave clear air above every new section kicker after the first section."
    desktop: "section.wrap { padding-top: 46px; padding-bottom: 56px; } main section.wrap + section.wrap { padding-top: 82px; }"
    mobile: "section.wrap { padding-bottom: 42px; } main section.wrap + section.wrap { padding-top: 62px; }"
    footer: "footer.wrap should have both margin-top and padding-top so Sources/disclaimer blocks do not run into the final checklist/card."
    specificity: "If sections also use .wrap, target section.wrap or main section.wrap + section.wrap. A plain section selector loses to .wrap padding."
  card-grid:
    columns: "repeat(auto-fill, minmax(min(100%, 320px), 1fr))"
    rule: "Avoid fixed minmax(320px, 1fr) without min(100%, ...); it causes narrow-phone overflow."
    expandableRows: "If grid cards stretch to equal row height and one card expands, expand every visible card in that row or use align-items:start. Never leave stretched sibling cards blank."
  sticky-nav:
    rule: "Set scroll-padding-top to the sticky-nav height plus breathing room. Re-align hash targets after dynamic content renders."
  mobile:
    verifyWidths: "Check at 320px and 390px. documentElement.scrollWidth must equal clientWidth unless a deliberate internal scroller is visible."

components:
  title-hero:
    backgroundColor: "{colors.canvas}"
    titleStyle: "{typography.display-mega}"
    motif: "Oversized title with one tiny primary-colour full stop."
  frosted-hero:
    backgroundColor: "{colors.canvas-warm}"
    motif: "Large blurred pastel radial orbs; use only for hero or divider slides."
  pastel-tile:
    backgroundColor: "one of pastel-peach, pastel-mint, pastel-lavender, pastel-sky, pastel-yellow"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 44px
    rule: "Large tiles may be colourful; text inside them must stay large enough to read at presentation distance."
  label-pill:
    backgroundColor: "alternates between primary-soft, pastel-sky, pastel-lavender, pastel-mint, pastel-peach, pastel-rose"
    textColor: "paired darker tone for the chosen pastel"
    rounded: "{rounded.pill}"
    padding: "12px 20px"
    typography: "{typography.pill}"
  colour-pill-row:
    motif: "Linear/Cursor pill grammar using Notion-style pastel fills."
    rounded: "{rounded.pill}"
    gap: 14px
  metric-block:
    backgroundColor: "frosted white panel containing three soft pastel metric cards"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    rule: "Use small label pills above each metric; avoid over-accenting units or percentages."
  contrast-close:
    backgroundColor: "{colors.dark-panel}"
    textColor: "{colors.on-dark}"
    motif: "Finish with a restrained contrast slide using soft blurred pastel atmosphere and a light CTA."
  progress:
    placement: bottom
    style: "Visible animated rail and fill, flush with the very bottom edge of the slide, closer to Linear than Apple's hidden hairline."

component_library:
  ui_reference: "/Users/matt/Library/Mobile Documents/com~apple~CloudDocs/Claude Access Folder/Projects/Design System Development/Lumina v0.1/design/design-system.html"
  ui_components: "Buttons (ink / accent / soft pills), label pills (pastel, mono uppercase), pastel tiles, frosted metric block, status badges, bottom progress rail, line icons (~2px stroke, rounded caps, currentColor), wordmark lockups."
  motion_gallery: "/Users/matt/Library/Mobile Documents/com~apple~CloudDocs/Claude Access Folder/Projects/Design System Development/cinematic-site-components-demos.html"
  motion_router: "/Users/matt/Library/Mobile Documents/com~apple~CloudDocs/Claude Access Folder/Projects/Design System Development/cinematic-component-preview.html — renders any single component full-size via ?component=<slug>"
  motion_set: "30 self-contained, zero-dependency motion components across 4 families — scroll-driven, cursor/hover, click/tap, ambient."
  usage: "Incorporate where appropriate when building Lumina slides, one-pagers, or UI. Match the component to the surface; keep motion restrained on calm, evidence-led content."

rules:
  - "Default canvas is white or very near-white; dark slides are occasional contrast, not the house style."
  - "Pastels come from the Notion family: soft, airy, and non-saturated."
  - "Avoid Figma's strong green, Cursor's orange as a core accent, and Airtable's bold colour blocks."
  - "Use coloured words sparingly inside large headings, Apple/Linear style."
  - "Top label pills should alternate through the pastel accent colours, not default to blue every slide."
  - "Use frosted orbs sparingly for atmosphere, never as background noise on every slide."
  - "Progress indicator sits flush with the bottom edge of the slide and animates between slides."
  - "Use a contrast closing slide when the deck needs a stronger finish."
  - "No tiny text in coloured tiles. If it cannot be read, split the slide."
  - "No default dark theme, no generic purple gradients, no over-styled metrics."
  - "In long reports, section kickers must never touch the preceding card/list/checklist. Use the report-section-rhythm rules and verify computed padding, not just source CSS."
  - "Interactive card grids must not create empty stretched cards. Expansion behaviour and grid row stretching must be designed together."
  - "Every Lumina HTML artifact should be browser-checked at desktop, 390px, and 320px before delivery."

implementation_gotchas:
  - issue: "Section spacing appeared unchanged after adding margin-top."
    cause: "The sections also had the .wrap class, whose padding shorthand overrode the plain section padding selector."
    fix: "Use higher-specificity layout selectors such as section.wrap and main section.wrap + section.wrap; then verify computed styles in the browser."
  - issue: "One expanded card made the whole CSS grid row taller while sibling cards stayed visually empty."
    cause: "CSS grid stretches items in a row to the tallest item by default, but only one card's hidden detail panel was opened."
    fix: "Either set align-items:start for independent-height cards, or make expansion row-aware. Lumina report cards should open/close all visible cards sharing the clicked card's row top."
  - issue: "Standalone page rendered with avoidable layout quirks."
    cause: "The file lacked a full HTML document shell, including <!doctype html>."
    fix: "Always generate a complete standards-mode document shell for standalone Lumina artifacts."
  - issue: "Mobile layout produced subtle horizontal overflow."
    cause: "Grid/card minimum widths and nowrap pills can exceed narrow viewports."
    fix: "Use responsive minmax(min(100%, width), 1fr), allow pills/banners to wrap when necessary, and verify 320px and 390px widths."
  - issue: "Deep links could land high or low after dynamic content rendered."
    cause: "Anchor navigation happened before script-generated cards/lists changed page height."
    fix: "After dynamic render, re-run scrollIntoView for location.hash and set scroll-padding-top for the sticky nav."

verification:
  browser_checks:
    - "Confirm standards mode: document.compatMode === 'CSS1Compat'."
    - "Confirm no page-level overflow: document.documentElement.scrollWidth === document.documentElement.clientWidth at desktop, 390px, and 320px."
    - "Measure section rhythm on long reports: every section after the first should have about 80px desktop / 60px mobile before the kicker."
    - "Click expandable cards in the first desktop row; all stretched row cards must show detail content or none should stretch."
    - "Check console errors and dynamic controls: filters, toggles, estimators, checklists, and hash links."
---
