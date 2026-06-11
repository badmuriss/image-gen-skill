---
name: image-gen
description: >-
  Generate real images (product photos, hero/lookbook shots, graphics, mockups,
  illustrations, textures, icons, backgrounds) by driving the Codex CLI as a
  subprocess. Use this skill WHENEVER the user wants to create, generate, make,
  or render an image, photo, graphic, mockup, print, logo concept, catalog shot,
  hero image, or any visual asset — even if they don't say "Codex". Also use when
  a build/site/doc needs placeholder or final imagery and none is available.
  Covers single shots, batches, background runs, prompt art-direction, and
  ImageMagick post-processing.
---

# image-gen

Generate images by shelling out to the **Codex CLI**, which has a built-in image
generation tool. Claude itself can't render pixels, but Codex can — so this skill
treats Codex as an image-generation backend you call from Bash.

## When to reach for this

Any "make me an image" task: ecommerce product shots, brand/hero/lookbook imagery,
graphics and prints, mockups, textures, backgrounds, icons, concept art. If a site
or document needs real imagery, generate it here instead of leaving placeholders.

## Prerequisites (check once)

- `codex` CLI installed and authenticated: `which codex && codex --version`. If the
  user isn't logged in, Codex image gen will fail — ask them to run `codex` once to auth.
- ImageMagick for post-processing: `which convert` (or `magick`).

## HARD RULE — the image is rendered NATIVELY, never composited

The whole point of this skill is the Codex **image-generation model**. Codex is a
coding agent, so when a prompt asks for text/logos/layout it will often "help" by
shelling out to **ImageMagick `convert`/`annotate`**, PIL/Python, or HTML/CSS to draw
the text or paste elements on top. **This is wrong and produces flat, off-brand,
template-looking output.** Every prompt you send MUST forbid it explicitly:

> "Use ONLY your built-in image generation tool. Do NOT use ImageMagick, convert,
> mogrify, annotate, Python, PIL, HTML/CSS, SVG or any drawing/compositing tool. ALL
> text and visuals must be rendered NATIVELY inside the generated image by the image
> model. The ONLY shell command allowed is a single `cp` of the model output to the
> target path. If text would be garbled, regenerate natively at higher quality —
> never overlay text with a tool."

- **Text in the creative → native.** Headlines, paragraphs, numbers, handles: all
  rendered by the image model, in the prompt, with correct accents spelled out. Yes,
  native text can garble — the fix is **regenerate**, not `annotate`.
- **Logos / cutouts placed on a creative → 2-step native edit.** Generate the base,
  then a second `codex exec` pass with the asset attached via `-i` (see "Adding a logo /
  2-step edit" below). Never `convert -composite` a logo onto a slide.
- **ImageMagick is allowed ONLY for true post-processing** of the finished native
  image: colorspace/grayscale, format conversion, downscale/crop, or chroma-key alpha
  (see "Transparent cutouts"). Never for text, never for laying out the creative.

When a domain skill (e.g. a project's own brand/creatives skill) defines the art,
follow its brand rules — but this native-only rule overrides any temptation to composite.

## Adding a logo / 2-step edit

To put a real logo (or any exact asset) on a generated creative, do a **second native
pass**, not a composite. Pass the base image and the asset as two `-i` references and
ask the model to edit. With multiple `-i` flags, send the prompt via **stdin** (a bare
`-` as the prompt arg) — passing it positionally can make Codex read an empty stdin and
abort:

```bash
codex exec -c sandbox_mode=workspace-write --skip-git-repo-check \
  -i base.png -i logo.png - < prompt.txt
# prompt.txt: "EDIT the first attached image: place the second image (the logo) in the
# top-left, height ~8% of canvas, keep its exact shape/colors, keep everything else
# identical. Native edit only, then cp to <path>."
```

## Core invocation

```bash
codex exec -c sandbox_mode=workspace-write --skip-git-repo-check "<PROMPT>"
```

- `sandbox_mode=workspace-write` — REQUIRED so Codex can write the file to disk.
- `--skip-git-repo-check` — needed when the working dir isn't a git repo.
- `-i <file.png>` — optional, attach a reference image to guide the generation.
- `-m <model>` — optional model override.

**Where the file lands:** Codex saves generated images to
`~/.codex/generated_images/<session-uuid>/*.png` first, then (if you tell it to) copies
them to your target path. ALWAYS instruct Codex to **save the final PNG to an exact
absolute path and print that path**, e.g.:

> "...Save the final PNG to `/abs/path/out.png` and print the absolute path when done."

Codex will generate, then run a `cp` to your path. Verify after (see below).

## Workflow

1. **One test shot first (foreground).** Generate a single image to confirm the
   pipeline works and the style is right before committing to a big batch. A single
   image takes ~1-3 min and ~30-40k tokens.
2. **Verify** it exists and inspect it: `identify -format '%f %wx%h %[channels]\n' out.png`,
   then Read the image to judge quality.
3. **Batch the rest in the background** (image gen is slow; see Batching).
4. **Post-process** with ImageMagick if needed (grayscale, contrast, crop, format).
5. **Verify** the batch (sizes + view a few), then use the assets.

## Batching (multiple images)

One Codex session can generate many images. Tell it to do them **one by one** and copy
each to an exact path, then list the files at the end. Run big batches in the
background (a 8-image batch can take 15-25 min) and keep working while it runs.

```bash
codex exec -c sandbox_mode=workspace-write --skip-git-repo-check "Generate these images ONE BY ONE, copy each final PNG to the EXACT path (overwrite if exists), then list all files with sizes:
1. /abs/catalog/a.png — <concrete description>
2. /abs/catalog/b.png — <concrete description>
..."
```

Pitfall: don't let another process (a build, a deploy) consume the target files while a
batch is mid-write — you'll ship truncated/half-written images. Wait for the batch to
finish, then build/deploy.

## Prompt art-direction (the part that matters)

A vague prompt yields generic "AI slop". Be a director. Specify, in order:

- **Subject** — exactly what's in frame.
- **Composition / placement** — centered, off-center, full-bleed, flat-lay, 3/4, from behind.
- **Style / medium** — concrete references, not "cool". E.g. woodcut, linocut, scratchboard,
  hand-inked india ink, screenprint, halftone, risograph, editorial photo, 35mm film.
- **Palette** — exact (e.g. "monochrome, bone-white on black; no color").
- **Lighting / mood** — soft studio, moody high-contrast, etc.
- **Background** — clean studio color (give a hex), concrete wall, transparent, etc.
- **Constraints** — "no watermark, no text, no extra logos, no distorted hands".
- **Output** — resolution + aspect ratio (e.g. "4:5 portrait, high resolution").

### Avoid the generic-AI look

The default model output is smooth, symmetric, over-rendered, glossy — reads as "AI". To
get character/"aura", explicitly push toward **hand-made**: visible hand linework, ink
bleed, rough/imperfect edges, grain, heavy negative space, ONE dominant motif. And
explicitly negate the clichés: "NOT smooth digital illustration, NOT 3D, NOT airbrushed
gradients, NOT a generic vintage halftone, NOT centered/symmetric." Off-center / asymmetric
placement reads as more intentional and disruptive than dead-center.

### Ecommerce product shot (recipe)

> "Realistic ecommerce product photo of a [garment] on a clean [bone #F7F5EF] studio
> background, soft even lighting, the print follows fabric folds, 4:5 portrait, high
> resolution, no watermark, no tags."

### Editorial / lookbook (recipe)

> "Editorial lookbook shot, 4:5: a person [pose/angle] wearing [item] against [setting],
> moody high-contrast fashion lighting, film grain, lots of attitude. Not a flat product shot."

## Transparent cutouts (hero photos, product cutouts)

When you need a subject on transparent alpha (hero cutout placed over a colored
panel, product on no background), do NOT just prompt "transparent background" —
the model usually fakes a checkerboard with no real alpha (`channels=srgb`).
Use one of two routes, picked by subject:

**Route A — AI background removal (BEST for photos, people, hair, complex edges).**
Generate the subject on a CLEAN, evenly-lit studio background (any uniform-ish
color is fine), then remove the background with [rembg](https://github.com/danielgatis/rembg)
using the BiRefNet model:

```bash
pip install "rembg[cli]"
# fast (default model)
rembg i in.png out.png
# quality (better hair/edges)
rembg i -m birefnet-general in.png out.png
```

Use this for hero person/closeup cutouts — it handles hair and soft edges far
better than chroma key. Verify: `identify -format '%[channels]\n' out.png` must
print `srgba`.

**Route B — chroma key (BEST for flat high-contrast art, lettering, mascots).**
Prompt the model to place the art on a flat solid chroma color that is NOT used
anywhere in the art (green `#00FF00`, blue `#0000FF`, or magenta), with a hard
ink edge and no glow/rim/soft shadow in that color. Then key it out:

```bash
convert in.png -fuzz 8% -transparent '#00ff00' out.png
identify -format '%[channels]\n' out.png    # srgba = real alpha
# despill a thin chroma fringe if needed:
convert out.png -alpha on \( +clone -alpha extract -morphology erode diamond:1 \) -compose CopyOpacity -composite out-clean.png
```

Chroma prompt rule: the chroma color must NEVER appear in the artwork — not in
anti-aliased edges, glow, rim light, outline, shadow, or texture. If the model
draws a colored rim, **regenerate** with a different chroma color; lowering
`-fuzz` won't fix a rim that's part of the drawing.

Pitfalls:
- `channels=srgb` after removal → the alpha is fake; redo with chroma/BiRefNet.
- Hair/fur/smoke → BiRefNet, never chroma (chroma halos on hair).
- Always inspect the cutout edges on black, white, AND gray backgrounds.

## Post-processing (ImageMagick)

Fix color/format after generation instead of fighting the model:

```bash
convert in.png -colorspace Gray out.png                 # neutralize sepia -> true B&W
convert in.png -colorspace Gray -brightness-contrast 0x8 out.png   # B&W + punch
convert in.png -resize 1600x out.png                    # downscale
convert in.png out.webp                                  # format
identify -format '%f %wx%h %[channels]\n' out.png        # verify (srgba = has alpha)
```

Tip: if you want pure white ink but the model gives cream/sepia, generate then
`-colorspace Gray` — cheaper and more reliable than re-prompting for "pure white".

## Pitfalls

- **No write permission** → forgot `-c sandbox_mode=workspace-write`.
- **"not a git repo"** → add `--skip-git-repo-check`.
- **File not where expected** → Codex saved to `~/.codex/generated_images/...`; always tell
  it the exact target path + to copy + print it, and verify with `ls`/`identify`.
- **Slow / many tokens** → batch in the background; do one test shot first.
- **Text in images renders garbled** → keep lettering minimal; for precise text, add it in
  post (or accept rough hand-lettering as a style).
- **Sepia/cream when you wanted neutral** → grayscale in post.
- **Race conditions** → never build/deploy off files a running batch is still writing.
- **Reference image** → use `-i ref.png` to steer style/subject toward an existing asset.

## Note on domain skills

If a project has its own image skill with brand rules (palette, characters, do/don'ts),
read and follow it for the art-direction, and use THIS skill for the mechanics (how to
actually call Codex, batch, and post-process).
