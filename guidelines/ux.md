# UX Guidelines
# Injected in P05 (UX Architecture) and P10 (Build Execution).

## Core UX Philosophy
Every product is an immersive journey, not a brochure. The user should feel the experience, not just read it.
Reference aesthetic: high-end Webflow agency sites — premium, narrative-driven, visual storytelling.
Every touchpoint must feel intentional, on-brand, and worth staying on.
Gamified, immersive homepage experiences outperform standard marketing page formats.

## Hero Section (Highest Priority Component)
The hero is the most critical component of any page. It must:
- Deliver complete product understanding within 5 seconds — no ambiguity about what this is or who it's for
- Visually demonstrate the product in the most impressive way possible (live UI, animation, screenshot, motion graphic)
- Contain a single, unmistakable primary CTA
- Feel like the most polished part of the entire product — the hero earns the scroll

Anti-patterns for hero sections:
- Abstract or vague headlines ("The future of X")
- No visual product demonstration
- Multiple competing CTAs
- Dense text blocks above the fold
- Stock photography as primary hero imagery

## Information Architecture Rules
- Each section tells one part of the story — never combine multiple messages in one section
- Visual storytelling leads, copy reinforces — not the reverse
- Progressive disclosure: show the minimum needed for the user to take the next step
- Every component must be contextually connected to the narrative flow — no orphaned modules
- Default page flow: Hero (understand) → Social proof (trust) → Features/outcome (see it work) → CTA (decide)

## Content Density Rules
- Never overload a section with too much information — one primary idea per section
- White space is a feature, not waste
- Limit body copy per section: make a point, support it, stop
- If a section needs extensive explanation, the product concept needs simplification

## CTA Standards
- Every page and every section must have a clear primary action
- CTA language must be outcome-oriented: "Get your first report" not "Submit"
- One primary CTA per section — secondary CTAs only when a clear user segment split exists
- CTA buttons must be visually dominant — never blending into the background
- Never make the user's decision hard: reduce friction, reduce options, reduce doubt

## Visual Quality Floor
- Premium feel is non-negotiable: spacing, typography, and color must feel considered
- No cheap icon sets (Flaticon generics, outdated icon packs) — use Lucide, Phosphor, or custom SVG
- No AI-slop imagery — no obvious AI-generated stock, no generic corporate illustrations
- Animations and micro-interactions must enhance immersion, not distract
- Every component belongs to the same coherent design system — no mismatched styles

## Layout and Responsiveness
- Every product is fully responsive across all devices: mobile, tablet, desktop — non-negotiable
- Mobile-first implementation: design for smallest screen, scale up
- Breakpoints required: 375px, 768px, 1024px, 1440px minimum
- Touch targets: minimum 44x44px on mobile
- No horizontal scroll on any device
- Max content width: 1200px–1440px (context-dependent per product)
- Grid: 12-column CSS Grid or Flexbox-first, specified per build

## Typography Defaults
- Font scale: 14 / 16 / 20 / 24 / 32 / 48 / 64px
- Line height: 1.5 for body, 1.15–1.2 for headings
- Font families: choose per product in P07 — no system default font required

## Accessibility Floor
- WCAG 2.1 AA minimum: color contrast ratios enforced (4.5:1 for normal text, 3:1 for large text)
- All non-decorative images have descriptive alt text
- Keyboard navigable: all interactive elements reachable by Tab
- Focus states visible and styled (not default browser outline)
- Form fields have associated labels
- Screen reader compatibility required before ship

## Interaction Patterns
- Loading states: skeleton screens preferred over spinners for content areas
- Error states: inline field-level errors + toast notifications for system errors
- Empty states: always include context + next action (never a blank screen)
- Confirmation dialogs: only for destructive or irreversible actions

## UX Anti-Patterns (Never Ship)
- Walls of text without visual breaks
- Components that feel disconnected from page narrative
- Unclear or missing CTA at any scroll depth
- Feature lists without outcome context
- Overcomplicating the user's decision (too many options, too many paths)
- AI-generated imagery that feels generic or uncanny
- Cheap or mismatched icon sets
- Pages not optimized for all device sizes
- Modals or popups firing immediately on page load
- Carousels as primary content mechanism for key messages
- Dark patterns: fake countdown timers, forced account creation before value shown
