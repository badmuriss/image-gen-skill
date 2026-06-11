# image-gen

A [Claude Code agent skill](https://docs.claude.com/en/docs/claude-code/skills) that gives Claude real image generation by driving the **Codex CLI** (which has a built-in image-generation tool) as a subprocess.

Claude can't render pixels — Codex can. This skill turns Codex into an image backend Claude calls from Bash: product photos, hero shots, graphics, mockups, icons, textures, transparent cutouts, batches, and ImageMagick post-processing.

## What it covers

- **Native-only rendering rule** — forces all text/logos to be rendered by the image model itself, never composited with ImageMagick/PIL (composites look flat and template-y)
- **2-step logo edits** — placing an exact asset on a creative via a second native edit pass with `-i` references
- **Batching** — multi-image runs in the background, with verification
- **Prompt art-direction** — subject/composition/style/palette/lighting recipes, plus anti-"AI slop" negations
- **Transparent cutouts** — rembg/BiRefNet for photos & hair, chroma key for flat art, with real-alpha verification
- **ImageMagick post-processing** — grayscale, resize, format, alpha checks
- **Pitfalls** — sandbox flags, output paths, garbled text, race conditions

## Requirements

- [Codex CLI](https://github.com/openai/codex) installed and authenticated (`codex --version`)
- ImageMagick (`convert` / `magick`) for post-processing
- Optional: [rembg](https://github.com/danielgatis/rembg) for AI background removal

## Install

Copy the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/badmuriss/image-gen-skill.git
cp -r image-gen-skill/image-gen ~/.claude/skills/
```

Or for a single project:

```bash
cp -r image-gen-skill/image-gen .claude/skills/
```

Claude Code picks it up automatically — just ask for an image ("generate a hero image for...", "make a product shot of...").

## License

MIT
