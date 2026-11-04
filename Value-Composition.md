# Value Composition

Parameter layers and inlet writers combine through scope rank and a composition mode.
Arms expose additive and ducking landings; custom control buses expose their own fold.

## 1. Layers on a parameter

A cell's final parameter value is assembled in this order:

1. Read the base cascade from cell, block, tree and preset settings.
2. Apply active override layers from senior to junior scope.
3. Apply arithmetic layers on top of the override result.
4. Clamp to the declared parameter range.

At equal rank, override layers follow declaration order; the last active declaration wins.
A closed layer contributes nothing. Preset modulation is evaluated for its sounding voices.

| Mode | Operation |
|---|---|
| `over` / `override` | Replace the accumulated value with a base-reactive override. |
| `sum` / `+` | Add the layer. |
| `mul` / `×` | Multiply by the layer. |
| `min` | Select the smaller value. |
| `max` | Select the larger value. |

An override follows live changes to the base relative to its reference base. An additive arm
retains its depth in destination units as that base moves. Ducking scales the result after
additive arms. See [[Arm Kinds|Arm-Kinds]].

## 2. Example

For a base of 0.20, consider preset override 0.30, block override 0.55, cell override 0.10
and an additive layer of 0.07.

| Active layers | Result |
|---|---|
| Preset, block, cell and additive | `0.10 + 0.07 = 0.17` |
| Preset, block and additive | `0.55 + 0.07 = 0.62` |
| None | `0.20` |

The additive layer applies after the active override chain.

## 3. Inlet fan-in

Writers into one inlet follow scope rank. Equal-rank overrides follow declaration order;
the last active override wins. Arithmetic writers combine on top of that result.

The inlet's own constant supplies its fallback. Channel sources are scaled at their
connection. In-patch writers take precedence over the channel fallback. Missing ordinary
sources disappear when their windows close. Feedback reads the previous tick.

A target can retain several assigned sources while only a subset is active. Sequence and
order windows open those sources at different times; parallel branches can overlap them.
With its default block carrier, a data-row assignment includes only that block. An explicitly
widened carrier can combine reached data rows on the same lane.

## 4. The scope bus

The scope bus displays the base, applicable layers and composed result for the selection.
Inactive layers remain distinguishable from active contributions. Parameter inspection
exposes the available layer-editing actions.

A live ghost on a control shows the composed value. Polyphonic voices can have distinct
values at the same time. See [[Modulators]] and [[Scopes]].

## 5. Clamping and ranges

Declared parameter ranges determine final clamping. Unit specifications and built-in control
ranges supply defaults; an explicit parameter range changes the working span.

Arm geometry describes the configured excursion. Several sources can reach a boundary
together even when each individual depth fits the range. A combined reach band describes
possible extremes, while live clamp markers describe the current value.

Custom bus `lo` and `hi` calibrate arms that read its control signal. Its fold combines
writers independently of parameter-layer ranking. Audio streams sum their writers.
See [[Routing]] for shared control/audio buses.

See also: [[Scopes]], [[Routing]], [[Windows]].
