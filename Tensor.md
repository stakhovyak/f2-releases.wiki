# Tensor

Tensor edits a scene's tree, blocks, presets and modulation. The canvas provides direct
selection, drawing and structural editing; the sidebars expose exact values and routing.

## Header

**BPM** sets the global tempo. Drag vertically, click to type, or use arrow keys; Shift scales
an arrow step by 10 and Alt by 0.1. Phase-based windows follow the tempo. Parameters expressed
in seconds retain their own time units.

**Stop** hushes every row and clears active playback. Authored scenes remain available for
launch. A running recording continues. Individual row launches and stops are in
[[Scenes|Scenes]].

**Sessions** provides Save, Load, import, export and a new session. Loading replaces the
session after successful validation; a failed load preserves the current state. Saved and
loaded session names also provide the recording filename prefix. A new session has no name.

The sessions menu's **engine** section contains project-context loading and modulation sync.
The context supplies synth and preset definitions. Reloading it imports the project's presets.
The modulation controls enable, disable or restart document synchronization with the core.
Project compilation is also available from Palette and Shell; watched asset changes can
trigger compilation. See [[Project Structure|Project-Structure]].

## Panels

| Panel | Contents |
|---|---|
| Canvas | [Blocks and Cells](Blocks-and-Cells), [Data Blocks](Data-Blocks), [Tree Operators](Tree-Operators) |
| Scope | Cell, block and tree settings; [Scopes](Scopes) |
| Scenes | Row launch grid; [Scenes](Scenes) |
| Macros | Global macro controls; [Scenes](Scenes#global-macros) |
| Palette | Presets; [Palette](Palette) |
| Harmony | Voice trees and progressions; [Harmony](Harmony) |
| Buses | Custom control and audio buses; [Routing](Routing) |
| Deck | [Card Chains](Card-Chains), [Decks](Decks) |

One sidebar is open on each side. Selecting a block frame selects its deck. Cell editing
preserves the existing deck selection. Context menus operate on their target; the Scope
sidebar provides the corresponding exact controls.

## Value and structure changes

Value changes include parameter values, arm depth, macro values and modulator shape fields.
They preserve the running structure and function state. Tree weights are read when an upcoming
iteration is fixed; an already prepared iteration keeps its choices and timing.

Structure changes include cells, branches, cards and arm connections. They enter at the affected
scene's iteration boundary and reset its iteration-dependent state. Linked scenes are included
in the same deployment. A sampler's manual file BPM changes its slice grid structurally.

The editor can therefore show an authored structure ahead of the one currently playing.
Playback indicators report the active structure. A deployment failure is shown in Scenes and
reported in Shell.

## Cycles

A cycle supplies one value per scene pass. Supported numeric targets include preset and deck
parameters, parameter locks, ramp shape fields, func fields and harmonic-arm notes or degrees.
Their context menu opens **Cycle…** beside the target.

A cycle contains 2–16 values. The active entry advances modulo its length. Without a playing
pass, the editor shows the first entry. `+` copies the last entry; `−` removes the last entry.
Removing the cycle retains its first value. Closing the floating editor preserves the cycle.
Editing a displayed active value changes that entry.

See [[Keyboard|Keyboard]], [[Windows|Windows]] and [Value
Composition](Value-Composition.md).
