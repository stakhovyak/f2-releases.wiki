# Routing

Modulator outputs reach parameters and inlets through arms, and named control buses through
SEND. Audio outputs reach rack buses or the audio stream of a custom bus.

## 1. A layer on a parameter name

A PARAM lock sets a named parameter for sounding cells in its scope that expose that
parameter. Ramp and func cards publish sources for arms and SEND. Their card labels name
those sources; a label does not select an audio parameter.

An arm onto a preset parameter contributes to that parameter's modulation layer. An arm
onto a deck parameter contributes to its holder's layer. Node and block decks receive
eligible layers from their tree path; preset-scope modulation stays with the preset.

FX and FX ramp cards select an effect argument. See [[Rack]] and
[[Value Composition|Value-Composition]].

## 2. An arm from a writer

An arm connects the source output to a specific modulator inlet or parameter. Connections
use stable identities. Each assignment has its own depth, kind and optional processing.
A single source can feed several destinations; several sources can feed one inlet.

Ramp inlets include `from`, `to`, shape controls, `phase` and `seed`. ENV exposes its stage
and curve controls. Func inlets depend on its processor: `value`, `amount`, `b`, `c` and
`clock`. A source's own inlet is unavailable as a direct aim target.

Connections act while the source is eligible. An explicit ENV release retains its connected
deliveries until release ends. Reciprocal connections use the previous tick on a feedback
edge. See [[Windows]] and [[Func]].

## 3. Channel sources

The destination's **ω** control or source list selects a published signal. Scaling maps
that signal into the receiving quantity's units. The inlet's own constant supplies its
fallback when its writers are absent.

| Selector | Signal |
|---|---|
| `m:<index>` | A global macro. |
| `win` | The reader's own window phase. |
| `win:up` | Parent window phase; unavailable at preset scope. |
| `@<uid>` | A modulator's output. |
| `=<param>@<cell>` | A cell's composed parameter value. |
| `bus:<name>` | A custom bus's control stream. |
| `sc:<name>` | Published audio-unit telemetry. |
| `pick:<id>` | A tree decision for the playing window. |
| `roll:<id>` | A tree decision used by structural modulation. |
| `data:<bid>:<row>` | A data block's row. |

By default, a data-row source reads its own block, including inside an order or sequence.
Selecting a wider carrier in the source settings joins reached data rows on its lane.
See [[Data Blocks|Data-Blocks]].

Data and roll sources have a gate indicating whether their source is active. The arm's
rest setting determines the contribution during gaps. See [[Arm Kinds|Arm-Kinds]].

## 4. Fallbacks

A modulator inlet with no active writer reads its own constant. A parameter with no active
modulation layer reads its base cascade. Closing an ordinary source window removes its
contribution. Structural tree-field holds and explicit ENV releases have separate rules in
[[Windows]] and [[Arm Kinds|Arm-Kinds]].

## 5. Evaluation order

Connections are evaluated in dependency order. Feedback uses a one-tick delay. Inlet
fan-in applies scope ranks; equal-rank overrides use declaration order, last active writer
winning. Arithmetic combination follows overrides. See [[Value Composition|Value-Composition]].

## 6. Assigning by pointing

Ordinary modulation uses this gesture; harmonic assignment is described in [[Harmony]].

1. Click **μ** on the source; right-click it to choose the arm kind and landing.
2. Press an addressable control and drag to set depth.
3. Release to finish. Hold **Shift while releasing** to retain aim for another target.

Escape or a second click on the source's μ cancels aim. Reassigning an existing connection
edits its depth. Ordinary dragging after assignment changes the control's base value.

Knobs, sliders, numeric fields and suitable two-state controls accept arms. Structural
SynthDef options use their own configuration controls. Tree weights, slots and matrix
entries support structural arms.

Right-click a destination to manage its sources in the inline modulation popup. **ω** on
an arm quantity chooses its driver. Depth links require this explicit source-pick mode.

## 7. Depth and offset

An additive arm maps the source's range to an excursion in target units:

```
scale = depth / (to - from)
offset = -from * scale
contribution = source * scale + offset
```

A centred arm adds a further offset of `-depth / 2`. A zero-width source range cannot supply
a normalized excursion. Ducking uses a ratio, with unity as its inactive factor.

Depth changes remain live. The arm's configured additive depth remains constant when the
base value moves. The target's range and final clamp determine its usable excursion.

## 8. SEND

Ramp, func, FX ramp and PARAM cards expose **SEND**. Select a named bus or **new bus…**;
Enter declares and selects the name, Escape cancels creation. Clearing the name stops that
bus write. Gate selection controls when the card contributes.

The source retains its own output and existing arms while sending to a bus. The bus's fold
combines its active control writers. See [[Modulators]].

## 9. Audio: ports and buses

The **Buses** sidebar lists declared names and names used by saved routes. Each name can
carry a control stream and an audio stream independently. SEND writes control; preset,
node, deck and rack outputs can write audio. There is no automatic conversion between them.

| Destination | Audio route |
|---|---|
| Rack bus | Through that rack chain and its configured output. |
| Custom bus / port | Into a named audio bus, available to receivers. |

Tree Scope **out** contains **rack buses** and **custom buses**. Select a destination or
use `+` to create a custom name. Clicking the selected destination clears the override and
restores parent inheritance. A node's deck processes its audio before the output. A child
with its own output leaves the ancestor's route. An explicit preset out port takes precedence
over its inherited tree route.

Audio writers to one custom name sum. A node/deck output joins the bus's first stereo writer
slot. Polyphonic preset writers retain per-voice slots: per-voice inputs read their assigned
slot; deck and rack receivers read the combined stream. Port reads have one-block latency.

Custom buses have no implicit speaker output. A receiving route makes their audio audible.
A preset receiver opens its external input for active voices. A stopped receiver preset
provides no monitoring. Input closure precedes effects, allowing existing effect tails to
finish. Rack and node-deck receivers operate within their respective chains.

The sidebar lists control/audio writers and readers from saved routes. Its `lo`, `hi` and
`fold` settings govern control signals; audio-only buses hide those fields. Audio writers
always sum. Control folds offer `override`, `sum`, `mul`, `min` and `max`.

Renaming follows both signal types throughout the document and rack. Removing a declaration
preserves existing connections, so a used name remains listed. A declared bus keeps its
receiver binding when its last writer disconnects. Audio-routing changes take effect on
deployment; old voices retain their routes through release.

See also: [[Arm Kinds|Arm-Kinds]], [[Rack]], [[Synth Modules|Synth-Modules]], [[Windows]].
