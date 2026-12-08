---
name: gen-image
description: "Generate one or more images via the gen-image CLI and return image links ready to paste into notes or docs. For explicit image-generation requests, standalone or batch; for turning a transcript (raw or speaker-resolved, e.g. an auto-podcast) into a set of per-topic images; AND for turning a code snippet into a memory/execution diagram (where data lives + what each line does). Use when the user says '/gen-image', 'generate an image of X', 'make me N images about Y', 'generate visuals for this', 'make images for this podcast/transcript/interview', or 'visualize how this code runs'."
license: MIT
allowed-tools:
  - Read
  - Edit
  - Bash
---

# gen-image

Generate standalone images via the `gen-image` CLI. This skill is for **explicit, user-requested generation**, single or batch, and returns image links ready to paste into a note or document.

It does one thing: prompt in, image file(s) out, link returned. It is the generation primitive. Planning an image narrative and embedding it into a specific note is a separate, higher-level workflow that typically *wraps* this skill, not part of it.

## Prerequisites

This skill shells out to a CLI called `gen-image` ([github.com/grepinsight/gen-image](https://github.com/grepinsight/gen-image)). Install it and set an API key before use:

- The `gen-image` CLI on `PATH` (a typer-based wrapper over Google Gemini / OpenAI image models), from [github.com/grepinsight/gen-image](https://github.com/grepinsight/gen-image).
- An API key in the environment or in `~/.config/gen-image/.env` (recognized keys: `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `OPENAI_API_KEY`).

Verify the tool is reachable:

```bash
gen-image --show-config | grep -E "provider|model"
```

If `gen-image` is not found, tell the user to install it and set a key, then stop.

Some flags below need a recent CLI. `gen-image --version` exists only from 0.12.0 on, so check for the flags themselves once per session (this works on every version) and use only what is listed:

```bash
gen-image --help | grep -oE -- '--(model|no-copy|json)' | sort -u
```

| Flag or feature | CLI version | If absent |
|---|---|---|
| `--json` (result as JSON on stdout: real path, format, bytes) | ≥ 0.13.0 | verify with `stat` and `file` (Step 4) |
| `--model <id>` (one run, config untouched) | ≥ 0.10.0 | switch the global model with `gen-image --edit-config` |
| `--no-copy` (leave the clipboard alone) | ≥ 0.9.0 | omit it; the CLI may copy an image link to the clipboard |
| `-o <name>.webp` (WebP output, needs `cwebp` on `PATH`) | ≥ 0.8.0 | save `.png` |

## When to Invoke

- `/gen-image <description>`
- "generate an image of X"
- "make me 5 images showing Y"
- "regenerate the images in this note" (after a model switch)
- "create visuals for this concept"
- "make images for this podcast / transcript / interview" → see **Transcript Mode** below
- "visualize how this code runs" / "explain this code" / "show the memory layout / stack / heap / grid-block-thread for this" → see **Code Explainer Mode** below

## Step 0, Load Skill Config (do this first)

This skill is configurable so it can adapt to a personal note system without hardcoding anyone's paths. Before anything else, look for an optional config file and apply it:

```bash
SKILL_CFG="${GEN_IMAGE_SKILL_CONFIG:-$HOME/.config/gen-image/skill.toml}"
[ -f "$SKILL_CFG" ] && echo "found: $SKILL_CFG" || echo "none (using built-in defaults)"
```

If it exists, `Read` it and let its values override the defaults below. Every key is optional; anything unset falls back to the built-in default. The schema (link format, output resolution, model map, costs, extended reference) is documented in `references/skill-config.md`. **If no config file is present, the built-in defaults make this skill fully functional on their own.**

| Config key | Controls | Built-in default |
|---|---|---|
| `link_format` | Emitted reference style: `wikilink` or `markdown` | `markdown` |
| `output.note_resolver` | Command that resolves a note's output dir | none (use `assets/` beside the note) |
| `output.standalone_dir` | Output dir when not bound to a note | the current working directory |
| `models.*` | Concrete model ids per use-case (see Model Selection) | none (reason by model class) |
| `cost.<model-id>` | Per-image USD cost for the cost note | none (use the generic estimate) |
| `extended_reference` | Path to an extra prompt/style reference to consult | none |

## Defaults

| Thing | Default | Override |
|---|---|---|
| Output dir | `output.note_resolver` if note-bound and configured; else `assets/` beside the note; else `output.standalone_dir`; else cwd | Ask only when context is genuinely ambiguous |
| Filename slug | `<topic-kebab>-<index>.png` or a descriptive per-image name | User can specify; a `.webp` name saves WebP, about 80% smaller (see Prerequisites) |
| Style | Auto-select from the presets below based on content | `--style <preset>` |
| Model | Active config (`gen-image --show-config`) | `--model <id>` for one run; `gen-image --edit-config` to change the default |
| Link format | `config.link_format`, else `markdown` | per request |
| Parallelism | All in parallel when N>1 | — |

## Model Selection (has a real quality delta)

The CLI has a default model in its config, and `--model <id>` (`-m`) overrides it for one run without touching that config. The skill's job is to make sure each image is drawn by a model that fits the task. If the skill config provides concrete model ids under `[models]`, prefer those exact ids; otherwise pick an id of the right class from `gen-image --list-models`.

| Use-case | Config key | Class fallback (no config) |
|---|---|---|
| **Data viz / infographics / any image with labels, numbers, or text** | `models.text_heavy` | a Gemini "pro image" model (best text rendering by a wide margin) |
| Photorealistic or painterly subject, text absent or incidental | `models.photoreal` | an OpenAI `gpt-image` model |
| Fast / cheap iterations, quality secondary | `models.fast_cheap` | a Gemini "flash image" model, or its "flash-lite" sibling when listed (about half the time and cost) |
| Cost-sensitive bulk, no text | `models.bulk_no_text` | a smaller/mini image model |

Before generating, ask: **"Does this image need legible text/numbers?"** If yes, the image must come from the text-heavy model (`models.text_heavy`, or a Gemini pro-image model).

Check the active model once per session (`--list-models` marks it and prints every valid id; with `--json` it is an array of `{provider, id, description, active}`):

```bash
gen-image --show-config | grep -E "provider|model"
gen-image --list-models
```

When the active model does not fit the image, pass the right one for that run and leave the user's default alone:

```bash
gen-image "<prompt>" --model <id-from-list-models> --style diagram-alternative -o "$ASSETS/<slug>.png"
```

An unknown id exits with status 2 and prints the valid ones. On a CLI older than 0.10.0 (no `--model` in `--help`), the model is global only: switch it with `gen-image --edit-config`, generate, and tell the user the default changed.

## Style Selection

The CLI owns the style catalog (each preset is baked-in prompt engineering). Get the live list, never hardcode it:

```bash
gen-image --list-styles
```

Your job is to map the request to the right preset. Rough heuristic (defer to whatever `--list-styles` actually reports):

- text / labels / numbers / data → the infographic preset (`diagram-alternative`)
- metaphor / explainer with characters → the cartoon preset (`educational-cartoon`, the default)
- language mnemonic / visual pun → `mnemonic`
- "you are there" POV scene → `first-person`
- step-by-step walkthrough → a sequential-panel preset if present (`manga-strip`)
- invention / mechanism / design rationale → a blueprint preset if present (`vintage-blueprint`)
- user supplies a full style spec → `custom`

If the preset you want isn't in `--list-styles`, fall back to `custom` with an inline spec, or add the preset to the CLI. If `extended_reference` is configured (e.g. a style-to-dimension mapping for a personal note system), `Read` it and apply its recipes on top of this heuristic.

## Prompt Patterns

Always structure prompts with:

1. **Layout direction**: "two-column", "vertical ladder", "7-day calendar strip", "split panel"
2. **Explicit labels/text**: every callout, axis, percentage, caption
3. **Color palette**: name 2-3 colors, e.g. "navy + gold + green"
4. **Style hint at end**: "flat infographic style, clean typography, no photorealism"

Vague prompts produce garbage. See `references/prompt-patterns.md` for reusable templates (split-panel, process flow, analogy mapping, system, problem-viz, data-insight, plus the transcript-oriented spectrum-triad / metaphor-mapping / thought-experiment patterns, plus the code-oriented code-execution-map pattern) plus naming and embedding rules.

## Workflow

### Step 1, parse request

Extract from the user's message:

- Number of images (1 or batch)
- Subject / concept
- Target note or doc, if any (so the output dir picks up)
- Any constraints (style, palette, aspect ratio)

If ambiguous, make reasonable assumptions and proceed. Don't ping-pong questions.

### Step 2, pick output dir

Resolve in this order (values from Step 0):

```bash
# 1. note-bound + a resolver is configured: let it compute and return the dir
#    NOTE="/path/to/My Note.md"
#    ASSETS="$("$NOTE_RESOLVER" "$NOTE")"   # NOTE_RESOLVER = config output.note_resolver
#
# 2. note-bound, no resolver: an assets/ folder beside the note
#    ASSETS="$(dirname "$NOTE")/assets"
#
# 3. standalone: configured standalone dir, else cwd
ASSETS="${STANDALONE_DIR:-$PWD}"      # STANDALONE_DIR = config output.standalone_dir

mkdir -p "$ASSETS"
```

Use a topic prefix so batches stay grouped (e.g. `bonvoy-*.png`, `git-rebase-*.png`).

### Step 3, generate in parallel

For N>1, launch all with `&` and `wait`:

```bash
# $ASSETS comes from Step 2
gen-image "<prompt 1>" --style diagram-alternative --no-copy -o "$ASSETS/<slug>-1.png" &
P1=$!
gen-image "<prompt 2>" --style diagram-alternative --no-copy -o "$ASSETS/<slug>-2.png" &
P2=$!
# ... up to N
wait $P1 $P2
ls -la "$ASSETS"/<slug>-*.png
```

Pass `--no-copy` on every agent-driven run (when the CLI has it), so a batch never overwrites the user's clipboard. Add `--model <id>` per image when the batch mixes text-heavy and text-free images.

Run in the background (e.g. with `run_in_background: true`) so you don't block on the Bash call. Each image takes roughly 5-40s depending on the model.

### Step 4, verify

**With `--json` (CLI ≥ 0.13.0)**, add `--json` to each run and send its stdout to a file. Progress text goes to stderr, so the file holds one object per image:

```bash
gen-image "<prompt 1>" --style diagram-alternative --no-copy --json \
  -o "$ASSETS/<slug>-1.png" > "$ASSETS/.<slug>-1.json" &
```

```json
{"output_path": "/abs/path/<slug>-1.png", "format": "jpeg", "bytes": 412883,
 "provider": "gemini", "model": "<id>", "size": "1024x1024", "quality": "standard",
 "estimated_cost_usd": 0.04, "link": "![[<slug>-1.png]]", "dry_run": false}
```

- An image succeeded when the run exited 0 and `bytes` is above 0. A failed run leaves the file empty and exits non-zero; retry it on its own.
- Build the links from `output_path`, not from the name you asked for: the CLI renames to `<slug>-1-1.png` when the file already existed.
- `format` is read from the saved bytes, so no `file` call is needed.
- Delete the `.json` files once the links are returned.

**Without `--json`**, check each file by hand. Gemini may return JPEG despite a `.png` extension. This is harmless (most renderers content-sniff). Check with:

```bash
stat -f '%z bytes  %N' <path>   # 0 bytes = failure (macOS); use `stat -c` on Linux
file <path>                     # should show JPEG or PNG (or Web/P for a .webp output)
```

Don't parse `ls -la` columns for byte counts, use `stat`.

### Step 5, return image links

Emit a code block the user can copy, in the configured `link_format`.

For `wikilink` (Obsidian):

```
![[<slug>-1.png]]
![[<slug>-2.png]]
```

For `markdown` (default):

```
![](assets/<slug>-1.png)
![](assets/<slug>-2.png)
```

For single images, embed the link inline in the response.

## Transcript Mode (segment → distill → generate)

When the input is a **transcript** rather than a single concept, generation is not one-shot. A transcript carries many distinct ideas, and the goal is one strong image per *idea worth showing*, not one image of "the transcript." This mode wraps the generation primitive above with two planning steps in front of it.

Handles either input shape:

- **Raw transcript**: plain text, no speaker labels.
- **Speaker-resolved transcript**: lines tagged with speakers/timestamps (e.g. `**[02:15] Host A:** ...`), as produced by an auto-podcast / diarization pipeline.

Speaker labels and timestamps are **navigation aids, not segment boundaries**. Strip them when reading for content. Topics are defined by *idea*, not by who is talking, so a topic routinely spans many speaker turns.

### Step T1, Segment into topics

Read the whole transcript, then partition it into **distinct, non-overlapping topics**:

- Each topic is one self-contained idea that would benefit from its *own* image.
- **Merge** scattered turns that circle the same idea into one topic.
- **Drop** pure banter, filler, intros/outros, and "mm-hmm" exchanges, they carry no visual.
- **Score** each topic for *visual density*, how concretely the idea can be shown:
  - **High**, depict immediately: a vivid metaphor, a 2- or 3-way contrast, a thought experiment, a concrete scene, a specific number/ratio.
  - **Medium**, depictable with one concrete handle: an abstract idea that has a single clear visual anchor.
  - **Low**, skip: transitions, restatements, meta-commentary, banter.

Produce a short ordered table (topic, timecode span if present, visual hook, density). This is the artifact the user reviews before any image is generated.

### Step T2, Distill each chosen topic

For each topic you will illustrate, extract the **single most salient frame**, not a summary of everything said:

| Field | What it captures |
|---|---|
| `core_message` | The one sentence the image must make land |
| `the_one_visual` | The concrete scene/metaphor that carries it |
| `labels[]` | Every word that must appear legibly (headers, captions, numbers) |

If a topic has no concrete visual after distillation, it was mis-ranked in T1, drop it rather than forcing a generic illustration.

### Step T3, Select and generate

- **Default: generate for every topic at the visual-density threshold (Medium or above), no fixed count.** The threshold, not a top-N cap, decides how many images you make, so a dense transcript yields many and a thin one yields few. Skip Low topics entirely.
- Because the count is open-ended, **state the topic count and rough cost before generating** when it clears 5 images (see Cost Awareness), and let the user move the bar: "only the strongest" / "High only" raises the threshold, `--top N` caps the count, "all topics" includes Low.
- Map each distilled topic to a template + style (the `gen-image` CLI ships templates tuned for this content, see the table below), then generate via the **Workflow → Step 3** primitive (parallel, verified).
- Return links in transcript order. If the transcript is a note, offer to embed each image above the section it illustrates (per the embedding rules in `references/prompt-patterns.md`).

### Topic shape → template/style

| Topic shape (common in interviews) | CLI template | Style |
|---|---|---|
| 3-point spectrum (fragile/robust/antifragile, low/mid/high) | `spectrum-triad` | `diagram-alternative` |
| One vivid central metaphor (crystal ball, Damocles' sword) | `metaphor-mapping` | `educational-cartoon` |
| "Imagine 100 people..." two-outcome thought experiment | `thought-experiment` | `diagram-alternative` |
| 2-way comparison (X vs Y, before/after) | (inline) split-panel | `diagram-alternative` |
| Step-by-step process / mechanism | (inline) process-flow | `manga-strip` |

These templates require the `gen-image` CLI **≥ 0.6.0**. Verify with `gen-image --list-templates`; if a template is absent, fall back to the inline prompt patterns in `references/prompt-patterns.md` with the same style. Run `gen-image --show-template <name>` to see each template's `--var` slots.

## Code Explainer Mode (code → memory/execution diagram)

When the input is a **source snippet** and the user wants to *see* how it runs, not a generic illustration, use the `code-execution-map` CLI template (≥ **0.7.0**). It renders two memory/hardware domains side by side and overlays numbered, arrowed steps mapping each key line to what it does and where data moves.

The two domains flex to whatever duality the code has:

| Code shape | `left_domain` | `right_domain` |
|---|---|---|
| GPU / CUDA / accelerator | Host , CPU + system RAM (stack frame + heap arrays) | Device , global memory + the grid→block→thread fabric |
| Plain C / systems | Stack , frames and locals | Heap , malloc'd objects |
| Client/server, producer/consumer | one side | the other side |

Read the snippet, then fill the slots from it (this is the skill's job, the user shouldn't have to):

```bash
gen-image --template code-execution-map \
  --var title="<what the program does, one line>" \
  --var language="<e.g. CUDA C>" \
  --var left_domain="<left duality + what hardware/region>" \
  --var left_contents="<the concrete objects there: stack scalars, heap arrays w/ sizes & values>" \
  --var right_domain="<right duality>" \
  --var right_contents="<concrete objects; for CUDA describe the grid of blocks of N threads, each thread's index formula>" \
  --var step_1="<line 1 → what it does, source→dest>" \
  --var step_2="..." --var step_3="..." --var step_4="..." --var step_5="..." \
  --size 1792x1024 --no-copy -o "$ASSETS/<slug>-execution-map.png"
```

- Use **landscape** (`--size 1792x1024`), the two-domain layout needs the width.
- This is a **text-heavy** image (labels, index math, array values), draw it with the text-heavy / Gemini pro-image model per **Model Selection** (`--model <id>` when that is not the active one).
- The 5 `step_N` slots are the per-line mapping. If the snippet's salient operations don't fit five, fold related lines into one step (allocate, copy-in, compute, copy-out, free is a common five).
- For the index math itself (the real "aha" of CUDA: `i = blockIdx.x*blockDim.x + threadIdx.x`), a **second, focused image** zooming on one block exploded into thread cells often lands better than cramming it into the map. Generate it as an inline `custom`-style prompt.

Requires `gen-image` CLI **≥ 0.7.0**; verify with `gen-image --list-templates`. If absent, fall back to the **Code Execution Map** inline pattern in `references/prompt-patterns.md`.

## Cost Awareness

If `[cost]` maps the active model id to a per-image price, use it for an exact total. The CLI's own `estimated_cost_usd` (in `--json` output) is a flat per-provider estimate, the same for every model of that provider, so prefer the `[cost]` map when it is set. Otherwise, image models charge per image (roughly $0.01-$0.04 each depending on model), so 10 images is on the order of a few tens of cents. Mention the rough total when batching 5 or more.

## Common Gotchas

- **`.png` extension on JPEG files**: the model returns JPEG; the filename is what the user asked for. Harmless for most renderers.
- **0-byte outputs**: the CLI may report success while the file is empty (transient API error or rate limit). Retry the failures individually.
- **Text comes out garbled**: the image was drawn by a model that is weak at text. Regenerate with `--model <text-heavy id>` (on a CLI older than 0.10.0, switch the global model with `gen-image --edit-config`).
- **A `.webp` output fails**: WebP needs `cwebp` on `PATH`; the CLI stops with the install command instead of writing a PNG under a `.webp` name. Install it, or save `.png`.
- **Parallel failures**: sometimes one of N fails silently. After `wait`, run `stat` on every output and retry any 0-byte files.
- **Config drift**: the user may have switched the default model earlier. Confirm with `--show-config` if results look wrong, and prefer `--model` over editing their config.

## Config Changes

A one-off model choice needs no config change: pass `--model <id>`. If the user asks to change the **default** model/provider:

1. Read `~/.config/gen-image/config.toml` (the CLI's own config)
2. Edit it with the `Edit` tool (not `sed`)
3. Confirm with `gen-image --show-config`

To change this skill's behavior (link format, output dirs, model map), edit the skill config file (`references/skill-config.md` documents every key).

## Related

- `references/skill-config.md`: the optional skill config schema (link format, output, models, cost, extended reference).
- `references/prompt-patterns.md`: reusable prompt templates, naming, and embedding rules.
