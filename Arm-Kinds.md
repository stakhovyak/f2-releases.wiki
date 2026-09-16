# Arm kinds

Arming a modulator and clicking a control builds a patch. For a long time that patch was
always the same one: a summing layer on the knob and one edge into it. It still is, by
default — that is the kind called `plain` — but it is now one recipe out of sixteen, and the
same table also supplies the **interceptors** that can be spliced into an arm afterwards.

Nothing here is new machinery. Every kind is made of mods both engines already run, and the
cross-engine fixture (`core/mods/testdata/armkinds.json`) holds them to the same numbers tick
for tick. If that test passes, the feature is a front-end and document change and nothing more.

---

## 1. The shape of an arm

```
W ──normalise──► n₀ ──1:1──► … ──1:1──► n_last ──calibrate──► slot ──sum──► knob
```

* the **normalising** edge maps the writer's own output span onto `0…1`;
* interior edges are `1:1`;
* the **calibration** edge is the only one the swing drag touches. Its `depth` is the swing in
  the knob's units, and — for a centred arm — its `offset` is `−swing/2`.

Two rules hold the whole thing up.

**A node never carries `param`.** A func's `lo`/`hi` come from `paramRange[param]` and from
nowhere else, so a node with a param would quantise, fold or compare a `0…1` signal against
absolute knob units: `quantize` on `cut` returns 20 Hz for everything. Without one, the engine
default `lo = 0, hi = 1` applies — exactly the domain the normalising edge delivers.

**Nodes live in the writer's carrier**, never in the preset. They then share the writer's
window: when it closes they are absent too, the slot's `value` inlet falls back to its const
`0`, `add` returns 0, and a `sum` layer of 0 changes nothing. Put a node in the preset instead
and `fold` alone breaks it — `fold(0)` at gain 2 is **0.5**, a standing half-swing on a knob
whose modulator has gone.

There is no stored `_kind`. The kind is read back off the shape of the chain, because a tag can
disagree with the mods it names and a shape cannot. A chain patched by hand into something no
recipe mints reads honestly as `custom`.

---

## 2. The kinds

`⊕` arms with the last kind picked, `plain` by default; **right-click `⊕`** to choose. While
the sight is up the button carries the choice, so the mode is never invisible.

### How it lands

| kind | nodes | what changes |
|---|---|---|
| `plain` | — | the modulator's own shape is added to the knob |
| `centred` | — | the swing straddles the knob instead of hanging above it |

`centred` costs no mod: it is one term in the offset.

### Shaped

| kind | node | default | what changes |
|---|---|---|---|
| `smooth` | `lag` | `amount 0.25` beats | glides between values — a stepped source stops jumping |
| `slew` | `slew` | `amount 2` swings/beat | caps how fast the swing may move |
| `stepped` | `quantize` | `amount 4` | the swing lands on n even steps |
| `folded` | `fold` | `amount 2` | turns back on itself at the ends instead of clipping |
| `gate` | `schmitt` | `amount 0.4`, `b 0.6` | two positions and nothing between, with a dead band |
| `curve` | `ramp exp` driven on `phase` | — | exponential response instead of a straight line |

All the func nodes are minted with the **same inlet set** `{value, amount, b}` whether the func
reads `b` or not. That is deliberate: `StructureSig` hashes a mod's inlet *keys* but not its
`fkind`, its consts or its `lo`/`hi`, so swapping any of these for any other is a **value**
edit. The row keeps its dice, its held samples and its lag state, and the change is audible on
the next tick rather than at the next iteration boundary.

`curve` is the one shaped kind that is not a func: a `ramp` used as a transfer function, with
the writer driving its `phase`. It must declare `phase: 0`, or the engine falls back to the
window phase and the curve would sweep the knob on its own once the writer's window closed. Its
normalising edge stops at `0.999` because a ramp takes its phase **mod 1** — a writer at full
scale would otherwise snap the curve back to its start.

### When it lands

| kind | nodes | default | what changes |
|---|---|---|---|
| `ticked` | `tsh` + a square on its `clock` | `rate 4` per window | re-sampled n times across the window, locked to the bar |
| `ramped` | `mul` + a `ramp` on its `b` | — | fades in across the window instead of landing at full depth |
| `chance` | `mul` + `prob` on its `b` | `p 0.5` | lands on a share of the notes, dealt by dice |
| `euclid` | `mul` + `euclid` on its `b` | `n 8, k 4, rot 0` | lands on k notes out of every n |
| `ladder` | `mul` + `count` on its `b` | `n 4` | one step deeper on each note, resetting every n |
| `drift` | `dice` + `lag`, writer on `to` | `rate 4`, `lag 1` beat | a smooth random wander the modulator sizes |

The generator's edge carries **no combine**, so it overrides `mul.b`'s const `1`: delete the
generator by hand and the arm plays at full depth rather than going silent.

`chance`, `euclid` and `ladder` share the inlet set `{value, amount, b, c}`, so switching among
those three is a value edit too. Their `clock` is unwired, which the engine reads as the
scope-window onset — one deal per note, with nothing to patch. `ramped`'s generator is a ramp
rather than a func, so moving to or from it is structural.

`drift` is the only kind where the writer is not the shape. It sets **how far** a bounded random
wander may stray, and its landing inlet is the dice's `to` rather than a node's `value`. The
const there is `0`, so a writer whose window has closed means no wander at all.

---

## 3. Two recipes that are not offered when arming

The `⊕` menu is used **before** anything has been heard, so a line there must sound different
from `plain` on its first click. Two recipes fail that bar and are reachable only as
interceptors, from a knob that already carries an arm.

**`held`** — `tsh` with an unwired clock samples at its window onset, and a node shares the
writer's window. On an ordinary same-scope ramp it therefore samples the writer at its start
value and holds that for every note: run continuously it is a flat zero. It is exactly the
right tool on a `dice` or `rand` writer, or on a writer at a coarser scope — but by then you
have heard what you are freezing.

**`vca`** — a bare unity multiplier. `b` is 1, so its first click is bit-identical to `plain`.
Its point is that the depth becomes an inlet, which is what [arm links](#5-binding-one-arm-to-another)
splice to host themselves.

`sh`, the free-running sampler, is not in the table at all. It latches when `acc += dt·rate`
crosses 1 — a free accumulator over a wall-clock-derived beat delta — so the core's fixed ticker
and the preview's UI rate latch at different musical instants. Measured at beat 2 of 4 it reads
0.379 on one tick grid and 0.502 on another, where `ticked`'s phase-derived clock reads 0.254
against 0.251. It remains reachable from the patch bay, where you can see what you are asking
for.

---

## 4. Interceptors

Right-click a knob that carries an arm and the range popup grows a **modulation** section, one
block per arm: its kind, an `add` list, the chain with each node's numbers editable in place, its
links, a centre box, the swing, and remove.

`add` splices a node **at the tail**, between the last node and the slot. The new node takes the
calibration edge over; the edge that used to land on the knob becomes a unit edge (or the
normalising edge, if the chain was empty). **The depth and offset are moved, not recomputed** —
the ring does not jump, the readout does not change, and the next drag edits the same number.
Removing a node is the exact reverse.

Order is insertion order, and it is the signal order: `smooth` then `stepped` is a glide
quantised afterwards, `stepped` then `smooth` is a staircase with slewed corners. Both are
wanted; there is no reordering UI, so remove and re-add.

The cap is three mods per arm — a `mul`, a generator and one unary node — which is also the
number of rings a control can draw. Past that, the patch bay is the honest tool.

A kind line marked `·` in the menu is a **structural** change: it rebuilds the row, which
re-deals every dice in it and clears every func's state, not only this arm's. Lines without the
mark are value edits. This is existing engine behaviour for any structural edit; the inlet-set
discipline above is what keeps the common moves — every kind swap inside a family, every
number, every swing — off that path.

---

## 5. Binding one arm to another

Two modes, both ordinary edges into a `mul`'s `b` inlet. If the bound arm has no `mul`, a `vca`
is spliced to host the link.

| mode | what it does |
|---|---|
| `depth ←` | the source arm's own excursion opens the bound one, 0 to full |
| `gate ←` | the same signal through a threshold first, so the result is two-state |

Both go through a node of their own, and the reason is easy to miss: **`combine` is a property
of the mod, not of the edge.** A source writer already carries `combine: sum` — that is what
makes its own modulation an addend on its own knob — so an edge straight from it into `b` would
*add* to b's const 1 and drive the bound arm to 150% instead of scaling it. A node with no
combine of its own overrides that const, which also keeps the fallback honest: pull the link out
and `b` is 1 again, i.e. full depth.

The mod-level gate (`gateSel`) is one mod cheaper and deliberately unused: `GateFrom` is part of
the structural signature, so turning it on or off rebuilds the row and re-deals its dice, whereas
`gt`'s threshold is a live number.

---

## 6. What the ring says

One arm is one ring, in the **origin writer's** colour — with a chain, the edge that lands on the
knob belongs to the tail node, and a ring naming that node would be telling you about a mod you
never made.

| mark | meaning |
|---|---|
| solid arc from the value | `plain`, or any shaped kind |
| arc straddling the value | `centred` |
| dashed | the arm does not land on every note — a generator is holding its `mul`'s `b` |

A `ticked` arm is **not** dashed: its generator picks the instant, not whether the modulation
lands at all.

Dragging a centred arm past either edge of a control widens its range, in the direction it went.

---

## 7. Known limits

* **The slot smooths the steps.** The summing layer is a `func add`, which the engines class as
  a smooth modulator, so SuperCollider's `VarLag` (≈ 1/60 s) rounds every step edge. `stepped`,
  `ticked` and `ladder` all sell a staircase and all get a slightly rounded one.
* **A structural edit re-deals the row.** Adding or removing a node clears every func's state in
  the row and re-deals every dice in it, not only this arm's. `plain → chance` is always audible
  as a row-wide re-deal.
* **Macros stay `plain`.** A macro's targets are declared on its preset rather than patched, so
  there is no chain to give it a kind.
* **`held` and `ticked` hold a stale sample past a closed window** if their writer lives at a
  coarser scope than the knob. In the ordinary case the node and the writer go dark together.

See also: [[Routing]], [[Func]], [[Value Composition|Value-Composition]], [[Randomness]].
