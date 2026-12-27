---
name: product-ui-standards
description: Domain-adaptive, anti-AI-slop design, UX, and engineering standards for designing, building, redesigning, auditing, or polishing any website, web app, SaaS product, dashboard, landing page, or authentication flow. Use whenever creating or refining frontend UI so brand identity, background restraint, typography, copy, navigation, feedback states, motion, mobile responsiveness, and pre-ship checks stay consistent system-wide.
---
# Master Design, UX, and Engineering Standards (Apply System-Wide)

Adapt every rule below to the specific domain, brand identity, and product type of this project. Apply these standards consistently across every page, component, modal, drawer, table, chart, empty state, loading state, and error state. Never fix or style one screen in isolation.

## 1. Anti-AI-Slop Identity & Domain Adaptation
- Design for mature, editorial, human-crafted software. Avoid generic SaaS templates, purple/indigo/neon-blue gradients, glowing badges, glassmorphism gimmicks, and decorative filler.
- Derive a restrained, domain-authentic palette for this specific product:
  - 1 primary brand color (+ hover and subtle active tint).
  - 1 restrained secondary accent color (used sparingly for links and active indicators).
  - Clean neutral surfaces (crisp white primary canvas and cards, subtle tinted sidebar/section band where structurally needed, hairline borders).
  - Restrained, brand-harmonized semantic colors for positive/healthy, warning, critical/error, and neutral states (avoid default harsh neon Tailwind colors and muddy washed-out tones).
- Never use pure black (`#000`, `#000000`, `bg-black`, `text-black`, or default pure-black Tailwind shadows `shadow-sm/md/lg/xl/2xl`). Always tint dark ink and shadows with the brand's primary hue (for example, deep navy-tinted ink or brand-tinted charcoal, and soft brand-tinted translucent shadows).

## 2. Zero Unnecessary Background Boxes & Zero Decorative Dots
- Do NOT put subtle or tinted background boxes behind:
  - Status, severity, type, category, role, priority, or disposition text labels.
  - Icons (no rounded/square gray or tinted icon wrappers).
  - Monogram/initial squares next to names or titles unless explicitly requested as real avatars.
  - Nested metric sub-cards or sub-sections inside already-bordered cards.
  - Inline counts inside buttons (write `Review alerts (12)` instead of putting `12` inside a pill box).
- Instead of boxes, create hierarchy with typography, restrained semantic text color, middot (`·`) separators, hairline borders (`border-t` / `border-l` / `divide-y`), and open whitespace.
- Interactive IDs, codes, or references should be clean underlined links, not tinted chips or pills.
- Do NOT place decorative colored dots inside badges, pills, KPIs, section headings, counters, list items, or toasts. Only use a tiny functional dot where it communicates genuine unread/active state (such as a header notification bell indicator or collapsed-rail alert dot).
- Keep subtle background fills strictly for functional structural chrome:
  - Navigation rail / sidebar surface and active navigation item highlight.
  - Hover, focus, active-selection, and drag-over feedback states.
  - Disabled form inputs.
  - Progress/meter tracks and segmented control tracks.
  - Image loading placeholders and subtle alternating landing page section bands.

## 3. Typography, Copy & Content Restraint
- Use one cohesive, intentional UI font family across the entire interface (including charts, SVGs, tables, toasts, and modals). Enable `tabular-nums` for numbers, currencies, percentages, dates, and reference IDs.
- Do NOT scatter `font-mono` / `monospace` across UI labels, tables, badges, or diagrams unless building a literal code editor or terminal.
- Write concise, direct, plain professional English:
  - ZERO em dashes (`U+2014`) anywhere (UI copy, headings, docs, code comments).
  - ZERO AI buzzwords (never use: `elevate`, `seamless`, `cutting-edge`, `empower`, `unlock`, `leverage`, `delve`, `supercharge`, `revolutionize`, `next-gen`, `game-changing`, or generic slogans like "Seamless work experience").
  - Remove filler writeups, explanatory paragraphs, redundant card subtitles, decorative step numbers (`01`, `02`, `03`), and internal/marketing disclaimers inside the application UI. Let clear labels and data speak for themselves.
- Never expose raw technical internals, raw system payloads, or upstream JSON/API/stack errors in the UI. Show calm, plain-language messages instead. If raw source inspection is a real product requirement, keep it tucked behind an explicit on-demand drawer or modal.

## 4. Brand Mark, Favicon, Icons & Imagery
- Build a proper, crisp geometric SVG logo mark and wordmark tailored to the brand (never a generic icon dropped inside a colored square). Include proper favicons (`icon.svg` and `apple-icon.png` / web metadata).
- Use a single icon library (such as Lucide) with consistent stroke weight. Place icons directly on clean surfaces without decorative wrapper boxes.
- Use real, contextually relevant imagery or refined bespoke architectural/editorial visuals that fit the product domain. Never use cartoon 3D characters, cheesy stock illustrations, or fake decorative widget clutter.

## 5. Landing Page & Authentication Pages
- When the product has a public entry point, build a proper landing page sharing the exact brand palette, typography, hairline grid structure, and visual restraint of the core app.
- Never build a generic centered floating login box sitting in empty whitespace. Use a mature 50/50 split-screen auth layout on desktop:
  - Form panel: crisp white surface, subtle back-to-home link, brand mark + wordmark, clean heading, consistent-height inputs with password show/hide toggle, full-width primary brand CTA, concise role/access caption.
  - Brand showcase panel (desktop `lg+` only): full-height primary brand color background with a subtly framed architectural visual and 3 concise clickable/auto-advancing highlights (honoring `prefers-reduced-motion`).
  - Mobile (`< lg`): collapses cleanly to the white form panel only, with zero horizontal overflow.

## 6. Navigation, Layout & UX Architecture
- Collapsible navigation:
  - Desktop sidebars must collapse cleanly between expanded and icon-rail states, with the collapse toggle placed ergonomically (such as cleanly mounted on the sidebar border edge, never colliding with headers or content).
  - Nested entity lists or sub-sections in navigation (such as Companies, Workspaces, or Projects) should be collapsible with a clean dropdown toggle.
- Zero duplicate actions: audit every page, header, toolbar, and card so two visible controls never trigger the exact same action.
- Controls must match user mental models: for example, a header notification bell must open a proper Notifications popover showing recent items and a "View all" footer link, not silently redirect to another page.
- Role-based honesty: hide or clearly disable write actions for read-only roles in the UI AND enforce identical authorization checks on the backend/API (returning HTTP 403).
- Correct stacking (`z-index`) and portals: render slide-over drawers, modals, popovers, and toasts via portals cleanly above sticky headers and sidebars so titles and close buttons are never occluded.
- Desktop table fit: size columns and padding so data tables fit cleanly inside their card at standard desktop width (`1440px`) without awkward horizontal clipping.

## 7. On-Brand Feedback: Toasts, Inline Notices & States
- Action toasts, inline notices, banners, alerts, confirmations, and empty states must share the app's exact brand typography, border radii, hairline borders, and surface palette.
- Toasts: crisp white surface, hairline border, soft brand-tinted shadow, single uniform icon, concise copy, and mobile-safe viewport insets (`left-4 right-4` on small screens). Never use dark floating pills with colored dots.
- Inline notices: crisp white surface with a subtle semantic 1px border and clean icon (avoid heavy pastel-filled banner boxes).

## 8. Minimal, Purposeful Motion
- Keep animations subtle, fast, and purposeful (`150ms` to `220ms`, smooth ease-out): gentle hover feedback, subtle button press (`active:scale-[0.99]`), clean page/drawer/popover transitions, and smooth sidebar collapse.
- Never add busy, bouncy, flashy, or laggy animations.
- Always respect `prefers-reduced-motion: reduce`.

## 9. Mobile & Cross-Viewport Adaptability
- Guarantee zero horizontal overflow across all routes on both mobile (`375x812`) and desktop (`1440x900`), using `overflow-x: clip` as a safeguard where needed.
- Never allow popovers, dropdowns, notifications panels, or modals to pan off-screen on mobile: pin mobile popovers inside viewport margins (for example `fixed left-4 right-4 top-[header-offset]`), include a tap-to-close backdrop, an explicit close (`X`) button, outside-tap dismissal, and internal scrolling for tall lists.
- Wrap filter bars, button rows, and segmented controls cleanly on small screens, and keep tables horizontally scrollable within their own wrapper only on narrow viewports.

## 10. Mandatory Pre-Ship Audit
Before considering any build or UI change complete:
1. Run static checks across all source files to confirm zero matches for: em dashes (`U+2014`), banned AI buzzwords, pure black (`#000`, `#000000`, `bg-black`, `text-black`, default black Tailwind shadows), stray `font-mono` / `monospace` in UI components, and leftover tinted background boxes behind labels, icons, or nested sub-sections.
2. Run tests, typecheck, and production build cleanly.
3. Verify visually on both desktop (`1440x900`) and mobile (`375x812`) across key routes and interactive states (navigation collapse, drawers, modals, open notifications popover, toasts, auth page), confirming zero console/page errors and zero horizontal overflow.