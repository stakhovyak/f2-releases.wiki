# Data Blocks

A data block contains numeric streams. Its rows receive the block's tree window and can drive
parameters or structural fields through arms. It produces no audio.

## Creation and scope

The canvas insertion menu offers **data block**. A block's type menu switches between sound
and data. Data blocks accept block-scope ramps and funcs. They have no preset, audio output,
processor deck, parameter locks, effect locks or effect ramps. Their cells have no individual
modulator scope.

Converting a sound block clears its sound cells and audio-related settings, retaining its
geometry and source ramps and funcs. Converting back clears the data values. Connections to
removed sources or targets become unavailable. Each conversion is one undo step.

## Modes

Width sets the number of equal time steps; height sets the number of independent streams.
An empty cell contributes no point. A point belongs to the start of its column.

| Mode | Output |
|---|---|
| hold | Keep each point's value until the next point |
| line | Linear interpolation between points |
| smooth | Cosine interpolation between points |
| const | One constant number per row for the block window |

Empty cells between points extend the interpolation or held value. A const row accepts any
finite number; its width is retained but hidden.

Switching among hold, line and smooth preserves points and end values. Switching to const
uses each row's first point, or 0 for an empty row, and clears its points and end value.
Switching from const puts the clamped constant in the first column. The block range is retained.

## Editing

The Scope sidebar's block tab contains mode, range bounds and row values. Time modes provide
one numeric field per cell. Type to set a point; empty the field or double-click to clear it.
A dimmed value in an empty field shows the interpolated result. Drag a field vertically to
adjust its value; continue across fields to paint one stroke. Const provides one field per row.

The canvas supports point dragging and drawing. Line and smooth rows also expose an end-value
point at the right edge. The row's square **μ** button starts source assignment and lights
while aiming. Assigning a target ends ordinary aim; Shift keeps it for further targets.

The cell context menu opens the editor, copies or pastes a value, clears a point or clears a
row. Clearing a const row sets its number to 0. Space, Enter and density keys leave data cells
unchanged.

Time-based data blocks support [[cutting|Blocks-and-Cells#cutting]]. Both parts retain the
mode and range. Each row's end value belongs to the right part. Const blocks cannot be cut.

## Range

One range applies to the whole block, initially 0–1. Its upper bound must exceed its lower
bound. The block editor and a data arm's range controls edit these same bounds.

- Time-mode points and end values are clamped to the range, including after a range change.
- Const values retain their authored number.
- An arm normalizes the range to 0–1 and clamps the result.
- A range containing negative values gives a plain arm centred movement.
- A weighted-parallel leader reads the authored number directly.

Rows share the range. Per-row ranges are unavailable.

## Carrier and gate

An arm's default carrier is the block's first tree reference. It reads that block alone and
closes with its window. Other blocks in the same sequence, order or choice need their own
connections.

The arm popup's **carrier** control can choose an ancestor container, including the scene
root. Within that carrier, data blocks on the same lane feed a combined stream. Parallel
branches separate lanes; row indices distinguish the streams within each block. Sequence,
order and choice preserve the lane through their children.

A wider carrier can remain open while the selected block is absent. Other data blocks on
the same lane continue its stream. A gap occurs when that lane has no data interval within
the carrier. The data gate is 1 during a run and 0 in a gap. **Let go** returns the target to
its other contributions in gaps; **stay** and **ease back** retain or release the last value
according to the arm's rest settings. The arm ends when its carrier window closes.

A block-level arm using parent-window counts cannot move to a container carrier. Moving a
block's first reference outside the selected carrier invalidates that connection until its
carrier is corrected. Deleting a block or row makes its data source unavailable.

A repeated block is read through its first reference. Copying a block or subtree leaves its
data and decision connections with the original; the copy retains its ordinary modulators
and their supported connections.

## Boundaries

Touching data intervals in one lane form a run. Each block's mode controls its part of the
run, and its range normalizes its values.

After the last point, line and smooth continue towards the next point when the run crosses
a loop boundary without a gap. Otherwise they hold the last value. A hold row always holds
its final step. Leading empty cells continue a preceding run; without one, they take the
first point's value.

An explicit **end value** makes line or smooth reach that value exactly at the block's end.
Drag the right-edge point to set it; double-click to clear it. An unset end point is hollow.
The final value remains available through a gap while its carrier is open. A following data
block uses its own first point, or holds the preceding endpoint through leading empty cells.

Hold ignores stored end values; const has none. Clearing a row clears its end value. Resizing
preserves end values for surviving rows.

## Tree operators

| Operator | Effect on a data stream |
|---|---|
| sequence | Consecutive block windows with weighted durations |
| order | Blocks placed in the iteration's drawn order |
| choice | The selected branch supplies the window |
| parallel | Concurrent streams in separate lanes |
| weighted parallel | Concurrent streams, with an optional decision leader |

As a leader, a data block supplies row 0's first available value when the iteration is fixed.
Const supplies row 0's constant. End values are excluded. A choice follower selects the
zero-based child at `floor(value)`, clamped to its child range; an order follows the
corresponding
rotation. A data block does not follow another leader.

## Live changes

Point values, constants, ranges and endpoints update the stream without redeployment. A tree
roll already fixed retains the leader value it sampled. Changes to kind, mode, dimensions or
connections enter structurally at the scene boundary.

See [[Tree Operators|Tree-Operators]], [[Arm Kinds|Arm-Kinds]], [[Scopes|Scopes]]
and [[Windows|Windows]].
