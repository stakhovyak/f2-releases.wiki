# Windows

A window is the interval in which a scope's modulation is active. Its local phase runs from
0 to 1 across that interval.

## 1. Definition

| Scope | Window |
|---|---|
| Cell | Its active slot. |
| Block | Its interval in the tree. |
| Container | Its interval within its parent. |
| Preset | The playing note's cell or merged HOLD run. |

For window boundaries `[w0, w1)`, phase is `(position − w0) / (w1 − w0)`. Ordinary ramp
forms use this phase, modified by span or an explicit phase input.

## 2. The window contract

An ordinary modulator contributes within its source window. At closure its live output
becomes absent; receiving inlets use their fallback and parameter layers stop contributing.
Unselected branches have no active modulation windows.

Cell rests close the cell's window. Block and container windows continue across rests
inside their own intervals. A block-scope source therefore keeps progressing through gaps
between that block's notes.

### ENV release

ENV body time uses the original window, excluding `WIN+n`. Its independent `rel` duration
starts at body closure and is measured in beats. The release starts from the current output
and follows eligible arm and inlet connections. Unrelated sources in the scope remain closed.

Each polyphonic voice has its own release. A non-polyphonic onset replaces the previous
release. Completion, stop and voice retirement clear it. Release consumes no onset step
and triggers no additional note. See [[Forms]].

### Onset groups

Span and implicit clock funcs count scheduled window onsets. Simultaneous preset voices
within one row share an onset group. A HOLD continuation adds no onset. Each window retains
its assigned step when later windows start. Counters remain independent across modulators
and rows/scenes.

### Signals and held structural values

`win` reads the current scope's phase. At preset scope it reads that row's preset window;
a preset has no static `win:up` parent. Ordinary modulator outputs disappear at closure.

Composed cell parameter values remain available as base values when modulation is absent.
Structural tree-field arms can retain a separate last value for the next roll according to
their rest setting. See [[Arm Kinds|Arm-Kinds]] and [[Value Composition|Value-Composition]].

## 3. The window tail — WIN+n

A preset's `WIN+n` extends its ordinary modulation window by a duration in beats. Phase
spans the original window plus that tail. The next onset bounds that window's ordinary tail.
The setting changes modulation timing without extending the audio gate.

ENV uses its original body window and explicit release. Its release duration is neither
provided nor increased by `WIN+n`.

## 4. Hold merges windows

HOLD merges time-adjacent cells of the same preset within a lane into one gate and one
preset modulation window. Adjacency can cross sequence/order block boundaries and loop
boundaries. Rows of a block and branches of a parallel remain separate lanes.

An order follows its played arrangement. Across loop boundaries, continuity follows the
neighbouring iterations' played cells. A rest or a different preset breaks the held run.
A merged run has one onset for span and implicit clocks. Random deals also depend on
iteration and span state; see [[Randomness]].

A sustained run can continue through full loops. Local phase can wrap while the gate remains
held; that wrap does not increment its onset counter.

Data-block hold mode retains data values between points. An arm's rest setting `stay`
retains its contribution between its own triggers. These settings are separate from note
articulation HOLD.

## 4a. Note, gate and modulation durations

| Duration | Controlled by |
|---|---|
| Audio gate | Cell timing, rhythm and articulation. |
| Audible voice lifetime | The audio gate, instrument envelope and effect tails. |
| Ordinary modulation | Source window and an eligible preset WIN+n tail. |
| ENV modulation | Source body window plus its explicit release. |

RE-ATK and LEGATO change audio gating. HOLD also merges preset modulation windows.
An early audio gate closure or an overlapping audio gate leaves the ENV body boundary at
its source-window end.

Arm **rest** operates between triggers while the source remains eligible. `stay` alone
cannot extend an ordinary source beyond its window. An ordinary tail also needs an eligible
destination. Structural tree values have the retained-value rule described in
[[Arm Kinds|Arm-Kinds]].

## 5. Windows as signals

Window phase can drive another ramp's phase or a modulator inlet. A connected clock triggers
on its upward crossing of 0.5: raw window phase crosses midway through the window.

Use an unconnected clock for the implicit onset of `tsh`, `count`, `flip`, `eucl` and `prob`.
An explicitly inverted phase, `1 − win`, produces an opening edge. A phase offset selects
another sampling position. Arm **counts** can select own, parent or destination timing.

## 6. Source and destination lifetime

A source and its target may have different windows. The arm reads its named source;
assignment to one source does not include adjacent sources in an order or sequence.
A connection contributes when its source and delivery are eligible.

For sequential data sources, assign each required row separately. For parallel sources,
fan-in combines their active contributions. Explicit ENV release can overlap another
window, with voice-specific state retained through its delivery path.

See also: [[Scopes]], [[Forms]], [[Func]], [[Arm Kinds|Arm-Kinds]].
