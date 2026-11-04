# Forms

A ramp form maps its window phase and `from`/`to` bounds to a control value. `span` distributes
that phase across successive onsets. Writers into `phase` follow the inlet composition rules.

## Continuous

| Form | Behaviour |
|---|---|
| `lin` | Linear interpolation from `from` to `to`. |
| `exp` | Exponential interpolation; a zero `from` value uses 0.001. |
| `log` | Fast initial movement followed by a cubic approach to `to`. |
| `sin` | Cosine ease-in-out between the bounds. |

## ENV

`env` provides ADSR, AHDSR, AR, AD, PLUCK, SHOT and SEGS. Its stage controls follow the
reusable synth ENV family. Modulation body stages use window fractions; release uses beats.

| Shape | Body | Closure |
|---|---|---|
| ADSR | Attack, decay to sustain, hold. | Release from the current value. |
| AHDSR | Attack, hold at peak, decay to sustain, hold. | Release from the current value. |
| AR | Attack, hold at peak. | Release from the current value. |
| AD | Attack and decay, with optional looping. | Body ends without a separate release. |
| PLUCK | Attack and shaped decay. | Gate release from the current value. |
| SHOT | Fade-in, hold and fade-out. | Body ends without a separate release. |
| SEGS | Drawn points before the R boundary. | Drawn points after R, over rel beats. |

**Analog** uses fixed curves. **Digital** and **Relative** expose adjustable stage curves;
Relative evaluates like Digital. Drag a curve diamond vertically to bend its
stage. Round handles edit stage endpoints. SEGS opens the shared point editor; moving R
changes the body/release split while preserving the drawn points.

### Timing and levels

- `atk`, `hold`, `dec`, `fadeIn` and `fadeOut` are fractions of the body.
- Durations whose sum exceeds one scale together to fit the body.
- `susl` is a level in the `from`/`to` range.
- `rel` is an independent duration in beats.
- `releaseAt` is the normalized SEGS body/release boundary.
- `atkC`, `decC` and `relC` control stage curvature where the model exposes them.

Defaults are attack 0.1, hold 0.1, decay 0.15 and release 0.25 beats. Sustain defaults to the
midpoint of `from` and `to`. Digital attack, decay and release curves default to 0, -4 and -4.

### Release

The body follows the original source window, including merged HOLD runs and excluding
`WIN+n`. Early note-off and audio-gate overlap do not move that boundary. At closure,
release begins from the actual current output, including closure during attack or a span
slice. Release requires no `WIN+n` and consumes no additional span step.

Polyphonic preset voices retain their own releases while later voices begin. An ordinary
non-polyphonic onset replaces its preceding release. A release keeps modulation and its
connected deliveries alive; it triggers no extra note. Completion, stop and voice retirement
remove that contribution. See [[Windows]].

## Oscillating

`lfo` runs `rate` periods per window. `morph` blends phase-aligned sine at 0, triangle at 0.5
and square at 1. Bounds set the output excursion. Rate follows window length and tempo.

## Stepped

`step` divides the window into N equal time intervals and produces N levels from `from` to
`to`. N comes from the steps control, with a minimum of two.

`slew` traverses the same levels with a cosine transition over the first quarter of each
interval between levels.

## Stochastic

| Form | Signal | Controls |
|---|---|---|
| `rand` | A seeded random value at each step. | Rate, minimum four steps. |
| `dice` | A seeded stepped pattern using its own deal. | Rate, minimum one step. |
| `drift` | A smooth sum of two seeded sine phases. | Speed. |

All three use the modulator's deal. Their outputs differ for the same seed through their
form-specific construction. An explicit seed pins the pattern. At span 1, generated deals
depend on loop iteration and source onset. HOLD through a loop boundary can receive another
deal without an onset. For span greater than one, the onset group supplies the shared deal
across its N slices. See [[Randomness]].

## Exact formulas

For phase `t` in `[0, 1)` and `s = to − from`:

| Form | Value |
|---|---|
| `lin` | `from + s·t` |
| `exp` | `from · (to/from)^t`, using 0.001 for zero `from`. |
| `log` | `from + s·(1 − (1−t)³)` |
| `sin` | `from + s·(0.5 − 0.5·cos(πt))` |
| `lfo` | `from + s·osc((t·rate) mod 1, morph)` |
| `step` | `from + s·floor(t·N)/(N−1)` |
| `rand`, `dice` | `from + s·roll(deal, stepIndex)` with form-specific seed handling. |
| `env` | Selected body contour followed by its independent release. |

Data-row `line` interpolation uses the linear form; `smooth` interpolation uses cosine
easing. See [[Data Blocks|Data-Blocks]].

## Preview

ENV displays its body and release separately. The SPAN view numbers the displayed onset
slices. Live markers and retained traces come from observed output. Random scopes display
the output range and observations as playback proceeds.

See also: [[Modulators]], [[Func]], [[Randomness]], [[Windows]].
