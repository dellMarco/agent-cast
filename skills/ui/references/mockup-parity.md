# Mockup parity before cleanup

Before any ticket deletes a design mockup, measure the live UI against it.
Per-ticket checks can all pass while the board, list and chrome drift from the
mockup; once the mockup is gone nobody can see it.

- Recover a deleted mockup with `git archive <sha>~1 <path> | tar -x -C $TMPDIR/...`.
- Theme colour differences are not diffs; compare sizes, radii, spacing,
  structure, content.
- Put the diff list plus the probe scripts in a brief file for the implementer; ask
  for a mockup-vs-live table per item, then re-run the probes yourself and keep the
  scripts in `$TMPDIR` so the same probe re-runs after each fix.

## Selector-pair diff

Load mockup and live app in the same headless browser (CDP client and launch in
`self-check-dom-probes.md`) and compare the same measurements for mapped elements:

```python
PAIRS = {  # name: (mockup selector, live selector)
  "lane": (".lane", ".k-lane"),
  "card": (".card", ".k-card"),
  "new":  (".top .primary", ".shell-header .k-btn[data-variant=primary]"),
}
PROPS = ["width","height","borderRadius","padding","fontSize","gap","boxShadow"]
```

Navigate to `file://…/board/index.html`, evaluate a JS snippet returning
`getBoundingClientRect()` plus `getComputedStyle(el)[p]` for each first match,
repeat on the live URL and print side by side. Also dump the visible text of
repeated structures (lane headers, a card's rows, statusbar segments): a
structural mismatch (different lane names, a date where the mockup has a progress
bar) matters more than a 1px drift.

- Click the view toggle inside the snippet (find the button by text) and wait
  about 800ms before measuring the second view.
- Measure the phone layout with `Emulation.setDeviceMetricsOverride` at 390×844,
  `mobile: true`.
- A child's "matches the mockup" table only covers the selectors it mapped: also
  sweep the whole page for elements with browser-default styling (computed
  `fontFamily` not the app font), overlays covered by other layers
  (`elementFromPoint` inside each overlay) and horizontal overflow
  (`scrollWidth > clientWidth`), with a ticket open.
