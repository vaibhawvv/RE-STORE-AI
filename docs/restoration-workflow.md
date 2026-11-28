# Restoration Workflow

## Recommended sequence

`Input → Analyze → Detect → Review → Plan → Edit → Verify → Export`

### Analyze
Understand the image before suggesting changes.

### Detect
Create candidate defects with location, severity, and confidence. Avoid treating stylistic choices as errors.

### Review
Allow a human to approve, reject, or clarify uncertain findings.

### Plan
Choose the smallest safe edit region and define what must remain unchanged.

### Edit
Use masks/inpainting or selective editing. Preserve the source file.

### Verify
Review all edited regions and the full image for side effects.

### Export
Keep originals and restored outputs separate. Include a report describing actual edits and limitations.

## Batch processing

Process images independently, maintain stable identifiers and original order, and report failures per image rather than silently skipping them.
