# Writing Synths

A `.scd` file in `Synths/` can define instruments and named presets. F2 compiles project files
with the installed `sclang` when the asset folder opens and when a watched file changes.

## Plain SynthDef

```supercollider
SynthDef(\mySynth, {
    |out = 0, gate = 1, freq = 200, pitchLag = 0, amp = 0.5, pan = 0,
     atk = 0.01, dec = 0.3, sus = 0.7, rel = 0.5, curve = -4|
    var pitch = Lag.kr(freq, pitchLag);
    var env = EnvGen.kr(Env.adsr(atk, dec, sus, rel, 1, curve), gate, doneAction: 2);
    var sig = SinOsc.ar(pitch) * env * amp;
    Out.ar(out, Pan2.ar(sig, pan));
}).add;
```

| Control | Meaning |
|---|---|
| `out` | Output bus assigned by the player. |
| `gate` | Note gate, including articulation. |
| `freq` | Note frequency in Hz. |
| `amp`, `pan` | Level and stereo position. |
| `pitchLag` | Frequency smoothing for glide. |
| `atk`, `dec`, `sus`, `rel`, `curve` | Envelope controls exposed as parameters. |

A plain synth without `i_free` gets a node at note onset. Its envelope must free the node when
finished. HOLD continuations retain the node. A reused voice can retain its current frequency
for glide; a fresh node begins at its initial frequency.

A synth declaring `i_free` uses persistent voice nodes. Its envelope uses
`doneAction: i_free`; the player supplies zero while the pool owns the voice.

Additional non-system controls appear as parameters. Declare ranges for controls whose useful
range differs from the inferred default.

## Unit contract

A unit supports persistent voices and card-chain processing. Its controls include `out`,
`gate`, `t_trig`, `amp`, `i_free` and the envelope family. Pitched units also take `freq`.

- Use `doneAction: i_free` for voice envelopes.
- Drive gated envelopes from `gate`. Use `t_trig` for onset-sensitive DSP resets.
- Sanitize outgoing audio and remove DC where required by the signal path.
- External port inputs use `InFeedback`; an unconnected port is `-1` and contributes silence.
- Feedback through external ports introduces one audio-block delay.

### Processor input

A processor declares `chainIn = -1`. Read an assigned chain input with `In.ar`, combine it
with the primary external input, then apply input conditioning. A negative index contributes
silence. Secondary ports remain independent.

A processor's own envelope is bypassed while it runs inside a chain:

```supercollider
var envG = EnvGen.kr(Env.adsr(atk, dec, sus, rel, 1, curve), gate, doneAction: i_free);
var env = Select.kr(chainIn >= 0, [envG, 1]);
```

Standalone and external-port use retain the gated envelope. `~f2CondIn` provides gain,
damping and saturation for input conditioning. These audio helpers do not create interface
sections automatically.

## Parameter ranges

`~f2UnitSpecs` describes control ranges and presentation:

```supercollider
~f2UnitSpecs[\mySynth] = (
    freq: (min: 20, max: 20000, warp: \exp, unit: "Hz", label: "frequency"),
    amp: (min: 0, max: 1, warp: \lin, label: "level")
);
```

Fields are `min`, `max`, `warp`, `unit`, `label` and optional `sel`. A `sel` array supplies
labels for a discrete control. Controls without a spec derive a range from their defaults.

## Structural menus

A structural menu selects a generated SynthDef variant. Register a generator and its options:

```supercollider
~f2UnitGen[\myTone] = { |opts, name|
    var bright = opts[\shape] == \bright;
    SynthDef(name, {
        |out = 0, gate = 0, t_trig = 0, freq = 220, amp = 0.3, i_free = 0,
         atk = 0.01, dec = 0.1, sus = 0.8, rel = 0.2, curve = -4|
        var env = EnvGen.kr(Env.adsr(atk, dec, sus, rel, 1, curve),
            gate, doneAction: i_free);
        var sig = if(bright) { Saw.ar(freq) } { SinOsc.ar(freq) };
        Out.ar(out, Pan2.ar(Sanitize.ar(LeakDC.ar(sig)) * env * amp));
    })
};
~f2UnitOpts[\myTone] = (shape: (values: #[\soft, \bright], def: \soft, label: "shape"));
~f2UnitGen[\myTone].value((shape: \soft), \myTone).add;
```

The generator receives all selected options and the required definition name. Return a
SynthDef with that name. All variants must expose compatible controls.

The compile builds menu combinations up to 64 variants per unit. Above the cap, the base
remains available and structural menus are disabled. Resource options and continuously valued
controls do not generate combinations.

Variant names include non-default options. Punctuation in option names is encoded as `_`;
colliding names are reported. A failing generator or invalid return value is reported and the
affected variant remains unavailable. A plain SynthDef without a generator has no generated
structural menus.

## Named presets

```supercollider
~defs[\myBass] = (
    instrument: \mySynth,
    atk: 0.001, dec: 0.25, sus: 0.3, rel: 0.4,
    amp: 0.4
);
```

Registered presets appear in the [[Palette]]. Their values are defaults for the instrument's
controls.

## Generated tables

Register a generated waveform with `~f2Table.(\name, samples, sr)`. `samples` is the sample
array and `sr` its reference rate. Name the table in a preset as `buf: \name`.

Table generation must finish synchronously during compilation. The compile has no live audio
server; asynchronous work waiting on server replies cannot complete there. F2 writes the
table to the project's generated-data folder and loads it with the sample resources.

## Reloading and errors

Saving a watched `.scd` file recompiles the project. Palette's reload control and Shell →
`export ctx` request the same operation. Parse errors and unresolved classes fail compilation
with the file and available location. Runtime failures are reported for the affected files.

Updated definitions apply to subsequently created nodes. Restart a row to replace its existing
voices. Custom UGens need installed language classes and plugins compatible with the selected
audio server.

See [[Synth Modules|Synth-Modules]], [[Card Chains|Card-Chains]],
[[Writing Effects|Writing-Effects]] and [[Project Structure|Project-Structure]].
