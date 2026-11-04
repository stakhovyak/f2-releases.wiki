# Architecture

F2 separates document editing, musical scheduling and audio rendering.

## Processes

```mermaid
flowchart LR
    UI["Interface"] <-->|"document and telemetry"| Core["Playback core"]
    UI <-->|"files and configuration"| Shell["Desktop shell"]
    Shell -.->|"supervision"| Core
    Shell -.->|"supervision"| Live["Live audio server"]
    Core <-->|"timed OSC"| Live
    Core -->|"project compilation"| Lang["Installed sclang"]
    Core -->|"sample analysis"| Offline["Offline scsynth"]
    Live -->|"final mix"| Take["WAV recording"]
```

| Component | Responsibility |
|---|---|
| Interface | Document editing, parameter controls, canvas and playback displays. |
| Desktop shell | Files, project watching, audio-device configuration and process supervision. |
| Playback core | Clock, tree decisions, windows, modulation, voices, routing and recording control. |
| Live server | SynthDefs, audio processing, hardware input/output and recording data. |
| `sclang` | Compilation of project synths and effects and export of their controls. |
| Offline server | Sample analysis and other non-realtime renders. |

macOS and Linux releases bundle F2's patched Supernova for playback and a separate scsynth
for offline work, each with its matching plugins. Windows uses an installed server. Bundled
Supernova takes precedence for playback; scsynth is the fallback when Supernova is unavailable.
`F2_SCSYNTH` overrides the live server. Config selects the language and offline scsynth.

Project compilation requires an installed SuperCollider language, `sclang`. It runs for the
duration of a compile. Playback uses the resulting definitions.

## Time and scheduling

The core's beat clock determines note timing. Tempo changes preserve the current beat and
change its rate of advance. Each row has its own loop length on that clock.

For a row of length `L` beats:

```text
iteration = floor(beat / L)
phase     = frac(beat / L)
```

The player sends timestamped events ahead of playback. The server executes them at their
scheduled times. The interface interpolates transport telemetry for animation.

Tree decisions are shared by note scheduling and modulation-window evaluation. A choice's
selected branch, an order's arrangement and a weighted parallel's leader therefore refer to
the same iteration in both paths.

## Edits during playback

Live parameter values update through the modulation frame. Structural changes require a
replacement playback program or audio graph and land at a scheduled boundary. A pending edit
can remain visible before its audio change takes effect.

The core tracks submitted and acknowledged programs. A row whose replacement cannot be
confirmed reports an alert. The [[Scenes]] display distinguishes pending and playing states.

Changing a SynthDef updates the definition available for subsequent nodes. Existing voices
retain the graph with which they were created. Restart the row after recompilation when a
definition change must reach all voices.

## Audio paths

Preset voices contain card chains. Decks process the output of their holders. A tree-node
splitter divides the node's combined audio into frequency bands, processes each band's deck
and recombines them before the shared chain.

Rack buses feed the global rack. Custom buses carry named control and audio signals; their
audio requires an active receiver or another explicit route to an audible output. A receiver
in a preset follows that preset's voice activity.

See [[Card Chains|Card-Chains]], [[Decks]], [[Rack]] and [[Routing]].

## Project lifecycle

Opening an asset folder compiles its synths and effects, scans samples, loads their resources
and publishes the available presets and controls. Watched file changes request another
compile. Compilation runs separately from playback; a failed compile is reported in
[[Shell|Log]].

The desktop shell supervises the core and live server. An unexpected exit triggers a restart
and a status message. Closing the application asks the core to finish recording before the
server stops.

Recordings contain the final stereo mix. Config selects their folder; the default is the
open asset folder's `Recordings/`. A take ends when stopped, when its project closes or when
the application exits. See [[Project Structure|Project-Structure]].

## Connections

| Connection | Purpose |
|---|---|
| Interface ↔ core | Local WebSocket carrying document changes, transport and telemetry. |
| Interface ↔ desktop shell | File access, application settings and process status. |
| Core ↔ live server | OSC commands, timed bundles, acknowledgements and audio telemetry. |
| Core → `sclang` | Headless project compilation. |
| Core → offline scsynth | Isolated offline rendering and analysis. |

The interface and core must use matching protocol versions. Config shows the selected
executables; Shell reports startup failures and protocol mismatches.

See [[Diagnostics]] for failure symptoms and [[Project Structure|Project-Structure]] for
project files and executable selection.
