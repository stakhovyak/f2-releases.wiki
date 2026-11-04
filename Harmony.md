# Harmony

Harmony contains voice trees with independent chord progressions. Each voice provides a pitch
trajectory and can bind presets or supply harmonic arms.

## Trees and progressions

Tree tabs occupy the top of the sidebar. Selecting a tab changes the editor; all trees keep
running. Right-click a tab and choose **Rename…**. Enter or leaving the field saves the name;
Escape cancels. Names do not affect voice bindings or arm connections.

Each tree owns its progression and voices. A new tree starts with an eight-beat C major chord.
Its loop length is the sum of its chord durations, independently of other trees and scene rows.

Chord tabs select the chord to edit. Each chord has a root, quality, extensions, duration,
scale and optional scale root. The circle selects the chord root and displays its tones and
tendencies. Add and remove controls change the progression. Progression templates and applying
a scale to all chords affect the selected tree.

## Voices

| Setting | Meaning |
|---|---|
| rule | Anchor selection: root, indexed chord degree, or nearest tone to the previous anchor |
| position | Register position within the octave range, from 0 to 1 |
| octaves | Lower and upper register bounds; the lower bound cannot exceed the upper |
| slew | Pitch glide time in beats; 0 is immediate |
| walk | Movement around the anchor within each chord |
| presets | Presets bound to this voice |

The voice-rule degree uses the displayed 0–6 index. Harmonic-arm degrees use 1-based ladder
positions as described below.

Walk modes are `hold`, `up`, `down`, `updown`, `random`, `enclosure`, `leap`, `pairs` and
`drunk`. `step` sets the movement interval in beats; `range` sets its span in ladder steps.
The ladder can be `chord`, `scale`, `penta`, `quartal`, `upper` or `chromatic`. **Avoid**
removes
the ladder's avoided tones and displays the resulting notes on its own row.

A contour specifies offsets from −7 to +7 for the selected chord's steps. It overrides that
chord's walk pattern; clearing it restores the walk. Slew also applies between walk steps.
The preview spans the selected tree's progression and includes walk steps. Random walks show
the first pass's result.

## Preset bindings

A preset binds to one voice across all trees. Assigning it elsewhere removes its previous
binding. Several presets may share a voice.

Every note onset samples its voice's pitch. Simultaneous onsets of one preset share that pitch;
notes starting at different moments can retain different pitches. Harmony overrides the
bound preset's base frequency and preserves its other parameters.

| Articulation | Pitch sampling |
|---|---|
| RE-ATK, LEGATO | Each cell takes the voice pitch at its onset |
| HOLD | Adjacent cells of the same run retain the first onset's pitch |
| Channel-gated preset | Each cell samples pitch; the channel controls its gate |

A rest or a separate run starts another HOLD onset. Polyphony limits can merge or steal voices;
see [[Polyphony|Polyphony]]. A note starting during slew captures the intermediate pitch.

## Harmonic arms

The voice card's **μ** button starts assignment. The target determines its meaning:

| Target | Result |
|---|---|
| Occupied sound cell | A note or selected harmonic degree for that cell |
| Supported frequency parameter | A frequency derived from the selected harmonic degree |

The same assignment flow serves both targets. Hover and context menus expose the
connection's editor and removal. Pressing the source button again cancels its aim.

### Cell notes

A cell arm offers **note** and **degree** modes. A note is a MIDI value from 0 to 127;
scientific note names are also supported where a note field is shown. A degree follows the
voice's current chord, ladder and avoid selection.

The cell's preset must be bound to that voice for the arm to act. A different or missing
binding leaves it idle; deleting the source voice leaves the connection unavailable.
When the pinned cell plays, its pitch also becomes the voice's anchor for the rest of the
chord. A pin can change pitch during a held run without another attack. A queued played pin
survives a row stop; hush clears it.

### Frequency parameters

A frequency arm selects a positive **degree**, an integer **octave** shift and a reading mode:

- **capture:** sample at the target window's onset and keep that frequency for the window;
- **continuous:** follow the current chord's selected degree, with the voice's slew.

Degree 1 is the first tone of the active ladder after the avoid mask. Higher degrees continue
through successive octaves. For C major with F avoided, the set is C D E G A B: degree 4 is G,
and degree 7 is C one octave higher. Walk, contour and played pins leave this degree selection
unchanged. Frequency reading preserves the harmony tree's movement and anchor.

The result is fitted by octaves to the target's supported frequency range. An unavailable
source or an unrepresentable pitch produces no harmonic contribution. Rack capture and rack
cycles require a clock row; its active scene pass supplies the timing.

### Cycles

A note or degree can have a 2–16 entry cycle, advancing once per scene pass. Right-click the
value and open **Cycle…**. The floating editor adds, removes and edits steps; removing a cycle
keeps its first value. Cycles belong to their target and are managed there.

See [[Tensor|Tensor#cycles]], [[Palette|Palette]], [[Arm Kinds|Arm-Kinds]] and
[[Scenes|Scenes]].
