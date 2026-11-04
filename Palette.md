# Palette

The Palette contains preset tiles with two-letter identifiers, an uppercase first letter,
and a preset colour. Presets are shared by every row and scene that uses them.

## Selection and creation

The `+` tile creates a preset from the built-in library or a project SynthDef. Click a tile
to select its preset and show its card chain. Shift-click selects several tiles without
changing the displayed deck.

A tile's context menu provides its colour and preset actions. Duplicating a preset creates
an independent variant. Editing a shared preset changes every use of it; cell and block
scope settings provide local overrides.

## Voices and articulation

The preset's Scope editor exposes voice count, articulation and modulation-window tail.
Voice count is **1 to 16**. Successive notes use the available voice slots; insufficient
slots cause voice stealing. Releasing notes can overlap fresh notes while slots remain.

| Articulation | Gate behaviour |
|---|---|
| RE-ATK | Each note re-attacks; its duration and legato value determine gate length. |
| LEGATO | The gate closes shortly before the next boundary and reopens for the note. |
| HOLD | Touching notes of the same preset and musical lane continue one gate. |

HOLD can continue across sequential blocks and loop boundaries. Block rows and parallel
branches form separate lanes. Gaps end a held run. A Sampler follows that merged gate,
so each touching cell does not restart its playhead.

Changing the voice count is structural. A continuing held note can retain its existing
pool until a fresh onset. See [[Polyphony|Polyphony]] for stacking and allocation limits.

## Stack and spread

**Copies** sets 1 to 8 layers per voice. One copy is the unstacked setting. Copy count is
structural; each copy receives the same note and gate.

A spread provides a named table with one value per copy, each from -1 to 1. Its targets are
parameters of this preset. Each target has an amount and a centred or upward direction.
The target knob displays the resulting copy positions. Spread values and amounts are live.
Changing the copy count resets the values to an evenly spaced distribution.

A preset modulator can target one spread copy value. Spreads cannot target another preset,
a deck or a rack effect. See [[Polyphony|Polyphony#spread]].

## Window tail

**Window tail** is a non-negative duration in beats, editable in increments of 0.01. Zero
adds no tail. It changes modulation lifetime independently of the instrument's gate and audio
release. Overlapping preset notes retain separate modulation instances.

Ramp ENV has its own release duration in beats. Its body follows the original source window
or span, and its release continues after that body closes. WIN+n does not extend that ENV
release again. See [[Windows|Windows]] and [[Forms|Forms]].

## Preset editing

The Scope editor provides voices, stack and spread, module routing and the preset's
modulator rails. Empty modulator rails begin collapsed; insertion separators add cards.
The deck holds the instrument and processor controls. Modulated knobs display their live
values and available voice or copy markers.

The module settings provide named audio output, external inputs, an optional control gate
and telemetry. Tree **OUT** selects the route to rack or custom buses for the corresponding
branch. A preset's own named output also supports audio connections between instruments.

A custom input on a preset processor follows that preset's active gate. A declared custom
bus can carry audio and control values independently. See [[Channels|Routing]].

## Deletion and undo

Deleting a preset clears its cells and updates palette references throughout the session.
Harmony assignments and affected audio-input references are updated with it. Inputs still
served by another writer remain connected. Undo restores the preset and affected references
as one operation.

See also: [[Card Chains|Card-Chains]], [[Harmony|Harmony]], [[Scopes|Scopes]].
