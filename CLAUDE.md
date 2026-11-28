# Playground — rules for agents

This is Jackie's design exploration playground. Jackie is a design engineer: she cares about feel, motion and craft as much as working code. Optimize for exploring many directions fast, then refining the winners.

## Stack
- Next.js (App Router) + TypeScript + Tailwind
- Motion (`motion/react`) for all animation
- DialKit for live tuning (`useDialKit`)
- Font: Geist / Geist Mono

## Structure
- Each exploration lives in `/explorations/<name>/`, one file per variant (`variant-a.tsx`, ...), plus an `index.ts` that registers them.
- The left sidebar lists explorations, the main grid shows that exploration's variant cards, and the right side is the DialKit panel for the selected variant.
- Never break other explorations when adding a new one.

## Exploration rules
- Every new exploration gets **10–15 variants that are genuinely different directions**, not small tweaks of one idea. Spread them wide: different styles, materials, eras, interaction ideas. Range is the point.
- Every variant must work in both light and dark mode. The playground has a global light/dark toggle.
- Expose anything worth tuning to DialKit: colors, sizes, rotation, texture amount, spring stiffness/damping, durations, easing. If you'd otherwise hardcode a magic number, make it a dial.
- Give dials human labels ("ink roughness," not `noiseAmt`) and sensible ranges.
- Label each variant card with a short name for its direction.

## Visual taste (still forming — this playground is how Jackie finds it)
- Leaning: minimalism, sometimes dark mode. Treat that as a starting point, not a rule. Within an exploration, push some variants well outside it.
- Craft always matters: considered motion, hover/press states, detail.
- Avoid the generic AI look (purple gradients, default glassmorphism, stock UI kits) unless a variant is deliberately exploring it.
- When Jackie picks favourites, note the pattern under "Lessons learned" so her style becomes clearer over time.

## Working style
- Plan briefly before building; for big changes, show the plan first.
- Keep variants self-contained so they're easy to delete or copy.
- After building, run the dev server and make sure nothing errors.
- When Jackie corrects your taste, suggest adding the lesson to this file.

## Lessons learned
<!-- add a line every time you correct an agent -->
