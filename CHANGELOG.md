# Changelog

Notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versioning follows
[Semantic Versioning](https://semver.org/). While the version is 0.x, a breaking change
bumps the minor version.

## [Unreleased]

## [0.16.0] - 2026-12-13

### Added

- A block instance that is a multiple insert (`InsertEntity::array`) carries `grid` in `blocks.json`:
  `columns`, `rows`, `column_spacing`, `row_spacing`. Its block is drawn in every cell, so the picture and
  the instance's `bbox` cover them all; a text inside the block is listed once, at the first cell.
  Needs the `iron-render-cad` and `uncad-model` releases that draw and carry the grid.

### Changed

- **Output change:** the package's images are drawn by `iron-render-cad` 0.17.0, so they change with its
  output: a block reference clipped to a boundary is cut to it where the renderer applies the clip, and on
  the light paper a pen color with less than 3:1 contrast against white is drawn darker, its hue kept.

- Built on `iron-render-cad` 0.17.0, `uncad-model` 0.13.0 and `undxf` 0.12.0.

### Security

- Requires `serde_json` 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659) and `serde` 1.0.230
  (1.0.229 is yanked).

## [0.15.0] - 2026-11-05

### Changed

- **Breaking:** entity reference IDs in `report.json` and the sheet records are decimal strings, as they
  already were in the record files: the dropped and excluded entities' `id`, the hidden list's `ids`,
  `unresolved_block_refs`, `undefined_arcs`, `edgeless`, and a sheet viewport's `id` (the public
  `Excluded::id` and `SheetViewport::id` are `EntityId` instead of `u64`). Built on `uncad-model`'s
  change of IDs to strings.

- Built on `iron-render-cad` 0.16.0, `uncad-model` 0.12.0 and `undxf` 0.11.0.

## [0.14.0] - 2026-11-02

### Added

- The package documentation notes that a request carrying many images can meet a stricter per-image size limit than the profile's
  sizes assume, and says to send the overview and the tiles the question needs.

### Changed

- Built on `iron-render-cad` 0.15.0, `uncad-model` 0.11.0 and `undxf` 0.10.0. The model's types are part of this
  crate's interface, so a program that uses this crate with `uncad-model` moves both to the new version together.

### Fixed

- **Breaking in what it answers:** a dimension record's `delta` is now the stored measurement minus the points'
  length *scaled by the style's length factor* (`dimlfac`), the way the label is. A file stores the number its
  label shows, so a dimension drawn in inches under a style that shows millimetres (`dimlfac` 25.4) stores 3048
  for points 120 apart, and its `delta` was reported as 2928 -- a disagreement the drawing does not have. Such a
  dimension now has a `delta` of 0, and one whose stored number is off by more than the factor still reports the
  difference. An angle is not scaled. `measurement_from_points` stays the unscaled length of the points.

## [0.13.0] - 2026-10-30

### Changed

- Built on `iron-render-cad` 0.14.0.

## [0.12.0] - 2026-10-30

### Changed

- Built on `iron-render-cad` 0.13.0, `uncad-model` 0.10.0 and `undxf` 0.9.0.

## [0.11.0] - 2026-10-27

### Changed

- Built on `iron-render-cad` 0.12.0.

## [0.10.0] - 2026-10-22

### Added

- `report.json` lists `edgeless`: the 3DSOLIDs, REGIONs and meshes the overview could not draw because they have no edge (a whole torus or sphere, an empty body), by reference ID. Such a body was counted as an unsupported type before.

### Changed

- Built on `iron-render-cad` 0.11.0 and `undxf` 0.8.1.

### Fixed

- A sheet whose layout states no paper unit reports `units: "du"`, as a drawing that states no unit does, instead of `mm`. The renderer no longer sizes such a sheet -- or one in pixels -- from its plot settings either, so without usable limits its `rect_source` is `entities`, not `paper_size`.

## [0.9.0] - 2026-10-07

### Changed

- Built on `iron-render-cad` 0.10.0, `uncad-model` 0.9.0 and `undxf` 0.8.0.

## [0.8.0] - 2026-10-07

### Changed

- Built on `iron-render-cad` 0.9.0, `uncad-model` 0.8.0 and `undxf` 0.7.0.

## [0.7.0] - 2026-10-07

### Changed

- Built on `iron-render-cad` 0.8.0, `uncad-model` 0.7.0 and `undxf` 0.6.0.

## [0.6.0] - 2026-10-07

### Changed

- Built on `uncad-model` 0.6.0.
- Built on `iron-render-cad` 0.7.0 and `undxf` 0.5.0.

## [0.5.0] - 2026-10-05

### Added

- A table (ACAD_TABLE) is a block instance in `blocks.json`: the block reference that draws it,
  with the same placement fields and `table` in place of `attribs` -- its `rows`, `columns` and
  `cells`, every cell with text by `row` and `column`, readable `text`, `raw` text when that
  differs, and the `span` it covers. When the reader did not read the cells, the counts and cells
  are `null` with a `why`, so unknown contents do not read as an empty table. Each cell's text is
  indexed in `strings.json` to the table's record, and the table is listed among its block's
  instances in `drawing.json`. A table had no record of its own before; the texts its block draws
  were, and still are, text records under its ID.

### Changed

- Built on `uncad-model` 0.5.0, `iron-render-cad` 0.6.0 and `undxf` 0.4.0.

## [0.4.0] - 2026-10-04

### Added

- The text a MULTILEADER points out is a text record (`kind` `MULTILEADER`, under the
  multileader's ID), placed where the picture draws it -- the picture draws a multileader's text
  now, and every text it draws has its record.

### Changed

- Built on `uncad-model` 0.4.0 (a multileader's line type and content; the header's drawing
  identifiers) and `iron-render-cad` 0.5.0, so a package draws and records what a multileader
  points out.

## [0.3.0] - 2026-10-02

### Changed

- **Breaking:** built on `iron-render-cad` 0.4.0, whose `Fonts` and `Crop` this crate's API
  hands through (`ExportOptions::fonts`, `fonts::bundled`, `frame::renderer_crop`). Upgrade
  them together. The package is drawn on the renderer's light page, so its files are unchanged.

## [0.2.0] - 2026-10-02

### Changed

- **Breaking:** the package's units are the ones the drawing's model states
  (`CadDatabase::header`, from `uncad-model`), with or without a `Header` handed in.
  `Header::insunits` and `Header::units` are gone; an `insunits` key in a header's JSON is
  kept in `Header::other` and written back to `drawing.json` unchanged, as any other variable.
- Built on `uncad-model` 0.3.0 and `iron-render-cad` 0.3.0: a multileader's lines are drawn
  on to their leader roots in the overview and tiles.

## [0.1.0] - 2026-09-29

### Added

- Initial release. `export_package` writes an
  [uncad-model](https://github.com/iyulab/uncad-model) drawing as a directory an LLM or a
  vision model can read, its images drawn by [iron-render-cad](https://github.com/iyulab/iron-render-cad).
- The package holds an overview image sized to a patch budget, a pyramid of overlapping tiles
  with JSON sidecars, one image per paper layout, and records of texts, dimensions, geometry,
  regions and block instances with the exact numbers a picture cannot give, each pointing at its pixels.
- A string index maps normalized strings (Unicode NFKC, case and spacing folded) to records.
  The same drawing and options give the same bytes; the format is in `docs/PACKAGE.md`.
