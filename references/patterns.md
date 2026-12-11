# Concrete Code Patterns

Brand-agnostic implementation recipes in CSS, React (`motion/react`), and
SwiftUI. Every styling token delegates to semantic CSS variables (`var(--bg)`,
`var(--surface)`, `var(--fg)`, `var(--accent)`, `var(--accent-2)`) so you keep
your own palette and typography.

## 1. Concentric Border Radius (3-Step Formula)

Exact implementation of:
1. Same center: `outer - padding`
2. Account for outer border: `outer - border - padding`
3. Floor at `0.5 * outer`, then ease back to `naturalInner` between offset
   `outer` and `2 * outer`.

```ts
export function concentricRadius(
  outer: number,
  padding: number,
  border = 0,
  naturalInner = outer
): number {
  const offset = Math.max(0, padding + border);
  if (offset <= 0) return naturalInner;

  const halfOuter = outer * 0.5;
  const exact = outer - offset;

  // Tight nesting: follow exact shared circle center down to the 0.5x floor
  if (offset <= outer) {
    return Math.max(halfOuter, exact);
  }

  // Far nesting: stop pairing and ease back toward natural inner radius by 2x outer
  const t = Math.min(1, (offset - outer) / Math.max(1, outer));
  return halfOuter + (naturalInner - halfOuter) * t;
}

// Examples:
// concentricRadius(12, 4, 0, 8)  -> 8   (Step 1)
// concentricRadius(12, 4, 1, 8)  -> 7   (Step 2: border included)
// concentricRadius(12, 10, 1, 8) -> 6   (Step 3: 0.5 * outer floor)
// concentricRadius(12, 24, 0, 8) -> 8   (Step 3: back to natural radius at 2x outer)
```

Pure CSS for tight cards where `padding + border < 0.5 * outer`:

```css
.card {
  --card-radius: 16px;
  --card-border: 1px;
  --card-pad: 6px;
  border-radius: var(--card-radius);
  border: var(--card-border) solid color-mix(in oklch, var(--fg) 12%, transparent);
  padding: var(--card-pad);
}

.card-action {
  border-radius: max(
    calc(var(--card-radius) * 0.5),
    calc(var(--card-radius) - var(--card-border) - var(--card-pad))
  );
}
```

## 2. OKLCH Optics, Alpha Borders & Dark-Mode Elevation

```css
:root {
  --border-subtle: color-mix(in oklch, var(--fg) 10%, transparent);
  --border-strong: color-mix(in oklch, var(--fg) 18%, transparent);
  --surface-elevated: color-mix(in oklch, var(--surface) 92%, var(--fg));
}

.surface-card {
  background: var(--surface);
  border: 1px solid var(--border-subtle);
}

/* Dark theme: step surface lightness upward and soften peak ink glare */
[data-theme="dark"] .surface-card-elevated {
  background: var(--surface-elevated);
  border: 1px solid var(--border-strong);
  color: color-mix(in oklch, var(--fg) 88%, var(--bg));
}

/* Vivid gradient interpolation in OKLCH with safe sRGB fallback */
.brand-wash {
  background-image: linear-gradient(135deg, var(--accent), var(--accent-2));
}

@supports (background-image: linear-gradient(in oklch, red, blue)) {
  .brand-wash {
    background-image: linear-gradient(135deg in oklch, var(--accent), var(--accent-2));
  }
}
```

## 3. Edge-Fade Horizontal Scroller

```css
.scroll-fade-x {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  scrollbar-width: none;
  -webkit-mask-image: linear-gradient(
    to right,
    transparent,
    black 20px,
    black calc(100% - 20px),
    transparent
  );
  mask-image: linear-gradient(
    to right,
    transparent,
    black 20px,
    black calc(100% - 20px),
    transparent
  );
}

.scroll-fade-x::-webkit-scrollbar {
  display: none;
}
```

## 4. Mobile Viewport, Safe Areas & Pointer-Capability Gating

```css
.screen-shell {
  min-height: 100dvh;
  padding-top: max(16px, env(safe-area-inset-top));
  padding-bottom: max(16px, env(safe-area-inset-bottom));
  padding-inline: max(16px, env(safe-area-inset-left));
}

.tap-target {
  min-width: 44px;
  min-height: 44px;
  touch-action: manipulation;
  user-select: none;
  -webkit-user-select: none;
  -webkit-tap-highlight-color: transparent;
}

/* Prevent scroll inside modals/sheets from pulling the page behind them */
.modal-sheet-scroll {
  overscroll-behavior: contain;
}

/* Keep the mobile browser status bar matched to active surface color */
/* Call whenever light/dark theme or screen surface changes:
   document.querySelector('meta[name="theme-color"]')?.setAttribute("content", bgColor); */

/* Prevent iOS Safari zoom on input focus */
input,
select,
textarea {
  font-size: max(16px, 1rem);
}

/* Gate hover lift so touch devices never get stuck hover states */
@media (hover: hover) and (pointer: fine) {
  .interactive-card:hover {
    transform: translateY(-2px);
  }
}

/* Light-surface cutout only; disable on dark themes unless using transparent alpha PNG/SVG */
[data-theme="light"] .white-bg-cutout {
  mix-blend-mode: multiply;
}
```

## 5. Tactile Press & Sliding Tab Indicator

### React (`motion/react`)

```tsx
import { motion } from "motion/react";

const TACTILE_SPRING = { type: "spring", stiffness: 520, damping: 32, mass: 0.8 } as const;

export function TactileButton({
  children,
  onClick,
}: {
  children: React.ReactNode;
  onClick?: () => void;
}) {
  return (
    <motion.button
      type="button"
      onClick={onClick}
      whileTap={{ scale: 0.97 }}
      transition={TACTILE_SPRING}
      className="tap-target"
    >
      {children}
    </motion.button>
  );
}

export function SlidingTabs<T extends string>({
  tabs,
  active,
  onChange,
  layoutId = "active-tab-pill",
}: {
  tabs: { id: T; label: string }[];
  active: T;
  onChange: (id: T) => void;
  layoutId?: string;
}) {
  return (
    <div role="tablist" className="relative inline-flex rounded-full p-1">
      {tabs.map((tab) => {
        const isActive = tab.id === active;
        return (
          <button
            key={tab.id}
            role="tab"
            aria-selected={isActive}
            onClick={() => onChange(tab.id)}
            className="tap-target relative z-10 px-4 py-2"
          >
            {isActive && (
              <motion.span
                layoutId={layoutId}
                transition={{ type: "spring", stiffness: 450, damping: 34 }}
                className="absolute inset-0 -z-10 rounded-full"
                style={{ background: "var(--surface)" }}
              />
            )}
            {tab.label}
          </button>
        );
      })}
    </div>
  );
}
```

### SwiftUI Equivalent

```swift
// Tactile press via ButtonStyle + sliding pill via matchedGeometryEffect
struct TactilePressStyle: ButtonStyle {
    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? 0.97 : 1.0)
            .animation(.spring(response: 0.22, dampingFraction: 0.78), value: configuration.isPressed)
    }
}
```

## 6. Rolling Numeric Counter (Odometer)

Key digits from the **right** (`length - index`) so growing from `9` to `10`
keeps the ones column stable instead of remounting every digit.

### React (`motion/react`)

```tsx
import { AnimatePresence, motion } from "motion/react";

export function RollingNumber({ value }: { value: number }) {
  const chars = String(value).split("");
  return (
    <span className="inline-flex overflow-hidden tabular-nums" aria-label={String(value)}>
      {chars.map((char, idx) => {
        const placeKey = chars.length - idx;
        return (
          <span key={placeKey} className="relative inline-block overflow-hidden">
            <AnimatePresence mode="popLayout" initial={false}>
              <motion.span
                key={`${placeKey}-${char}`}
                initial={{ y: "65%", opacity: 0 }}
                animate={{ y: "0%", opacity: 1 }}
                exit={{ y: "-65%", opacity: 0 }}
                transition={{ duration: 0.19, ease: [0.22, 1, 0.36, 1] }}
                className="inline-block"
              >
                {char}
              </motion.span>
            </AnimatePresence>
          </span>
        );
      })}
    </span>
  );
}
```

### SwiftUI Equivalent

```swift
Text("\(count)")
    .monospacedDigit()
    .contentTransition(.numericText(value: Double(count)))
    .animation(.spring(response: 0.22, dampingFraction: 0.85), value: count)
```

## 7. Blurred Icon Morph

```tsx
import { AnimatePresence, motion } from "motion/react";

export function MorphIcon({
  iconKey,
  children,
}: {
  iconKey: string;
  children: React.ReactNode;
}) {
  return (
    <AnimatePresence mode="popLayout" initial={false}>
      <motion.span
        key={iconKey}
        initial={{ opacity: 0, scale: 0.85, filter: "blur(2px)" }}
        animate={{ opacity: 1, scale: 1, filter: "blur(0px)" }}
        exit={{ opacity: 0, scale: 0.85, filter: "blur(2px)" }}
        transition={{ duration: 0.18, ease: "easeOut" }}
        className="inline-flex items-center justify-center"
      >
        {children}
      </motion.span>
    </AnimatePresence>
  );
}
```

## 8. Directional Slide & Animated Delete / Undo

```tsx
import { AnimatePresence, motion } from "motion/react";

const slideVariants = {
  enter: (dir: number) => ({ x: dir >= 0 ? 24 : -24, opacity: 0 }),
  center: { x: 0, opacity: 1 },
  exit: (dir: number) => ({ x: dir >= 0 ? -24 : 24, opacity: 0 }),
};

export function DirectionalStep({
  stepKey,
  direction,
  children,
}: {
  stepKey: string;
  direction: 1 | -1;
  children: React.ReactNode;
}) {
  return (
    <AnimatePresence mode="popLayout" custom={direction} initial={false}>
      <motion.div
        key={stepKey}
        custom={direction}
        variants={slideVariants}
        initial="enter"
        animate="center"
        exit="exit"
        transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}

// Animated sorting + smooth exit/restore on Undo:
export function AnimatedListRow({
  id,
  children,
}: {
  id: string;
  children: React.ReactNode;
}) {
  return (
    <motion.li
      layout
      initial={{ opacity: 0, y: 8, scale: 0.98 }}
      animate={{ opacity: 1, y: 0, scale: 1 }}
      exit={{ opacity: 0, scale: 0.96 }}
      transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
    >
      {children}
    </motion.li>
  );
}
```

## 9. Desktop-Only Magnetic Pull & Pointer Spotlight

Always guard pointer-tracking motion by `(hover: hover) and (pointer: fine)`
and `(prefers-reduced-motion: no-preference)`. Update `transform` or CSS custom
properties directly on the DOM node rather than re-rendering React state on
every `pointermove`.

```ts
export function supportsPointerCraft(): boolean {
  if (typeof window === "undefined") return false;
  return (
    window.matchMedia("(hover: hover) and (pointer: fine)").matches &&
    window.matchMedia("(prefers-reduced-motion: no-preference)").matches
  );
}
```

## 10. Skeleton Shimmer & Battery-Aware Ambient Motion

```css
@media (prefers-reduced-motion: no-preference) {
  .skeleton-line {
    background: linear-gradient(
      90deg,
      color-mix(in oklch, var(--fg) 7%, transparent) 25%,
      color-mix(in oklch, var(--fg) 13%, transparent) 50%,
      color-mix(in oklch, var(--fg) 7%, transparent) 75%
    );
    background-size: 200% 100%;
    animation: skeleton-sweep 1.4s ease-in-out infinite;
  }

  @keyframes skeleton-sweep {
    from { background-position: 200% 0; }
    to { background-position: -200% 0; }
  }
}
```

Pause ambient shaders or background loops whenever the tab is hidden (`visibilitychange`)
or reduced motion is enabled; on iOS/SwiftUI also observe
`ProcessInfo.processInfo.isLowPowerModeEnabled`.

## 11. Thumb-Reachable Sign-In Skeleton + "Last Used" Badge

```tsx
const LAST_PROVIDER_KEY = "auth_last_provider";

export function AuthScreen({
  artwork,
  onSocial,
  onEmailContinue,
  legalFooter,
}: {
  artwork: React.ReactNode;
  onSocial: (provider: "apple" | "google") => void;
  onEmailContinue: () => void;
  legalFooter: React.ReactNode;
}) {
  const lastUsed =
    typeof window !== "undefined" ? window.localStorage.getItem(LAST_PROVIDER_KEY) : null;

  const choose = (provider: "apple" | "google") => {
    window.localStorage.setItem(LAST_PROVIDER_KEY, provider);
    onSocial(provider);
  };

  return (
    <main className="screen-shell flex flex-col">
      <div className="flex flex-1 items-center justify-center">{artwork}</div>

      <section className="mt-auto flex flex-col gap-3">
        {(["apple", "google"] as const).map((provider) => (
          <button
            key={provider}
            type="button"
            onClick={() => choose(provider)}
            className="tap-target relative flex items-center justify-center gap-2 rounded-2xl px-4 py-3"
          >
            <span>Continue with {provider === "apple" ? "Apple" : "Google"}</span>
            {lastUsed === provider && (
              <span className="rounded-full px-2 py-0.5 text-xs">Last used</span>
            )}
          </button>
        ))}

        <button type="button" onClick={onEmailContinue} className="tap-target rounded-2xl px-4 py-3">
          Continue with Email
        </button>

        <footer className="pt-2 text-center text-xs">{legalFooter}</footer>
      </section>
    </main>
  );
}
```

## 12. In-Place State Morph Card

Keep the outer shell mounted and animate shared layout bounds so flipping
between two primary states feels seamless instead of snapping.

```tsx
import { AnimatePresence, motion } from "motion/react";

export function StateMorphCard({
  stateKey,
  children,
}: {
  stateKey: string;
  children: React.ReactNode;
}) {
  return (
    <motion.section
      layout
      transition={{ type: "spring", stiffness: 420, damping: 34 }}
      className="surface-card overflow-hidden"
    >
      <AnimatePresence mode="popLayout" initial={false}>
        <motion.div
          key={stateKey}
          initial={{ opacity: 0, y: 6 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -6 }}
          transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
        >
          {children}
        </motion.div>
      </AnimatePresence>
    </motion.section>
  );
}
```

## 13. Floating Glass Chrome & Reduced-Transparency Fallback *(Optional)*

Use translucent surfaces **only** for floating navigation chrome/controls, keep
primary content cards opaque underneath, raise foreground contrast, and drop
translucency cleanly when reduced transparency is requested.

```css
.floating-glass-bar {
  background: color-mix(in oklch, var(--surface) 72%, transparent);
  backdrop-filter: blur(20px) saturate(160%);
  -webkit-backdrop-filter: blur(20px) saturate(160%);
  border: 1px solid color-mix(in oklch, var(--fg) 14%, transparent);
  color: var(--fg);
  font-weight: 600;
}

/* Accessibility fallback: crisp solid surface when reduced transparency is on */
@media (prefers-reduced-transparency: reduce) {
  .floating-glass-bar {
    background: var(--surface);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```

On iOS/macOS, prefer native SwiftUI Liquid Glass / system material modifiers
from Apple's live HIG docs rather than manually stacking blur layers.
