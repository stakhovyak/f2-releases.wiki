# Polyphony, Stacking and Spread

## Note, voice and copy

| Term | Meaning |
|---|---|
| Note | A played event or a touching HOLD run with a musical window. |
| Modulation instance | The preset's modulation state for a particular note window. |
| Voice | One slot in a preset's pool, available for an active note or its release. |
| Copy | One layer inside a voice, sharing its note and gate. |
| Spread | Per-copy offsets applied to selected parameters of the same preset. |

Presets provide **1 to 16 voices** and **1 to 8 copies per voice**. Separate rows maintain
separate playing pools. Copies add their audio levels; increasing their count can increase
output level and processing cost.

## HOLD and musical lanes

Touching notes of the same preset continue one gate when they occupy the same lane.
Overlap alone does not join notes. A gap ends the run.

Block rows match by row index across sequential blocks. Row 0 can continue into a
single-row block. Different rows and parallel branches remain separate lanes. A sequence,
order or choice preserves the lane through the selected path. Runs can continue across
loop boundaries when the neighbouring musical events touch.

The held run has one onset and one source window. Preset ramps use that window, and the
Sampler playhead continues until a fresh note begins. Cell-scope modulation keeps its
individual cell windows.

## Allocation and structural edits

Notes use the available voice slots. Reusing an occupied slot steals its previous note.
A release can continue while another slot begins a note. Voice count limits sounding
voices independently of the modulation windows represented by the arrangement.

Changing voice count, copy count or chain structure rebuilds the affected pool at its
scheduled boundary. A continuing HOLD run can defer replacement until a fresh onset.
Rebuilding can reset modulation state and processor tails.

## Per-note modulation

Preset-scope modulators retain independent state for overlapping note windows. Block,
cell, tree and global sources contribute through their applicable scope and target routes.
An external source can fan out to several notes without becoming a separate source for
each voice.

Ramp span and the clock-only Func modes use onset groups. Simultaneous starts of one
preset's modulator in one row and scene share a step; the next distinct onset advances it.
A held continuation keeps its step. With span N, a window receives one of N slices in
cyclic order and retains that slice while it is active.

A polyphonic ramp ENV can release for an old note while a fresh instance starts. The
release begins from the value reached when its body closes. A non-polyphonic source's
fresh onset replaces its preceding release. A modulation release keeps only its relevant
state and deliveries alive; it does not create an audio note.

A reader outside a preset's per-note parameter layers receives one representative instance
of its published modulation channel. It cannot select arbitrary simultaneous notes through
that channel. Sub-notes generated inside one cell share that cell's modulation instance.

## Spread

Each spread contains one value per copy in -1 to 1 and a list of parameter targets. A target
adds an offset after normal modulation composition, then the result is clamped to the
parameter's range.

| Direction | Offset for copy value x and amount a |
|---|---|
| Centred | `a * x / 2` |
| Upward | `a * (x + 1) / 2` |

Several spreads add their offsets. Changing a slider or target amount is live. Changing
copy count resets the sliders to an evenly spaced distribution from -1 to 1.

A modulator belonging to the preset can target a copy's spread value. The resulting value
remains within -1 to 1. Macro and spread assignment cannot target another spread's copy
value. Removing the copy or spread removes its related assignments.

Spread targets belong to this preset. They cannot address another preset, a modulator
inlet, a deck or a rack effect. A preset's post-divider chain processes the sum of copies;
its shared processors have no individual copy offsets.

## Limits

- Multiple rhythm events inside one cell share one cell-level modulation instance.
- A voice stolen by another note stops representing the older note's sound.
- Published modulation channels expose a representative note; per-note parameter layers
  retain the other instances.
- More voices, copies and per-voice processors increase processing and audio-bus use.
- Meters and scope displays can select or aggregate voices; their display count does not
  define the voice allocation limit.

See also: [[Palette|Palette]], [[Card Chains|Card-Chains]], [[Modulators|Modulators]],
[[Windows|Windows]].
