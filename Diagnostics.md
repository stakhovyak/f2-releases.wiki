# Diagnostics

Use Config's status section and [[Shell|Log]] to distinguish project, playback and audio-server
failures. Shell filters messages by source and preserves the reported error text.

## Modulation

| Symptom | Check |
|---|---|
| Arm has no audible effect | Source window, selected branch, target, depth and combine mode. |
| Base knob moves but the result stays fixed | Active `over` contributions and driven inlets in the parameter's arm menu. |
| Several arms change the result unexpectedly | Each arm's depth, source and mode; equal-rank `over` follows declaration order. |
| A source disappears between events | Its window or data gate has closed. Inspect the arm's rest behavior. |
| A depth edit changes a different value | Select the intended arm row. Ordinary knob drag edits the base after assignment ends. |
| A source keeps targeting controls | Ordinary assignment ends on release; Shift retains the aim. Cancel the active aim when finished. |
| A deck ignores preset modulation | Decks use their holder's scope and explicit targets. Preset modulators affect preset voices. |

`sum` with zero and `mul` with one are neutral. An ordinary ramp or func requires an arm or a
SEND destination; creating its card alone does not assign a parameter.

### Windows, span and clocks

A closed source window removes its ordinary contribution. ENV can continue through its
configured release. HOLD continuations share a window start. Simultaneous voices of one
preset within one row/scene share a span step. `span` counts window starts, so a sparse branch
advances when it is reached.

`tsh`, `prob`, `eucl`, `flip` and `count` use window onset when clock has no explicit driver.
The last four ignore value. The integrator needs an explicit clock for reset; edge detectors
read value. An explicit clock uses its rising edge. Window phase rises from zero to one;
connecting it to a clock changes trigger timing.

### Random and structural changes

`rand`, `dice` and `drift` use the source's deal. An explicit seed pins the pattern; unpinned
deals depend on source onsets and loop timing. At `span = 1`, a loop boundary can change the
pattern inside a held run. At `span > 1`, onset groups share a deal. Scheduled tree decisions
retain their frozen values. Weight and matrix edits can appear after the announced roll.

See [[Windows]], [[Forms]], [[Func]], [[Randomness]] and [[Arm Kinds|Arm-Kinds]].

## Audio routing

| Symptom | Check |
|---|---|
| Lit cells with no sound | Source card, mute/solo state, envelope, output route and server errors. |
| A chain becomes silent at one card | Missing SynthDef, invalid resource or disconnected input at that stage. |
| Custom bus carries audio but nothing is heard | An active receiver and its route to an audible output. |
| Receiver becomes silent when its preset stops | Receiver audio follows the preset's voice gate. |
| Band effects appear to process the wrong signal | The selected band deck and splitter boundaries; bands process the node's combined audio. |
| Convolution passes dry audio | Selected impulse, trim length and resource errors. |

The server reports unavailable definitions with errors such as `SynthDef not found`. Check
project compilation and the selected unit before changing downstream routing.

### Audio device

Config → Audio settings selects devices, sample rate and buffers. Read the server startup log
to confirm which device actually opened. A missing saved device can cause system-default
selection. Reconnect it and restart, or save a different valid device selection.

The hardware buffer must contain a whole number of server blocks. On Linux, the JACK or
PipeWire-JACK configuration supplies the hardware period. Device-rate or block-size errors
are reported during startup.

## Custom synths and effects

### A synth plays once

Persistent unit voices require an envelope with `doneAction: i_free`. A hard-coded
`doneAction: 2` frees a pooled node. Plain synths without `i_free` use per-note nodes and
must free them after their envelope ends. See [[Writing Synths|Writing-Synths]].

### HOLD retriggers

HOLD joins adjacent cells of the same preset in the same lane. Separate lanes, gaps or voice
stealing can produce fresh onsets. Check the lane arrangement and available voices.

### An edited definition sounds unchanged

Confirm `project compiled` in Shell. Recompilation updates definitions for subsequent nodes;
restart the row to rebuild voices. Deploy the rack to replace effect nodes after an effect
recompile.

### Structural menus are unavailable

A custom unit needs a generator registered for its structural options. The compile permits up
to 64 variants per unit. Above that cap the base remains available and menus are disabled.
Generator failures, incompatible controls and variant-name collisions are reported by the
compile. See [[Writing Synths|Writing-Synths]].

### Compilation fails

`project failed` includes the failing file, compile stage and available source location.
Check syntax, unresolved variables or classes, and whether the chosen `sclang` can start.
Fix the named project file and save it, or use Shell → `export ctx`.

Custom UGens require both language classes and server-compatible plugins. `Class not defined`
refers to the language installation. A missing server UGen appears when loading a definition.
Supernova and scsynth require different plugin binaries.

On installations without the required extensions, Spectral sampler mode can use its Warp1
fallback and some filter models are unavailable. The selected runtime reports its missing
capabilities. Bundled macOS and Linux runtimes include the supported live extensions.

## Connection and deployment

| Symptom | Check |
|---|---|
| Empty live indicators | Core connection, active playback and telemetry availability. |
| Empty spectrum | Active audio at the analysed stage and available analysis resources. |
| Project cannot open | Asset-folder path, permissions, configured executables and server startup. |
| `context-failed` | Access to the generated context file and the reported write error. |
| Protocol mismatch | Matching interface and core from the same application build. |
| Row alert or unconfirmed launch | Core log and server allocation or deployment errors. |
| Repeated core/server restarts | Config status and the process's final log lines. |

Spectrum analysis has a concurrent-card limit. A card beyond the limit can retain its static
response curve without live spectrum. Resource exhaustion and server refusal are reported;
closing other analysers releases their resources.

A failed asset-folder open can close the previous project. Confirm the active folder before
starting playback or recording.

## Recording

Recording requires an open project and a connected core. Config → Audio settings → Recording
selects the folder; an empty setting uses the project's `Recordings/`.

| Symptom | Check |
|---|---|
| Record control is unavailable | Open project and core connection. |
| Take cannot start | Destination path, write permission, free space and the reported server error. |
| A take is already running | The current recording state and path in Shell. |
| Take stops during a project change | Recording ends when its project closes or the asset folder changes. |
| File is incomplete | Closing error, application interruption or audio-server exit. |

A successful stop reports the completed file and duration. An error while stopping can leave
an incomplete WAV. See [[Project Structure|Project-Structure]] for filename rules.

## Reporting a fault

Include the application version, operating system, selected server, sample rate and buffer
settings, the smallest session that reproduces the issue, and the corresponding Shell error.
For custom instruments or effects, include the relevant source and required plugins.
