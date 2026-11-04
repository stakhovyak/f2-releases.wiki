# Randomness

Random decisions use seeds and stable source identities. Reproducibility depends on the
scene, iteration, restart state and any live input that participates in the decision.

## 1. Seeds and deals

Each playing row has iteration seeds derived from its scene and restart epoch. Tree choices,
orders and modulator deals use independent identities. A structural restart changes the
epoch and resets associated state.

The played tree decisions determine both note scheduling and modulation windows. Decisions
already scheduled for an iteration remain fixed when a control changes mid-iteration.

## 2. Branching

A choice makes a weighted pick; an order produces an arrangement. A parallel's leader can
supply decisions followed by its other branches. See [[Tree Operators|Tree-Operators]].

For choice memory, the effective odds of child j after child i are
`weight[j] · matrix[i][j]`; an unspecified matrix entry is one. The previous pick advances
when that choice is reached. A first visit after launch or restart uses its ordinary weights.

Unselected branches contribute no active modulation. Arms on tree weights, slots and
matrix entries supply values when the next roll is fixed.

## 3. Random forms

| Form | Construction | Rate |
|---|---|---|
| `rand` | Seeded stepped values with its own seed salt. | At least four steps per form cycle. |
| `dice` | Seeded stepped values. | At least one step per form cycle. |
| `drift` | Two smooth sine components with seeded phases. | Speed controls movement. |

Each form uses the modulator's deal. Generated deals include source identity, the deal
setting and timing. At span 1, the current loop iteration and source onset participate in
the seed. HOLD across a loop boundary can therefore change the pattern without another
onset. Different modulators retain independent deals.

The random scope displays its range and live output. It does not invent an unobserved future
trajectory. See [[Forms]].

## 4. The seed as an inlet

A finite explicit `seed` pins the deal and takes precedence over the generated seed.
The same seed and form settings reproduce the same pattern. A connected seed input can
select patterns through a macro, counter or another source.

The **deal** control changes the generated deal for the source. A pinned seed remains the
authoritative seed. Changing depth or the target control's base does not select a new deal.

## 5. Span across window onsets

`span = N` distributes one form across N scheduled onset groups. N is rounded to at least
one. For onset index j and local phase wp:

```
slice = j mod N
phase = (slice + wp) / N
```

For N greater than one, the generated deal is shared across the group `floor(j / N)`.
A later group receives its own deal. At N = 1, the current iteration and source onset
supply the timing described above. An explicit seed continues to pin the pattern.

Simultaneous preset voices in one row share the group step. A held continuation adds no
step; a gap starts another window. Each voice retains its assigned slice. Counters are
independent per modulator and row/scene. ENV release consumes no step.

## 6. Variants

An iteration resolves choices and order arrangements into a played tree variant. Notes,
window timing and source activity follow that resolution. Tree editing and live controls
can change future resolutions at their applicable scheduling boundary.

## 7. Reproducing a performance

Stable seeds reproduce decisions when their other inputs and timing are the same. Choice
memory includes the history of reached picks. Structural relaunch changes the epoch;
changing one source's seed changes its deal.

A modulated tree field is sampled when the next roll is fixed. Live input or a continuously
changing source can therefore change a decision between performances. Pinning a modulator
seed preserves its pattern while leaving those other decision inputs active.

See also: [[Forms]], [[Windows]], [[Tree Operators|Tree-Operators]], [[Arm Kinds|Arm-Kinds]].
