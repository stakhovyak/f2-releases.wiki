# Scenes

Scenes is a grid of independent rows and their scenes. Each row plays one scene at a time.
The editor can display a scene while another scene in that row plays.

## Rows and timing

A row's `dur` is its loop length in beats. The coloured row control opens a slider and numeric
field with a range of 2–128 beats. From the global beat, the row derives:

```
iteration = floor(beat / dur)
phase = frac(beat / dur)
```

Rows may have different loop lengths. Their scene launches and structural changes enter on
row boundaries. A row of 3 beats and a row of 4 beats realign every 12 beats.

Changing `dur` scales phase-based windows, subdivisions and forms. Explicit time parameters,
such as a release in beats or an effect delay in seconds, retain their own units.

## Scene cells

| Control | Action |
|---|---|
| Launch square | Queue launch or stop at the row boundary |
| Drag area | Reorder scenes |
| Double-click | Load the scene into the editor |
| Context menu | Capture from editor, copy, paste, duplicate, stop all or clear |

The grid distinguishes active, pending, edited and empty scenes. The active scene shows its
loop progress. A pending scene waits for the core's transport boundary.

Each scene owns its tree and output routing. A root's Out selection sets the default for its
branches. Descendants may choose their own rack or custom bus. Without an explicit destination,
the tree reaches the rack's default output. See [[Tree Operators|Tree-Operators#out]].

## Global macros

Macros occupy their own sidebar, opened with `7`. A new session contains no global macros.
The add control creates a macro; each macro can be adjusted, assigned and removed.
Its value is saved with the session and is available across rows.

A global macro is a control source. Its μ button assigns it to targets, with independent
settings for each connection. Func inputs, arm sources and gates can read it. Preset macros
belong to their own preset; see [[Card Chains|Card-Chains]].

## Stop and hush

- **Stop a row:** end it on its boundary.
- **Stop all:** queue the row stops.
- **Hush:** stop playback immediately and release its voices and processing groups.
- **Close or switch project:** finish recording and stop the project's playback.

Tensor's Stop and Shell's Hush use the immediate path. They leave a running take recording.
Authored scenes remain in the session. A scene that fails to deploy shows an alert; Shell
contains the error details.

See [[Tensor|Tensor]], [[Harmony|Harmony]] and [[Diagnostics|Diagnostics]].
