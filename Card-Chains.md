# Card Chains

A preset contains a left-to-right chain of source and processor cards. The selected preset's
chain appears in the bottom deck panel.

## Signal flow

- A source adds sound to the current stage. Adjacent sources form layers.
- A processor reads the current stage and writes the next stage.
- The final stage passes through the preset's output level.

For example, Polysynth followed by Comb, Sampler and Shimmer mixes the Sampler with the
Comb output, then sends their sum through Shimmer.

Each voice and stack copy owns its own stages before the post divider. Source cards share
the voice's note, gate and trigger. A processor connected inside a chain processes the
incoming signal continuously; its standalone amplitude envelope is inactive there.

## Card controls

`+` separators insert cards. Drag a card's header to reorder it. Its menu provides bypass,
rename, replacement and deletion. Bypass preserves settings and removes the card from the
active audio path. Reorder, insertion, removal and bypass are structural edits applied when
the row's updated program lands.

Card parameters have stable identities such as `poly.cut` or `smp.pos`. Reordering a card
preserves its modulation targets. The preset also has an overall note frequency and level.
Individual card levels remain separate controls.

The card's **IN** block holds external inputs and input conditioning. **OUT** holds its
output level and available wet/dry controls. **EQ+** is a separate processor. Instruments
and processors can also have their own filter, cabinet or other timbral controls.

## Post divider

The post divider separates per-voice processing from a shared chain. Cards after it process
the sum of the preset's voices and copies, once per preset pool in each row.

Only processors can stand after the divider. Sources added at that position are placed
before it. A valid divider leaves cards on both sides. Removing the final card on either
side removes the divider. Bypass preserves the card's side.

A shared reverb or compressor remains active between notes while its pool exists. Its
parameters receive one composed value, including applicable active scope layers. Preset
polyphony produces no separate post-processor value for each sounding note.

The preset's output follows the post chain. A custom output after a post chain carries its
summed signal. Structural changes that rebuild the pool can restart processor tails.

## External audio inputs

[[Custom audio buses|Routing]] connect separate presets, tree outputs and rack nodes.
A chain connection passes its stage in the current audio cycle. A custom-bus connection
carries the preceding audio block and permits feedback paths.

Preset processors receive external audio through their preset's active gate. An inactive
receiver preset contributes no continuous monitoring path. Receivers in a standing deck or
rack follow that holder's lifetime.

A Sampler in HOLD follows the merged note gate across adjacent cells. A fresh note triggers
its playhead and envelope. See [[Sampler|Synth-Modules#sampler]].

## Macros

Preset macros are named controls with target ranges. A target maps the macro's value from
its lower bound to its upper bound. Macro values can also be used as modulation sources.
Their targets belong to the preset. The separate Macros sidebar provides global macros.

Cell and other applicable scope layers compose with a macro's contribution under the
normal [[value-composition rules|Value-Composition]].

## Nested reverb chains

Reverb provides **WET** and **TANK** chip rails. Each holds up to four processor cards.
Nested cards cannot contain another nested chain.

- **Wet FX** process the wet signal after the reverb's width and wet gain, before dry/wet mix.
- **Tank FX** process the FDN feedback return. They are available with the FDN engine.
  Other engines preserve the stored Tank FX chain while disabling it.

A tank chain adds an audio-block return delay. The return level is bounded against the
level sent into that loop, so added gain is compensated. Attenuating a tank return can
shorten the decay. This level control applies to the combined return signal.

Click a chip to open its processor beside the Reverb. Its menu can reorder it within its
chain, bypass it, rename it or remove it. Closing the editor preserves the processor.
Nested parameters retain their own identities and accept modulation.

A nested chain follows its Reverb's placement: per voice and copy before the divider,
shared after it, or once in its [[deck|Decks]]. FDN Tank FX processing also scales with
the selected FDN order.

See also: [[Synth Modules|Synth-Modules]], [[Palette|Palette]], [[Polyphony|Polyphony]].
