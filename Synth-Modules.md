# Synth Modules

F2 provides source instruments and processors for [[preset chains|Card-Chains]],
[[decks|Decks]] and supported nested chains. Sources generate audio. Processors read
an incoming stage and produce the next stage.

Card knobs are live parameters. Structural choices such as an oscillator model, filter
family or processing layout take effect when the updated playing program lands.

## Source instruments

| Instrument | Main sections | Structural choices |
|---|---|---|
| Polysynth (`polysynthU`) | Two oscillators, blend, sub/noise, filter, filter envelope, amplitude ENV, output | 1/2/4/8/16 unison voices per oscillator; filter and ENV models |
| Polymer (`polymerU`) | Oscillator, sub, noise, phase modulation, filter, envelopes, output | Sine, Tri, Pulse, Saw, Union, Phase1, Swarm, Bite or Scrawl; filter and ENV models |
| Sampler (`samplerU`) | Sample and slices, play engine, filter, envelopes, output | Repitch, Cycles, Textures, Spectral or Fragments; single/sliced playback |
| FM-4 (`fm4U`) | Four operators, modulation matrix, noise, ENV, note and output | PM or linear FM; ENV model |
| Phase-4 (`phase4U`) | Four phase-distortion oscillators, matrix, filter, envelopes, X-Y editor | Filter and ENV models |

### Polysynth and Polymer

Polysynth provides pitch, octave, shape, pulse width, sub, sync, retrigger, detune, width
and pan for each oscillator. Its blend modes are MIX, NEG, WIPE, AM, SIGN and MAX.
Shared note controls include pitch and glide.

Polymer exposes controls appropriate to its selected oscillator model. Scrawl uses an
editable cycle shape. Sub, noise, phase modulation, filter feedback, glide, gain and pan
remain separate controls. Filter feedback includes an audio-block feedback delay.

### FM-4 and Phase-4

An FM-4 operator provides a frequency ratio, Hz offset, output level, send depth and a row
of modulation amounts from operators 1 to 4 and noise. A ratio numerator of zero makes
the Hz control determine its frequency. Turning off an operator removes its modulation
connections while its output level remains a separate setting.

PM matrix amounts represent phase deviation. FM amounts represent frequency deviation
relative to the receiving operator. Connections from higher-numbered operators to lower
ones are immediate; reverse-direction connections use an audio-block feedback path.
Noise is a modulation source.

Phase-4 adds SAW, SQR, PLS, DBL and RES phase warps, formant, shape, modulation depth,
stereo detune, pan, retrigger and filter-modulation amounts. Global SHAPE and MOD scale
the corresponding oscillator settings. Its X-Y editor changes each oscillator's shape
and modulation depth; the axes follow those controls' ranges.

## Sampler

The sample window provides file selection, start/end and loop markers, slicing and live
playheads. Waveform and spectrum are alternative display modes. Modulated read and loop
boundaries display their effective positions.

| Engine | Operation | Main controls |
|---|---|---|
| Repitch | Tape-style playback; speed affects pitch | Speed, pitch, direction and loop controls |
| Cycles | Captured periods with separate time and pitch controls | Character, modulation, harmonics and fundamental |
| Textures | Granular playback | Grain size, motion, grain envelope and repeats |
| Spectral | FFT playback and stretch | Onset preservation, formants, harmonic bend and quantization |
| Fragments | Independently controlled grains | Density/rate, direction, phase dispersion, latch rate and survival |

The per-voice grain cap is 16, 32, 64, 128 or 256. Spectral quality selects low, medium,
high or ultra analysis resolution. Required sample analysis can finish after playback
starts; spectral output waits for its analysis. Onset, pitch and automatic-beat slicing
use a division grid while their analysis is pending. Analyzed root falls back to the
manual root during that interval.

Slicing modes are divisions, beats, onsets, pitch and manual cuts. Beat slicing uses
analyzed tempo in Auto mode and file BPM in Manual mode. Beat lengths include straight,
triplet and dotted divisions. Sample selection, analysis settings and slice-table edits
can rebuild resources at a playing boundary.

**HOLD** continues the head across touching cells in one merged musical gate. A fresh note
restarts playback. The `play` position offset (`pos`) remains live, including arm modulation,
within the current read window. With Freeze enabled, position controls the stationary head.

In sliced playback, **step** selects the active slice. A live change preserves normalized
position: 40% through the previous slice becomes 40% through the selected slice. The change
preserves the current envelope phase. A fresh note trigger starts the selected slice anew.

Repitch uses a 3 ms crossfade between readers for live step changes. A reader is reassigned
when its contribution reaches zero. Faster requests can combine into the latest pending
selection. The next transition uses the current relative position. Loop crossfade separately
controls transitions at the loop boundary.

SHOT uses the sample read window as its body duration. Its fades remain editable. Freeze
is unavailable with SHOT. Other envelope modes retain their own gate or trigger semantics.

### Additional sources

| Source | Main controls |
|---|---|
| Sub (`subU`) | Drive, pitch-envelope amount and decay, click |
| Chip (`chipU`) | Wave, pulse duty, bits, sample rate, filter, arpeggio and vibrato |
| Harmonic (`harmU`) | Harmonic count, slope, odd balance, stretch and shimmer |
| Pad (`padU`) | Detune, width, sub amount, movement and tone |
| Grain (`grainU`) | Sample, read position, pitch, mode, grain rate/size/jitter/spread/envelope |
| Chaos (`chaosU`) | Chaos, rate and blend |
| Stochastic (`stochU`) | Density, probability and decay |
| Noise (`noiseU`) | Crackle, resonance and pitch sweep |
| FM Oscillator (`fmOscU`) | Ratio and external FM depth |
| PM Oscillator (`pmOscU`) | Ratio and external PM depth |

These sources retain their applicable envelope and output controls. Grain, Chaos,
Stochastic and Noise also retain their source-specific three-band timbral EQ.

## Processors

The **IN** block exposes available audio ports and gain, damping and saturation.
**OUT** exposes output level, dry/wet mix where available, and device-specific wet controls.
Shared equalization is provided by the standalone EQ+ processor.

| Processor | Main controls and options |
|---|---|
| Comb (`combU`) | Comb frequency, feedback, damping and mix |
| Convolution (`convU`) | Impulse source/channel layout, trim, tune, envelope, span, gain, predelay, brightness, width and mix |
| Fold (`foldU`) | Drive, fold, crush, tone and mix |
| Modal (`modalU`) | Excitation input, inharmonicity, brightness, decay, click and noise |
| Pluck (`pluckU`) | Excitation input, feedback, damping, burst and burst frequency |
| Receiver (`recvU`) | Four inputs, gains, fold, strategy, depths, normalization, width and mix |
| Scatter (`scatU`) | Grain count, scatter, duration, pitch dispersion, lookback, threshold and width |
| Shift (`shiftU`) | Frequency shift, feedback and mix |
| Shimmer (`shimU`) | Pitch ratio, dispersion, feedback and mix |
| Spectrum (`specU`) | Smear, bin shift, freeze, spectral comb and mix |
| Stutter (`stutU`) | Slice length, pitch, chance, lookback and mix |
| Transient (`tranU`) | Transient, body and snap |
| Vocoder (`vocU`) | Carrier/modulator inputs, sensitivity, hardness, attack and release |
| Cross-Spectrum (`xspecU`) | Carrier/modulator inputs, mode and mix |
| Filter (`fltU`) | Shared filter model, cutoff, resonance, envelope, shaper and mix |
| Transient Control (`tctrlU`) | Detector/sidechain, fast and slow response, sensitivity, attack/sustain, lookahead and mix |
| De-Esser (`dessU`) | Band frequency/slope, threshold, attack/release, amount, listen and mix |
| Dynamics (`dynU`) | Detector/sidechain, attack/release, upper/lower threshold, ratio, knee, lookahead and mix |
| Peak Limiter (`plimU`) | Ceiling, release, 1/2/5/10 ms lookahead and mix |
| Reverb (`spaceU`) | Engine, size, decay, damping, diffusion, early/late balance, modulation, freeze, wet gain and mix |
| EQ+ (`eqxU`) | Up to eight editable bands, dynamics, channel placement, analyzer and gain compensation |
| Tool (`toolU`) | Width, pan, channel polarity and output level |
| Saturator (`satU`) | Drive, transfer curve, tone and mix |
| Amp (`ampxU`) | Drive, bias, presence, one/two stages, cabinet and mix |

Processor amplitude envelopes are inactive while a chain input is connected. Resonators
such as Modal and Pluck still respond to excitation and their internal decay controls.
Saturator and Amp operate without oversampling; nonlinear settings can introduce aliasing.

### Convolution

Bus mode captures an impulse from its kernel input. Sample mode prepares a selected audio
file. The sample button is embedded in the impulse window. Wave and volume views expose
trim endpoints and the three-point impulse envelope.

Sample controls include start, length, tune, envelope start/mid/end and midpoint time.
They commit when a drag ends and require impulse preparation. Channel layout selects how
the impulse's channels are used. Preparing or replacing an impulse can restart its tail.
Sample mode has partition latency; predelay adds its own delay.

### Reverb

Engines are Free, FDN, GVerb, Plate, JP and Grey. FDN supports order 4 or 8 and one- or
three-band tank arrangements. Wet FX process its wet output. Tank FX process its feedback
return with FDN. Each nested chain holds up to four processors.
See [[nested reverb chains|Card-Chains#nested-reverb-chains]].

### EQ+

EQ+ supports **eight bands maximum**. Adding a band in the plot reuses a disabled band or
expands the processing capacity in pairs: 2, 4, 6, 8. The plot is the band-selection and
editing surface; each selected band has its own parameter controls.

Shapes are low cut, high cut, low shelf, high shelf, peak, notch, dual shelf, band-pass,
tilt and all-pass. Frequency covers 20 Hz to 20 kHz, gain -24 to +24 dB, and Q 0.1 to 18.
Cut slopes are 6, 12, 18, 24, 36, 48, 72 and 96 dB/octave. Applicable shapes also expose
resonance. Controls unused by a shape are unavailable.

Drag a band to change frequency and gain; cuts use resonance on the vertical axis. Spread
handles and the wheel adjust width. The resonance handle adjusts resonance. Double-click
empty space to add a band, or a node to toggle it. The context menu selects shape, slope,
bypass, channel placement and dynamics. Selection supports a box, multiple bands and undo.

Bands can act on ST, L, R, M or S. Dynamic mode provides threshold, range, ratio, attack,
release, detector source and above/below direction. Detector choices are self, external
and band. Global controls include frequency shift, gain depth, adaptive Q and automatic
gain compensation. Hold SOLO to audition the selected band.

The emphasized response line shows the combined EQ curve. Input and output spectra show
the measured card stages. Analyzer tools include peak hold, freeze, tilt, piano reference
and another card's spectrum. The comparison source can expose overlapping spectral regions.
A dragged spectrum peak creates a bell band. Display channel and gain range affect the view.

## Shared filter

Filter families are Poly, LD, MG, Sallen-Key, SVF, Comb, XP, Vowels, Fizz, Rasp and Ripple.
Available modes depend on the selected family. Common controls include cutoff, resonance,
drive, key tracking, envelope amount, frequency modulation and shaper. The model selector
is structural; supported continuous parameters remain live.

A source's filter spectrum shows the source card's full output, including its amplitude
shape. The Filter processor's spectrum shows its input stage and full output, including
its dry/wet mix. Displayed spectra are measured at card boundaries.

## Shared instrument ENV

| Model | Stages and behaviour |
|---|---|
| ADSR | Attack, decay, sustain and gate-controlled release |
| AHDSR | Attack, peak hold, decay, sustain and release |
| AR | Attack, sustained peak and release |
| AD | Triggered attack/decay; optional loop |
| PLUCK | Triggered decay with a gate-controlled release |
| SHOT | Fade-in, body and fade-out |
| SEGS | Drawn one-shot contour with a length control |

Instrument stage times are seconds. Analog, Relative and Digital select the applicable
curve behaviour; Relative currently follows Digital. Editable models expose stage curvature
handles. Fixed or unused curve controls remain unavailable.

Ramp ENV shares the model vocabulary and visual controls, with body time measured in
source windows and release in beats. Drawn ramp SEGS has a separate release boundary.
See [[Forms|Forms]] for modulation timing.

## Spectra and meters

Frequency scopes can display card input and output spectra while their cards are visible.
Source cards have output spectra. The analysis covers 20 Hz to 20 kHz in 128 bands, with a
separate level scale. Meters and spectra are measured data; response curves depict the
control settings. They can therefore show different information during modulation.

At most 16 cards are analyzed concurrently. A further visible card can show its response
curve while waiting for an analysis slot. Rack cards do not provide this spectrum view.
Nested and deck cards use the corresponding playing holder. FFT resolution limits the
precision of low-frequency peaks.

## Named audio inputs

Several writers to one custom audio bus sum. Preset voice inputs use the corresponding
voice slots. A standing deck or rack receiver can read the combined signal. An audio-bus
handoff introduces one processing block of delay and supports feedback routes.

Receiver accepts up to four sources. Its Left, Carrier and Pairs folds combine them under
SUM, DIFF, XFADE, AM, RING, RING2, MAX or MIN. Per-input depths and master depth control
contribution; normalization and width shape the received result.

Preset processor inputs are gated by their receiving preset. A custom bus alone creates
no audible path. See [[Channels|Routing]], [[Rack|Rack]] and [[Decks|Decks]].

## Project synths

Project SynthDefs follow the [[custom synth contract|Writing-Synths]]. Their published
parameters, inputs and supported structural options become card controls. Shared library
helpers are available during compilation. The built-in instrument layouts described here
apply to their corresponding built-in units.
