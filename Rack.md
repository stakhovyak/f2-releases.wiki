# Rack

The Rack processes named stereo buses through effect pipelines and a master chain.
Its configuration is stored separately from the session in `f2_rack_config.json`.

## Editing and deployment

The view contains the project's effects, bus cards, aliases and the master pipeline.
`+ bus` adds a bus. Each bus has a pipeline and an output destination. Effects expose
editable aliases used by FX and FX Ramp modulators.

**Deploy** applies the configuration and saves it. The menu provides configuration
save/load and context reload. The log reports deployment and routing errors. Deployment
rebuilds rack processors and can interrupt their tails.

Rack bus names use letters, digits and underscores. Unsupported characters become
underscores; duplicate names receive a numeric suffix. The fixed master name is reserved.
Custom bus names have their own identity in the [[Buses sidebar|Routing]].

## Pipeline nodes

| Node | Function |
|---|---|
| FX | An instance of an effect from the project's `Effects/` folder. |
| Merge | Adds or combines another rack bus at this point. |
| Split | Runs several child pipelines and combines their outputs. |
| Receiver | Reads up to four custom audio buses. |

An FX alias is editable and identifies its argument targets. Reorder changes the processing
order. A merge refers to its source bus; a missing source is reported at deployment.

A split supports **copy** and **crossover** modes. Copy sends the full signal to each lane.
Crossover divides two or three lanes at `xf` and `xf2` with phase-compensated Linkwitz-Riley
filters. A single lane and lanes beyond the third receive the full signal.

Tree-container frequency splitting uses dedicated LOW/MID/HIGH chains over the container's
summed input. Its child tree nodes remain independent of those bands. See [[Decks|Decks]].

## Mix character

Merge, split output and master bus sum provide SUM, DIFF, XFADE, AM, RING, RING2, MAX and MIN.
Plain sum is the default. Strategy can interpolate between adjacent choices.

Merge provides separate gains for its current signal and tapped bus. Split and master
fold their inputs in listed order. Depth controls the contribution of subsequent inputs;
at zero only the first input remains.

## Receivers

A rack Receiver exposes four audio inputs, individual gains, a fold mode, strategy,
per-input depths, overall depth, normalization, width and dry/wet mix. Its alias makes
its controls available to FX and FX Ramp cards.

- **Left:** combine the inputs successively.
- **Carrier:** combine the first input with the sum of the other three.
- **Pairs:** combine the first pair, then the second pair, then their results.

An unconnected input is omitted where the fold supports omission. In Carrier mode an
empty modulator side is zero; multiplicative strategies therefore yield silence.

Receiver knobs can update the running rack. A control driven by an FX lock retains that
modulation assignment; a changed base value applies through the appropriate deployment.
Input routing and fold changes apply on deployment.

## Outputs and custom buses

Tree Scope's **OUT** section lists rack buses and custom buses. A tree container or sound
block reference can override its inherited route. Enclosing decks process sound that
continues along their route; an explicit child output exits through its own destination.

A rack bus can exit to the master or a custom audio bus. A custom exit removes that bus
from the master sum. A receiver can read it elsewhere, including in a different scene.
Several writers to the same custom audio bus contribute their sum.

A custom bus can also carry control signals through the same declared name. Audio and
control readers select their respective signal types. Audio is not converted into a
control value by the declaration itself.

Writing a custom bus creates no audible monitoring path. A preset receiver must be active
to hear that bus through the preset. Rack receivers and deck processors follow their
standing holder's lifetime. Feedback through custom audio buses incurs an audio-block
handoff delay.

## Modulating effects

**FX** holds a constant effect argument; **FX Ramp** supplies a time-varying form. Both
select an effect alias and argument, and follow their scope's window. A rack Receiver
is addressable by its alias in the same way. Harmonic arms can target supported rack
frequency parameters in Hz. Rack effect locks and harmonic arms retain their respective
target and window rules.

Named rack buses keep their allocations while their names and widths remain applicable
across deployments. Removed routes are released with their owning resources.

See also: [[Writing Effects|Writing-Effects]], [[Channels|Routing]], [[Routing|Routing]].
