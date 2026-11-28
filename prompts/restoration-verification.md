# Restoration Verification Prompt

Compare the original and restored image.

For every approved defect, determine:
- Corrected, partially corrected, unchanged, or worsened.
- Whether a new defect appeared.
- Whether the correction blends in geometry, perspective, lighting, color, material, texture, and edges.
- Whether unrelated areas changed.
- Whether identity, composition, framing, background, and intentional details were preserved.

Review the entire image, not only edited regions.

Return a concise pass/fail/uncertain result for each correction and a final summary. Do not claim pixel-level preservation unless a genuine pixel comparison was performed. If the result cannot be inspected, say verification was not possible.
