---
name: ui
description: "Use when building, changing, reviewing or debugging any UI. Who checks it, how to check, design and UX guidance."
---

# UI

## First: who checks the UI?

At the start of a UI session, ask the user once: **"Should I check the UI myself,
or will you?"** Keep the answer for the rest of the session.

- **The user checks:** hand them concrete test steps (what to open, what to do,
  what they should see). Don't run scripted checks.
- **You check:** use the cheapest method that answers the question:
  1. A DOM probe (box sizes, computed styles, visible text) when the question
     is about layout, spacing or content. Costs no image tokens.
     `references/self-check-dom-probes.md`.
  2. One screenshot when you really need to see it:
     `playwright screenshot --viewport-size=1440,900 --wait-for-timeout=2500 <url> $TMPDIR/ui.png`
     (`--viewport-size=390,844` for phone), then look at the image. The wait
     matters: single-page apps show a loading skeleton first. If it fails with
     "Executable doesn't exist", the browser build is missing: ask the user to run
     `playwright install chromium-headless-shell`.
  Report what you measured or saw, and what is left for the user's eyes.

## Which design rules apply

- **An existing product:** the repo's own design is the only look, for its code
  and for every mockup or sketch about it. Read its design doc
  (`docs/style-guide.md`, `docs/design.md`, its CLAUDE.md), its token/variables
  files and its existing components. If you can, look at the running UI as
  well. Then copy the real values for colours, fonts, radii, spacing, light and
  dark. A new element is built from the repo's existing components and colours;
  when nothing fits, say so instead of inventing an accent. One project's look
  never travels into another.
- **A new visual identity** (the user asks for a fresh brand, landing page or
  look): `references/design-direction.md` (avoid templated defaults,
  typography, restraint, UX copy). Never the default for an existing product.
- **Always:** `references/interface-guidelines.md` is the review checklist
  (accessibility, focus, forms, motion, performance, copy). Use it when
  reviewing UI code or before handing work over.

## More

- Throwaway design variants to compare: the `sketch` skill.
- A build made from a mockup: measure it against the mockup before anything
  deletes the mockup: `references/mockup-parity.md`.
