# Taste Skill — Claude Code Instructions

This project is a collection of premium frontend design skills. When writing any frontend code (HTML, CSS, React, Next.js, Tailwind, etc.), read and follow all five skill files below.

## Skills

Read each of these files and apply their rules when generating frontend code:

1. **taste-skill/SKILL.md** — Core design system. Covers layout, typography, colors, spacing, motion, performance guardrails, and forbidden AI patterns. Uses configurable baselines (DESIGN_VARIANCE, MOTION_INTENSITY, VISUAL_DENSITY).

2. **soft-skill/SKILL.md** — Premium visual design. Defines the exact fonts, spacing, shadows, card structures (Double-Bezel architecture), and animations that make interfaces feel like $150k agency builds.

3. **output-skill/SKILL.md** — Full output enforcement. Bans placeholder comments (`// ...`, `// TODO`), truncated code, and lazy shortcuts. Every deliverable must be complete and production-ready.

4. **redesign-skill/SKILL.md** — Existing project upgrades. Comprehensive audit checklist for typography, color, layout, interactivity, content, components, and iconography. Apply when improving existing code.

5. **minimalist-skill/SKILL.md** — Editorial minimalism. Warm monochrome palettes, serif/sans-serif contrast, massive whitespace, flat bento grids with hairline borders, muted pastel accents. Use when a clean, Notion/Linear-inspired aesthetic is requested.

## Priority Rules

- Always check `package.json` before importing any library
- Never use emojis in code or content
- Never use Inter, Roboto, or Arial — use Geist, Outfit, Cabinet Grotesk, or Satoshi
- Never use `h-screen` — use `min-h-[100dvh]`
- Animate only `transform` and `opacity` — never layout-triggering properties
- Write complete code — no placeholders, no skipped sections, no "rest follows same pattern"
