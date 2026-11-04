# Decks

A deck is a processor chain owned by a tree container or a sound block. A container deck
processes the combined sound routed through that container. The scene root has a deck too.
Data blocks have no audio deck.

## Selection and editing

Select a tree node or a sound block's frame to show its deck. Editing a block's cells,
values or rulers preserves the selected deck. Selecting a preset shows its
[[card chain|Card-Chains]].

The `+` separators insert processors. Cards support reorder, bypass, rename and deletion.
Their controls, port inputs, modulation menus and nested chains use the same editors as
preset cards. The panel's shortcut is configurable; its default is `5`.

A deck contains processors and processor plugins. Source instruments belong to presets.
An empty deck passes its input through.

## Audio path

Decks follow the tree's output routing:

- A block deck processes the block's sound before its reference's output destination.
- A container receives children that inherit its output route.
- A child with its own output destination exits through that destination.
- The combined signal passes through the nearest enclosing deck, then through enclosing
  decks on the same route, and finally reaches the selected output.

Scope's **OUT** section lists **rack buses** and **custom buses**. A custom output receives
all sound reaching that node, including fan-in from several children. It becomes audible
through an active reader routed to an audible output. Declaring a custom bus creates no
monitoring path. See [[Rack|Rack]] and [[Channels|Routing]].

A deck has one processing instance per row and owner. Voice count and stack copies do not
multiply it. Its processors remain active while the row runs, including between notes.
Stopping the row or rebuilding a changed chain ends that instance.

## Frequency lanes

The technical **LANE** module at the start of a container deck splits its summed input.
The node's tree operator and number of children are independent of this split.

| Lanes | Band chains | Crossovers |
|---|---|---|
| 1 | Common chain | None |
| 2 | LOW, HIGH | `xf`, initially 200 Hz |
| 3 | LOW, MID, HIGH | `xf` and `xf2`, initially 200 Hz and 2500 Hz |

Crossover frequencies cover 20 Hz to 20 kHz. LOW, MID and HIGH select separate processor
chains. **ALL** selects the common chain after the band outputs have been summed.
Every enabled band continues processing while another tab is selected. An empty band chain
passes its filtered signal.

For example, distortion in LOW processes the low frequencies of the node's entire input.
Reverb in HIGH processes its high frequencies. Compression in ALL receives their sum.

Reducing the band count preserves hidden chains and their settings. With one lane all
band chains are dormant; with two lanes MID is dormant. Restoring the count activates the
stored chains. Tab selection changes only the editor view.

The crossover is phase-compensated Linkwitz-Riley. Empty band chains preserve a flat summed
magnitude response; the crossover still changes phase. Frequency edits are live. Changing
the band count or processor structure rebuilds the deck.

Frequency splitting belongs to tree containers. Sound blocks and presets use their own
chains; block rows define musical lanes independently of frequency bands.

## Modulation and ports

Deck knobs accept explicitly assigned arms from applicable modulation sources, including
preset modulators. Parameter layers follow the applicable tree, block and cell scopes.
Their base values remain editable during silence. Ordinary preset-scope parameter layers
remain within that preset. A deck has no stack copies for a spread to offset.

A deck processor's external input reads the sum of a named audio bus's writers. The
primary port is combined with the deck stream; a detector's sidechain supplies its detector.
A receiver can combine up to four inputs. Port reads introduce an audio-block delay.

Deck processors have no individual note triggers. Note-dependent controls can therefore
be unavailable, including a Filter's note tracking and triggered envelope stages.

[[Convolution|Synth-Modules#convolution]] supports prepared sample impulses on a deck.
[[Reverb|Card-Chains#nested-reverb-chains]] supports Wet FX and Tank FX there. Meters and
spectra follow the selected deck instance while the corresponding card is visible.

See also: [[Scopes|Scopes]], [[Modulators|Modulators]], [[Tree Operators|Tree-Operators]].
