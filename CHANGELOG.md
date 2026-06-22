# Changelog

All notable changes to Recipe Machine are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Configurable host-facing port via `APP_PORT` in `.env` (defaults to `8000`).

### Changed
- Reinforced offline-first operation — no CDNs, external JS/CSS, or telemetry at
  request time once the corpus is indexed.

## [1.1.0] — 2026-05-22

The editor release: create, edit, and delete recipes from the browser without
ever leaving the markdown-as-source-of-truth model.

### Added
- **Web editor** with a form-based mode (live preview, drag-to-reorder ingredient
  rows via SortableJS, ingredient sub-groups, inline group naming) and a
  **raw-markdown mode** for power users, with round-trip toggling between them.
- **Create-new and delete flows** — `/recipes/new` derives a slug live as you
  type the title; deletes remove the underlying `.md` file.
- **Unparsed-line conversion UX** — lines the rules parser can't structure surface
  in a "Verify these" section with a one-click convert-to-structured action.
- **Concurrency awareness** — mtime polling warns when a recipe changed on disk
  underneath an open editor.
- `RecipeSerializer` with a full-corpus round-trip parity test, plus an incremental
  single-recipe reindex (`RecipeReindexer`) and an atomic, path-validated
  `RecipeFileWriter`.
- Parser support for the `up to` prefix and trailing-period units so LLM-derived
  ingredients round-trip cleanly.

### Changed
- Form-mode amounts accept unicode fractions (½) and mixed numbers (1½).
- Corpus-size expectations in the health check derive from a single baseline.
- Mobile editor polish: restored syntax cues, helper text, improved `Tab` handling.

### Fixed
- Empty Form → Raw → Form round-trip on `/recipes/new`.
- Raw-mode syntax shadow now repaints after a Form → Raw toggle.

## [1.0.0] — 2026-05-21

Initial release: a single-container web app that treats a directory of markdown
recipe files as canonical and SQLite as a rebuildable cache.

### Added
- **Markdown → SQLite indexer** with a standalone, fixture-tested recipe parser
  (frontmatter, ingredients, method, notes) and a corpus health-check command.
- **Browse & search** — category navigation and full-text search across titles,
  ingredients, method, and notes via SQLite **FTS5**.
- **Recipe scaling** — fraction- and count-noun-aware math, with the same
  formatter implemented in PHP and JS and held in lockstep by a parity test.
- **Shopping lists** — cross-recipe aggregation grouped by aisle, unit-class
  conversion, per-source notes, and a shareable URL.
- **Cooking mode** — distraction-free big-text view, tappable timer phrases that
  start countdowns (including cross-unit ranges), Wake Lock to keep the screen on,
  and a sessionStorage-backed step bookmark.
- **Cross-linking** — explicit `[[recipe-slug]]` references, auto-detection of bare
  titles in prose, a Jaccard-similarity "Similar recipes" section, and a `/recipes`
  index page that visualizes the whole cross-link graph.
- **Optional LLM ingredient fallback** — routes lines the rules parser can't handle
  through Claude Haiku at index time only, caches results permanently, and never
  phones home at request time.
- Self-hosted Fraunces + Inter fonts, Docker/Docker Compose deployment, and a
  Makefile of dev-workflow targets.

[Unreleased]: https://github.com/kbennett2000/recipe-machine/compare/v1.1...HEAD
[1.1.0]: https://github.com/kbennett2000/recipe-machine/compare/v1.0...v1.1
[1.0.0]: https://github.com/kbennett2000/recipe-machine/releases/tag/v1.0
