# Changelog

Changes of this edition (`UNOFFICIAL`) compared to the original FastMachines.

## 2026-12-12

### Fixed
- Shift-clicking an item from the inventory into a fast machine no longer merges it into the recipe preview
  items. It now only goes into the input slots (this also applies to the Bedrock machines).

## 2026-12-08

### Changed
- Jars are named `SF_<plugin>` (including the plain jar), so the shaded jar replaces the plain one.

## 2026-12-03

### Changed
- README links to the mybezo Slimefun edition.

## 2026-12-02

### Changed
- The default energy capacity of the fast machines is raised from 1024 to 4096.
- CI uploads the shaded jar.

## 2026-11-28

### Fixed
- `ItemWrapper` hash matches the patched UNOFFICIAL jar.
- `ItemWrapper` tests no longer fail when no plugin is loaded.

## 2026-11-21

### Added
- Bedrock-friendly fast machines (craft buttons with fixed amounts and a layout that works on Geyser/Floodgate).

### Fixed
- `ItemWrapper` hash for Slimefun items whose meta was re-serialized.

### Changed
- MockBukkit 4.116.3 for the Paper 1.21.11 tests.
- Build workflow runs on JDK 21 and on this branch.
