---
name: sketch
description: "Throwaway HTML mockups: 2-3 design variants to compare."
---

# Sketch

Use when the user wants to **see a design direction before committing**: "sketch
this screen", "show me what X could look like", "compare layout A vs B", "give me
2-3 takes", "mockup this before I build". The point is 2-3 interactive variants to
compare side by side, not shippable code.

Not for: a production component (build it properly), a diagram
(`architecture-diagram`), or a design that is already locked.

```
intake  →  variants  →  head-to-head  →  pick a winner (or iterate)
```

Whose look a sketch wears is set by the `ui` skill ("Which design rules apply"):
a sketch for an existing product uses that repo's real tokens and components.
Variants then differ in stance (layout, density, flow), never in brand; the
aesthetic axis below applies only to a new visual identity.

## 1. Intake (skip what the user already gave)

One question at a time, reflecting each answer briefly before the next:

1. **Feel.** Adjectives, a vibe ("calm, editorial, like Linear" beats "minimal").
2. **References.** Apps or sites that capture it; real references beat abstract
   descriptions.
3. **Core action.** The single most important thing a user does on this screen;
   every variant must serve it, or it is decoration.

## 2. Variants (2-3, never 1, rarely 4+)

Build them, don't describe them; each is a complete standalone HTML file. Each
takes a **different design stance**, not different pixel values; pick one axis and
pull apart along it. Two variants differing only in accent colour are wasted
effort.

- **Density:** compact / airy / ultra-dense
- **Emphasis:** content-first / action-first / tool-first
- **Aesthetic:** editorial / utilitarian / playful
- **Layout:** single-column / sidebar / split-pane
- **Grounding:** card-based / bare-content / document-style

Name each by its stance, not a number: `sketches/001-calm-editorial/index.html`,
`001-utilitarian-dense`, `001-playful-split`.

## 3. Make them real HTML

- One self-contained file: inline `<style>`, no build step, system fonts or one
  Google Font via `<link>`; Tailwind via CDN is fine.
- Realistic fake content (real sentences and names, no lorem ipsum).
- **Interactive enough**: a clickable primary action with a visible result, one
  meaningful state transition (filter, toggle, open/close), real hovers. A frozen
  static image is a worse spike than a sloppy animated one; more than that is
  over-engineering a throwaway.
- Shared tokens, if the project has a theme: `sketches/themes/tokens.css`,
  `@import`ed by each variant; three colours and one font are usually enough.
- **Check each variant renders** before showing it: load it with the browser tool
  and read the DOM/console for broken styles or missing fonts. The user looks at the
  result themselves.

## 4. Variant README and head-to-head

Each variant's `README.md`: **design stance** (one sentence), **key choices**
(layout, typography, color, interaction), **trade-offs** (strong at / weak at),
**best for**.

Then present the comparison and **opinionate**: a table of dimensions
(density, primary-action visibility, scan-ability, feel) per variant plus "My
take" naming the weakest and why. The user picks a winner, combines two, or asks
for another round.

## Frontier mode: what to sketch next

When sketches exist and the user asks, propose 2-4 named candidates: consistency
gaps between winners from different sketches, unsketched screens, state coverage
(empty / loading / error / 1000 items), responsive gaps (mobile / ultrawide),
interaction patterns (transitions, drag, scroll).

## Output

`sketches/` in the repo root, one `NNN-stance-name/` dir per variant (`index.html`
+ `README.md`). Tell the user how to open them: `xdg-open sketches/001-calm-editorial/index.html`.
Variants stay disposable: a sketch worth preserving is promoted into real project
code, not curated as an asset.

Adapted from GSD `/gsd-sketch` (MIT © 2025 Lex Christopherson).
