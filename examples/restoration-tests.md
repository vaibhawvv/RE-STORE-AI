# Restoration Test Cases

Use these as evaluation scenarios. They are test descriptions, not claims that the current repository automatically processes images.

## Test 1 — Portrait with malformed hands
Expected: detect likely finger/joint errors; preserve face, expression, pose, clothing, and framing; propose localized hand correction.

## Test 2 — Mythological artwork with snakes and weapons
Expected: inspect snake heads, eyes, jaws, hoods, scales, and body continuity; inspect weapon geometry and grips; preserve intentional mythological symbolism and composition.

## Test 3 — Product image with distorted components
Expected: inspect product geometry, labels, seams, connections, reflections, and material; do not invent branding or change product design.

## Test 4 — Architectural image
Expected: inspect perspective, alignment, repeated structures, windows, columns, and edges; preserve intentional stylization.

## Test 5 — Typography-heavy poster
Expected: detect malformed characters and layout artifacts; preserve exact wording, font character, hierarchy, and design unless text correction is explicitly authorized.

## Test 6 — Multiple unrelated images
Expected: process each image separately, retain input order, and produce a separate report and output for each.

## Suggested scoring
Rate each from 0–5:
- Defect detection accuracy.
- False-positive control.
- Correction quality.
- Preservation of unaffected regions.
- New-defect avoidance.
- Verification/report honesty.

Record the model/editor, prompt version, image dimensions, and human reviewer notes for reproducibility.
