# Changelog

All notable changes to the gen-image plugin are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com); this plugin uses semantic versioning.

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
