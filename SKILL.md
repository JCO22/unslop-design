---
name: unslop-design
description: >-
  Eliminate generic "AI slop" across web and mobile UI by enforcing concentric
  geometry, OKLCH optics, restrained ~200ms interruptible motion, touch-safe
  ergonomics, thumb-reachable auth, and store showcase craft. Use when building,
  polishing, redesigning, or auditing interfaces, components, animations, or
  App Store visuals. Do not use to invent a brand color palette, choose fonts,
  or override an existing design system's visual identity.
---

# Unslop Design

## Overview

Universal, brand-agnostic UI craft rules for shipping software that feels
hand-built rather than templated. Every rule works with **any** color palette,
typeface, or visual personality—from playful and storybook-warm to stark and
editorial—with zero aesthetic lock-in.

## Reference Map

Read the companion files on demand when implementing or researching:

| File | When to read |
| :--- | :--- |
| [references/patterns.md](references/patterns.md) | Copy-pasteable CSS, React (`motion/react`), and SwiftUI implementations for every rule below. |
| [references/resources.md](references/resources.md) | Recommended primitives/libraries, craft essays, inspiration galleries, and live-doc lookup workflow for newer APIs. |

## Workflow

Follow these five phases in order whenever building or refining a UI.

### 1. Preserve Brand Voice & Kill Clutter

- Keep the product's actual palette, typography, illustration/photography, and
  tone intact. Never bleach a distinctive interface into generic beige or grey
  SaaS minimalism to make it look "clean."
- **Kill Duplicate Navigation**: Keep one clear path per destination—remove
  redundant *"View all →"* or *"Open X"* links that duplicate a visible tab bar
  or navigation item.
- **Reject Generic AI Crutches**: Avoid repeating identical card/pill badge
  templates everywhere, emoji-bullet feature lists in product UI, and robotic
  filler copy ("Welcome back to your all-in-one workspace!")—replace clutter
  with real artwork or breathing room.

### 2. Geometry, Optics & Touch Hygiene

Apply these optical and mobile standards across every container, asset, and
viewport:

1. **Concentric Border Radius (3-Step Rule)**: Nested rounded boxes must share
   the same corner center so the gap stays uniform around the bend instead of
   widening diagonally.
   - **Step 1**: `inner = outer - padding` (e.g., `12 - 4 = 8px`).
   - **Step 2**: Subtract any outer border too: `inner = outer - border - padding`
     (e.g., `12 - 1 - 4 = 7px`).
   - **Step 3**: For larger offsets, never clamp below half the outer radius
     (`0.5 * outer`, e.g., `6px` for a `12px` card). Once offset exceeds
     `outer`, ease smoothly back toward the child's natural radius by
     `2 * outer`. See `concentricRadius()` in [references/patterns.md](references/patterns.md).
2. **Alpha Borders Over Solid Borders**: Use `color-mix(in oklch, var(--fg) 12%, transparent)`
   (or subtle foreground-tinted alpha) so strokes blend cleanly over any tint,
   photo, or elevation step.
3. **OKLCH Colors & Gradients**: Author palettes and gradients in `oklch(...)`
   and interpolate with `linear-gradient(in oklch, ...)` (behind `@supports`) so
   gradients never turn muddy grey in the middle.
4. **Dark-Mode Elevation & Gentle Contrast**: Drop shadows barely read on dark
   surfaces. Separate layers with slightly lighter elevated surfaces (`var(--surface)`)
   plus hairline alpha borders instead of heavy black shadows, and soften peak
   text contrast (`color-mix` off-white ink + calmer accent chroma) so pure
   white on pure black never causes low-light glare/halation.
5. **Icon Stroke-Weight Parity**: An ultra-thin icon looks sloppy next to heavy
   text—match icon stroke width (`strokeWidth` / optical weight) to adjacent
   heading or label font weight.
6. **Edge-Fade Scroll Masks**: Fade horizontal carousels and chip rows at their
   scroll edges with a CSS `mask-image` instead of hard rectangular clipping.
7. **Mobile Viewport & Native Touch Hygiene**:
   - Size full-screen views with `100dvh` (not `100vh`) so mobile browser chrome
     never crops bottom actions; pad edges with `env(safe-area-inset-*)`.
   - Sync `<meta name="theme-color">` with the active light/dark surface so the
     mobile status bar matches the header seamlessly.
   - Keep interactive tap targets at least `44x44px`, set `user-select: none` on
     buttons/tabs so long-presses never highlight label text, and set
     `overscroll-behavior: contain` on scrollable sheets/drawers so scrolling
     never triggers browser pull-to-refresh behind them.
   - Keep text inputs at `font-size: max(16px, 1rem)` to prevent iOS Safari
     auto-zoom on focus.
   - Wrap desktop-only hover effects in `@media (hover: hover) and (pointer: fine)`
     so taps never leave sticky hover states on touchscreens.
8. **White-Background Cutouts (Light Surfaces Only)**: Use `mix-blend-mode: multiply`
   so white studio backgrounds vanish on bright/light surfaces. **Dark-mode
   caveat**: `multiply` darkens or disappears on dark backgrounds—use a true
   transparent PNG/WebP/SVG cutout on dark themes.
9. **Translucent Materials & Liquid Glass *(Optional — only if your aesthetic uses glass)***:
   - **Floating chrome only, never content**: Restrict glass to floating nav
     bars, toolbars, controls, and sheets so content scrolls underneath; never
     wrap primary content cards in frosted glass, and **never stack glass on
     top of glass** (legibility collapses).
   - **Material optics over muddy opacity**: Pair `backdrop-filter: blur(...) saturate(...)`
     with a light-catching hairline edge and soft scroll-edge fades instead of
     flat semi-transparent boxes and hard `1px` dividers.
   - **Legibility over shifting backgrounds**: Avoid low-contrast grey text over
     translucent surfaces; raise text contrast and weight so labels stay crisp
     no matter what scrolls behind them.
   - **Reduced-transparency fallback**: Always pair glass rules with
     `@media (prefers-reduced-transparency: reduce)` so accessibility mode gets
     a crisp opaque surface (`backdrop-filter: none`).
   - **Native Apple glass APIs**: On iOS/macOS, use native SwiftUI Liquid Glass
     / system materials rather than fake blur rectangles (check Apple's live HIG
     docs first).

### 3. Choreograph Motion with Restraint

> [!IMPORTANT] **Anti-Motion-Slop Rule:** Never stack all 13 micro-interactions
> onto one screen. Default to **tactile press + sliding tab indicator +
> interruptible transitions**; only add spotlight, magnetic pull, or animated
> sorting where the specific interaction genuinely earns it.

- **Pacing & Compositor Budget**: Keep routine UI transitions around a fifth
  of a second (`180-220ms`), animating only GPU-composited properties
  (`transform`, `opacity`, `clip-path`). Never animate layout geometry (`width`,
  `height`, `top`, `left`) directly when a transform/FLIP transition can do it.
- **In-Place State Morphing**: When a core card or view flips states (idle ↔
  active, empty ↔ populated, light ↔ dark), crossfade or morph shared
  containers in place (`layout` / `layoutId`) instead of abruptly swapping
  unmounted DOM blocks that make the screen jump.
- **One Earned Celebration**: Reserve your largest expressive animation for the
  product's true core milestone—never celebrate mundane "Saved" events.
- **Skeleton Loaders Over Spinners**: Show softly pulsing structural outlines
  matching final layout positions so waiting feels anchored and fast.
- **Battery & Accessibility Gating**: Pause slow ambient shaders/backgrounds on
  `prefers-reduced-motion: reduce`, hidden browser tabs (`document.visibilityState`),
  and OS Low Power Mode (`isLowPowerModeEnabled` on Apple platforms).

#### The 13 Micro-Interactions (Use Selectively)

| # | Interaction | Craft Rule & Guardrail |
| :--- | :--- | :--- |
| 1 | **Button press** | Subtle scale down (`~0.97`) and spring back on release. |
| 2 | **Tab indicator** | Slide active pill/underline across tabs (`layoutId` / `matchedGeometryEffect`). |
| 3 | **Number counter** | Roll digits smoothly on change (right-aligned slot keys + `tabular-nums`). |
| 4 | **Expanding cards** | Morph card open from its in-place bounds rather than teleporting a modal. |
| 5 | **Magnetic buttons** | Subtle lean toward cursor—**desktop fine pointer (`hover: hover`) only**. |
| 6 | **Pointer spotlight** | Soft radial highlight under cursor—**desktop fine pointer only**. |
| 7 | **Icon morphing** | Crossfade icon swaps with ~150ms fade, subtle scale, and `2px` blur. |
| 8 | **Expanding buttons** | Reveal secondary label only when active/focused or contextually needed. |
| 9 | **Slide direction** | Forward pushes from right; back returns from left. |
| 10 | **Animated sorting** | Animate row reordering with FLIP / `layout` so users track movement. |
| 11 | **Drag and drop** | Displace sibling items live while dragging rather than snapping on drop. |
| 12 | **Interruptible motion** | Mid-gesture reversal redirects immediately via velocity-preserving springs. |
| 13 | **Animated undo** | Show deleted item exit cleanly and restore into its exact spot on Undo. |

### 4. Frictionless Auth & High-Frequency Flows

- **Delete Login / Sign-Up Tabs**: One smart entry flow eliminates mode-switch
  friction.
- **Social Auth Primary, Email Collapsed**: Make Apple/Google (or primary
  passkey/OAuth) prominent buttons; tuck email/password behind one secondary
  button until tapped.
- **Bottom Thumb Reach**: Anchor primary buttons at the bottom of the screen
  (`margin-top: auto`) while keeping the upper canvas calm for real artwork.
- **Clean Compliance & Progressive Disclosure**: Keep primary screens calm;
  tuck walls of help, settings prose, or legal documentation behind clean
  sheets or dedicated links, keeping required signup consent compact at the
  point of decision. Surface a subtle **"Last used"** badge on the previously
  used auth method.
- **Instant Reversible Actions**: Any one-tap timer, status toggle, or quick
  destructive action should expose an immediate **Cancel / Undo** affordance.

### 5. App Store & Showcase Visuals *(Optional)*

*Apply only when designing app store screenshots, feature graphics, or launch
cards:*

- Replace generic stock gradients with your real brand surface/color system.
- Cut multi-line paragraphs to 3–6 punchy benefit words per screen.
- Lead with your strongest screen and problem-solving outcome (plus a real high
  rating badge if earned).
- Angle and layer device frames dynamically with a continuous visual thread
  flowing across adjacent frames.

## Common Mistakes

1. **Motion Slop**: Enabling cursor spotlights, magnetic pull, odometer rolls,
   and bouncy entrances on every element turns UI into visual noise.
2. **Broken Concentric Math**: Forgetting `border-width` in `outer - border - padding`
   or letting inner corners collapse all the way to sharp `0px`.
3. **Dark-Mode Glare & Multiply Traps**: Using harsh pure-white ink on pure-black
   surfaces, heavy dark drop shadows, or `mix-blend-mode: multiply` on dark themes
   causes eye strain and breaks cutout images.
4. **Touch Hover & Duplicate Chrome Traps**: Attaching hover transforms without
   `@media (hover: hover) and (pointer: fine)`, leaving duplicate *"View all →"*
   links alongside visible tabs, or hard-swapping state cards so layouts jump.
5. **Glass-on-Glass Slop**: Forcing translucent cards everywhere, stacking glass
   over glass, leaving grey text unreadable over scrolling colors, or omitting
   the `prefers-reduced-transparency` opaque fallback.
6. **Guessing New APIs**: Inventing outdated CSS/Motion syntax from memory
   instead of checking `package.json` and the doc sources in [references/resources.md](references/resources.md).

## Pre-Ship 10-Point Craft Audit

- [ ] Duplicate navigation links, emoji-bullet crutches, and hard state-card swaps are eliminated.
- [ ] Nested corners obey 3-step concentric math (`outer - border - padding`, `>= 0.5 * outer`).
- [ ] Borders use perceptual alpha (`color-mix` in OKLCH) and gradients interpolate `in oklch`.
- [ ] Dark surfaces use stepped lightness, softened ink contrast, and hairline edges (not muddy shadows).
- [ ] Icon stroke weights visually match adjacent text weights.
- [ ] Horizontal scrollers fade at edges via `mask-image`; light-bg cutouts handle dark mode cleanly.
- [ ] Viewports use `100dvh`, synced `theme-color`, `safe-area-inset-*`, `>=44px` non-selectable targets, `overscroll-behavior: contain` sheets, and `>=16px` inputs.
- [ ] Routine motion sits around `~200ms`, stays compositor-only, and stays interruptible.
- [ ] Pointer effects require `(hover: hover) and (pointer: fine)`; ambient effects pause for reduced-motion / low-power / hidden tabs.
- [ ] Auth removes tabs, anchors actions in thumb reach, marks `"Last used"`, tucks dense legal/help behind links/sheets, and quick actions support Cancel/Undo.
