# Recipes

These patches use arms for parameter and inlet assignments. **μ** starts ordinary source
aim; releasing the assignment ends it, while Shift retains aim. **ω** selects a source from
the destination. Depth is set per connection.

## Window sweep

Create a `lin` ramp in the required scope with `from = 0`, `to = 1`. Arm it onto a parameter
with `add` and the required depth. The ramp traverses that excursion during each active
source window. The target's base value supplies the offset.

Set `span = 4` to distribute one sweep across four source-window starts. HOLD continuations
share a start; simultaneous voices of one preset within one row/scene share a slice.

## Window envelope

Choose ramp `env`, select ADSR and set attack and decay as fractions of the window. Set
sustain within the from/to range and release in beats. Arm it onto the target parameter.

The body follows the source window. Release begins from the current value at closure.
For a drawn contour, choose SEGS and place R at the body/release boundary.

## Repeated modulation

Create an `lfo` ramp with `from = 0`, `to = 1` and `rate = 4`. Select its shape with morph
and arm it onto a parameter. With `span = 1`, it completes four cycles during the source
window. Arm depth sets the excursion in destination units.

Place the source on a branch to limit its contribution to that branch's active window.

## Stepped random values

Create a `dice` ramp and connect it to a `quant` func's value input. Set the func's level
count, then arm its output onto the target. Use `latt` with an explicit value list for an
uneven set of allowed levels.

The source deal follows onset, loop timing and span state. A finite seed pins the pattern. A
macro
connected to seed selects deals while preserving each selected pattern's reproducibility.

## Window counter

Create a `count` func, set N and leave clock unconnected. Connect its output to the target.
It advances on each source-window onset and cycles through N levels. HOLD continuations do
not add a step. A choice branch advances only when reached.

Use `flip` for alternating low/high values, `eucl` for a K-in-N pattern, or `prob` for a
probability-controlled result at each onset. These processors ignore the value input.

## Clocked sample-and-hold

Connect a ramp to `tsh.value`. Connect a square LFO to `tsh.clock`. The func samples on the
clock's rising edges and retains each value until the next edge. Arm its output onto the
destination parameter.

Leaving the clock unconnected samples at the source-window onset instead. The LFO rate sets
the number of cycles inside its own window.

## Shared control bus

In a ramp or func's SEND section, select **new bus…**, enter a name and confirm. Select that
bus as the source of another parameter or inlet. Additional SEND writers use the same name;
the Buses sidebar's fold determines their control combination.

The same name can carry audio independently. Control values do not become an audio signal.

## Shared audio bus

Select a custom bus in a node's **out** section. Descendants that inherit that output feed
its summed audio through the node's processing. Add a receiver for the same name to another
preset or processing path and route that path to an output.

A receiving preset reads while its voices are active. Stopping it closes the incoming audio;
existing downstream effect tails can continue.

## Frequency-band processing

Open a tree node's deck and set LANE to two or three bands. Select LOW, MID or HIGH and add
processors to that band's chain. Use ALL for processing after the bands recombine.

The splitter receives the node's combined audio. Band chains can therefore apply distortion
to low frequencies and reverb to high frequencies without assigning children to bands.

## Harmonic frequency control

Select a voice in a harmony tree and activate its **μ**. Assign a cell for note control or a
Hz-valued parameter for frequency control. The destination determines the assignment type.

Configure its degree and follow behavior in the assignment menu. An attached cycle can
change values across scene iterations. Frequency assignments read the harmony voice while
its tree continues independently.

See [[Arm Kinds|Arm-Kinds]], [[Forms]], [[Func]], [[Harmony]], [[Routing]] and [[Decks]].
