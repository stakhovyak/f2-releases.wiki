# Shell

Shell displays project, core, audio-server and recording messages. It is a log view with
recompile and panic-stop controls.

## Status

The `core` indicator shows the connection to the playback core. The header also shows the
project-open phase and compile status: `compiling`, `compiled`, `failed` or `context-failed`.

## Streams

| Stream | Content |
|---|---|
| `system` | Project opening, watched files, recompile requests and recording paths. |
| `core` | Playback-core output, row alerts and audio-server refusals. |
| `server` | Supernova or scsynth output, device startup and server errors. |
| `result` | Results of interface actions. |
| `error` | Failed operations, compile errors and unexpected process exits. |
| `command` | Commands issued from this view. |

Select a stream to filter the pane. `all` restores the complete log. The count shows visible
and retained lines. Scrolling upward suspends automatic scrolling; `auto↓` resumes it.

## Controls

| Control | Action |
|---|---|
| `export ctx` | Recompile the open project's synths and effects, rescan samples and reload context. |
| `hush` | Clear queued playback and free playing voices and decks. A recording continues. |
| `clear` | Empty the visible log history. |
| `auto↓` | Follow incoming lines. |

Saving a watched project file requests the same recompile as `export ctx`. Compile failures
include the file and available error location. A successful compile updates definitions for
subsequently created synth nodes; existing voices can retain their previous graph.

Recording messages report the selected path when a take starts and its duration after the
file closes. An error while closing a take can leave an incomplete file.

An unexpected core or server exit is reported with its reason and recent output. Config's
status section also shows the process state.

See [[Diagnostics]], [[Project Structure|Project-Structure]] and [[Architecture]].
