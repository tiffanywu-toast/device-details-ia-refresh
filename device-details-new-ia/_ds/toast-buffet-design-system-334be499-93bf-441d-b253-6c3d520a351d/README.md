# Toast Buffet Design System

A living design system reference for **Buffet — Toast's Responsive Web Components** library. Buffet is the shared component library used across Toast's restaurant-facing web apps (Toast Web, back-office dashboards, SendGrid email templates, and responsive admin surfaces).

> **Source:** Figma file "Buffet: Responsive Web Components" (mounted as a read‑only virtual filesystem of 54 pages, 1,470 top‑level frames, ~52k nodes). All tokens in this system were derived from the Figma pseudocode (fonts, colors, components, spacing, radii) — not from screenshots.

## What is Toast?
Toast, Inc. is a cloud‑based restaurant management platform: point‑of‑sale, online ordering, payroll, payments, guest marketing, reporting. Buffet components power its **restaurant‑operator web experience** — dashboards, menu management, payroll runs, reporting, settings.

## Products represented
The Figma file covers a single product surface — responsive web — with two breakpoints:
- **Desktop web** (restaurant operator dashboard, back of house)
- **Mobile / tablet responsive web** (same users on phones)

Also included: a **SendGrid Email Templates** page with transactional email patterns.

Native mobile app and marketing website are **not** in this design system.

## Index
| File | What |
| --- | --- |
| `README.md` | This file — brand context, content + visual foundations, iconography |
| `SKILL.md` | Agent-Skill manifest (can be dropped into Claude Code) |
| `colors_and_type.css` | All color + type tokens as CSS variables (semantic + primitive) |
| `assets/` | Logos, icon SVGs (copied from Figma) |
| `preview/` | HTML cards that populate the Design System tab |
| `ui_kits/web/` | Clickable Toast Web dashboard recreation |

## Fonts
| Role | Font | Status |
| --- | --- | --- |
| Body / UI (all components, 95% of text) | **Source Sans Pro** (regular 400, semibold 600, bold 700) | ✅ Loaded via Google Fonts as "Source Sans 3" (its open-source successor) |
| Display (hero titles, "Buffet" cover, 68px) | **Effra Medium** | ⚠️ Not available on Google Fonts — commercial font by Dalton Maag. Substituted with **Mulish** (closest geometric humanist match). **Please provide the real Effra font files to replace.** |
| Legacy fallback | Helvetica | System |

---

## CONTENT FUNDAMENTALS

Toast's voice in product is **clear, helpful, and hospitality-forward** — a tool talking to a busy restaurant manager, not a consumer app trying to be your friend.

### Tone
- **Informative, not cute.** Alerts literally say: "This is an alert message that is telling you something informative." Copy prioritises clarity over personality.
- **Operator-direct.** Second-person "you" when giving instructions; otherwise neutral product descriptions. No "we" marketing voice inside the app.
- **No emoji in product UI.** Emoji appear only once across 52k+ nodes (a single 🙂 in the cover description). Treat emoji as off-limits.
- **Minimal exclamations.** "Saved!" and "Deleted" are the only celebratory micro-copy in the button system. Success is acknowledged, never congratulated.

### Casing
- **Sentence case** for everything: button labels ("Button text"), nav items, table headers, alert titles. Never Title Case for anything but proper nouns.
- **UPPERCASE** only for small eyebrow labels in dashboard cards ("RESOURCES", "IMPORTANT") and semantic badges ("NEW", "BETA", "EARLY ACCESS").
- **Product names capitalised**: Toast, Toast Web, Buffet.

### Specific language patterns from the file
- "Saving…" / "Saved!" — ellipsis during, exclamation on complete
- "Deleting…" / "Deleted" — same pattern, no exclamation on destruction
- "Responsive Web Components" — descriptive, never cute
- "Enable the Responsive Web library in your Figma file and update when prompted." — imperative, specific
- Helper/placeholder text is plain English: "Search", "Select an option", "mm/dd/yyyy"

### Vibe
Restaurant software talking shop. Functional, confident, respects the reader's time. The brand is warm (orange!) but the product copy is **cool and competent**.

---

## VISUAL FOUNDATIONS

### Color system
Three hero colors drive everything:
1. **Toast Orange `#FF4C00`** — brand only. Logo, product branding. **Never used for primary CTAs in the product itself.** The "ProductBuffet" cover slab is the major exception.
2. **Buffet Blue `#5069C3` → `#002182`** — this is the actual primary action color. All primary buttons, all links, all focus rings. The blue ramp is surprisingly dark (`#002182` for pressed states).
3. **Toast Red `#D40023`** — destructive + error. Same red for "Delete account" buttons and error alerts.

Neutrals are **warm-neutral greyscale** — no tint. Page backgrounds are `#F7F7F7` (warm off-white), not pure white. Body text is `#252525`, not true black.

Semantic surfaces are **very pale tints** (Info `#E3F0FB`, Success `#E8F7D4`, Warning `#FEF6D9`, Error `#FFE6E9`) — alerts sit on gentle washes, not saturated fills.

### Typography
- **Source Sans Pro** does ~95% of the work. It's the UI font: 16px body, 17px large button text, 15px small button text, 14px helper, 12px captions.
- **Effra Medium** appears almost exclusively for giant display text (68px hero, 50px H1, 26px section titles). It's the "marketing-inside-the-product" font.
- Letter-spacing is **positive and deliberate**: +0.2px on body (16px), +0.5px on large button labels (17px), +0.322px on display. This gives the UI a crisp, airy quality.
- Line-heights: 24px body (1.5×), 17px on small buttons (tight), 46–68px on display.

### Spacing
4/8 scale: 4, 8, 12, 16, 24, 32, 40, 48, 64. Buttons use 11/13/24 padding (top/bottom/sides) which is deliberately top-heavy to optically centre text. Cards are 16 or 24 padded. Alerts are 12/16.

### Backgrounds & imagery
- **Overwhelmingly flat and white.** `#FFFFFF` is the #1 fill across the entire file (4,034 uses).
- **No gradients.** Zero decorative gradients in UI components. The only gradients are occasional photographic backgrounds in the Cover page.
- **No textures, patterns, or illustrations in UI.** This is a data-dense operator product; decoration is ruthlessly absent.
- Product marketing surfaces (Cover, About) use **photographic imagery** warmly lit and food-forward (implied from file structure), but the component library itself is chromeless.

### Borders
- **2px black borders on secondary buttons** — this is a distinctive Toast tic. Not 1px gray — genuinely black (`#000`) at 2px weight. Gives secondary actions a punchy editorial feel.
- Cards / inputs use **1px borders** in `#E5E5E5` or `#C0C0C0`.
- Dashed purple border (`#7B61FF`) is a Figma-only convention (marks documentation frames) — never in production UI.

### Corner radii
- **8px for buttons and inputs** — this is the workhorse radius
- **12px for alerts and surface cards**
- **16–19px for modals and hero containers**
- **Pill radius** reserved for avatars and status chips

### Shadows
Three elevation tiers, all built from layered blacks at 4/6/9% opacity — very subtle. Toast avoids dramatic shadows; the aesthetic is "clean paper on a desk", not "elevated glass". The shadow system is explicitly `rgba(0,0,0,0.04)`, `0.06`, `0.09` in the raw tokens.

### Focus states
Focus is shown with a **blue glow ring** `#558EDD` at 2px offset with a 2px white inset — very visible, accessible-first. Never just an outline.

### Hover / pressed
- Hover on primary buttons: **darker blue** (not a tint / lighten). `#5069C3` → `#1A45AB`
- Pressed: **darker still** → `#002182`
- Secondary button hover: fills with `#F0F0F0` (gray tint, keeps the black border)
- Inverse text-link hover: adds a `rgba(255,255,255,0.2)` backdrop
- **No scale / transform on press.** Toast does not shrink buttons when clicked — color change only.

### Transparency & blur
- Used **sparingly**. Inverse buttons on dark backgrounds use `rgba(255,255,255,0.2)` for hover states.
- **No backdrop-blur** anywhere. No glassmorphism.

### Animation
- **Fast, functional.** Loaders use a simple spinner ("Merry Go Round"), button success uses a checkmark swap. Durations are short: 120–200ms.
- **No bounces, no springs.** Easing is a simple `cubic-bezier(.2, 0, 0, 1)` out-curve (standard material-ish).
- Transitions apply to color / background only — no size/position animation on components.

### Cards
Typical card: white background, **12px radius**, 1px `#E5E5E5` border **or** shadow-2, 16–24px padding. Dashboard reporting cards add a subtle header band, but visually they're identical to a plain container.

### Layout rules
- **Desktop canvas is effectively 1440–1920 wide.** Cover artwork sits on 1920×1120.
- **Mobile canvas is 375** — the "Device=Res Web" top nav is explicitly 375px wide.
- Fixed top-nav chrome is 56–64px tall, white with a 1px `rgba(0,0,0,0.08)` bottom border.
- Page content is gutter-padded to 24px on mobile, 32–40px on desktop.

---

## ICONOGRAPHY

Toast Buffet uses a **Material-Symbols-style icon set**: rounded, single-weight strokes at ~2px, 24×24 viewBox, flat solid fills for status icons. Icon names (`done`, `close`, `arrow-drop-down`, `calendar-today`, `info`, `warning-filled`, `expand-more`, `chevron-left/right`, `check-circle`, `launch`, `location`, `tag`, `search`, `add`, `copy`) are a **1:1 match with Google Material Symbols**. The file explicitly pulls them as individual SVGs — there is no custom icon font.

**We have copied the 14 most-used icons** from the Figma library into `assets/icons/`. See that folder for the actual SVGs. For anything not covered there, use **Material Symbols Rounded** via Google Fonts icon CDN as a drop-in replacement — it's the same visual family:

```html
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,400,0,0" rel="stylesheet" />
<span class="material-symbols-rounded">restaurant</span>
```

### Rules
- **Flat / single stroke.** No duotone, no outlines-with-fill, no gradients on icons.
- **Default icon color: `currentColor`** — icons inherit text color by default. Semantic states add color (info = blue, warning = red/yellow, success = green).
- **24px is the workhorse size.** 16px inside small buttons, 32/40px for empty-state and dashboard illustrations.
- **No emoji in product.** Ever. (The one stray smiley in the cover doc is a documentation artifact.)
- **Logos:** Toast orange mark (`assets/toast-logo-icon.svg`) and horizontal lockup (`assets/toast-logo-horizontal.svg`) — both official, copied from the Figma library.

---

## CAVEATS & FLAGS
1. **Effra font substitution.** We're using Mulish as a Google-Fonts stand-in. The real Buffet hero/display uses Effra Medium (Dalton Maag, paid). Please drop Effra `.woff2` files into `fonts/` and we'll swap the `@font-face`.
2. **Photography.** The Figma cover contains food photography (`af8cd23766d8.png`, etc.) but we haven't embedded brand marketing imagery — the component library itself doesn't use it, and the Toast-owned stock isn't ours to redistribute.
3. **Secondary button text color** reads as white on black-border in the Figma pseudocode — likely a Figma artifact. Real Toast secondaries show black text on white. We've coded them black-on-white in the CSS tokens.
4. **Native mobile app and marketing site are out of scope** — this system is web only.
