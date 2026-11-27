# Flint patches

This branch is Blitz 0.3.0-beta.6 with the fixes below, used by an HTML email renderer. Each is a separate commit; they are rebased onto new Blitz releases and dropped as upstream fixes them.

Each change is marked `[flint]` in the source. To take a new Blitz release:
`git fetch upstream --tags && git rebase <new-tag>`, resolve conflicts, then run the
consumer's tests and render corpus against the result.

## Changes

1. **Anonymous table cells** (`src/layout/table.rs`, `collect_table_cells`). A box inside a
   table that isn't table-internal (`display: block`, `flex`, `grid`, `table`, e.g. the very
   common `td.container { display: block }` in mail templates) was skipped, so it and
   everything in it got no layout at all. It is now laid out as its own anonymous cell,
   in an anonymous row unless its parent is a row (CSS 2.1 §17.2.1), keeping its own sizes
   and margins.
2. **Table height is a minimum** (`src/layout/table.rs`, `build_table_context`). A table's
   `height` was a fixed size, so `height: 100%` against a short containing block (mail sets
   `html, body { height: 100% }`, and the body is first laid out in a 1px viewport) cut the
   table off and everything in it was clipped away. It is now the table's min-height, as
   in CSS 2.1 §17.5.3.
3. **Percentage table heights are ignored** (same place). Inside an auto-height cell a
   percentage height doesn't resolve in browsers; resolving it against the stretched cell
   made every nested `height="100%"` table as tall as its row, stacking into thousands of
   px of empty space.
4. **Line height quirk** (`src/document.rs` `LineHeightQuirk` + `set_line_height_quirk`,
   `src/layout/inline/build.rs`). Blitz lays everything out in standards mode. In quirks
   mode a block's strut only counts when it holds text (or a `<br>`) directly; in
   limited-quirks mode a line of nothing but images has no strut, so sliced images in table
   cells meet without gaps (<https://quirks.spec.whatwg.org/#the-line-height-calculation-quirk>).
   The embedder picks the mode; flint-html derives it from the doctype.
5. **Legacy colours** (`src/stylo/presentational_hints.rs`). `bgcolor` used its own parser,
   which read `#fff` as `#0f0f0f` (white cards turned black) and dropped values without a
   `#`; it now uses Stylo's legacy colour parser (`#fff`, `fff`, `white`, `0046be`). The
   same parser now maps `<font color>` and `<body text>`, which weren't mapped at all.
6. **Image aspect ratio from attributes** (same file, plus `src/layout/replaced.rs` and
   `src/layout/mod.rs`). `<img width height>` maps to `aspect-ratio: auto w / h` as in
   browsers, so `height: auto` keeps the image's shape before or without loading. The
   `auto` part is honoured in replaced layout: a loaded image's own ratio wins.
7. **`table[align=center]` centres the table** (`assets/default.css`), with auto inline
   margins as in the HTML spec's rendering section; `align` matches case-insensitively.
8. **Cell height is a minimum** (`stylo_taffy/src/wrapper.rs` `StyleFlags::IS_TABLE_CELL`,
   set in `src/node/node.rs`; `src/layout/table.rs`). A cell's `height` grows to fit its
   content instead of letting it spill over the next row; a percentage cell height is
   dropped. Min/max sizes don't apply to cells either (`max-width` on a `td` is ignored).
9. **A hidden box doesn't split a line** (`src/layout/construct.rs`). A `display: none`
   element between two runs of text in a block with block children closed their anonymous
   block, putting the runs on separate lines.
10. **Collapsed borders as separate borders** (`src/layout/table.rs`). The collapsing model
    was a uniform grid from the first cell's border; single-side cell borders vanished or
    doubled and the table's border was lost. A collapsed table is now laid out and painted
    as `separate` with zero spacing: cells and table draw their own borders. Remaining gap:
    where two neighbours both set a border on a shared edge, both show (no conflict
    resolution yet).
11. **Over-full percentage columns** (`src/layout/table.rs`, fixed layout). Columns whose
    percentages add up to more than 100% are scaled to share the table, as browsers do.
12. **Anonymous cells, continued** (`src/layout/table.rs`). Construction damage is no longer
    cleared on a row group's children, so a non-row child (`tr { display: block }` from a
    mobile stylesheet) keeps its subtree. Consecutive block-level non-cell boxes in a row
    stack (each in a row of its own; exact for mobile `td { display: block }` rows, where
    browsers share one anonymous cell). An inline-level box made of cells (`tr { display:
    inline-block }` icon rows) is laid out as a row. Cells outside any row
    (`display: table-cell` boxes straight in a `display: table`) share one anonymous row;
    they were numbered row 0 and their widths ignored.
13. **Auto table layout column widths** (`src/layout/table.rs`, `build_table_context`). A
    column's length width is its preferred width, `minmax(min-content, W)`, not a fixed track;
    percentage widths are honoured as `minmax(min-content, p%)` (scaled when over 100%); and
    in a table of definite width with no auto column the surplus goes to the length columns
    in proportion (`fr(W)`). A table's `max-height` is ignored, as for cells.
14. **Cells don't impose their width on their content** (`stylo_taffy/src/wrapper.rs`). The
    cell width has sized the column; inside, the cell fills it, so a `width: 100%` image in
    a `td style="width:600px"` no longer makes a narrower column 600px wide.
15. **Compressible replaced boxes** (`src/layout/replaced.rs`). A replaced box with a
    percentage width or max-width contributes zero min-content width, also when measured
    in content-size mode.
16. **`img[align=left|right]` floats** (`assets/default.css`), as in the HTML spec.
17. **Replaced min/max with a specified size** (`src/layout/replaced.rs`). The
    ratio-keeping min/max table (CSS 2.1 §10.4) ran even when width or height was set, so
    a `min-width: 600px; height: 0` spacer became 600x600 and `width: 600px; max-height:
    150px` 150x150. A specified axis is now clamped on its own and an auto axis follows it.
18. **Percentage table heights** (`src/layout/table.rs`): kept, as a min-height, when the
    table's parent has a fixed height (where they resolve); dropped otherwise (see 3).

## Upstream status

Patches here that upstream PRs or issues cover (drop each patch once its fix lands):

| Patch | Upstream |
|---|---|
| 1, 12 anonymous cells, `tr { display: block }`, orphan rows | DioxusLabs/blitz#781, #783, #786 (issue #1430) |
| 2 table height is a minimum; table `max-height` | #1810 |
| 3, 18 percentage table heights | fixed on main as of c3b584e |
| 4 quirks-mode line height | issue #1812 |
| 5 legacy colours | #1344 |
| 6 image ratio from `width`/`height` attributes | #393, #1250 |
| 7 `table[align=center]` | #1809 |
| 8 cell height is a minimum, `max-width` ignored on cells | #1481 (issue #1431) |
| 9 a hidden box doesn't split a line | #1808 |
| 10 collapsed borders | #1702, #1112, #793 (issue #504) |
| 11 over-full percentage columns (fixed layout) | #1811 |
| 13, 14 auto table layout column widths | #1345, #1482, #1486, #1700 (issues #1435, #1484) |
| 15 compressible replaced boxes | fixed on main (taffy#1401, #1451) |
| 16 `img[align]` floats | #1707 |
| 17 replaced min/max with a specified size | #1111, #1480 |

Open upstream issues without a patch here: columns that only colspan cells cover
(#1813), the `background` attribute (#1814).
