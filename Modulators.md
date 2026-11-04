# Modulators

Modulators produce control signals within a scope. Arms connect their outputs to parameters
or other modulators; SEND publishes them to named control buses.

## 1. The module model

| Property | Meaning |
|---|---|
| Scope | Source window and composition rank. |
| Inlets | Stored values with optional modulation sources. |
| Output | The modulator's live signal. |
| Arms | Independently configured source-to-target connections. |
| SEND | An optional custom bus and gate. |

An undriven inlet reads its stored value. Multiple writers follow
[[Value Composition|Value-Composition]]. Closing an ordinary source window removes its
contribution. ENV can retain its output and connected deliveries through an explicit release.

## 2. Cards

| Card | Function |
|---|---|
| PARAM | Set a named parameter in its scope; optionally publish through SEND. |
| RAMP | Generate a window-based form. |
| FUNC | Process a value or clock with optional state. |
| FX | Set an effect argument. |
| FX RAMP | Generate a form for an effect argument. |

Ramp and func cards expose sources. Their outputs are assigned through arms or SEND; card
names label those sources. An LFO is the `lfo` ramp form. FX argument choices come from the
available effect definitions.

## 3. Inlets by kind

| Source | Inlets |
|---|---|
| Ramp | `from`, `to`, `rate`, `speed`, `hold`, `morph`, `phase`, `seed`. |
| ENV | Stage controls, sustain level, curve controls and release position. |
| Func | `value`, `amount`, `b`, `c`, `clock`, according to the processor. |
| PARAM | Its value. |

**Phase** supplies a form's timing when connected. **Seed** selects a repeatable random deal.
**Clock** supplies explicit trigger edges. With no clock source, the clocked funcs described
in [[Func]] follow their scope onsets.

### Span

`span = N` divides a form across N successive window onsets. N is rounded to an integer of
at least one. The first window receives slice zero:

```
slice = onsetIndex mod N
formPhase = (slice + localWindowPhase) / N
```

At span 4, successive windows play successive quarters of the form. Simultaneous preset
voices in one row share a step. HOLD continuations belong to one onset. Each voice retains
its assigned slice when later notes begin. Counters are independent per modulator and
row/scene. Release consumes no additional step.

Span is a source setting, with no arm input of its own. See [[Windows]] and [[Randomness]].

### ENV

ENV offers ADSR, AHDSR, AR, AD, PLUCK, SHOT and SEGS. Body stages use window fractions;
release uses beats. Analog has fixed curves. Digital and Relative expose draggable curve
diamonds; round handles edit stage endpoints. Relative evaluates like Digital.

SEGS uses a drawn shape and an R split point. The body occupies the shape before R, and
release occupies the portion after R. See [[Forms]] for stage and lifetime rules.

## 4. Card controls

The header contains the name, power control and menu. RAMP and FUNC also expose **μ** aim.
Double-click a name to rename the source. The preview and inlet controls follow the selected
form or func.
An active indicator and live ghosts display observed modulation activity.

**μ** selects destinations from a source. **ω** selects a source from a destination or arm
quantity. Assignment ends on mouse release; Shift-release keeps aim active. The arm popup's
**source → knobs** setting alternates target controls. See [[Arm Kinds|Arm-Kinds]].

The menu includes supported actions such as rename, comment, duplicate and delete. Ramp
options include stepped delivery and latching `from`/`to` at window onset; `latch q` sets
quantization of those latched bounds. A duplicate receives its own identity.

### Rails

Cards of one kind share a horizontal rail. Empty rails start folded. Fold state belongs to
the selected owner, so opening a rail in one preset or scene does not open another owner's
rail. The height setting is shared by kind.

An expanded rail has a visible `+` before, between and after its cards. An empty expanded
rail has one `+`. These separators create a card at that position. The rail caption folds
or expands it; creation uses the separators.

## 5. Creating a modulator

| Selection | Available cards |
|---|---|
| Sound cell, sound block, tree node | PARAM, FX, RAMP, FX RAMP, FUNC. |
| Data block | RAMP, FUNC. |
| Data cell | No modulator rail. |
| Active sequence/order place | RAMP, FUNC. |
| Dormant choice/parallel place | Read-only. |
| Preset scope | Preset modulator rails, without PARAM. |

Click a separator, or focus it and press Enter or Space. The created card belongs to the
selected owner and occupies that position among cards of its kind. Its picker then edits
the card; cancelling the picker leaves the created card in place.

Arming a source creates a connection. Longer processing chains are built from separate
modulator cards and arms.

## 6. Ghosts and previews

Live ghosts show the composed parameter value or observed source output. Polyphonic notes
can display separate values. An ordinary ghost ends with its window; an ENV contribution
can remain visible through its release.

Random-form scopes show a range and live observations. Func plots retain current and
previous window observations. A preview's axes and zoom control presentation independently
of the signal range.

See also: [[Forms]], [[Func]], [[Routing]], [[Value Composition|Value-Composition]].
