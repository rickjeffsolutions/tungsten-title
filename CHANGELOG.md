# CHANGELOG — TungstenTitle

All notable changes to this project will be documented in this file.
Format loosely follows Keep a Changelog. Loosely. Don't @ me.

---

## [0.9.4] — 2026-06-14

### Fixed

- **Conflict graph resolution** — finally fixed the cycle detection bug that Priya flagged back in April (#TR-1182). The DFS traversal was not resetting visited state between subgraph passes, so you'd get false positives on any title chain longer than ~40 nodes. Хорошо что нашли это до релиза honestly
- Conflict graph: edge case where two simultaneous lien holders with identical recording timestamps were being collapsed into one node. They are NOT the same node. They never were. (#TR-1201)
- Fixed priority inversion in `resolveEncumbranceOrder()` — was sorting ascending when it needed descending. This was wrong for like... six weeks? सब ठीक है अब at least
- **OCR pipeline** — accuracy on scanned deeds pre-1970 improved significantly after switching the binarization threshold from 0.5 to 0.38 (calibrated against the Harris County test set, ~2300 docs, see `benchmarks/ocr_harris_2026q1.csv`)
- OCR: stopped stripping em-dashes from legal descriptions. Turns out "N—E corner" is meaningful. Who knew. (#TR-1188 — blocked since March 22, finally unblocked when Seb sent the correct regex)
- Tesseract config was ignoring the custom `tung_legal.traineddata` model we spent two weeks on. The path was wrong. One character off. я не буду говорить кто виноват
- **Jurisdiction mapper** — Montana and Wyoming edge cases where county boundaries changed post-2003 were falling through to the default handler and returning null FIPS codes. Fixed by adding the 2003–2019 boundary transition table (#TR-1155, #TR-1156)
- Jurisdiction mapper: Puerto Rico municipalities were mapping to wrong state code intermittently. Something about the unicode normalization on Spanish place names with tildes. Fixed, tested, moving on
- Fixed a crash in `mapJurisdiction()` when input string had a trailing newline. Trivial fix. Should have caught this in review. ugh

### Improved

- Conflict graph resolution is now ~30% faster on dense graphs (>200 nodes) thanks to adjacency list rewrite — Dmitri suggested this in the code review, he was right, I should have listened sooner
- OCR pipeline now retries with deskew correction if confidence score < 0.72 on first pass. Catches a lot of the rotated scan garbage we keep getting from the Chicago batch (#TR-1177)
- Added better logging throughout `JurisdictionMapper` — you can now actually tell where it fails instead of getting a generic `mapping_error` with no context. बहुत जरूरी था यह

### Changed

- `ConflictGraph.serialize()` output format has a new `meta.schema_version` field (currently `"2"`) so downstream tools can detect the old format. Old format still deserializable, we're not monsters
- Bumped `pillow` to 10.4.1 because of the CVE. Didn't break anything as far as I can tell

### Notes

<!-- TODO: ask Dmitri if the graph serialization change needs a migration script for anything older than 0.8.x -->
<!-- verified on staging 2026-06-13 23:47 — ran full title search suite, 0 regressions, 3 new passes -->

---

## [0.9.3] — 2026-05-02

### Fixed

- Null pointer in `OcrPipeline.extractGrantorName()` when PDF had no text layer at all (#TR-1144)
- Jurisdiction mapper returning stale cache entries after config reload (race condition, not fun, #TR-1139)
- Recording date parser choked on dates formatted as `MM-DD-YY` (two-digit year). We now assume >50 = 1900s, <=50 = 2000s. Hacky but correct 99.8% of the time

### Improved

- OCR batch processing throughput up ~15% after removing redundant image clone step

---

## [0.9.2] — 2026-03-28

### Fixed

- Critical: conflict graph was dropping subordination agreements entirely (#TR-1101). Regression from 0.9.1 refactor
- Fixed memory leak in long-running title search jobs — graph objects weren't being released after export (#TR-1098)

### Changed

- `GraphExporter` now writes to a temp file then renames atomically. Should prevent the half-written output files Kenji kept reporting

---

## [0.9.1] — 2026-02-11

### Fixed

- OCR pipeline crash on zero-byte input files (#TR-1072)
- Conflict graph serialization was silently truncating notes fields longer than 512 chars. Limit raised to 4096, still a limit but a reasonable one

### Added

- `--dry-run` flag for `tungsten-resolve` CLI — runs full analysis without writing output, useful for testing (#TR-1065 — feature request from the Dallas team)

---

## [0.9.0] — 2026-01-19

### Added

- Initial conflict graph resolution engine (`ConflictGraph`, `ConflictResolver`, `GraphExporter`)
- OCR pipeline v1 with Tesseract backend and custom legal doc model
- Jurisdiction mapper supporting all 50 US states + DC + PR + VI
- Title chain builder with support for up to 150 years of history

### Notes

This is the "we think it mostly works" release. Do not use in production without talking to me first.