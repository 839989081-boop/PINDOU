---
name: bead-pattern-web-builder
description: Create or improve a browser-local single-page web app that converts uploaded images into editable MARD 221-color bead pattern charts. Use when a user asks for a 拼豆 / perler bead pattern generator, image-to-bead conversion, board-size selection, pixel-grid labels, color-count legends, pattern mirroring, ironing-texture previews, or 4K chart export.
---

# Bead Pattern Web Builder

Build a reusable, browser-local image-to-bead-chart tool. Prefer dependency-free HTML, CSS, and JavaScript unless the user explicitly requests a framework.

## Operating rules

- Treat the user's supplied MARD color-card data as authoritative. Do not invent new bead codes or silently rename codes.
- Default to a flat, readable chart: dominant-color sampling, 24-color reduction, conservative connectivity cleanup, visible grid, and visible per-cell codes.
- Keep 16, 24, 32, and full 221-color modes explicit and reversible.
- Preserve aspect ratio by default, while exposing width, board size, board layout, scale, drag positioning, and centering.
- Do not promise 95% accuracy for every image. State that accuracy is a test target and validate representative images.
- Keep image processing local whenever possible. Never upload user images without explicit permission.

## Workflow

### 1. Inspect the request and source material

Extract the target image type, bead style, board size, desired output, and any provided reference chart or color card. Distinguish a clean source image from screenshots containing arrows, red boxes, labels, or an existing chart. If the source is ambiguous, ask for the clean original before claiming a faithful conversion.

### 2. Establish the palette contract

Use the MARD 221 palette as structured data with `id`, `hex`, RGB, and Lab values. Validate the expected groups: A26, B32, C29, D26, E24, F25, G21, H23, M15. Map sampled colors to the palette with perceptual distance, never to arbitrary CSS colors.

Load [product-spec.md](references/product-spec.md) for board sizes, palette groups, exports, and acceptance criteria.

### 3. Convert the image into cells

1. Decode the image and preserve its aspect ratio.
2. Choose chart width and derive height from the source ratio.
3. Sample each cell using a grid of source pixels.
4. Use dominant-color voting by default for illustrations, logos, flat art, and large color regions.
5. Offer average-color and edge-preserving modes after the dominant mode.
6. Map each representative color to the MARD palette.
7. Reduce to 16, 24, 32, or full 221 colors; default to 24 for a clean thumbnail-like chart.
8. Apply conservative cleanup: bridge one-cell same-color gaps, fill a 2×2 missing corner, and remove only isolated colors surrounded by a strong majority. Do not erase small eyes, mouths, highlights, or other one-cell details automatically.

### 4. Render the chart

Render flat square cells with no decorative gradients or artificial highlights. Add a thin reference grid, MARD code in every non-transparent cell when readable, board boundaries for multi-board layouts, and a bottom export legend containing color swatch, code, and quantity. Effect preview should hide chart guides and optionally overlay user-provided ironing textures.

Support 52×52, 78×78, 104×104, 120×120, 48×48, and user-specified board sizes. Support 1×1, 2×1, 2×2, 3×2, and 3×3 layouts.

### 5. Add editing and export behavior

Provide drag positioning, scale control, center, manual cell correction, horizontal mirror, vertical mirror, reset orientation, 4K PNG export, and CSV export. Mirror the displayed cells in PNG and CSV coordinate order without changing underlying palette counts.

### 6. Validate before delivery

Run a JavaScript syntax check and serve the page through a local HTTP server. Check a flat illustration, a character with dark outline and small facial details, transparency, a multi-board layout, both mirror directions, all color limits, PNG legend, CSV coordinates, and texture preview.

Use [qa-checklist.md](references/qa-checklist.md) for the complete gate.

## Prompt design

Use [prompt-templates.md](references/prompt-templates.md) when creating, fixing, extending, or testing the app. Put product constraints, algorithm defaults, interaction requirements, export requirements, and acceptance tests in that order.

## Response discipline

Report the implemented result first. Then list files changed, validation performed, and remaining accuracy caveats. If a screenshot shows a defect, explain whether it is sampling, palette reduction, rendering, or UI state before changing code.
