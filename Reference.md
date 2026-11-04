# Reference

## Ramp forms

| Form | Behavior | Controls |
|---|---|---|
| `lin` | Linear sweep. | From, to. |
| `exp` | Exponential sweep. | From, to. |
| `log` | Cubic approach to the end value. | From, to. |
| `sin` | Cosine ease-in-out. | From, to. |
| `lfo` | Repeated oscillation. | Rate, morph. |
| `step` | Equal time steps and levels. | Steps. |
| `slew` | Stepped levels with transitions. | Steps. |
| `rand` | Seeded random steps, minimum four. | Rate, seed. |
| `dice` | Seeded random steps, minimum one. | Rate, seed. |
| `drift` | Smooth seeded motion. | Speed, seed. |
| `env` | Window body and separate release. | Shape, stages, curves. |

`span` distributes a form across successive window starts. Phase writers follow the inlet
composition rules. See [[Forms]] and [[Randomness]].

## ENV

| Setting | Meaning |
|---|---|
| Shape | ADSR, AHDSR, AR, AD, PLUCK, SHOT or SEGS. |
| Model | Analog, Digital or Relative; Relative evaluates like Digital. |
| Attack, hold, decay | Fractions of the body window. |
| Sustain | Level within the from/to range. |
| Release | Duration in beats after the source window closes. |
| SEGS R point | Boundary between the drawn body and release. |
| Curvature | Adjustable stage curves in Digital and Relative. |

AD and SHOT finish within their body. HOLD joins adjacent note windows. Simultaneous voices
of one preset within one row/scene share a span step; voice releases remain independent. See
[[Windows]].

## Func processors

| Group | Processors |
|---|---|
| Smoothing and selection | `lag`, `slew`, `quant`, `s&h`, `fold`, `latt` |
| Arithmetic | `×`, `+`, `−`, `÷`, `\|Δ\|`, `mod`, `lerp`, `min`, `max` |
| Logic | `cmp`, `>`, `<`, `≈`, `in`, `and`, `or`, `xor`, `not`, `schm` |
| Clock and state | `tsh`, `count`, `flip`, `↑edg`, `↓edg`, `∫`, `eucl`, `prob` |

`count`, `flip`, `eucl` and `prob` use clock input and settings. With clock unconnected,
they and `tsh` trigger on window onset. An explicit clock triggers when it rises through
0.5. The integrator resets only from an explicit clock. Time quantities use beats.

See [[Func]] for each operation and its controls.

## Sources

| Selector | Signal |
|---|---|
| `m:<index>` | Global macro. |
| `win` | Own window phase. |
| `win:up` | Parent window phase, where available. |
| `@<uid>` | Modulator output. |
| `=<param>@<cell>` | Composed cell parameter. |
| `bus:<name>` | Custom control bus. |
| `sc:<name>` | Audio-unit telemetry. |
| `pick:<id>` | Current tree decision. |
| `roll:<id>` | Decision used by structural modulation. |
| `data:<block>:<row>` | Data-row signal. |

Data and roll sources also expose activity gates. Window phase is a ramp from zero to one;
its direct connection to a clock crosses the clock threshold near mid-window.

See [[Routing]] and [[Arm Kinds|Arm-Kinds]].

## Composition

| Mode | Operation |
|---|---|
| `over` / `override` | Replace with a base-reactive value. |
| `sum` / `+` | Add. |
| `mul` / `×` | Multiply. |
| `min` | Select the smaller value. |
| `max` | Select the larger value. |

Override layers apply from senior to junior scope; equal-rank declarations apply in order,
with the last active one winning. Arithmetic layers follow. Final values use the parameter's
range. Decks use the scope and targeting of their holder.

Arms expose `add` and `duck` landings. Additive depth uses destination units; ducking uses a
ratio. Custom bus folds govern control writers; audio writers sum independently.

See [[Value Composition|Value-Composition]].

## Tree operators

| Operator | Timing | Weights |
|---|---|---|
| Sequence | Ordered portions of the parent window. | Duration shares. |
| Order | A drawn arrangement in configured slots. | Stickiness. |
| Parallel | Children share the parent window. | Leader priority. |
| Choice | One selected child receives the window. | Selection odds, with optional transition memory. |

See [[Tree Operators|Tree-Operators]] for leader, slot and matrix rules.

## Articulation

| Mode | Behavior |
|---|---|
| RE-ATK | Retrigger each event with a gap. |
| LEGATO | Retrigger at connected boundaries with minimal separation. |
| HOLD | Retain one voice and gate through adjacent same-lane events. |

`WIN+n` extends eligible modulation windows by a nonnegative duration in beats. ENV uses its
source body window and separate release. See [[Polyphony]] and [[Windows]].

## Audio and files

| Item | Role |
|---|---|
| Preset chain | Instruments and processors allocated per voice. |
| Deck | Processing on a preset, node or block output. |
| Node splitter | One full-band path or two/three band chains followed by ALL. |
| Rack bus | Input to a global rack chain. |
| Custom bus | Named, independent control and audio streams. |
| `Synths/` | Custom SynthDefs and presets. |
| `Effects/` | Effect functions. |
| `Samples/` | WAV, AIF, AIFF, FLAC and OGG assets. |
| `f2_sessions/` | Saved documents. |
| `Recordings/` | Default destination for stereo 24-bit WAV takes. |

Config can select another recording folder. Filenames use the saved session name or `f2`,
followed by date, time and a collision suffix when needed.

## Glossary

| Term | Definition |
|---|---|
| Arm | A source-to-target modulation assignment with its own depth and kind. |
| Base | Stored parameter value before active modulation. |
| Carrier | The tree occurrence supplying a data stream's window. |
| Channel | A named control value with defined activity. |
| Data block | Numeric rows with hold, line, smooth or const interpretation. |
| Deal | A seeded pattern used by a random source. |
| Epoch | Structural restart state participating in scheduling and seeds. |
| Iteration | One loop of a row. |
| Layer | A contribution to a parameter's composition. |
| Rank | Scope precedence used by composition. |
| Roll | Resolved tree decisions for an iteration. |
| Scope | A preset, tree node, block or cell owning values and modulators. |
| Span | Number of window-onset slices occupied by one form cycle. |
| Stage | Audio connection between adjacent cards. |
| Take | One recording of the final mix. |
| Variant | A resolved tree arrangement or a selected SynthDef graph. |
| Window | Interval in which a scope is active. |
| Writer | A source contributing to an inlet, parameter or bus. |

See [[Home]] for the full index.
