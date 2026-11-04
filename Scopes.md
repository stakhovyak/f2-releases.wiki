# Scopes

A scope defines a modulator's activity window and its position in value composition.
Preset, tree-node, place, block and cell scopes form a hierarchy.

## Levels

| Scope | Rank | Window |
|---|---|---|
| Preset | 0 | A playing voice's articulated note window |
| Tree node | Twice its tree depth | The node's share of its parent's window |
| Place | One above its container's rank | The child position in a sequence or order |
| Block | Twice its depth | The block's interval |
| Cell | Twice its depth | The occupied cell's step window |

A deeper scope has greater rank. A place sits between its container and the seated child.
Base locks resolve by rank. Arm kinds and combine modes determine how contributions fold;
`over` connections at the same rank follow declaration order, with the last taking precedence.
See [[Value Composition|Value-Composition]] and [[Arm Kinds|Arm-Kinds]].

## Preset

A preset is shared by every row and scene that uses it. Editing it changes every use.
Its modulators follow its playing voices and articulation. HOLD joins adjacent cells into a
single window; other attacks create their own windows.

Preset ramps and clock functions count actual window starts. Simultaneous starts of the same
preset within one row/scene share one counter step. A `span` distributes a form over
successive counted windows.
Polyphonic windows can retain separate release tails. See [[Modulators|Modulators]] and
[[Windows|Windows]].

Preset layers apply to the preset's voice processing. Node and block decks have their own
parameter composition and exclude preset-level modulation.

## Tree node

A node receives a window from its parent operator. An unchosen branch has no active window.
A node modulator runs while its branch is active and covers the descendants inside that window.

A node also owns a processor deck. It processes the sum of the descendants routed through it.
Deck processors persist through silence; their parameters receive the applicable node, parent
and descendant layers. The LANE module divides that summed signal into frequency bands.
See [[Decks|Decks]].

## Place

A sequence or order has one place per child position. In a sequence, a position keeps its
child; in an order, the draw determines which child occupies it on each iteration.

Places hold ramps and funcs. They have no parameter locks, effects, deck or output destination.
Their rank is between the container and the seated child. The container's deck and decks above
it receive their modulation; the seated child's own deck is outside that fold.

Select a place in the node editor's modulator-scope selector. Inserting a child inserts an empty
place; deleting a child removes that place and its modulators. Reordering children preserves
place positions. Choice and parallel keep places dormant until the operator changes back.

## Block

A block's window spans all its columns and rows. Block modulators start once for that window.
An arm's count controls can select a finer trigger source when supported.

A sound block accepts parameter locks, effect locks, ramps, effect ramps, funcs and a processor
deck. A data block accepts ramps and funcs as sources. Data cells carry numeric points and
have no individual cell scopes. See [[Data Blocks|Data-Blocks]].

## Cell

An occupied sound cell has the deepest scope on its path. It accepts parameter and effect
locks, ramps, effect ramps and funcs. Density 0 creates a rest with no cell window.

For example, a preset base of 0.2, a block lock of 0.4 and a cell lock of 0.9 resolve as
follows:

| Location | Base value |
|---|---|
| Locked cell | 0.9 |
| Other cells in that block | 0.4 |
| Same preset outside the block | 0.2 |

Removing a lock exposes the next applicable base. Arm contributions are composed on that base.

## Locks and connections

A parameter lock addresses a parameter by name within its scope. A ramp or func supplies a
source; an arm connects that source to a concrete parameter or modulator inlet. Each connection
has its own mapping and composition settings. A named custom bus can distribute a control
signal among several readers. See [[Routing|Routing]].

The Scope sidebar follows the selected cell, block or node. It contains exact numeric settings,
modulator rails and the relevant output controls. Ramps and funcs inserted into a place use
that place's window and rank. Empty rails start folded for each owner.

See [[Tensor|Tensor]], [[Tree Operators|Tree-Operators]] and [[Windows|Windows]].
