# Unslop Design

Make AI-built apps and websites look hand-crafted instead of generic templates.

Drop this skill into your coding agent to enforce **concentric geometry, OKLCH
color optics, gentle dark mode, restrained ~200ms motion, native mobile feel,
and thumb-reachable auth**—without ever prescribing colors, fonts, or layouts.

![Before and After comparison of unslop-design improvements](assets/hero-before-after.png)

> **Zero aesthetic lock-in:** The screenshots in this README use neutral demo UI
> purely to show the mechanics. Whether your product is playful and illustrated
> or stark and editorial, the skill preserves *your* brand voice and palette.

---

## What Changes at a Glance

| Area | Typical AI Default | With `unslop-design` |
| :--- | :--- | :--- |
| **Nested corners** | Copies outer radius onto inner cards (`22px` inside `22px`) | 3-step concentric math (`outer - border - padding`, `>= 0.5x` floor) |
| **Color & dark mode** | Muddy sRGB gradients; harsh white-on-black glare + invisible shadows | `in oklch` gradients; stepped lighter surfaces + softened ink contrast |
| **Icons & scroll edges** | Thin `1px` strokes next to heavy titles; abrupt horizontal cuts | Stroke weight matched to heading weight; CSS `mask-image` edge fade |
| **Clutter & navigation** | Emoji bullets, cheesy filler text, duplicate *"View all →"* links | Real artwork, calm copy, and one clear path per destination |
| **Motion & state swaps** | Instant snaps, spinners, hard card unmounts, or over-animated noise | ~200ms interruptible GPU springs, in-place morphs, and skeletons |
| **Auth & mobile polish** | `Log In / Sign Up` tabs, top inputs, `100vh` clipping, selectable labels | `100dvh` bottom thumb zone, `"Last used"` badge, `theme-color`, `overscroll: contain` |
| **Glass *(optional)*** | Frosted content cards, stacked glass-on-glass, muddy grey labels | Floating chrome only, specular edge highlight, `reduced-transparency` fallback |

---

## Visual Breakdown

### 1. Concentric Corners That Never Pinch

When a card and its inner button share the same radius, the side gap looks tight
while the diagonal corner swells apart. Subtracting both `border` and `padding`
shares one circle center around the bend, while the Step 3 floor keeps large
containers from collapsing down to `0px`.

![Real CSS concentric border radius comparison](assets/concentric-radius.png)

*See `SKILL.md` Phase 2.1 and `concentricRadius()` in [`references/patterns.md`](references/patterns.md).*

---

### 2. Perceptual Color Math, Gentle Dark Mode & Optical Parity

Four small optical details instantly separate human-crafted software from raw
AI output: interpolating gradients `in oklch`, elevating dark cards with lighter
surfaces and softened ink instead of invisible black shadows, matching icon
stroke thickness to adjacent text, and fading horizontal chip strips cleanly.

![Browser-rendered OKLCH gradients, dark elevation, icon strokes, and edge masks](assets/optics-and-darkmode.png)

*See `SKILL.md` Phase 2.2–2.6 and Sections 2–3 in [`references/patterns.md`](references/patterns.md).*

---

### 3. Restrained ~200ms Motion & In-Place State Morphing

Good motion feels light, physical, and interruptible (~180–220ms on
GPU-composited `transform`, `opacity`, and `clip-path`), morphing shared
containers in place instead of snapping DOM blocks—while strictly guarding
against **motion slop** (never stacking every trick onto one screen).

![Restrained ~200ms motion rhythm and five micro-interaction patterns](assets/motion-and-states.png)

*See `SKILL.md` Phase 3 (plus all 13 micro-interactions and battery gating) and Sections 5–10 & 12 in [`references/patterns.md`](references/patterns.md).*

---

### 4. Frictionless Auth, Progressive Disclosure & Native Feel

Cut login/sign-up mode-switching tabs, keep walls of help or legal text tucked
cleanly behind links/sheets, anchor primary social buttons in one-handed
`100dvh` thumb reach with a `"Last used"` badge, and add native mobile details
(`theme-color` sync, `user-select: none` on controls, `overscroll-behavior: contain`
inside sheets, `>=44px` tap targets, and `>=16px` inputs).

![Side-by-side mobile wireframe of high-friction vs thumb-reachable auth](assets/auth-and-mobile.png)

*See `SKILL.md` Phase 2.7 & Phase 4, and Sections 4 & 11 in [`references/patterns.md`](references/patterns.md).*

---

### 5. Translucent Materials & Liquid Glass *(Optional — Only If Used)*

Never force glass onto flat, opaque, or textured brands. When a design *does*
use translucency, restrict blur to floating chrome/controls (`backdrop-filter:
blur() saturate()`), never stack glass on glass, keep content cards opaque and
legible underneath, use native SwiftUI Liquid Glass APIs on Apple platforms,
and automatically switch to solid surfaces under `prefers-reduced-transparency`.

![Real CSS before and after comparison of glassmorphism slop vs floating glass chrome](assets/glass-materials.png)

*See `SKILL.md` Phase 2.9 and Section 13 in [`references/patterns.md`](references/patterns.md).*

---

### 6. App Store & Launch Showcase *(Optional)*

Only when designing store screenshots or promo graphics: swap generic stock
gradients for your real brand colors, trim paragraphs to 3–6 benefit words,
lead with your strongest screen and rating proof, angle device frames
dynamically, and run a continuous visual across adjacent frames.

---

## What's Inside

- [`SKILL.md`](SKILL.md) — Core 5-phase craft workflow, the 13 micro-interactions
  (with anti-motion-slop guardrails), common mistakes, and a 10-point craft audit.
- [`references/patterns.md`](references/patterns.md) — Copy-pasteable CSS, React
  (`motion/react`), and SwiftUI code snippets (`concentricRadius()`, `OKLCH`
  gradients, `.scroll-fade-x`, `100dvh`, native polish, odometer counter,
  blurred icon morph, Undo rows, state morph card, thumb-reach Sign-In,
  floating glass chrome).
- [`references/resources.md`](references/resources.md) — Recommended UI/motion
  libraries, craft guides, real-world design galleries, and live-doc lookup
  steps for newer web/iOS APIs.
- [`assets/`](assets/) — High-DPI browser-rendered visual comparisons shown above.

---

## Install or Share

Clone directly or copy this folder into your coding agent's skills directory:

```bash
git clone https://github.com/JCO22/unslop-design.git
```

| Agent / Tool | Project-local path | Global path |
| :--- | :--- | :--- |
| **Antigravity** | `.agents/skills/unslop-design/` | `~/.gemini/config/skills/unslop-design/` |
| **Claude Code** | `.claude/skills/unslop-design/` | `~/.claude/skills/unslop-design/` |
| **Codex** | `.agents/skills/unslop-design/` | `~/.agents/skills/unslop-design/` |
| **Gemini CLI** | `.gemini/skills/unslop-design/` | `~/.gemini/skills/unslop-design/` |
| **OpenCode** | `.opencode/skills/unslop-design/` | `~/.config/opencode/skills/unslop-design/` |
| **Cursor / Other** | Drop `SKILL.md` into `.cursor/rules/` | — |

---

## Example Prompts

- *"Audit this screen with `unslop-design`: keep our brand colors and fonts, fix nested corner radii, dark-mode contrast, duplicate nav links, and touch tap targets."*
- *"Refactor our Sign-In page using `unslop-design`—remove Login/Sign-Up tabs, push controls into thumb reach, move long legal copy to a link/sheet, and add a Last Used badge."*
- *"Add tactile press, sliding tabs, in-place state morphing, and Undo restoration to this view following `unslop-design`, without turning it into motion slop."*
