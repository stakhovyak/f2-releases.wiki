# Tree Operators

A tree distributes a scene row's loop window among its nodes and blocks. Each child receives
a window according to its parent's operator.

| Operator | Windows | Child weight |
|---|---|---|
| sequence | Consecutive windows in authored order | Relative duration, at least 0 |
| order | Consecutive slots with a drawn child arrangement | Stickiness to the authored position, 0–1 |
| parallel | Every child receives the whole window | Priority to lead, at least 0 |
| choice | One child receives the whole window | Selection weight, at least 0 |

A block divides its received window into equal column steps.

## Sequence

Children play in authored order, with durations proportional to their weights. Equal weights
give equal windows. A 1:3 sequence in a four-beat window gives its children one and three beats.
Weight 0 gives no window to that child.

Each iteration's split is prepared in advance. A live weight edit affects the first iteration
whose split has not been fixed, normally one to two loops later. Its notes and modulator
windows use the same split.

## Order

An order has one duration slot per child. Slot weights determine consecutive window lengths;
the draw places one child in each slot on every iteration.

Child stickiness controls attachment to its authored position. At 1 for every child, the
arrangement remains authored order. At 0, a child's ordering key is distributed across the
whole order. Intermediate values produce reflected position jitter with spread
`1 / (2 × stickiness)`, followed by sorting. Mixed stickiness does not give every child equal
odds for every slot.

The draw is deterministic for a row, scene, iteration, structural epoch and node. Each order
has its own random stream. A child carries its subtree, modulation, deck and output routing
into its assigned slot.

Switching sequence to order moves duration weights into slots and restores saved stickiness,
or 1 when none is stored. Switching back restores duration weights and retains stickiness
for a later switch. These conversions preserve the current random epoch and affect the next
unfixed iteration.

## Parallel

All children receive the same window. Blocks with different widths supply different
subdivisions over that shared span. Rows inside one block share its column grid; scene rows
have independent loop lengths.

### Leaders

A weighted parallel can share a decision among its direct children. Eligible leaders are:

- a choice, supplying its chosen child;
- an order able to move, supplying its arrangement;
- a weighted parallel with its own leader, relaying that value;
- a data block whose first row supplies a value.

Equal weights across all children give no leader. Otherwise, the eligible child with the unique
greatest positive weight leads. A tie among eligible children or all zero weights gives no
leader. Sound blocks and sequences supply no decision.

Other direct choices and orders follow the leader. A choice clamps the received index to its
children; an order uses the received rotation or arrangement. Followers use that decision
even when their own weights or matrix would choose differently. Data blocks never follow.

A data leader supplies its raw number. Followers take `floor(value)` and clamp it to their
valid child indices. Values 0, 1 and 2 select the first, second and third child. The data
block's
range normalization does not change this selection.

The canvas and node editor mark the leader. During playback, the reported upcoming roll
supplies driven weights and decisions. Before such a report, the authored weights determine
the preview. A weight edit may therefore precede the corresponding playing decision.

## Choice

One child receives the entire window. The other branches have no active windows for that
iteration. A zero weight excludes a child from the choice's own draw.

Choice is deterministic for the row, scene, iteration and structural epoch. A structural
restart changes the epoch. A fixed choice remains unchanged for its prepared iteration.

### Transition matrix

The matrix weights transitions from the previous child to the next. After child `i`, child
`j` has weight `weight[j] × matrix[i,j]`. An unset entry is 1; 0 forbids the transition.
The editor shows previous children as rows and next children as columns.

| Template | Matrix |
|---|---|
| cycle | Each child advances to the next, wrapping at the end |
| sticky | Diagonal entries are 4 |
| ping-pong | End children return inward; interior children choose adjacent neighbours |
| clear | All transitions use the default multiplier 1 |

An exact A B C B A sequence requires separate states for the two visits to B. Structural
ping-pong adds another reference to the middle block and connects those states cyclically.
It is available when the middle child is a block reference and enters on a structural boundary.

A child moved elsewhere in the tree retains dormant matrix entries. Returning the same child
restores them. Deleting it removes the entries. Templates and Clear replace dormant entries
as well. Connections targeting a departed child's matrix entries are removed.

Previous-choice state advances only when the node is reached. It pauses inside an unchosen
branch. The first visit after launch or an epoch change uses child weights alone.

## Places

Sequences and orders have a modulator place for every child position. The place remains at
its position when children move. Under an order, it applies to whichever child occupies that
slot on the current iteration.

Places hold ramps and funcs and rank between the container and seated child. Inserting a
child creates an empty place; removing a child removes its place. Choice and parallel retain
these places dormant. See [[Scopes|Scopes#place]].

## Structural modulation

Weights, stickiness, order slot durations and matrix entries accept arms. Start from a source's
μ button and assign the numeric field. A completed ordinary assignment ends the aim; Shift
keeps the source selected. Each connection has its own mapping.

The upcoming iteration samples these values when its roll is fixed, usually one iteration
in advance and earlier for very short loops. Subsequent changes affect an unfixed roll.
Rest handling controls a source contribution when its window is closed at sampling time.

Choices, orders and weighted-parallel decisions also act as sources. Their μ control is in
the node editor, and they appear in an arm's source list. For structural targets, a decision
comes from the preceding decided roll. For ordinary parameters, it follows the playing
node's decision during its window. Decision indices are normalized by the child count.

Sequence/order conversion moves duration-weight connections to slot connections and back.
Inserting or removing children updates slot addresses. Moving a child to another parent
removes connections to its former structural fields.

## Node editing

The tree editor contains the operator, its own parent weight, child weights, applicable slots
or matrix, modulators and Out. The root has no parent weight. An operator change retains
settings that can become active again when switching back.

**Delete with its children** removes the subtree. **Unwrap** removes only the container and
places its children in the parent. Blocks without any remaining reference leave the document.
Marquee selections can be wrapped into a container; see
[[Blocks and Cells|Blocks-and-Cells#selection-and-movement]].

## Deck and bands

Every container and sound block owns a processor deck, initially empty. The deck processes
the sum of audio routed through that scope, before its parent deck or final destination.
Selecting the node shows its deck; selecting a block frame shows the block deck.

A container's **LANE** module sets one, two or three frequency bands. One lane is full range;
two expose LOW and HIGH; three expose LOW, MID and HIGH. Crossover controls cover 20–20000 Hz.
The node's combined input feeds these bands, independently of its child count or operator.

Each band has a separate effect chain. The band outputs are summed before the common **ALL**
chain. Selecting a tab changes the displayed chain; it does not change playback. Adding a card
puts it in that chain. Reducing the lane count keeps unavailable band cards dormant.

See [[Decks|Decks]] for processing and modulation rules.

## Out

The final section of node and sound-block settings contains **rack buses** and **custom buses**.
Click a destination to set it; click it again to clear the selection and inherit the parent.
The custom row's `+` accepts a bus name.

- A root output supplies the scene's inherited destination.
- A container output redirects the audio routed through that container.
- A block output belongs to its tree reference; the block editor changes its first reference.
- An explicit child output exits the parent's deck path.
- With no explicit output, audio reaches the rack's default output.

Several sources routed to one custom bus are summed. A custom audio bus reaches sound through
an active reader routed to an output; declaring a bus or adding an inactive receiver does not
monitor it. The Buses sidebar manages the shared bus names and their control and audio uses.
See [[Routing|Routing]] and [[Rack|Rack]].

The canvas labels explicit destinations and inherited destinations distinctly. Data blocks
have no audio output.

See [[Blocks and Cells|Blocks-and-Cells]], [[Data Blocks|Data-Blocks]],
[[Randomness|Randomness]] and [[Windows|Windows]].
