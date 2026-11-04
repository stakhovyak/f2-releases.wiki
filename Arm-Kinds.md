# Arm kinds

An arm connects one source to a parameter, a modulator inlet or a structural tree value.
It has a source, a destination, a kind, a depth and optional timing or source controls.
A source can have several arms; a destination can receive several sources.

## 1. The shape of an arm

The source's output range is normalized to 0…1. The arm transforms that signal and scales
it by its depth. For an additive arm, depth is expressed in destination units. A centred
arm places half its excursion on each side of the base value.

Arms retain their identity when their depth or settings change. Creating an arm leaves the
source card in its scope and creates no additional user card. Removing a source or target
invalidates its connections.

An ordinary arm contributes while its source window is open. Its rest setting operates
inside that lifetime. An explicit ENV release can keep its connected deliveries active
through the release. See [[Windows]] and [[Forms]].

## 2. The kinds

For ordinary modulation, click **μ** on a source to aim it. Right-click **μ** to select a kind
and landing. The
selected kind applies to subsequent assignments; `plain` is the default.

Release an ordinary assignment to finish. Hold **Shift while releasing** to
keep the source armed for another target. Escape cancels aim. Assigning the same source to
an existing target with the same landing edits that arm's depth.

### How it lands

| Kind | Behaviour |
|---|---|
| `plain` | Scale the source's shape by the depth. |
| `centred` | Centre the excursion on the destination's base value. |

### Shaped

| Kind | Behaviour | Main controls |
|---|---|---|
| `smooth` | Glide toward the source. | Glide in beats. |
| `slew` | Limit movement speed. | Speed in normalized swings per beat. |
| `stepped` | Quantize the source to equal levels. | Number of steps. |
| `held` | Sample at a position in the selected window and retain the sample. | Samples at. |
| `folded` | Reflect the signal at the range boundaries. | Push. |
| `gate` | Switch between two levels with hysteresis. | Opens at, closes at. |
| `curve` | Apply an exponential response. | Steepness. |
| `blend` | Crossfade the source with an oscillator. | Blend, cycles. |

### When it lands

| Kind | Behaviour | Main controls |
|---|---|---|
| `ticked` | Sample repeatedly across the window. | Cycles. |
| `ramped` | Fade the depth across the window. | Start, end, shape. |
| `chance` | Admit a probabilistic share of triggers. | Chance. |
| `euclid` | Admit K triggers in an N-step pattern. | Length, hits, rotation. |
| `ladder` | Increase depth in repeating steps. | Length. |
| `drift` | Use the source to size a smoothed random signal. | Draws, glide, floor. |
| `follow` | Follow rising values immediately and falling values with lag. | Fall. |
| `burst` | Repeat the source form within its window. | Repeats. |
| `turing` | Read a repeating random sequence clocked by the source. | Length, deal. |
| `slip` | Quantize with a drifting offset. | Steps, slop. |
| `decay` | Fade from full depth across the window. | Start, end, shape. |
| `swell` | Raise and lower depth once across the window. | Start, end. |
| `accent` | Alternate full and reduced depth probabilistically. | Chance, ghost depth. |
| `zone` | Pass the source while it lies within a band. | Lower and upper bounds. |
| `pump` | Apply a Euclidean duck-and-recover pattern. | Length, hits, rise, tail. |

`pump` starts with the `duck` landing. `accent` retains its ghost-depth contribution on
unaccented triggers. `held` uses the window selected by **counts**.

## 2a. What a recipe has

The arm editor exposes named quantities for its kind and each added interceptor. Bounds
follow the operation: a Euclidean hit count is limited by its length, for example.

Common controls are **depth**, **counts**, **rest** and, for `ease back`, **tail**. A source
can drive a quantity when its row offers **ω**. A driven quantity retains its stored numeric
setting for use after the source is removed.

## 3. How it lands: add or duck

| Landing | Composition | Depth units |
|---|---|---|
| `add` | Add the arm's excursion to the base. | Destination units. |
| `duck` | Multiply the value by a depth-controlled factor. | Ratio. |

For an uncentred duck with source value `x` normalized to 0…1 and depth `a`, the factor is
`1 − a·x`. Depth 1 reaches silence at full source output; negative depth increases the value.
A centred duck varies around unity.

Additive arms combine before ducking. Several ducks into one parameter share the factor
`1 − Σ(aᵢ·xᵢ)`. A total above one can make that factor negative; the destination's final
range still applies. Changing the base value preserves additive depth in destination units.

Changing landing converts depth to preserve the current excursion where that conversion
is defined. An arm into a modulator inlet uses additive routing.
See [[Value Composition|Value-Composition]].

## 4. Interceptor-only kinds

`vca` exposes depth control through a multiplier and is available as an interceptor.
User-created func cards provide longer processing chains through ordinary arms.

## 5. Interceptors

Right-click a parameter to open its modulation popup. Select a source row to expand its
editor. Depth and landing remain visible; **shape**, **source** and **timing** group the
remaining settings. Each source has a remove action.

The popup supports knobs, sliders, segmented controls, numeric fields and two-state
parameters. Knobs also expose their editable range. Escape or an outside click closes it.

An interceptor extends an arm's processing in list order. Adding `smooth` after `stepped`
smooths the staircase; adding `stepped` after `smooth` quantizes the glide. Removing an
interceptor preserves the arm's depth. Reordering is done by removing and adding it again.

Each arm has a budget of four internal processing nodes. Its kind, interceptors, rest
behaviour, driven quantities and window relay share this budget. Unavailable combinations
are refused with a reason. A kind change can leave an interceptor unavailable.

A structural edit rebuilds modulation state for the row. Numeric changes remain live;
structural changes can restart counters and random deals.

## 6. Driven quantities

**ω** selects a source for a known destination or arm quantity. The list control beside it
also offers channels that have no directly selectable control. **μ** starts from a source
and selects its destination. Ordinary knob dragging changes the base value; rings accept
source selection only during an explicit pick.

A quantity takes one driving source. Selecting another replaces that drive; unlinking it
restores the stored number. A depth source scales the arm's numeric depth, which remains
its maximum excursion. Gate-source selection applies a threshold and produces two states.

### Source selectors

| Source | Signal |
|---|---|
| Arm | Its processed output. |
| Modulator | Its live output. |
| Macro | A global or preset macro value. |
| Cell parameter | Its composed live value, normalized by its parameter range. |
| `bus:<name>` | The control stream of a custom bus. |
| Telemetry | A published signal measured from an audio unit. |
| `win`, `win:up` | Own or parent window phase. |
| Tree decision | A choice pick, order rank or parallel decision. |
| Data row | The named row normalized by its block's value range. |

By default, a data-row arm reads its own block. Other blocks in the same order or sequence
require separate assignments. Selecting a wider carrier joins reached data rows on its
lane into one stream. Source settings also expose the data range.

A source must have a usable range and an available connection. Self-links, cyclic arm
follows, incompatible recipe inputs and assignments exceeding the processing budget are
refused. A recipe-owned input is unavailable for an additional quantity drive.

## 6a. What it does while it waits

| Rest | Behaviour during a gap |
|---|---|
| `let go` | Return to the unmodulated value. |
| `stay` | Retain the last contribution. |
| `ease back` | Decay toward the unmodulated value using tail. |

For sampled kinds, `stay` retains each reading until the next; `let go` produces a one-tick
contribution; `ease back` decays each reading. For gated kinds, rest begins when their gate
closes. A centred arm decays toward its centre.

Rest ends with the source window. It does not extend an ordinary arm beyond that window.
`WIN+n` can extend the preset's ordinary modulation window; an ENV has its own release.
Delivery also requires the destination to remain eligible.

Structural tree fields retain separate arm state for the next roll. For weights, slots and
matrix entries, `stay` supplies the last contribution after the source closes; `ease back`
retains its tail fraction per loop. Relaunch and structural restart clear that held state.

## 7. Whose window the arm counts by

| Counts | Timing source |
|---|---|
| `own` | The source's window. |
| `parent` | Its parent window. |
| `knob` | The destination's window. |

The choice applies to the arm's clocked processing. Preset scope has no static parent.
Structural tree fields have no note window to follow.

### 7a. The destination window

`counts: knob` lets a block- or node-scope source be sampled separately for destination
notes. The source still belongs to its original scope. A held run supplies one destination
window; a rest breaks the run. The destination relay shares the arm's processing budget.

### 7b. Initial settings

A fresh arm starts with depth zero. Where source and destination have different windows,
`counts` defaults to `knob`; otherwise it uses the source window. Structural fields use
`own`. A held reading defaults to the destination onset with `knob`, or phase 0.5 with `own`.

Rest defaults to `stay` for ordinary sources and `let go` for gated data and roll sources.
A first arm on a previously unmodulated audio parameter can require deployment at the next
quantized boundary. Depth edits are live. See [[Tensor]].

## 8. Taking turns

| Setting | Effect |
|---|---|
| Source → knobs | One source alternates among its target controls. |
| Source → arms | Sources on the same target alternate their contributions. |

The **knobs** setting selects alternate targets. It is independent of the source waveform.
Targets follow arm declaration order. Inlet overrides at equal rank follow declaration
order, with the last active declaration winning. See [[Value Composition|Value-Composition]].

Fan-out recipes can make target alternation unavailable. A non-selected additive arm
contributes zero; a non-selected duck leaves the factor at unity.

## 9. What the knob says

| Mark | Meaning |
|---|---|
| Outer arc | An arm's configured excursion. |
| Centred arc | Excursion on both sides of the base. |
| Downward proportional arc | Ducking. |
| Pip on an arc | That arm's current position. |
| Combined reach band | The possible combined excursion. |
| Ghost indicator | The composed live value. |
| Additional ghost | Another sounding voice or copy. |
| Clamp marker | The live value reaches a declared range boundary. |
| Dimmed or refused source | An inactive or invalid assignment; its editor provides the reason. |

The reach band combines configured extremes. Sequential sources can have a wider possible
band than the excursion heard at any one instant. The source list keeps every assignment
accessible even when the control cannot draw a separate arc for each one.

## 10. Limits

- A source window bounds an ordinary arm's lifetime.
- Changing a quantity cannot bypass its declared bounds or processing budget.
- Structural edits can reset the row's modulation state and random deals.
- Macro assignments retain their own mapping controls.
- Removing the selected source or arm cancels its active aim or source pick.
- Each source-to-target assignment is independent of other assignments from that source.

## 11. Stepped delivery

The final processing stage determines whether a modulation layer is stepped or smoothed.
A stepped arm preserves its discontinuities through delivery. Add smoothing explicitly when
continuous transitions are required.

See also: [[Routing]], [[Func]], [[Windows]], [[Value Composition|Value-Composition]].
