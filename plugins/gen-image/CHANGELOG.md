# Changelog

All notable changes to the gen-image plugin are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com); this plugin uses semantic versioning.

## [0.7.0]: 2026-12-09

### Added
- Verification through `--json` (CLI ≥ 0.13.0): each run reports the real
  output path, the format of the saved bytes and the byte count, so the skill
  no longer needs `stat` and `file`, and builds links from the path the CLI
  actually wrote. Older CLIs keep the manual check.
- A note that the CLI's `estimated_cost_usd` is a flat per-provider estimate.

## [0.6.1]: 2026-12-09

### Fixed
- The Prerequisites note said the CLI has no `--version` flag. It has one from
  0.12.0 on; the flag check stays, since it works on every CLI version.

## [0.6.0]: 2026-12-08

### Added
- **Per-run model selection**: the skill passes `--model <id>` (CLI ≥ 0.10.0)
  to draw one image with the model that fits it, leaving the user's default
  model alone. Older CLIs fall back to switching the global config.
- `--no-copy` (CLI ≥ 0.9.0) on every agent-driven run, so a batch never
  overwrites the clipboard.
- WebP output: a `.webp` output name saves WebP (CLI ≥ 0.8.0, needs `cwebp`).
- A capability check in Prerequisites (the CLI has no `--version` flag, so the
  skill greps `--help` for the flags it wants).
- The Gemini "flash-lite" class as the fastest, cheapest option.

### Fixed
- Removed the claim that the CLI has no per-call `--model` flag (SKILL.md and
  README).
- `marketplace.json` listed the plugin at 0.3.1 with a pre-Transcript-Mode
  description; it now matches `plugin.json`.

## [0.5.0]: 2026-06-30

### Added
- **Code Explainer Mode** in `SKILL.md`: turn a source snippet into a
  memory/execution diagram , where each value lives (host/device, stack/heap,
  the grid→block→thread fabric) and what each line does , via the
  `code-execution-map` first-class template in the `gen-image` CLI (≥ 0.7.0).
  Includes a two-domain slot-filling recipe, the landscape/text-heavy-model
  guidance, and the "second image for the index math" tip.
- A code-oriented prompt pattern (`Code Execution Map`) in
  `references/prompt-patterns.md` as the inline fallback when the CLI template
  is absent.

### Changed
- Skill description, trigger list, and README now cover code-snippet input.

## [0.4.0]: 2026-06-29

### Added
- **Transcript Mode** in `SKILL.md`: turn a transcript (raw or speaker-resolved,
  e.g. an auto-podcast) into a set of per-topic images via a segment → distill →
  generate pipeline. Segments by idea (not speaker), ranks topics by visual
  density, distills each to a single salient frame, and generates one image for
  every topic above a visual-density threshold (Medium or above), skipping
  transitions and banter, rather than one image per topic.
- Three transcript-oriented prompt patterns in `references/prompt-patterns.md`:
  spectrum-triad (3-point spectrum), metaphor-mapping (concept rendered as its
  metaphor with annotated callouts), and thought-experiment (two diverging
  outcomes). Each points at the matching first-class template in the `gen-image`
  CLI (≥ 0.6.0), with an inline fallback.

### Changed
- Skill description and trigger list now cover transcript/podcast input.
