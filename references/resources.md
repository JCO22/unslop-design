# Libraries, Craft Guides & Research Resources

Use these proven primitives, design galleries, and live-documentation workflows
instead of inventing brittle custom code or copying outdated patterns.

## 1. Recommended Stack & Primitives

| Need | Web / React | Apple / iOS |
| :--- | :--- | :--- |
| Springs, `layoutId`, `AnimatePresence`, FLIP sorting | `motion` (`motion/react`) | SwiftUI `.spring()`, `.matchedGeometryEffect` |
| Page/route directional transitions | CSS View Transitions API + `motion` | `NavigationStack` / matched transitions |
| Rolling counters | Right-keyed `AnimatePresence` + `tabular-nums` | `.contentTransition(.numericText())` |
| Gesture-driven drawers & sheets | `vaul` (interruptible velocity drag) | Native `.sheet` / presentation detents |
| Live-reflow drag and drop | `@dnd-kit/core` or Pragmatic Drag and Drop | `.draggable` / `List` reorder |
| Accessible headless UI primitives | Base UI or Radix UI | Native SwiftUI controls |
| Animated Undo toasts | `sonner` or interruptible spring banner | Floating toast with Undo button |
| Weight-matched icons | `lucide-react`, `@phosphor-icons/react`, Heroicons | SF Symbols (auto-matches font weight) |
| Living ambient shaders | CSS `@property` / lightweight WebGL2 (battery-gated) | SwiftUI `.colorEffect` / `.layerEffect` Metal shaders |

## 2. Craft & Motion Engineering Guides

Study these primary sources for physical springs, interruptibility, and micro-details:

- **Emil Kowalski** (`https://emilkowal.ski`, `https://animations.dev`) — spring timing, drawer physics, button press, icon transitions, and restraint.
- **Rauno Freiberg** (`https://rauno.me/craft`) — invisible interface details, focus rings, optical alignment, tactile choreography.
- **Josh W. Comeau** (`https://www.joshwcomeau.com`) — CSS `oklch`, springs, shadows, gradients, and layout mechanics.
- **Apple HIG & WWDC *Designing Fluid Interfaces*** (`https://developer.apple.com/design/human-interface-guidelines/`) — interruptible velocity-preserving motion, `44pt` touch targets, dynamic type, haptic pairing.
- **Refactoring UI** (`https://www.refactoringui.com`) — visual hierarchy, border restraint, and surface separation.

## 3. Real-World Inspiration Galleries

When designing flows or screenshots, study real shipped products rather than
generic AI templates:

- **Mobile & Onboarding Flows**: Mobbin (`https://mobbin.com`), Screensdesign (`https://screensdesign.com`), Refero (`https://refero.design`).
- **60fps Micro-Interactions**: 60fps.design (`https://60fps.design`), Design Spells (`https://www.designspells.com`).
- **Editorial Direction & Typography Pairing**: Godly (`https://godly.website`), SiteInspire (`https://www.siteinspire.com`), Fonts In Use (`https://fontsinuse.com`).
- **OKLCH Color Tools**: OKLCH Picker (`https://oklch.com`), Evil Martians OKLCH guide (`https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl`).

## 4. AI Research Playbook (Beyond Model Training Cutoffs)

Many high-craft CSS and motion APIs shipped recently or evolved across major
versions. When you are unsure of syntax, browser support, or library exports,
follow this order instead of guessing:

1. **Check the project's installed versions first**: inspect `package.json` (or
   `Package.swift` / `Podfile`) before writing imports—for example, `framer-motion`
   vs `motion/react` or Tailwind v3 vs v4.
2. **Look up current specs directly**:
   - Motion docs: `https://motion.dev/docs`
   - MDN CSS Color 4 (`oklch`, `color-mix`, `in oklch`): `https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/oklch`
   - MDN View Transitions & CSS `@starting-style` / `interpolate-size`: `https://developer.mozilla.org`
   - Browser support gates: `https://caniuse.com` and `https://web.dev`
   - Apple SwiftUI `contentTransition`, `matchedGeometryEffect`, Metal shaders: `https://developer.apple.com/documentation/swiftui`
   - Apple HIG Materials & Liquid Glass: `https://developer.apple.com/design/human-interface-guidelines/materials`
3. **Progressive-enhance newer CSS**: wrap `linear-gradient(in oklch, ...)` or
   View Transitions in `@supports (...)` and provide a clean baseline fallback.
4. **Verify motion in reduced-motion and touch emulation**: test with
   `prefers-reduced-motion: reduce`, narrow mobile viewports (`375px`), and touch
   device emulation so desktop hover styles never stick after a tap.
