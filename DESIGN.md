---
version: 1
name: "Nomads Marketing"
description: "Measured design language of Nomads Marketing, recorded from the public site on 2026-12-09. Values below are observed tokens; screenshot references document template-specific differences."
colors:
  primary: "#381128"
  plum: "#381128"
  purple-plum: "#5d1b4e"
  cta-pink: "#990f4b"
  navy: "#152638"
  navy-alt: "#152637"
  muted: "#6d7882"
  white: "#ffffff"
  cream: "#f2e6d8"
  cream-alt: "#f2e6d9"
  lavender: "#f2e5f6"
  cyan: "#e4fbff"
  blue: "#cae1f4"
  pale-rose: "#fde4f9"
typography:
  display:
    fontFamily: "Square Peg, sans-serif"
    fontSize: "75px"
    fontWeight: 400
    lineHeight: "90px"
  hero:
    fontFamily: "Montserrat, sans-serif"
    fontSize: "45px"
    fontWeight: 900
    lineHeight: "54px"
  heading:
    fontFamily: "Montserrat, sans-serif"
    fontSize: "37px"
    fontWeight: 900
    lineHeight: "40.7px"
  body:
    fontFamily: "Montserrat, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: "34.2px"
  bodyCompact:
    fontFamily: "Montserrat, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: "24.7px"
  eyebrow:
    fontFamily: "Roboto Mono, monospace"
  sectionLabel:
    fontFamily: "Montserrat, sans-serif"
    fontSize: "22px"
    fontWeight: 500
    lineHeight: "26.4px"
  accentKilimanjaro:
    fontFamily: "Kilimanjaro Sans Regular, sans-serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: "52px"
spacing:
  mobileInset: "30px"
  caseStudyIndexCardWidth: "341px"
  caseStudyIndexCardHeight: "70px"
  desktopContentMax: "1100px"
rounded:
  sharp: "0px"
components:
  announcementBar:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
  primaryButton:
    backgroundColor: "{colors.lavender}"
    textColor: "{colors.plum}"
    typography: "{typography.bodyCompact}"
    rounded: "{rounded.sharp}"
    height: "40px"
  hero:
    backgroundColor: "{colors.white}"
    textColor: "{colors.plum}"
    typography: "{typography.hero}"
  caseStudyIndexCard:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.plum}"
    rounded: "{rounded.sharp}"
    width: "{spacing.caseStudyIndexCardWidth}"
    height: "{spacing.caseStudyIndexCardHeight}"
  beforeAfterLabel:
    backgroundColor: "{colors.white}"
    textColor: "{colors.navy}"
    typography: "{typography.sectionLabel}"
  statCallout:
    backgroundColor: "{colors.plum}"
    textColor: "{colors.blue}"
    typography: "{typography.heading}"
  testimonial:
    backgroundColor: "{colors.plum}"
    textColor: "{colors.white}"
    typography: "{typography.body}"
  footer:
    backgroundColor: "{colors.plum}"
    textColor: "{colors.white}"
  logoMark:
    textColor: "{colors.purple-plum}"
  ctaButton:
    backgroundColor: "{colors.cta-pink}"
    textColor: "{colors.white}"
  secondaryBody:
    textColor: "{colors.navy-alt}"
  eyebrowLabel:
    textColor: "{colors.muted}"
    typography: "{typography.eyebrow}"
  alternateCreamPanel:
    backgroundColor: "{colors.cream-alt}"
  alternateComparisonPanel:
    backgroundColor: "{colors.cyan}"
  offerPanel:
    backgroundColor: "{colors.pale-rose}"
---

# Overview
Nomads Marketing pairs editorial conversion copy with bold case-study proof. The visual identity is energetic and direct: large Montserrat statements, hand-lettered accents, pale pastel panels, and hard-edged plum CTAs. This system is transcribed from live computed styles and page captures, not from a supplied brand kit.

**Audit date:** 2026-12-09. **Source:** public `nomadsmarketing.co`; route status sweep covered 30 sitemap URLs. Reference pages are in [`references/`](references/).

# Colors
Plum `#381128` is the dominant dark brand surface and heading color. CTA pink `#990f4b` appears for high-emphasis actions; lavender `#f2e5f6` is used on outlined/offset-shadow buttons. Cream, pale rose, cyan, and blue distinguish content panels and proof sections. The site also uses two near-identical navy values (`#152638`, `#152637`) and two near-identical creams (`#f2e6d8`, `#f2e6d9`); retain the exact observed variants rather than merging them.

Use color by semantic role, not as a generic rainbow: plum for brand anchors, navy for readable text on light surfaces, white for contrast on dark surfaces, and pastels for section grouping. Check contrast on every pairing; do not assume a sampled pastel is suitable for small text.

# Typography
Montserrat is the principal UI, heading, and body family. The live site uses a 45px/54px, weight-900 hero style on representative pages; compact case-study title layouts vary by page. Display accents use Square Peg (75px/90px, regular) and additional observed face files include MoonTime Regular, Better Brush Regular, Kilimanjaro Sans Regular, and Caveat Brush. Roboto Mono is used for eyebrow/technical labels. Load the exact available font files before relying on a fallback; these family names are not system-font guarantees.

Use sentence case for explanatory body copy and strong contrast in weight/scale for proof headlines. The observed body styles include 19px Montserrat with 34.2px or 24.7px line-height; choose the matching variant from the reference page rather than normalizing them.

# Layout
Desktop navigation is a two-band composition: a plum announcement strip above a white navigation row. The content is centered, with measured desktop max-widths varying up to 1100px. Mobile content has a measured 30px inset on representative sections; the mobile navigation becomes a compact stacked/header control. The site uses page-specific compositions, not a rigid universal grid. Preserve the distinct landing, case-study, industry, long-form, and utility page rhythms shown in the references.

The case-study index link card was measured at 341×70px in the observed desktop layout. Do not carry that size to unrelated cards. Responsive breakpoints and unmeasured gaps are intentionally not assigned a synthetic scale; use the corresponding 1440px and 390px screenshot as the visual authority for each template.

# Elevation & Depth
CTA and selected link cards use a sharp, offset hard shadow rather than a soft blurred elevation. The announcement CTA appears as a pale rectangular surface on plum; the main navigation CTA has a plum outline/offset edge. Keep shadows hard and rectangular. No global blur or generic elevation scale was observed, so add no invented shadow levels.

# Shapes
Most surfaces are square-cornered (`0px` observed radius). The case-study page navigation cards show a fine double/outlined edge, while major text panels remain rectangular. Do not round all cards or buttons by default; match the specific screenshot where an exception appears.

# Motion & Micro-interaction
The FAQ uses real buttons with `aria-expanded` and `aria-controls`, and supports an open state. Keep toggles keyboard operable, expose state to assistive technology, and preserve visible focus. No universal transition timing was established; follow each component’s observed behavior and avoid motion that changes reading order or blocks content.

# Voice & Content Strategy
Use direct, conversational, outcome-led language. Lead with the visitor or business result, then explain the conversion mechanism. Case studies use a clear challenge → collaboration/process → result progression and quantify claims only when supported by the source. Maintain the trademarked `Compounding Revenue Per Visitor™` and `CRPV™` forms where they appear; never fabricate client outcomes, percentages, or quotes.

# Components

- **Navbar:** two-band desktop header; retain the announcement CTA and the lavender, sharp-edged “Become a Client” action. At mobile width, collapse navigation without hiding the primary action or keyboard focus.
- **Hero:** center or align according to the page template; use the measured Montserrat hero scale and hand-script label only where the reference shows it. Preserve line breaks only when they are editorially intentional.
- **Buttons:** square corners, strong contrast, and the observed crisp offset/sharp edge. Provide hover, focus-visible, active, and disabled states; do not communicate state with color alone.
- **Case-study cards:** link to a case detail, use an outcome-led title and supporting label, and retain the 341×70px size only for the measured index-card pattern.
- **Before/after:** use explicit “before” and “with the CRPV OS” labels and keep the two states comparable. Never imply causation beyond the cited case-study evidence.
- **Stat callouts:** use large, high-contrast results with a nearby text explanation and source context; do not place a bare number without meaning.
- **Pricing:** show offer name, included scope, and next action in readable order. The site’s page-specific offer layout should be followed; no universal price-card dimensions were measured.
- **Testimonials:** preserve the exact quote and attribution, use a contrasting plum/white treatment where shown, and distinguish customer words from editorial summary.
- **Footer:** use the dark brand surface, clear grouped navigation, and readable contrast; keep legal and contact links accessible.

# Do's and Don'ts

**Do**
- Use the exact sampled colors, font names, and measurements in the tokens.
- Consult the matching desktop/mobile reference before adapting a template.
- Keep proof claims attached to their source and context.
- Use semantic headings, links, buttons, and accessible accordion state.

**Don't**
- Round the sharp-edged brand language into a generic SaaS UI.
- Treat the two observed navy/cream variants as interchangeable without checking the source section.
- invent spacing, font files, prices, testimonials, metrics, or breakpoint values.
- Use a hand-lettered font for long body copy or small functional controls.
