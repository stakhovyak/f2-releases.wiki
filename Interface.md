# Interface

F2 has four views. **MENU** opens their selector; arrow keys or Tab select a row, Enter opens
it, and Escape or a click outside closes the menu. An unclaimed Escape opens MENU after the
current editor, gesture or selection has handled its own cancellation.

| View | Contents |
|---|---|
| Tensor | Scene canvas, presets, scopes, harmony and decks |
| Rack | Audio buses and processing chains |
| Shell | Engine messages, project compilation and hush |
| Config | Asset folders, appearance, shortcuts, audio and engine settings |

F2 opens in Config. Opened views retain their state across view changes. The top bar contains
the recording control, elapsed recording time, theme toggle and active project indicator.
The project indicator follows the engine's running state.

## Tensor panels

| Side | Panels | Default keys |
|---|---|---|
| Left | Scope, Scenes, Macros | 1, 2, 7 |
| Right | Palette, Harmony, Buses | 3, 4, 6 |
| Bottom | Deck | 5 |

Each side holds one open sidebar. Opening another panel on that side replaces it; the opposite
side stays open. Edge tabs toggle their panels. Open sidebars reserve space beside the canvas.
Their widths and the deck height are resizable and retained in the interface settings.

**Scope** contains exact settings for the selected cell, block or tree node. **Palette**
contains presets. **Scenes** contains the row and scene grid. **Macros** contains global
macro controls. **Harmony** contains voice trees and their chord progressions. **Buses**
contains custom buses for control and audio routing.

The deck shows the selected preset's chain or the selected node's or sound block's processor
chain. Selecting a block's frame changes the deck subject; editing its cells preserves the
current subject. Node decks include the LANE module for frequency-band processing.
See [[Decks|Decks]] and [[Card Chains|Card-Chains]].

Modulator cards occupy separate horizontal rails by kind. Insertion separators between cards
and at both ends add cards. Empty rails start folded. Their open state belongs to the selected
owner, so opening a rail in one preset or scope leaves other owners' rails unchanged. Rail
heights are resizable; double-clicking a resize handle restores its default.

## Values and menus

Knobs support dragging and typed values. Their numeric readouts are centred. Ordinary numeric
fields align left. Right-click opens the object's available operations, including arm and
cycle editors where supported. These editors float beside the target and retain changes when
closed. The `?` buttons open documentation dialogs.

An ordinary source's **μ** starts arm assignment. Assigning one target ends the aim; holding
Shift keeps it active for additional targets. **ω** at a target selects a source in reverse.
The arm popup lists incoming connections and exposes the selected connection's controls.
See [[Arm Kinds|Arm-Kinds]] and [[Routing|Routing]].

## Recording

The record button captures the final stereo mix after the rack. Click to start or stop.
An open project and a connected core are required. The button and timer follow an active take
through a window reload.

Config → audio → recording selects the destination folder. An empty setting uses the active
project's `Recordings` folder. The saved session name supplies the filename prefix; an unnamed
session uses `f2`. Closing or switching the project finishes the take. Tensor's Stop and
Shell's Hush leave recording active. See [[Project Structure|Project-Structure]] for files
and [[Diagnostics|Diagnostics]] for recording errors.

## Config

| Category | Settings |
|---|---|
| welcome | Application information |
| asset folder | Add, open, stop and remove project entries |
| interface | Panel and control dimensions |
| look | Canvas ground, rail style, labels, weights and accent |
| shortcuts | Remap actions and restore default bindings |
| themes | Select, import and export themes |
| SuperCollider paths | Executable locations and their resolved status |
| audio | Device, sample rate, block size, memory, channels and recording folder |
| project | Active project information |
| status | Engine and project status |

Removing an asset-folder entry leaves its files on disk. Opening another project closes the
current project's playback and recording. Audio server settings take effect on restart.
Device and hardware-buffer controls depend on the platform's audio backend.

See [[Keyboard|Keyboard]], [[Tensor|Tensor]], [[Project Structure|Project-Structure]]
and [[Diagnostics|Diagnostics]].
