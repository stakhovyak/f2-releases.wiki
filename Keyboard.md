# Keyboard

`mod` means Command on macOS and Ctrl elsewhere. Config → shortcuts lists remappable actions,
their bindings and conflicts. Context-menu actions can also receive bindings there.

## Panels

| Key | Action |
|---|---|
| `1` | Scope |
| `2` | Scenes |
| `3` | Palette |
| `4` | Harmony |
| `5` | Deck |
| `6` | Buses |
| `7` | Macros |
| `mod+2` | Scene radial picker |
| `mod+3` | Preset radial picker |
| `Escape` | Cancel the current interaction or selection; open MENU when unclaimed |

Scope, Scenes and Macros share the left dock. Palette, Harmony and Buses share the right dock.
Each dock shows one panel; the two docks operate independently.

## Editing

| Key | Action |
|---|---|
| `mod+S` | Save session |
| `mod+Z` | Undo |
| `mod+Shift+Z`, `mod+Y` | Redo |
| `mod+C`, `mod+X`, `mod+V` | Copy, cut, paste |
| `mod+D` | Duplicate the selected block, or the selected palette preset |
| `Backspace`, `Delete` | Delete the batch, selected subtree, or selected block |

## Canvas

| Key | Action |
|---|---|
| Arrows | Navigate cells; at tree level, navigate parents, children and siblings |
| `Space` | Toggle the selected sound cell |
| `Enter` | Fill a sound cell with the selected preset; descend at tree level |
| `[`, `]` | Previous or next preset in the radial picker |
| `,`, `.` | Previous or next block |
| `=`, `-` | Increase or decrease sound-cell density |

Data cells accept value copy and paste into other data cells. Space, Enter and density keys
leave their values unchanged.

## Pointer modifiers

| Gesture | Action |
|---|---|
| Shift + knob drag | Fine adjustment |
| Shift while finishing ordinary arm assignment | Keep the source aimed for another target |
| Shift + block-frame click | Add or remove a block from the selection |
| Shift + marquee | Extend the block selection |
| Alt + drag, or middle-button drag | Pan the canvas |
| Alt + click on a block's top frame | Cut at the marked column boundary |
| Double-click a knob | Restore its default or initial value |

Numeric drag fields support typing and arrow keys; Shift scales an arrow step by 10 and Alt
by 0.1. A rounded readout preserves the underlying value's precision.

## Focused deck controls

| Key | Action |
|---|---|
| `Insert`, `+`, `Shift+Insert` | Open an insertion slot |
| `Alt+Left`, `Alt+Right` | Move the focused card |
| `Delete`, `Backspace` | Remove the focused card |
| `b` | Bypass the focused card |

These deck keys apply while a card or insertion slot has focus.

See [[Interface|Interface]], [[Tensor|Tensor]] and [[Blocks and Cells|Blocks-and-Cells]].
