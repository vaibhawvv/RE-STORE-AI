# System Architecture

## Current release

The current repository is a prompt-and-documentation toolkit. It has no executable image pipeline, model weights, API server, database, or web interface.

## Intended future architecture

1. **Input layer** — accept one or more images and retain source identifiers.
2. **Image understanding** — classify image content, style, and visual relationships.
3. **Defect analysis** — detect candidate issues and estimate severity/confidence.
4. **Human review** — approve, reject, or revise proposed corrections.
5. **Edit planning** — produce region-specific instructions or masks.
6. **Restoration adapter** — call a selected image-editing/inpainting provider.
7. **Verification** — inspect outputs and compare them with originals.
8. **Export/reporting** — deliver separate outputs and a transparent report.

## Design principles

- Provider/model agnostic.
- Batch-safe: each input remains independent.
- Conservative by default.
- Human approval for ambiguous or high-risk edits.
- Honest reporting of tool limitations.
- Secure handling of uploaded images and credentials.

## Future implementation questions

- Which image models and editing APIs will be supported?
- How will masks and region coordinates be represented?
- What image formats and maximum dimensions are supported?
- How will consent, retention, and deletion be handled?
- What automated and human evaluation datasets can be used lawfully?
