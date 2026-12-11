# Unslop Design

A shareable, brand-agnostic UI craft skill and guide for developers and AI
coding agents.

It teaches **geometry, color optics, restrained motion, mobile ergonomics, and
frictionless auth** without imposing any color palette, font stack, or visual
style—so a playful storybook product and a minimal developer tool both feel
hand-crafted.

## What's Inside

- [`SKILL.md`](SKILL.md) — Core 5-phase workflow, the 13 micro-interactions
  (with anti-motion-slop guardrails), common mistakes, and a 10-point craft audit.
- [`references/patterns.md`](references/patterns.md) — Copy-pasteable CSS, React
  (`motion/react`), and SwiftUI code snippets (3-step concentric radius math,
  `OKLCH` gradients, `.scroll-fade-x`, `100dvh`, odometer counter, blurred icon
  morph, Undo rows, thumb-reach Sign-In).
- [`references/resources.md`](references/resources.md) — Recommended UI/motion
  libraries, craft guides, real-world design galleries, and live-doc lookup
  steps for newer web/iOS APIs.

## Install or Share

Send this entire `unslop-design/` folder to a friend, or copy it into your
coding agent's skills directory:

| Agent / Tool | Project-local path | Global path |
| :--- | :--- | :--- |
| **Antigravity** | `.agents/skills/unslop-design/` | `~/.gemini/config/skills/unslop-design/` |
| **Claude Code** | `.claude/skills/unslop-design/` | `~/.claude/skills/unslop-design/` |
| **Codex** | `.agents/skills/unslop-design/` | `~/.agents/skills/unslop-design/` |
| **Gemini CLI** | `.gemini/skills/unslop-design/` | `~/.gemini/skills/unslop-design/` |
| **OpenCode** | `.opencode/skills/unslop-design/` | `~/.config/opencode/skills/unslop-design/` |
| **Cursor / Other** | Drop `SKILL.md` into `.cursor/rules/` | — |

## Example Prompts

- *"Audit this screen with `unslop-design`: keep our brand colors and fonts, fix nested corner radii, dark-mode contrast, and touch tap targets."*
- *"Refactor our Sign-In page using `unslop-design`—remove Login/Sign-Up tabs, push controls into thumb reach, and add a Last Used badge."*
- *"Add tactile press, sliding tabs, and Undo restoration to this list following `unslop-design`, without turning it into motion slop."*
