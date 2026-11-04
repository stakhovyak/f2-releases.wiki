# Philosophy

F2 combines a phase-tree sequencer, scoped modulation and modular audio processing.

## Time

A row runs a loop measured in beats. Its tree divides that loop into windows for containers,
blocks and cells. Sequence and order divide time; parallel shares time; choice selects a
branch. The selected structure determines both note timing and modulation windows.

A ramp reads normalised phase inside its source window. `span` distributes its shape across
successive window starts. HOLD joins adjacent note windows. Simultaneous voices of one preset
within one row/scene share a span step. ENV can continue through a separately timed release
after its window closes.

See [[Tree Operators|Tree-Operators]], [[Windows]] and [[Forms]].

## Scope

Presets, tree nodes, blocks and cells hold values and modulators. Scope determines where a
contribution applies and its rank in value composition. Deeper `over` contributions take
precedence; equal-rank `over` contributions follow declaration order. Arithmetic layers apply
to the resulting value.

A deck processes its holder's audio path. Preset-level modulation applies to preset voices;
deck parameters use their own targeting rules.

See [[Scopes]] and [[Value Composition|Value-Composition]].

## Connections

An arm connects a source to a specific parameter or modulator inlet. One source can have
several targets; a target can receive several sources. Each connection retains its own kind
and depth. Its contribution follows the source's activity window.

Custom buses provide named control and audio routes. Control writers use the bus's fold rule;
audio writers sum. Receivers read the corresponding signal domain. A bus declaration alone
does not route audio to the output device.

See [[Arm Kinds|Arm-Kinds]] and [[Routing]].

## Randomness

Tree choices and random forms use seeds. A fixed seed and the same structural state reproduce
the same decisions. Stateful choices also depend on their preceding decisions. Audio can
contain independent randomness inside a synth or effect.

See [[Randomness]].

## Runtime

The core evaluates time, structure and modulation. The audio server renders instruments and
effects. The interface edits the document and displays playback telemetry. Structural changes
are scheduled at confirmed boundaries; live parameter values update during playback.

See [[Architecture]].
