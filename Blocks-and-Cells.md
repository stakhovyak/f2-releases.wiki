# Blocks and Cells

The canvas edits one scene's tree and blocks. Each tree operator distributes its window to
children. A block divides its received window evenly among its columns.

## Block geometry

**Width** is the number of time columns, from 1 to 32. **Height** is the number of simultaneous
rows. All rows share the column grid. Different simultaneous subdivisions require separate
blocks under a parallel operator.

Changing width changes the subdivision of the same window. Five columns in a half-loop window
occupy five equal parts of that half-loop. A block's duration comes from its tree position and
the scene row's duration.

The frame has equal margins on all four sides. Click it to select the block and its deck;
drag it to move the block in the tree. Editing the contents preserves the current deck subject.
The top-frame dots and right-click open the block menu. Every column separator uses the same
colour.

Drag the right edge to resize width or the bottom edge to resize height. The resize preview
marks cells that would be removed. Releasing commits the change; Escape cancels it.

## Cutting

Hold Alt over the top frame or just above it. A marker selects the nearest column boundary;
click to cut there. An Alt drag pans the canvas. One-column blocks and `const` data blocks
cannot be cut.

The left part retains the original block; the right part receives the remaining columns in
all rows and a copy of the block's locks, modulators and deck. Moved cells keep their contents.
Every reference to the block is split. The whole operation is one undo step.

| Parent | Result |
|---|---|
| Sequence | Two direct children; the original duration weight is divided by their widths |
| Order | Two direct children; the slot duration is divided by width and both keep the original stickiness |
| Other | A sequence containing both parts replaces the reference and retains its weight and output |

For an 8-column block of weight 1 cut into 3 and 5 columns under a sequence, the weights become
3/8 and 5/8. Under an order, its ordering rules can seat the two parts separately. Existing
sequence and order parents receive no extra wrapper.

## Selection and movement

Drag on empty canvas to select blocks with a marquee. Shift extends the selection;
Shift-clicking a frame toggles that block. Clicking empty space or Escape clears the selection.
Middle-button or Alt dragging pans. During editing drags, approaching a canvas edge pans
in that direction.

A selection can be deleted or wrapped into sequence, parallel, choice or order. Wrapping uses
the deepest container holding all selected blocks. Fully selected subtrees remain intact.
The wrapper takes the summed weights under sequence or choice, and the greatest weight under
parallel or order.

Delete removes the batch first, otherwise the last selected subtree, otherwise the selected
block. Deleting a subtree removes blocks that have no remaining reference.

## Reuse and output

A block can appear at several positions. Each reference has its own window and parent weight;
all references share the block's cells and block-level settings. Duplicating creates independent
content and identifiers.

The block editor's **Out** section contains **rack buses** and **custom buses**. It edits the
block's first tree reference. Clicking the selected destination clears it and restores
inheritance. Data blocks have no audio output. See [[Tree Operators|Tree-Operators#out]].

## Sound cells

| Field | Meaning |
|---|---|
| preset | Instrument and processing chain used by the cell |
| density | 0: rest; 1: one event; greater integers: repeated events within the step |
| rhythm | Timing and articulation pattern within the step |
| locks | Cell parameter and effect values |
| modulators | Cell ramps, effect ramps and funcs |
| harmony arms | Notes or harmonic degrees assigned to the cell |

A stroke beginning in an empty cell draws the selected preset. A stroke beginning in an
occupied cell erases. Its mode stays fixed across that block, and skipped pointer positions
are filled along the stroke. Each stroke is one undo step.

A single click on a cell of the selected preset clears it; a single click on another preset's
cell replaces it. With multiple presets selected in Palette, a click lays their stack down
the column and grows the block to fit. This stack placement is a single action.

Density 0 leaves the step's time in place and removes its event and cell window. Density 1
places one event at the start. Higher integer density divides the step into repeated events.
The cell editor accepts density from 0 to 8.

## Rhythm

Rhythm signatures shape events inside the cell step. Preset articulation controls how the
resulting events join or retrigger.

| Rhythm | Behaviour |
|---|---|
| none | One full-length event |
| dot | Three-quarter event, then rest |
| stacc | Half-length event, then rest |
| tenuto | Lengthened event, overlapping the following step |
| accent | Increased level |
| marcato | Increased level and shorter duration |
| flam | Grace event followed by the main event |
| roll | Repeated events with rising level |
| swing | Unequal paired subdivisions |
| push | Rest followed by the event |
| trip | Three subdivisions |
| rest23 | Rest on the first triplet subdivision, events on the remaining two |

## Cell editing

The context menu opens the cell editor, copies or pastes a cell or lock set, opens density
and rhythm controls, fills a row or block, clears a row, removes locks or clears the cell.
Existing harmony-arm entries open their floating editors.

The Scope sidebar's cell tab provides precise values and insertion rails for parameter locks,
effect locks, ramps, effect ramps and funcs. A data cell opens its block's value editor.
See [[Data Blocks|Data-Blocks]].

See [[Scopes|Scopes]], [[Tree Operators|Tree-Operators]], [[Harmony|Harmony]]
and [[Keyboard|Keyboard]].
