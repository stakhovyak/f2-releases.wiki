# Func

FUNC processes a control value or clock and retains state between evaluations. Its output
can feed arms, other modulator inlets and SEND.

## 1. Inputs and state

Signal processors use `value`. `count`, `flip`, `eucl` and `prob` use clock and settings;
they ignore `value`. Additional inputs are `amount`, `b` and `c`, depending on the processor.

Range-dependent operations use `[lo, hi]`, with a default of 0…1 for ordinary func cards.
Arithmetic operations use their input values. Arming the output provides destination-range
calibration through the arm's depth.

Timing quantities use beats: lag time, slew speed, sampling rate and integration follow
tempo. A 0.1-beat lag at 120 BPM has a 50 ms time constant.

## 2. The processors

### Smoothing and selection

| Processor | Controls | Operation |
|---|---|---|
| `lag` | Time in beats. | One-pole smoothing. |
| `slew` | Units per beat. | Rate-limited movement. |
| `quant` | Levels. | Snap to equal levels across the range. |
| `s&h` | Samples per beat. | Periodic sample-and-hold. |
| `fold` | Gain. | Reflect the input around range boundaries. |
| `latt` | Value list. | Snap to the nearest listed value. |

### Arithmetic

Here `a` is the value input.

| Processor | Operation |
|---|---|
| `×`, `+`, `−`, `÷` | Multiply, add, subtract or divide a and b. |
| `\|Δ\|` | Absolute difference between a and b. |
| `mod` | Remainder of a divided by b. |
| `lerp` | Interpolate from a to b by mix c. |
| `min`, `max` | Select the smaller or larger input. |

### Logic

Logical results use the range's low and high values.

| Processor | Operation |
|---|---|
| `cmp` | Compare a with the amount threshold. |
| `>`, `<` | Compare a with b. |
| `≈` | Compare absolute difference with tolerance. |
| `in` | Test whether a lies between lower b and upper c. |
| `and`, `or`, `xor`, `not` | Boolean combination. |
| `schm` | Hysteresis gate with separate opening and closing thresholds. |

### Clock and state

| Processor | Operation |
|---|---|
| `tsh` | Sample value on a clock edge; retain it between edges. |
| `count` | Advance a repeating N-step staircase. |
| `flip` | Alternate low and high on successive edges. |
| `↑edg`, `↓edg` | Produce a one-tick pulse on the input's rising or falling edge. |
| `∫` | Integrate value with rate and leak; reset on a wired clock edge. |
| `eucl` | Advance a K-in-N pattern with rotation. |
| `prob` | Deal a low/high result on each edge using its probability. |

An explicit clock edge crosses from below 0.5 to at least 0.5. The value remains sampled
between `tsh` edges. A `count` with N steps produces levels
`lo + (hi − lo)·index/(N − 1)` and wraps its index modulo N.

### Implicit window clock

With clock unconnected, `tsh`, `count`, `flip`, `eucl` and `prob` trigger at their scope's
window onset. The integrator runs continuously until an explicit reset is connected.
Connecting clock supplies the trigger timing directly.

At preset scope, each distinct onset group advances the sequence. Simultaneous voices in
one row/scene share a step and retain their assigned result. HOLD continuations share one
window; a gap starts another. A local phase wrap inside a held run adds no onset.

Defaults are count 4; eucl 8 steps, 4 pulses, rotation 0; prob 0.5. Structural restart clears
state. Pause/resume retains it; seeking reconstructs scheduled onset positions.

## 3. Window phase and triggers

`win` is a phase ramp from 0 to 1. A direct connection to clock crosses its threshold around
mid-window. Unconnected clock uses the onset directly. An explicitly inverted phase
`1 − win` supplies an opening edge; sampled positions can use a phase offset.

The **counts** control of an arm chooses its own, parent or destination window.
See [[Arm Kinds|Arm-Kinds]] and [[Windows]].

## 4. Chaining and display

Arms connect a source to the func's value or another exposed inlet. The output can drive
another func. For example, `dice → quant` produces stepped random levels, and `ramp → fold`
reflects a sweep within the func's range.

The plot shows input and output observations from the selected live occurrence, retaining
the current and previous windows. Clock-only generators omit the unused IN trace and value
control. Zoom, pan and fit adjust the visible range; focused bounds allow exact editing.

See also: [[Modulators]], [[Forms]], [[Routing]], [[Randomness]].
