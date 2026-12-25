# Changelog

All notable changes to AEGIS are documented in this file.

## [Unreleased]

## [0.17.0] - 2026-12-25

### Added

- Evaluate the adoption survey and close phases, and a four-session chain that
  adopts two components one per session (`02_Tools/evaluate_aegis_adoption.py`).
- Note in the Log and on stdout when `advance` leaves a stage in checkpoint
  mode with no `pause` recorded for it; the transition still happens.

### Changed

- Keep a `changed`, `evidence` or `issues` value within the stage it was
  recorded for. The next stage shows it once more, marked with its stage as in
  `(design) note written`, so a stop right after `advance` still reports it;
  an older value is dropped.
- Write UTF-8 to a pipe or a file on every platform; a console keeps its own
  encoding.
- Start a new configuration with `[layout] docs = ["README.md", "docs/"]`, so a
  README update is not reported as `outside-layout`.
- Count only files and lines outside `.agentic/` on the delivery report's diff
  line.
- Tick the Done checklist before `report` in the validate card, and drop the
  `report appended` item, so the delivery report can show a complete checklist.
- Name the coverage table header in the specify card and `###` headings in the
  design card.
- Finish a skipped design like any other stage in the design card: in
  checkpoint mode it pauses for the user before `advance --skipped`.
- Say in the diagram card that autopilot writes the file name
  `diagram_TASK-<id>.md` in `--changed`, and that an explicit stop at design
  does not select the checkpoint presentation.

### Fixed

- Find a journal section by its exact heading: a Design heading such as
  `## State machine` or `## Log format` took the writes of `pause` and `log`.
- Put a space after the `Specification compliance:` and
  `Implementation quality:` summary labels.
- Correct the CLI reference: a command stopped by its time limit exits 124
  under `test` only, a requirement scaffold has no acceptance-criteria field,
  and redirected output is UTF-8 that a shell may still re-encode.
- Document a lint command that passes on a clean checkout,
  `python -m ruff check template tests`.

Older releases are in [CHANGELOG-archive.md](CHANGELOG-archive.md).
