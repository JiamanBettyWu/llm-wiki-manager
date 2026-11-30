# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- **`AGENTS.md` is now the schema filename; `CLAUDE.md` becomes a stub that imports it.** `AGENTS.md` is the vendor-neutral name coding agents converge on, so Claude Code, Codex and others read one file instead of each re-rendering the schema under its own name. `init_wiki.py` writes `AGENTS.md` plus a `CLAUDE.md` containing an `@AGENTS.md` import line.
- `assets/templates/wiki-CLAUDE.md.tmpl` renamed to `wiki-AGENTS.md.tmpl` (`init_wiki.py` falls back to the old name if only that is present).

### Added
- **Audit mode** (`references/audit-workflow.md`, `scripts/audit_measure.py`): the process for turning a source page that has outgrown its source — a lecture page carrying every instructor slip, prediction and tally alongside the teaching — back into a *map*: measure against healthy siblings, triage errata by whether a reader who believed them would get the material wrong, move the audit trail to a per-module threads note, grep and repoint inbound heading anchors, rewrite the page as a bulleted map with concept-page pointers and review questions, trim the concept page, bookkeep. Distilled from three conversions (10.9k → 1k, 22.9k → 1.4k, 12.6k → 2k words). The wiki's own `AGENTS.md` owns the budgets and page shape; this mode owns the process.
- Lint check **"Pages over their length budget"** (quality tier): a source page whose frontmatter lists several `lectures:` is measured in body words per lecture (`--max-words-per-lecture`, default 400); a page under `concepts/` in body words (`--concept-max-words`, default 2000). A lecture page is a *map* of its lectures and a concept page is what a reader reviews from; past the budget a page has stopped compressing its source and the reader goes back to the video. Motivated by three lecture pages that had grown to 2–4× their lectures' watch time without any existing check firing. Fenced code blocks are not counted.
- Lint check **"Two schema files"** (quality tier): fires when `AGENTS.md` and `CLAUDE.md` both exist and `CLAUDE.md` does not import `AGENTS.md` — i.e. two schemas that will drift apart.
- Lint check **"Timestamp citations pointing at the wrong cue"** (quality tier): for pages citing a `.srt`/`.vtt` transcript by timestamp, verifies that each quote's **first word** falls in the cue the citation names. Catches the failure where a memorable phrase from the middle of a quote is used to locate the cue and the quote is then written out from an earlier sentence — the citation stays a syntactically valid timestamp, so proofreading never catches it. Transcripts are resolved from a page's `raw:` frontmatter, and from a `lectures:` list of `L<n> · <Video title>` entries for a page accumulating several videos; a citation names its lecture explicitly (`L3 @ 04:12`), by its enclosing `## L3 · …` section, or implicitly on a single-transcript page. Findings are sorted worst-first by drift. Two multi-quote citation shapes are accepted rather than reported: a **range** (`@ 08:28–09:15`) covering several quotes, where any quote starting inside the span is correct; and a **comma-separated list** (`@ 07:38, 08:56`) giving one timestamp per quote, where any of them may be this quote's. Repeated phrasing is accepted rather than reported: if a quote's opening words occur at several points, any of those cues passes. Pages with no resolvable transcript are skipped.
- Lint check **"`raw:` frontmatter pointing at nothing"** (quality tier): a page's `raw:` pointer that resolves to no file. `raw:` is a relative path, so moving a page one level deeper — grouping a series into a subfolder — invalidates it unless the `../` count is bumped; nothing normally reads `raw:`, so a stale one goes unnoticed. Reports the corrected path where the target can be identified by re-anchoring on the `raw/` segment.
- Lint check **"Paths in the schema file that have moved"** (quality tier): every backticked absolute path in the schema file (`AGENTS.md`, or `CLAUDE.md` on a legacy wiki) must exist. The schema names script and tool locations in prose and nothing validates them, so when one moves the file goes on asserting the old location — quietly, because a move usually leaves a symlink behind and every documented command keeps working while the documented path is wrong. A path that resolves *only* by traversing a symlink is reported too, but only when the real location is named nowhere in the schema file: naming the real target beside the convenience path clears it, while naming merely an ancestor does not, since an ancestor doesn't say where the thing is. Paths inside fenced code blocks are exempt (command examples, templates), as are spans containing `<`, `>`, `*` or `…`, which are treated as placeholders. Note that the symlink case needs `realpath` rather than an `is_symlink` test, since the link is often an interior component of the path (`.../linked-dir/scripts/`). Relative markdown links in the schema file are checked too, resolved against its own directory: a schema split across several files (`AGENTS.md` linking `docs/*.md`) hangs together on those links, nothing else in the wiki reads them, and renaming a linked file leaves a link that still looks right. External URLs, in-page anchors and absolute paths are skipped.

- Timestamp citations may carry a **module label**, `M4 L3 @ 05:28`. Before, the `M4` stopped the citation pattern from matching at all, so a labelled citation was skipped silently — the natural way to write a concept page that quotes two modules of one course side by side was the one form the check could not see. The label narrows the candidate transcripts to pages whose `module:` frontmatter matches: the citing page, then the pages it links, then any page in the wiki. An explicit `[[slug]]` still wins, and the quote's words still pick among the candidates.
- Lint check **"Broken heading anchors"** (quality tier; formerly "Broken in-page anchors"): now checks cross-page heading links `[[page#Section]]` as well as same-page `[[#Section]]`. The dangling-link check reads only a link's page part, so a renamed heading on another page left every link into it looking correct while navigating nowhere — the failure mode of hub pages built from links into other pages' sections. Block references (`#^id`), attachment links and links to missing pages are skipped; a nested `a#b#c` link compares its last segment.

- **Concept-page word budget skips link-list sections** (`--concept-skip-sections`, default `Related,Related concepts,Sources,See also`). A concept page's `## Related` and `## Sources` lists are navigation rather than reading, and they grow with every source that cites the page — so a page could creep over `--concept-max-words` without its readable body getting any longer. Each named `## ` section is dropped from heading to the next `## ` (or end of file), matched case-insensitively; the report header names the skipped sections. Source-page budgets are unchanged.

- **Audit mode, step 7: trim a concept page by moving, not deleting.** Each section is sorted into *covered elsewhere → one-line pointer*, *unique and belongs here → compress*, or *unique and big enough → new sibling concept page*, and the trimmed page becomes a hub. A deletion-only trim lost summaries that existed nowhere else in the wiki. The audit layer (notation, tallies, re-narrated sources) is still cut.

- **Audit mode, step 7: check the answers after a trim.** For each review question linking into the trimmed page, confirm its answer survived the cut; grep for prose that names removed content; reread every shortened claim for widened scope or a dropped attribution. Lint checks that anchors exist, not that their content still answers anything.

- **The schema-path check reads a split schema.** `check_schema_paths` now also checks the markdown files the schema file links to by relative path (one level, inside the wiki root, outside `wiki/` and `raw/`): their backticked absolute paths and their own relative links. Moving a rule from `AGENTS.md` into `docs/` used to take its paths out of the check. Each finding names its file; a real path named in any of these files clears a symlink named in another; links inside inline code are skipped as examples.

- **Review mode** (`references/review-workflow.md`): a code-review pass for wiki pages. A fresh, read-only reviewer with no conversation context checks each claim in scope against its source at the cited location, against nine failure types (claim stronger than its source, lost attribution, unsourced and unlabelled, labelled-unverified, citation that doesn't support, premature absence, a source's error repeated, conflict with another page, arithmetic). It returns findings with a verdict and a severity (blocking / fix / nit); the writer answers each one (fixed, declined with reason, or raised with the user) and records `reviewed` and `reviewed-commit` in frontmatter so the next review covers only the diff. The wiki's schema owns the policy (which pages, when, what the writer may fix alone, how far verification goes). `append_log.py` accepts the `review` action.

### Changed
- **Audit mode is now Trim mode** (`references/audit-workflow.md` → `references/trim-workflow.md`). The source-page-to-map conversion steps (measure against siblings, errata triage, threads note, map writing) are removed: they were a one-time rescue for pages that had outgrown their sources, and the target page shapes belong in a wiki's schema. What remains is the recurring part: measure with lint, grep inbound anchors before renaming a heading, trim a concept page by moving rather than deleting (with the after-cut answer check), re-compress a source page to the schema's shape, bookkeep.

### Removed
- `scripts/audit_measure.py` — it measured lecture pages for the map conversion, which Trim mode no longer performs. Lint's *Pages over their length budget* is the measurement that remains.

### Fixed
- **`update_index.py` no longer reports a page as indexed twice when another entry merely mentions it.** The one-page-one-entry warning matched the page's link anywhere in another category's lines, so a source entry whose summary said "see [[concept]]" was reported as a duplicate entry for that concept. It now compares only each entry's head link (`- [Title](path)` or `- [[slug]]`), which is the page the entry is *for*.

### Backward compatibility
- **Existing `CLAUDE.md`-only wikis are unaffected.** `lint_wiki.py` and `migrate_wiki.py` prefer `AGENTS.md` and fall back to `CLAUDE.md` for reading and for the `schema_version` stamp; `init_wiki.py` will not drop an `AGENTS.md` beside a real `CLAUDE.md` schema.

## [1.4.0] - 2026-06-10

### Added
- `scripts/migrate_wiki.py` — schema upgrade tool (v1 → v2): deduplicates `index.md`, moves dated changelog blocks from `hot.md` into `log.md`, stamps `schema_version` in the wiki's `CLAUDE.md`. Dry-run by default, applies with `--apply`. Idempotent.
- `references/migrate-workflow.md` — full migrate workflow documentation.
- Lint expansion: broken-link detection for markdown and `[[wiki-link]]` formats, duplicate index entries, hot.md bloat, tag hygiene (single-use tags, over-tagged pages), ambiguous wiki-link slugs, log gaps, and schema-version drift.
- Schema version check (Step 0) in every operating mode — offers migration when the wiki is behind the expected schema.

### Changed
- Template revisions for clearer `hot.md` structure (changelog history now lives in `log.md`).
- Lint thresholds configurable via `--stub-words`, `--log-gap-days`, `--hot-max-words`, `--max-tags`.

### Fixed
- README counts corrected (5 scripts, 11 reference docs); `migrate_wiki.py` added to the script table in both READMEs.
- `lint_wiki.py`: script directory is put on `sys.path` so the `migrate_wiki` import works when invoked from any cwd; frontmatter parser exception handling narrowed.
- `migrate_wiki.py`: the `hot.md` → `log.md` move now verifies the full block content on disk before deleting from `hot.md`.

## [1.3.0] - 2026-05-31

### Added
- Turkish README (`README.tr.md`).

### Changed
- Restructured main `README.md`.
- Removed outdated related-projects section from README.

## [1.2.1] - 2026-05-21

### Added
- CI: auto-release workflow on SKILL.md version bump (`.github/workflows/release.yml`).

## [1.2.0] - 2026-05-21

### Added
- `hot.md` hot cache — most recently ingested sources and active references.
- Obsidian wiki-link (`[[...]]`) support in lint and index handling.

### Changed
- Script improvements: flexible log/index path detection in both `wiki/` and root layouts.

## [1.1.0] - 2026-05-07

### Added
- Multi-wiki routing with safeguards — routes writes between a project wiki and a global wiki via the `External Wiki:` declaration in the project `CLAUDE.md`.
- `references/multi-wiki-routing.md` with four canonical scenarios.
- Discoverability improvements (release badge, installation instructions).

## [1.0.0] - 2026-05-07

### Added
- Initial release: Bootstrap, Ingest, Query, Update, Lint, Schema-evolve, and Teach modes.
- Scripts: `init_wiki.py`, `append_log.py`, `update_index.py`, `lint_wiki.py` (Python stdlib only, idempotent).
- 8 page templates and core reference documentation.

[1.4.0]: https://github.com/sametbrr/llm-wiki-manager/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/sametbrr/llm-wiki-manager/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/sametbrr/llm-wiki-manager/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/sametbrr/llm-wiki-manager/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/sametbrr/llm-wiki-manager/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/sametbrr/llm-wiki-manager/releases/tag/v1.0.0
