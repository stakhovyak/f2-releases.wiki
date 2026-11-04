<div align="center">

# F2 Documentation & Guides

<img src="https://github.com/stakhovyak/f2-releases/blob/db6d5b3bc8c833931ba474720ac404546b7dc2ac/docs/images/logo.png" width="40%">

**An algorithmic DAW whose sequencer is a phase tree<br/>
and whose modulation is scoped to windows in that tree.**

<img src="https://img.shields.io/badge/SuperCollider-3.13+-2d5a2d?style=flat-square"
     alt="SuperCollider">
<img src="https://img.shields.io/badge/Tauri-v2-b35a00?style=flat-square"
     alt="Tauri">
<img src="https://img.shields.io/badge/Rust-native-8a4a2a?style=flat-square"
     alt="Rust">
<img src="https://img.shields.io/badge/Go-core-4a7a8a?style=flat-square"
     alt="Go">
<img src="https://img.shields.io/badge/Vue-3.5-3a6a3a?style=flat-square"
     alt="Vue">
<img src="https://img.shields.io/badge/license-proprietary-8a7d5a?style=flat-square"
     alt="License">

</div>

<br/>

F2 sequences instruments through phase trees and scoped modulation. Presets contain card
chains; decks and the rack process their audio. Projects can include editable sclang synths
and effects, compiled when the asset folder opens and when watched files change.

macOS and Linux releases include patched Supernova and an offline scsynth. Project compilation
uses an installed SuperCollider language, `sclang`.

<div align="center"><samp>time · sound · modulation · interface · reference</samp></div>

---

<table>
<tr>
<td width="50%" valign="top">

## Time and structure

<b>1.</b> <a href="Philosophy">Philosophy</a> — the sequencing model<br/>
<b>2.</b> <a href="Blocks-and-Cells">Blocks and Cells</a> · <a href="Tree-Operators">Tree Operators</a> — how a loop is divided<br/>
<b>3.</b> <a href="Scopes">Scopes</a> · <a href="Windows">Windows</a> — where a modulator lives, and when it acts<br/>
<b>4.</b> <a href="Modulators">Modulators</a> — the module model

</td>
<td width="50%" valign="top">

## Instruments

Custom SynthDefs expose parameters and named presets. Unit generators support structural
menus with up to 64 variants per unit.

<a href="Writing-Synths">Writing Synths</a> — both contracts<br/>
<a href="Synth-Modules">Synth Modules</a> — the built-in library<br/>
<a href="Card-Chains">Card Chains</a> — a preset is a strip of cards<br/>
<a href="Writing-Effects">Writing Effects</a> · <a href="Rack">Rack</a>
<br/>
<br/>
</td>
</tr>
<tr>
<td width="50%" valign="top">

## Diagnostics

<a href="Diagnostics">Diagnostics</a> — sound, modulation, project loading and recording<br/>
<a href="Log">Shell</a> — status, logs and recompile controls
<br/>
<br/>
<br/>
<br/>
<br/>
</td>
<td width="50%" valign="top">

## Runtime

<a href="Architecture">Architecture</a> — scheduling, audio paths and process roles<br/>
<a href="Project-Structure">Project Structure</a> — assets, sessions and recordings
<br/>
<br/>
</td>
</tr>
</table>

---

## Sequencing model

A **row** is a loop of some number of beats. Its content is a **tree**: containers holding
**blocks**, and a block is a grid of **cells**. A cell fires a **preset** — an instrument
with its own voices and articulation.

A container distributes its parent's window among its children:

| operator | each child gets |
|---|---|
| **sequence** | a share proportional to its weight, in order |
| **order** | a slot's share, the children's arrangement drawn per iteration by their stickiness |
| **parallel** | the whole parent window — all at once; a weighted parallel's leader decides for the rest |
| **choice** | one child per iteration, odds by weight, with an optional memory of the previous pick |

A **modulator** belongs to a **scope**: a cell, block, tree node or preset. Its source window
determines when it contributes. Scope rank and combine mode determine how simultaneous
contributions compose.

> A ramp traverses its shape within the source window. `span` distributes that shape across
> successive window starts. ENV has a separate release duration in beats. An ordinary arm
> stops contributing when its source window ends.

Custom buses carry control and audio signals. Harmony trees provide independent chord
sequences and voices; harmonic arms assign notes to cells or frequencies to Hz parameters.

---

## What runs

<table>
<tr><th align="left">process</th><th align="left">is</th><th align="left">owns</th></tr>
<tr>
  <td><b>the window</b></td>
  <td>Vue 3 in a Tauri webview</td>
  <td>document editing and playback displays</td>
</tr>
<tr>
  <td><b>the shell</b></td>
  <td>Rust (Tauri)</td>
  <td>audio-server and core supervision, files, configuration and project watching</td>
</tr>
<tr>
  <td><b>the core</b></td>
  <td>Go — one sidecar binary, <code>f2core</code></td>
  <td>clock, tree decisions, windows, modulation, voices, buses and rack routing</td>
</tr>
<tr>
  <td><b>the engine</b></td>
  <td>Supernova or scsynth</td>
  <td>timestamped audio rendering, hardware output and WAV recording</td>
</tr>
<tr>
  <td><b>the compile</b></td>
  <td><code>sclang</code>, headless, for the length of one compile</td>
  <td>your project's synths and effects, turned into definitions, and the context the window reads</td>
</tr>
</table>

macOS and Linux packages include the live and offline servers with matching plugins.
Windows uses an installed server. Config provides executable overrides. An installed
`sclang` compiles project synths and effects; see [[Project Structure|Project-Structure]].

---

## The whole wiki

<table>
<tr>
<td valign="top" width="20%">

**Orientation**

<a href="Philosophy">Philosophy</a><br/>
<a href="Architecture">Architecture</a><br/>
<a href="Project-Structure">Project Structure</a><br/>
<a href="Interface">Interface</a>

</td>
<td valign="top" width="20%">

**Time**

<a href="Tensor">Tensor</a><br/>
<a href="Blocks-and-Cells">Blocks and Cells</a><br/>
<a href="Data-Blocks">Data Blocks</a><br/>
<a href="Tree-Operators">Tree Operators</a><br/>
<a href="Scopes">Scopes</a><br/>
<a href="Windows">Windows</a><br/>
<a href="Scenes">Scenes</a>

</td>
<td valign="top" width="20%">

**Sound**

<a href="Palette">Palette</a><br/>
<a href="Polyphony">Polyphony</a><br/>
<a href="Card-Chains">Card Chains</a><br/>
<a href="Decks">Decks</a><br/>
<a href="Synth-Modules">Synth Modules</a><br/>
<a href="Rack">Rack</a><br/>
<a href="Writing-Synths">Writing Synths</a><br/>
<a href="Writing-Effects">Writing Effects</a>

</td>
<td valign="top" width="20%">

**Modulation**

<a href="Modulators">Modulators</a><br/>
<a href="Forms">Forms</a><br/>
<a href="Func">Func</a><br/>
<a href="Routing">Routing</a><br/>
<a href="Arm-Kinds">Arm Kinds</a><br/>
<a href="Value-Composition">Value Composition</a><br/>
<a href="Randomness">Randomness</a><br/>
<a href="Harmony">Harmony</a>

</td>
<td valign="top" width="20%">

**Practice**

<a href="Log">Shell</a><br/>
<a href="Diagnostics">Diagnostics</a><br/>
<a href="Recipes">Recipes</a><br/>
<a href="Reference">Reference</a><br/>
<a href="Keyboard">Keyboard</a>

</td>
</tr>
</table>

---

<details>
<summary><b>Notation used throughout the wiki</b></summary>

<br/>

| notation | means |
|---|---|
| `sequence` `order` `parallel` `choice` | the tree containers, as they appear on the canvas and in the menus |
| `p:<id>` | preset scope |
| `b:<id>` | block scope |
| `n:<id>` | tree-node scope |
| `c:<cid>` | cell scope |
| `=param` | a channel carrying a composed parameter value |
| `@uid` | a channel carrying one modulator's output |
| `~win` | a channel carrying a scope's window as a signal |
| `bus:<name>` | a user-named channel |
| `m:<k>` | a global macro channel |
| `sc:<name>` | telemetry published by a unit in SuperCollider |

Ranges are written `lo…hi`. Structural controls select an audio-graph variant or resource;
changes can require a graph rebuild at a scheduled boundary.

Keys are written as <kbd>mod</kbd>+<kbd>K</kbd>, where `mod` is <kbd>Ctrl</kbd> — or
<kbd>⌘</kbd> on macOS. See [[Keyboard]] for shortcuts and bindings.

</details>

<details>
<summary><b>Core semantics</b></summary>

<br/>

1. **Time follows windows.** ENV release can extend beyond the body window.
2. **Composition follows rank and mode.** Equal-rank `over` writers follow declaration order.
3. **Structural edits use scheduled boundaries.** Live values update during playback.
4. **Random decisions use seeds.** Stateful choices also depend on prior decisions.
5. **The core evaluates playback.** The interface displays its transport and telemetry.

See [[Philosophy]] and [[Value Composition|Value-Composition]].

</details>
