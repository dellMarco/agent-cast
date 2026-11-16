---
name: architecture-diagram
description: "Dark-themed SVG architecture/cloud/infra diagrams as HTML."
license: MIT
---

# Architecture Diagram Skill

Standalone HTML files with inline SVG: dark-themed technical architecture
diagrams. No external tools, API keys or rendering libraries; write the file and
open it in a browser (`xdg-open ./[project-name]-architecture.html`). Save to the
path the user names, else the current directory.

Best for software system architecture (frontend / backend / database layers),
cloud infrastructure (VPC, regions, subnets, managed services), microservice
topology, database + API maps, deployment diagrams. For science, physical
objects, floor plans, hand-drawn whiteboard looks or animated explainers use
something more specialised; this skill also serves as a general SVG diagram
fallback, with the dark tech look below.

Based on [Cocoon AI's architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) (MIT).

## Design system

### Color palette (semantic)

| Component Type | Fill (rgba) | Stroke (Hex) |
| :--- | :--- | :--- |
| **Frontend** | `rgba(8, 51, 68, 0.4)` | `#22d3ee` (cyan-400) |
| **Backend** | `rgba(6, 78, 59, 0.4)` | `#34d399` (emerald-400) |
| **Database** | `rgba(76, 29, 149, 0.4)` | `#a78bfa` (violet-400) |
| **AWS/Cloud** | `rgba(120, 53, 15, 0.3)` | `#fbbf24` (amber-400) |
| **Security** | `rgba(136, 19, 55, 0.4)` | `#fb7185` (rose-400) |
| **Message Bus** | `rgba(251, 146, 60, 0.3)` | `#fb923c` (orange-400) |
| **External** | `rgba(30, 41, 59, 0.5)` | `#94a3b8` (slate-400) |

### Typography and background

- **Font:** JetBrains Mono (Google Fonts). **Sizes:** 12px names, 9px sublabels,
  8px annotations, 7px tiny labels.
- **Background:** Slate-950 (`#020617`) with a subtle 40px grid:

```svg
<pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
  <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#1e293b" stroke-width="0.5"/>
</pattern>
```

### Components and connections

- Components are rounded rects (`rx="6"`) with 1.5px strokes. To keep arrows from
  showing through semi-transparent fills, **mask with two rects**: an opaque
  `#0f172a` background rect, then the styled rect on top.
- **Z-order:** draw arrows *early* (after the grid) so they render behind boxes.
  Arrowheads via SVG markers.
- Security flows: dashed rose lines (`#fb7185`). Boundaries: security groups
  dashed `4,4` rose; regions large dashed `8,4` amber, `rx="12"`.

### Spacing

- Services 60px high, large components 80-120px; at least 40px vertical gap.
- Message buses sit *in the gap* between services, not over them.
- **The legend goes outside all boundary boxes**: take the lowest Y of all
  boundaries and place it at least 20px below.

## Document structure and output

Four parts: header (title, pulsing dot, subtitle), main SVG in a rounded border
card, a grid of three summary cards, footer metadata. Info card:
`<div class="card"><div class="card-header"><div class="card-dot cyan"></div><h3>Title</h3></div><ul><li>• Item</li></ul></div>`.

One self-contained `.html`; all CSS and SVG inline (except Google Fonts); no
JavaScript (pure CSS for animations such as the pulsing dot); renders in any
modern browser.

Read `templates/template.html` for the exact structure, CSS and working SVG
examples of every component type, arrow style (standard, dashed, curved), security
groups, region boundaries and the legend.
