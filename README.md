# RE:STORE AI

**Universal image analysis, defect detection, and restoration workflow.**

RE:STORE AI is an open-source, model-agnostic starter project for analyzing images, identifying visual defects, planning conservative corrections, and verifying restoration results.

> **Core principle:** Restore what is wrong. Preserve what is already right.

## What this repository contains

- A reusable universal master prompt.
- Separate prompts for analysis, defect classification, restoration planning, and verification.
- A repeatable workflow for one or many images.
- Example test cases and a quality-control checklist.
- Documentation and a development roadmap.

## Important: what this project is (and is not)

The initial release is a **prompt and workflow toolkit**, not a standalone image-editing model or hosted restoration application. It does not itself detect defects, create masks, inpaint pixels, or guarantee pixel-perfect preservation. Those operations require an image model/editor or a future software integration.

Results depend on the selected image tool, its editing capabilities, available masks/inpainting controls, and the quality of the input image. Always inspect outputs before using them.

## Quick start

1. Open [`prompts/MASTER_PROMPT.md`](prompts/MASTER_PROMPT.md).
2. Upload one image or a batch to an image-capable AI editor.
3. Paste the master prompt.
4. Ask the editor to follow the stages in order: analyze → detect → classify → plan → restore → verify → report.
5. If the editor supports masks or inpainting, select only the defective region.
6. Compare the result with the original.

For a batch, ask the tool to process each image independently and return each result separately.

## Project workflow

1. **Recognize** the image category, subjects, style, and intentional elements.
2. **Inspect** the whole image, not only the main subject.
3. **Detect** visible defects without treating intentional stylization as an error.
4. **Classify** defects by severity and confidence.
5. **Plan** the smallest safe correction for each defect.
6. **Restore** using localized editing wherever possible.
7. **Verify** corrections and check for newly introduced defects.
8. **Report** completed work and remaining uncertainty honestly.

## Repository layout

```text
restore-ai/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
├── docs/
│   ├── system-architecture.md
│   ├── restoration-workflow.md
│   └── quality-control.md
├── prompts/
│   ├── MASTER_PROMPT.md
│   ├── image-analysis.md
│   ├── defect-detection.md
│   ├── restoration-planning.md
│   ├── restoration-execution.md
│   └── restoration-verification.md
├── examples/
│   └── restoration-tests.md
└── roadmap/
    └── development-roadmap.md
```

## Supported image types

The workflow is intentionally open-ended. It can be adapted to photography, portraits, fashion, animals, fantasy creatures, mythology, devotional art, illustration, products, architecture, landscapes, vehicles, machinery, weapons, typography, graphic design, and mixed-media images.

The prompt must distinguish **intentional creative choices** from actual defects. A surreal, mythological, stylized, or physically impossible element is not automatically a mistake.

## How to contribute

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Please include before/after examples only when you have the rights and permission to share both images.

## License

Released under the MIT License. See [`LICENSE`](LICENSE).

## Project status

**Initial prompt-toolkit release.** The roadmap describes future software capabilities; they are not implemented in this repository yet.
