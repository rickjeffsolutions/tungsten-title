# CHANGELOG

All notable changes to TungstenTitle are documented here.

---

## [2.4.1] - 2026-04-18

- Fixed a nasty edge case where overlapping lithium claims in Nevada would cause the conflict graph resolver to produce circular ownership loops instead of flagging them as contested (#1337)
- Deed scan ingestion now handles the specific flavor of blurry thermal-fax output that Elko County apparently still uses for everything
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Added multi-jurisdiction conflict tracking so a single mineral parcel can be actively tied to proceedings in up to five courts simultaneously — this was the whole reason #892 was open for eight months
- Title opinion export now includes a confidence tier (Clear / Clouded / Do Not Sign) based on chain-of-title gap scoring; lawyers have been asking for this since basically forever
- Improved rare earth parcel boundary reconciliation when historical deeds use metes-and-bounds descriptions that reference landmarks that no longer exist
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Patched the deed date parser to stop misreading two-digit years from 1890s mining claims as 1990s — this was silently corrupting ownership chain order in a way that was very hard to notice (#441)
- Conflict graph now correctly handles the case where the same grantor appears under three different name spellings across a single chain (extremely common in pre-1920 tungsten records)

---

## [2.2.0] - 2025-07-29

- First real pass at automated cross-jurisdictional record linking — ingests deed scans from separate county systems and attempts to stitch parcels that were split or merged across recorder offices
- Added a raw document viewer so you can pull up the actual scan next to the parsed chain output without leaving the app; turned out people really did not trust the parser until they could see it side by side
- Significantly reduced false-positive contested flags on rare earth claims that share a boundary but have no actual ownership overlap
- Minor fixes