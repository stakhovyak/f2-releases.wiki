# Project Structure

An asset folder contains instruments, effects, samples and saved sessions. Select it in
Config → Asset folder.

```text
my-project/
├── Synths/                custom SynthDefs and preset declarations
├── Effects/               effect functions
├── Samples/               audio files and sample subfolders
├── Plugins/               saved cards, presets and blocks (*.f2p.json)
├── f2_sessions/            saved session documents
├── Recordings/             default recording destination
├── .f2/fx/                generated definitions and compile data
├── f2_context_full.json   generated library and control descriptions
└── f2_rack_config.json    rack configuration
```

## Synths and effects

`Synths/` contains `.scd` files defining instruments and optional named presets. `Effects/`
contains `.scd` functions whose arguments become effect controls. Both folders are read at
project open and recompile; files directly inside them are included.

Root-level `.scd` files are also treated as synth files, except `boot.scd` and names beginning
with `f2` or a dot. `boot.scd` is ignored and reported when the project opens.

The compile loads F2's supplied helpers before project files. Custom tables can be registered
with `~f2Table`; they are written under `.f2/fx/tables/` and loaded alongside samples. Compile
artifacts and `f2_context_full.json` are generated data.

See [[Writing Synths|Writing-Synths]] and [[Writing Effects|Writing-Effects]].

## Samples

Supported formats are WAV, AIF, AIFF, FLAC and OGG. The sample scan descends up to seven
subfolder levels. A sample's key is its relative path without the extension, with `/`
replaced by `_`: `drums/break1.wav` becomes `drums_break1`. Spaces and punctuation remain.

When several paths produce the same key, an exact filename match takes precedence over a
flattened subfolder path. Extension priority is `wav`, `aif`, `aiff`, `flac`, then `ogg`.
Use unique keys to keep the selected file unambiguous.

Shared sample buffers contain the file's first channel. Convolution's stereo and true-stereo
impulse modes read the channels required by their selected layout separately.

Sample selectors display the available keys. File duration and channel metadata are available
to the sample and impulse controls.

## Watching and recompilation

Changes to supported synth, effect and sample files request a recompile after a short delay.
Adding or removing their folders also updates the library. Unsupported files and generated
recordings do not trigger compilation.

The watcher follows sample folders, including supported folder links. If an edit is missed,
use Palette's reload control or Shell → `export ctx`. A compile failure is reported in
[[Shell|Log]].

A recompile changes the definitions used by subsequently created nodes. Restart a playing row
to replace voices that still use the previous definition.

## Sessions

`f2_sessions/` contains the saved document: rows, scenes, trees, presets, modulation, harmony
and custom buses. Rack state is stored separately in `f2_rack_config.json`. Samples and source
files remain in the asset folder.

Loading replaces the document. Omitted optional fields take their defaults; empty global
macro lists remain empty. A load that cannot be applied leaves the current document intact
and reports the failure. Readable structural repairs are reported in the log.

Closing the application writes an autosave when the document contains content. Load that
file through the session menu. Session compatibility across builds is limited to the fields
and shapes accepted by the receiving build.

## Recordings

Config → Audio settings → Recording selects the export folder. Clearing that setting restores
`Recordings/` inside the open asset folder. The destination is created on the first take.

The top-bar record control writes the final mix as a stereo 24-bit WAV at the server's sample
rate. The filename uses the saved session's name and the start time:

```text
Session name-YYYYMMDD-HHMMSS.wav
f2-YYYYMMDD-HHMMSS.wav
```

`f2` is the prefix for an unnamed session. Filename-unsafe characters are replaced; collisions
add `-2`, `-3` and subsequent numbers. Existing takes are preserved.

Recording requires an open project and a connected core, including when the destination is
outside the project. A take ends on stop, project close, switching asset folders or application
exit. Recompiling the same project leaves the take running. Shell reports the final path and
duration after the file closes.

## SuperCollider executables

Install SuperCollider 3.13 or later for `sclang`, which compiles project synths and effects.
macOS and Linux releases include F2's patched Supernova, an offline scsynth and their matching
plugins. Windows uses installed server binaries and optional sc3-plugins.

Config → SuperCollider paths selects the language and offline scsynth. Automatic discovery
checks common installation locations and `PATH`. `F2_SCLANG` selects the language;
`F2_SCSYNTH` overrides live-server selection. Bundled Supernova takes precedence for playback;
scsynth is the automatic fallback when Supernova is unavailable.

An invalid explicit path is reported. For custom UGens, the language installation needs their
class definitions and the selected server needs compatible plugins. Supernova and scsynth use
different plugin binaries.

See [[Architecture]] and [[Diagnostics]].
