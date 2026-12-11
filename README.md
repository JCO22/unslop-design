# Unslop Design

A shareable, brand-agnostic UI craft skill and guide for developers and AI
coding agents.

It teaches **geometry, color optics, restrained motion, mobile ergonomics, and
frictionless auth** without imposing any color palette, font stack, or visual
style—so a playful storybook product and a minimal developer tool keep their own
identity while feeling hand-built instead of AI-generated.

> *The diagrams below use neutral wireframes on purpose—every rule adapts to your product's own palette, typography, and personality.*

---

## At a Glance: AI Slop vs. Unslop

| Area | Typical AI Default | With `unslop-design` |
| :--- | :--- | :--- |
| **Nested corners** | Copies outer radius onto inner buttons (`12px` inside `12px`) | 3-step concentric math (`outer - border - padding`, floored at `0.5x`) |
| **Colors & gradients** | Solid hex borders & sRGB gradients that turn grey in the middle | Alpha borders (`color-mix`) & `linear-gradient(in oklch, ...)` |
| **Dark mode** | Heavy black drop shadows that disappear on dark surfaces | Stepped surface lightness + subtle alpha hairlines |
| **Icons & scroll edges** | Thin `1px` icons next to heavy text; hard rectangular scroll cuts | Stroke weight matched to text weight; CSS `mask-image` edge fade |
| **Motion** | Instant state snaps, slow fades, or over-animated noise | ~200ms interruptible GPU springs, skeletons, & battery gating |
| **Auth & mobile** | `Log In / Sign Up` tabs, top email forms, `100vh` Safari clipping | Artwork up top, social auth in bottom `100dvh` thumb zone, `"Last used"` badge |

---

## Visual Guide: What the Skill Changes

### 1. Concentric Geometry (`SKILL.md` Phase 2.1)

Nested rounded boxes should share the same corner circle center so the gap stays
uniform around the bend instead of swelling diagonally—subtracting both
`padding` and `border`, flooring at half the outer radius, and easing back to a
child's natural radius at wide offsets.

![Concentric border radius before and after diagram](assets/concentric-radius.svg)

### 2. Color Optics, Dark Elevation & Edge Masks (`SKILL.md` Phase 2.2–2.6)

Fixes four subtle optical flaws that immediately expose AI-generated UI: muddy
sRGB gradient midpoints, flat dark-mode shadows, fragile hairline icons next to
heavy headings, and hard-clipped horizontal chip rows.

![Optics, dark mode depth, stroke parity, and edge fade mask diagram](assets/optics-and-depth.svg)

### 3. Restrained, ~200ms Motion (`SKILL.md` Phase 3)

Keeps routine transitions crisp (~180–220ms), compositor-only (`transform`,
`opacity`, `clip-path`), and interruptible mid-gesture—with an explicit
**anti-motion-slop guardrail** so agents never dump all 13 micro-interactions
onto one screen.

![Motion choreography timing and micro-interaction examples](assets/motion-choreography.svg)

### 4. Thumb-Reachable Auth & Mobile Ergonomics (`SKILL.md` Phase 2.7 & Phase 4)

Eliminates Login/Sign-Up mode-switching tabs and cheesy container filler, lifts
controls into the bottom `100dvh` thumb zone with `>=44px` tap targets and
`>=16px` inputs, keeps legal links tucked cleanly underneath, and surfaces a
**"Last used"** badge.

![Before and after thumb-reachable sign-in wireframe comparison](assets/auth-ergonomics.svg)

### 5. App Store & Showcase Visuals *(Optional — `SKILL.md` Phase 5)*

When creating launch graphics or store screenshots: swap stock gradients for
your real brand color, trim paragraphs to 3–6 benefit words, lead with your
strongest screen + rating proof, angle device frames dynamically, and run a
continuous visual across adjacent frames.

---

## What's Inside

- [`SKILL.md`](SKILL.md) — Core 5-phase workflow, the 13 micro-interactions
  (with anti-motion-slop guardrails), common mistakes, and a 10-point craft audit.
- [`references/patterns.md`](references/patterns.md) — Copy-pasteable CSS, React
  (`motion/react`), and SwiftUI code snippets (`concentricRadius()`, `OKLCH`
  gradients, `.scroll-fade-x`, `100dvh`, odometer counter, blurred icon morph,
  Undo rows, thumb-reach Sign-In).
- [`references/resources.md`](references/resources.md) — Recommended UI/motion
  libraries, craft guides, real-world design galleries, and live-doc lookup
  steps for newer web/iOS APIs.
- [`assets/`](assets/) — The four neutral Before/After diagrams shown above.

---

## Install or Share

Clone directly or copy the folder into your coding agent's skills directory:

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

- *"Audit this screen with `unslop-design`: keep our brand colors and fonts, fix nested corner radii, dark-mode contrast, and touch tap targets."*
- *"Refactor our Sign-In page using `unslop-design`—remove Login/Sign-Up tabs, push controls into thumb reach, and add a Last Used badge."*
- *"Add tactile press, sliding tabs, and Undo restoration to this list following `unslop-design`, without turning it into motion slop."*
