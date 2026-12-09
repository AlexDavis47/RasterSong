# Roadmap

What has shipped, what is next, and the backlog from hands-on testing, grouped by workstream. Decisions and their
reasons are in [Decisions](decisions.md); how things work today is in the other documents (start at the
[index](README.md)).

Each phase ends with its tests passing in CI. A checked box (`[x]`) is done; `[ ]` is open. Items tagged **bug**
are defects, **feature** is new behavior, **chore** is cleanup or refactoring with no new behavior. A tag in
*italics* after an item says what it depends on.

## Phases

**Phase 0: Foundation** (done)
- Tag the prototype as `prototype-2025`, start a fresh workspace with the [crate layout](engine.md#crate-layout)
- `cargo xtask fetch-ffmpeg`, `cargo xtask fixtures`
- CI on all three platforms: fmt, clippy, tests, `cargo-deny`
- `tracing` for logging
- Add the LICENSE file

**Phase 1: Media** (done)
- Backend trait and fake backend
- FFmpeg backend: packet index, frame-index API, sequential fast path, seeking, EOF flush, scaler reuse
- Full audio decode to `f32`
- Exit: media correctness tests pass on all fixtures

**Phase 2: Graph + CLI** (done)
- `Signal` and `Layout`, rate matching with interpolation modes, compiled sequential schedule, latency compensation
- Nodes: video input, audio input, Split, Combine, Interleave, three-band splitter, AM, Delay, Bit crush, Low pass, Output
- `rastersong-cli render <video> <audio> <graph> <out>`
- Exit: node property tests and first golden end-to-end renders pass. **This is where the core idea is proven.**

**Phase 3: Render Engine** (done)
- Background render-ahead thread, frame cache, warmup on seek, cancellation, playback clock with dynamic speed, preview scale
- Exit: engine tests pass; benchmarks recorded

**Phase 4: GUI** (in progress; the workstreams below are what remains)
- egui viewer driven only by the engine
- Node editor and parameter panels
- Minimal timeline: one video track, one audio track, with an offset (since grown into the multi-track timeline,
  see [Timeline, resources and routing](#timeline-resources-and-routing))
- Buffer health and playback speed indicators

**Phase 5: Export & Polish**
- Export (H.264 via OS/hardware encoders, ProRes, FFV1) with progress (done in the GUI and CLI, see
  [Export](app.md#export))
- State snapshots for faster seeking with stateful graphs
- SIMD and parallelism work guided by benchmarks
- Packaging and installers

## 1.0 requirements

- [x] Undo/redo (graph edits, timeline edits, parameter changes)
- [x] Copy and paste (nodes with their internal connections; see the bug below)
- [x] New nodes: compressor, gate, distortion
- [x] Node parameter inputs (modulation)
- [ ] [Timeline, resources and routing](#timeline-resources-and-routing): Premiere-style multi-track timeline
  (Graphs, Video and Audio sections), the Resources panel with linking and embedding, graph tracks whose items pick
  their inputs, subgraphs, raw files, images, automation tracks, output buses and GUI export
- [ ] The foundation workstream below (parameter types, units, modulation, text), since most node work depends on it
- [ ] The settings page (connection inspection is done; its keys are not rebindable yet)

## Suggested order

Many items depend on others. Doing them in this order avoids reworking nodes twice:

1. **Foundations**: integer parameters, conditional parameters, shared node settings (layout, blend), unit cleanup,
   percentage modulation, removal of log/exponential sliders, lang files, the inspector-growth fix. Every node
   change below builds on these.
2. **Project and settings**: the Settings page, max warmup frames.
3. **Editor fixes**: copy/paste connections, tooltips, timeline Fit removal, performance display.
4. **Shared UI and metering components**, then **connection inspection** (it reuses the same widgets and the Audio
   Output sink).
5. **Node work**, starting with shared DSP (filter slope, detectors) so Filter, EQ, Three-Band Split, DC Filter and
   the dynamics nodes use one implementation.
6. **[Timeline, resources and routing](#timeline-resources-and-routing)**, in its own stage order. It
   replaces the project model, the source nodes and the renderer's single graph, so finish other work that touches
   those (Video and Audio Input, the timeline, project loading) before starting, or fold it into the stages.

Renames, merges, splits and removals need **no migration** while the format is version 0 (see
[Decisions](decisions.md#no-migrations-before-10-october-2026)); migrations start at 1.0.

---

## Node settings and parameters

### Parameter types

- [x] **feature** Real integer parameters. A parameter that can only be whole (channel counts, divisions, steps,
  voices, band counts) is declared as an integer in its spec. The slider and the value box always snap to whole
  values; nothing between integers is ever shown or accepted, and floats are never allowed for these. *Fixes: Beat
  division, Pack channels, chorus voices, and every "int locked" slider that still lets the handle sit between
  values before snapping.*
- [x] **chore** Audit every number parameter and mark the integer ones (Beat division and steps, Pack channels,
  Chorus voices, Bit Crush bits if whole, Quantize levels, and so on). The property tests sweep them and assert
  only whole values reach `process`.
- [x] **feature** Conditional parameters: a declarative "shown when" rule on `ParamSpec`
  (`.shown_when(Self::MODE, Mode::Step)`). The inspector and the generated docs hide the parameter when the rule
  fails; a hidden parameter keeps its value and still saves. *Needed by: Beat steps and width, Oscillator pulse
  width, Filter slope, Distortion character, and any node whose mode changes which controls matter.*
- [x] **bug** Unmodulatable parameters have no explanation. *Done: see [Node authoring](node-authoring.md#parameters); only Pack channels and Resample width and height stay locked, with their reason shown in the inspector.* It is not about warmup. `.fixed()` covers three
  different reasons (structural, precomputed in `prepare`, or simply not implemented; the breakdown is in
  [Node authoring](node-authoring.md#parameters)). **Policy ([Decisions](decisions.md#modulation-is-allowed-unless-infeasible-october-2026)):
  this is datamoshing software, so a parameter is locked only when modulating it is truly infeasible or
  unreasonably hard.** Steps:
  1. Replace `.fixed()` with `.fixed("reason")`, shown in the inspector as a disabled pin with a tooltip. A
     reason that is only "nobody wrote it" is not accepted.
  2. Make the "not implemented" group modulatable, with a per-sample coefficient like the Phaser's: Envelope
     attack/release, Slew rise/fall, Limiter release, Beat width and division, Oscillator phase, Chorus spread,
     Reverb pre-delay, Three-Band Split crossovers (recompute the filter per sample or per small block).
  3. Make the "structural" group modulatable by allocating the maximum and rounding the value per sample: Chorus
     voices, Phaser stages, Beat steps, noise seed. Integer parameters round, not truncate, and the modulation
     range snaps to whole values.
  4. Reverb size and damping: attempt it (crossfading between delay-line lengths); lock with a reason only if it
     cannot be made to sound reasonable.
  5. What stays locked, with its reason: Pack channels and anything else that changes the output *layout* (the
     graph is compiled for a fixed layout, so it can't change per sample).

### Modulation

- [x] **feature** Modulation amount is a **percentage of the parameter's span** (done): 100% sweeps the whole
  usual range, both ways as the swing from lowest to highest. The inspector's knob and number show percent, the
  tooltip shows what it comes to in the parameter's unit, the outlined range is computed from it, and a new
  connection starts at 25%, one way. Graph format version 3 migrates older graphs, writing out the old base-dependent
  default amount, so they move parameters exactly as before. *Interacts with
  [Later: custom response curves and minimum/maximum](#later).*
- [x] Octave modulation was dropped: frequencies modulate linearly like every other parameter (a percentage of their
  linear span), which keeps the knob, the amount boxes and the slider's shaded range in agreement.
- [x] **feature** Remove exponential and logarithmic parameter sliders entirely. All sliders are linear. Frequency
  parameters keep their units (Hz, Row, …); neither the control nor the modulation is warped.
  Drops the "logarithmic for wide ranges" behavior in the [inspector](app.md#inspector).

### Units and parameter semantics

- [x] **chore** **Merge `TimeUnit` and `FreqUnit` into one `Unit`** (see
  [Decisions](decisions.md#one-unit-type-for-time-and-frequency-october-2026)). They are the same domain: both
  answer "how many samples is one of these", and a frequency is a time inverted. Today they are two enums with two
  label sets (`rows, frames, ms, seconds, beats, bars` against `Row, Frame, Hertz, Beat, Bar`), which is the
  inconsistency users see. One enum with `samples_per_unit(ctx)`, one `Unit::param`, one label set; time
  parameters multiply, frequency parameters divide and their label says "cycles per". `Hertz` becomes `second`.
  Migration maps every old option name.
- [x] **feature** New **pixel** and **sample** units (the "users never see samples" principle is dropped).
  *Decided ([Decisions](decisions.md#pixel-is-a-project-pixel-sample-is-the-renders-sample-october-2026)):
  a pixel is a project-resolution pixel, scaled with the preview so downscaled previews match the full render as
  closely as possible; a sample is the literal sample at the current render size, and its help text says it changes
  with preview scale.*
- [x] **chore** Keep the optional per-node `mix`, but build it once: one shared `MIX` parameter definition and one
  dry/wet helper in `dsp.rs`, used by every node that has it. No removal or migration.

### Shared node settings

- [x] **feature** Move **layout** out of per-node parameters and into the shared node settings (next to
  Resampling, Grouping and Channels). Beat, Constant, Noise and Oscillator all carry a `layout` parameter today.
  One shared implementation (`GeneratorLayout`) and one settings control.
- [x] **bug** Layout "audio" never works: Beat and Oscillator fail with `⚠ Beat: the host provides no 'audio'
  source to take a layout from`. Fix the host to supply an audio source layout to the compile step (or to fall
  back to a sensible default with a note when there is no audio track), and test it through the engine, not only
  the graph tests.

### Text and localization

- [x] **chore** Move all user-facing text into **lang files** (done: see [Text and languages](text.md)) so locale and wording can be changed without touching
  code. Covers: node labels, descriptions, parameter labels and help text, port help, choice labels, menu and
  button text, tooltips, notes and warnings, dialogs and errors. Proposed shape: a string table keyed by stable ids
  (`node.delay.label`, `node.delay.param.time.help`, `ui.timeline.loop`), `en` embedded at build time as the
  source of truth, other locales loadable at runtime, missing keys fall back to `en`. A registry test fails when a
  node, parameter or port has no `en` entry; `cargo xtask docs` reads the same table so [nodes.md](nodes.md) stays
  in step. Evaluate Fluent against a simple key/value format first (plurals and units need some formatting;
  keep it as small as that allows). Do this early: every new string in this roadmap should go in a lang file from
  the start.
- [x] **chore** Settings page picks the language (see [Project and settings](#project-and-settings)).

---

## Project and settings

- [ ] **feature** **Settings page.** A real Settings window (File → Settings, and a toolbar button) so hidden
  settings can be exposed. *Partly done:* the window (File → Settings…, Ctrl+,), its Application and Project pages
  and the settings that already existed (theme, wire style, node stats, keep connections, tempo, audio rate) are in;
  cache budget, render-ahead and the default preview resolution are in too (with a reset button); what is left is
  the default tool, the toolbar button and reset buttons on the older settings. Two scopes, clearly separated:
  - *Application* (remembered between sessions, not in project files): theme, wire style, language, default
    preview resolution, cache budget (1 GiB today), render-ahead window (10 s today), default tool, keep input
    connections when duplicating and pasting.
  - *Project* (saved in the `.rastersong` file): tempo, beats per bar, first-beat offset, audio rate (48 kHz
    today), **max warmup frames** (done), and later export defaults.
  Each setting has help text. Anything currently only changeable by editing a file or a constant should appear here
  or be consciously left out.
- [x] **feature** **Max warmup frames as a project setting** (default 120, range 0–9999). Nodes now report their
  real length and the engine applies the project's limit, so a small limit makes seeks less accurate for
  long-memory nodes but never shortens or alters what a node does. A test renders a feedback graph from the start
  with several limits and gets identical frames; only a seek differs. The Project page of Settings says when the
  graph needs more than the limit and which node needs it, and node stats flag it. See
  [Seeking and warmup](engine.md#seeking-and-warmup).
- [ ] **feature** **Keybinds.** Every keyboard action can be rebound by the user on a *Keys* page of Settings
  (Application scope: remembered between sessions, never in project files), with a reset per binding and for all.
  *Design:* one table of actions (`Action::Undo`, `Action::SplitItems`, `Action::Copy`, …), each with an id for
  the settings file, a label and help from the language files, a scope (*global*, *timeline*, *graph*) and default
  chords. Code asks the table (`keys.pressed(ui, Action::SplitItems)`) instead of testing keys, and menus and
  tooltips show the bound chord from it, so a binding changes everywhere at once. Today the keys are tested in
  `app.rs` (`shortcuts`), `timeline.rs` (`item_keys`), `editor/canvas.rs` and the menus' shortcut texts, which
  all move over. The page lists actions by scope with a "press a key" capture and warns about a chord bound twice
  in the same scope (timeline and graph may share one, since the pointer decides which gets it). Copy, cut and
  paste arrive from the platform as clipboard events rather than keys (only when the clipboard holds text, for
  paste), so rebinding them means handling those chords as plain keys and reading the system clipboard ourselves.
  Mouse modifiers (Ctrl to add to a selection, Shift to drag freely, Alt to stretch) stay fixed for 1.0.
- [x] **feature** **Open graphs with a single click** (Application setting, off by default): one click on a graph
  card in Resources or a graph item on the timeline opens it ([Settings](app.md#settings)). Behaviour that is a
  matter of taste becomes a setting ([Contributing](../CONTRIBUTING.md), rule 21).
- [x] **bug** The Settings window ran off the bottom of a small screen with no way to reach its last settings;
  its pages scroll now.

---

## Node graph editor

### Fixes

- [x] **bug** Duplicating a node lost the connections that feed it. Root cause found: `GraphEditor::fragment`
  (`editor/mod.rs`) keeps only connections whose *both* ends are in the selection, and drops linked nodes
  (Video, Audio) from the fragment entirely. Duplicate and paste share that path, so a lone node, or a node fed
  from outside the selection, comes back with no inputs. The existing test is not failing silently: it copies two
  nodes wired to each other and asserts that one wire, so it never covers external inputs. Fix: keeping the *input* connections (the copy's inputs wired to the same sources as the original, including
  the linked Video and Audio nodes and `@param` modulation wires; outputs are not duplicated, since an input takes
  one connection) is **both a setting and a keybind**:
  - Setting *Keep input connections when duplicating and pasting* (Settings page, application scope), which sets
    the default for Ctrl+D, the context menu and Ctrl+V.
  - Keybind that does the opposite for one action: Ctrl+Shift+V pastes with connections (or without, if the
    setting is on); Ctrl+Shift+D likewise for duplicate. Both are listed in the Edit menu and rebindable.
  - Internal wires (between the copied nodes) are always kept.
  Add tests for a lone node, a node fed by a linked input, a modulated parameter, a mixed selection, and each
  keybind and setting combination. Paste from another project can only keep connections to inputs that exist; the
  rest are skipped without an error.
  Done: the setting is a checkbox in the Edit menu until the Settings page exists (it then moves there), and
  Shift inverts it for one Ctrl+D or Ctrl+V. Not done: rebinding the keys, and tests for a node fed by a linked
  input and a modulated parameter (the test covers a lone node, the setting both ways, Shift and pasting into
  a project without the sources).
- [x] **bug** Typing a long number into a value box makes the inspector grow wider, repeatedly. This is a sustained
  problem and points to messy layout code, so do not patch it again. Root-cause it (a text edit sizing itself to
  its content and feeding the width back into the panel), then fix it once, permanently: one shared value-box
  widget with a fixed width, clipping, and a maximum number of characters, used by every numeric field in the
  inspector and the timeline; the inspector panel width is owned by the panel, not by its contents. Add a
  headless regression test that types a very long number and asserts the panel width does not change.
  Done: the cause was egui's `DragValue`, whose text field sizes itself to what is typed. All numeric fields now use
  `value_box::ValueBox` (fixed width, clipped, at most 12 characters, click to type, Escape cancels). The
  regression test types 40 digits and checks the box stays 58 px wide and the text is capped.

### Tooltips

- [x] **feature** Hovering a connection shows its metadata as a tooltip: source node and port, destination, kind, *(Done except a note or warning on the wire itself: notes show on the node's badge.)*
  channels and part (tag), nominal range, layout (width × height × samples per pixel), sample count per frame,
  and any note or warning on it.
- [x] **feature** Hovering a **pin** shows the pin's current output value as a tooltip, **sampled at the frame
  rate** (one value per rendered frame, the same cadence as the modulation ghost handle). Define what the one value
  is (recommended: the mean of the frame's block for a signal, the exact value for a constant) and show min/max too.
  Parameter pins show the live modulated value.

### Performance

- [x] **feature** Performance display on nodes, to find slow ones. The engine measures each node's processing time
  per frame (cheap timer around `process`, smoothed over recent frames, off the hot path) and the editor shows it
  as a badge on the node, and optionally a heat colour across the whole graph (View → Show performance). Report
  cost as time per frame and as a share of the graph's total, at the current preview resolution. The numbers are
  advisory and never part of the cache key. Feeds the benchmarks workflow in [benchmarks.md](benchmarks.md).
- [x] **chore** Profiling: samply as the documented sampling profiler, and `rastersong-cli render --trace` for a
  per-frame, per-node timeline of an export ([Development](development.md#profiling)).
- [x] **feature** Graph statistics (View → Show graph statistics): a card in the graph editor's corner with the
  nodes and connections, the samples the outputs hold per block, the render time and its share of a frame,
  samples per millisecond, and the render's latency and warmup.
- [x] **bug** With node latency and warmup and performance both shown, a narrow node's processing time was drawn
  over its warmup. It now goes on the line below, and a warning note below both.

Found by profiling 1080p exports (see [Benchmarks](benchmarks.md#2026-10-22-where-an-export-spends-its-time)),
roughly in order of payoff:

- [ ] **feature** Render on more than one core. 94% of an export runs on one thread of 24. Candidates: nodes
  without dependencies on each other (the three `delay`s in `bass_wave`), channels of a split node, row bands
  of stateless per-sample nodes, and decoding and encoding on their own threads alongside the graph.
  Memory bandwidth caps any scheme at about 20–24 fps for the example graphs at 1080p on the 3900X
  ([Benchmarks](benchmarks.md#2026-10-22-how-far-more-cores-can-go)), so the traffic cuts below come first.
- [x] **feature** Compute modulated parameters at the modulator's resolution. *Done: see
  [Decisions](decisions.md#modulated-parameters-are-worked-out-in-runs-october-2026); resampling works in runs,
  split nodes get their values without a copy, and held values are mapped per source sample. The example graphs
  render 26–27% faster with bit-identical output. Nodes still read a per-sample buffer: reading on demand was
  slower.*
- [ ] **chore** Fewer whole-frame copies: `memmove` is about 11% of `bass_wave` (ports copied in the composition,
  outputs assigned, rings pushed).
- [ ] **chore** Cheaper inner loops: `DelayLine::read` does two modulo operations per sample (8.5%), the modulated
  `filter` calls `exp` per sample (7.5%), and `to_rgb8` rounds per sample (3–20% of a frame depending on the
  graph). A held modulated value repeats for thousands of samples, so nodes that redesign a filter from it could
  skip the redesign while it is unchanged.

### Inspecting connections

This **supersedes the earlier Probe/Inspect tool** (see [Decisions](decisions.md#looklisten-replaces-the-probeinspect-tool-october-2026)),
and the separate Look and Listen tools tried first: hands-on testing showed a mode switch got in the way when the
meters already show on hover.

- [x] **feature** **Inspection on hover.** Hovering a connection shows its meter, readings and a view of the signal at
  the playhead; hold **Alt** and scroll to go through the views (picture, scope, spectrum, readings only; remembered for audio and for other signals),
  any signal in any view. The view is a setting; the update rate while the playhead moves is a project setting.
- [x] **feature** **Listen key.** Hold **Shift** over a connection to hear it through the Audio Output sink path, in place of
  the playback (kept under it at the Playback while listening setting, 0% by default), fading in and out.
- [ ] **feature** Keys are fixed (Alt for the views, Shift to listen) until the Settings page can rebind them.
- [x] **feature** **Engine taps.** *(done: see [Engine](engine.md#taps-and-listening); a dropped connection answers "not rendered")* The engine can be asked for the output of any connection at one frame without
  changing the render or the cache: the request is read-only, rate-limited, and dropped when the playhead moves or
  the graph is edited. A tap never enters the cache key and never changes deterministic output.
- [ ] **feature** More views: histogram, vectorscope, and a view of a signal's mean level over time.
- [x] **chore** Remove the Probe tool item and its distance-based master-fade mixer from the backlog; they are not
  being built.

---

## UI components and metering

Reusable widgets, built once in `rastersong-gui` (a `widgets/` module) and used everywhere they apply. See the
[DRY rule](#code-health-and-dry).

- [x] **feature** **Level meter** (peak and RMS, with hold and clip indicator), used by Audio Output, Gain,
  Compressor and Limiter.
- [ ] **feature** Level meters on the preview's volume control and the timeline's audio track headers.
- [x] **feature** **Spectrum analyzer** (FFT-based, log frequency axis, smoothing) as a shared widget with
  `dsp::Fft` underneath, shown in the connection inspection popup and computed only for visible meters.
- [ ] **feature** Spectrum analyzer in the Equalizer, Filter, Three-Band Split and DC Filter inspectors.
- [x] **feature** **Gain-reduction meter**, so the Compressor, Gate and Limiter show how much reduction is being
  applied right now.
- [x] **feature** **Waveform / scope** and a **picture thumbnail** widget, shared in `widgets/` and used by
  connection inspection.
- [ ] **feature** Node previews using the scope and thumbnail widgets.
- [x] **feature** **Node telemetry.** A way for a node to publish a few meter values per frame (gain reduction,
  peak, band energy) without allocation in `process` and without affecting output; the editor reads the last
  rendered frame, the same way it reads modulated values. Declared in the node's `SPEC` so the inspector draws the
  right widget with no per-node GUI code.
- [ ] **chore** Meters take values from telemetry or taps; no widget computes DSP of its own beyond display
  smoothing and the FFT.

---

## Timeline

- [x] Reaper-style track headers, grab-scroll, scroll-zoom, tick lines, tempo ruler, thumbnails and waveforms
- [x] **chore** Removed the Fit button (its tooltip was wrong and F already fits the view).
- [x] **bug** Switching to Tempo mode added the tempo bar above the timeline and pushed it down. A toolbar is
  always there now, with the Time / Tempo switch, the tempo, the Metronome (heard in either mode) and Snap, which
  left the ruler's corner.
- [x] **chore** UI polish pass (October 2026): note-length units (`16th`, `beat`, `bar`, dotted and triplet) picked on the value box with a Free / Sync switch, a unit per length or rate, rates readable as a period ("one cycle every 2 bars"), and one time signature field (`6 / 8`) shared by the Beat node, the timeline and Settings, samples per second
  in the graph statistics, round metronome lights, one default height for every track with Ctrl+scroll and reset
  entries, item titles that stop before the mute button, tick lines over the items, a warm-up bar in the export
  window, a delayed wire probe that stays hidden under other windows, and a double-click on a graph item that no
  longer clears the cache ([Timeline](app.md), [Decisions](decisions.md#one-spelling-of-a-graph-for-the-engine-october-2026)).
- [x] **feature** Resource label colours: **Color** in a media resource's menu picks one of eight labels, which
  its card and all its items on the timeline are drawn in ([Resources](app.md#resources),
  [Decisions](decisions.md#resource-colours-are-labels-not-free-colours-october-2026)).
- [x] **feature** Label colours for graph resources too: the Resources menu sets them, and the card and every
  graph item of the graph on the timeline are drawn in them ([Resources](app.md#resources)).
- [x] **chore** One resource, one track, one item (October 2026). Media and graphs grew two parallel copies of
  everything (storage, tracks, items, editing, the renderer's input, the panel and the timeline), so each feature
  landed on one side only ([Decisions](decisions.md#graphs-are-resources-october-2026)). Staged:
  - [x] Graphs are resources: one `Resource` with a media or graph `content`, one name set, colour, duplicate,
    remove and "used by" for both; which graph the editor shows is the app's, not the project's
    ([Projects](graph-format.md#projects)).
  - [x] One track type, one item type and one editing API for every section; items never overlap (placing one
    trims what it lands on), and video and audio drags apply on release
    ([Decisions](decisions.md#one-track-type-one-item-type-items-never-overlap-october-2026)).
  - [x] One projection to the renderer, the one-graph CLI route a project; graph-only projects render
    ([Decisions](decisions.md#one-projection-the-one-graph-route-is-a-project-november-2026),
    [Composition](engine.md#composition)).
  - [x] Per-item resources in the renderer and one stacking rule for video and graph tracks
    ([Decisions](decisions.md#per-item-resources-one-stacking-rule-no-audio-crossfades-november-2026),
    [Composition](engine.md#composition)).
  - [x] One path in the Resources panel: one action set, drag payload, selection, card group and remove dialog
    for every kind; graphs get colour, multi-select, multi-drag and Add to Timeline, and the open graph can be
    removed ([Resources](app.md#resources)).
  - [x] One selection, clipboard, action set and drop path on the timeline: graph rows are timeline rows, items
    of every kind select, snap, copy and move together, and media items move across tracks too
    ([Decisions](decisions.md#one-timeline-path-for-every-kind-of-track-november-2026), [Timeline](app.md#timeline)).
  - [x] A track takes items of any file of its kind, every media file is read when it is imported, items are drawn
    from their resource's view, and one item inspector and one track inspector cover every kind
    ([Decisions](decisions.md#a-track-takes-any-file-one-item-inspector-november-2026),
    [Inspector](app.md#inspector)).
- [ ] **feature** Change an item's speed from the item inspector, not only by Alt+dragging an edge (it has to trim
  or stop at the next item the way a stretch does).
  - [ ] One lane, header, menu and inspector for every kind of track, and tracks that play several files.
- [x] **feature** Graph inputs and outputs live on the graph: fixed Video In, Audio In, Output and master Audio
  Output in every graph, Video Source and Audio Source nodes that pick what they read, and Named Outputs for graphs
  above; the per-item source mapping is gone ([Node graph](app.md#node-graph),
  [Decisions](decisions.md#sources-on-the-graph-not-the-item-october-2026)).
- [x] **feature** Six routing nodes: Video Input, Audio Input and Named Input; Video Output, Audio Output and Named
  Output; plus Audio Bus Output for buses other than the master. Inputs pick their source (Below by default) and
  aren't locked; a Named Input lists every Named Output as `track › name`
  ([Node graph](app.md#node-graph), [Decisions](decisions.md#six-routing-nodes-october-2026)).
- [x] **bug** Named Outputs were dropped from the graphs the app renders, so nothing could read them
  ([Decisions](decisions.md#six-routing-nodes-october-2026)).
- [x] **feature** Track names rename in place: double-click the name, or F2 for the selected track
  ([Timeline](app.md#timeline)).
- [x] **chore** Removed the canvas header's **Bypass graphs** button and the project's `bypass_graph` flag
  ([Decisions](decisions.md#no-bypass-graphs-switch-october-2026)).
- [x] **feature** The canvas header's graph name opens a menu of the project's graphs to switch to
  ([Node graph](app.md#node-graph)).
- [x] **feature** **Fullscreen** preview: the preview fills the window and the window the screen; Esc goes back
  ([Preview](app.md#preview)).
- Automation clips and the multi-clip timeline are now part of
  [Timeline, resources and routing](#timeline-resources-and-routing).

---

## Timeline, resources and routing

The 1.0 project model, decided in October 2026 (reasons in
[Decisions](decisions.md#timeline-resources-and-graph-layers-october-2026) and, for the timeline's shape,
[Premiere-style timeline](decisions.md#premiere-style-timeline-october-2026)).
It replaces the one-video timeline, the single graph and the plain JSON project file. Build it in the stages below,
in order: each stage is a foundation for the next, so nothing is built on a model about to be replaced. Format
changes need no migration (version 0).

Graph layers shipped first, in stage 2: stacked lanes of graph items above the tracks, each reading the one below
through *Layer below*. Stage 2b replaced them with Reaper-style routing (folders as buses, graphs as FX), which
turned out too complex for the people RasterSong is for. Stage 2c makes the timeline **Premiere-style**
([Decisions](decisions.md#premiere-style-timeline-october-2026)): Graphs, Video and Audio sections, video layered,
audio summed, and graph tracks on top whose items pick a source for each input. The model below describes the
target; the first pass of it has shipped (stage 2c below).

**Rule: explicit over hidden.** Every signal a graph uses enters through a port that something visibly filled.
There are no fallbacks and no overrides that only apply in some situations (the old "Audio Output replaces the
source audio unless…" rules are what this avoids). Implicit behaviour needs a clear reason, such as Video Output's
stretch, and is documented where it happens. Something that reads nothing reads zeros and shows a note.

### The model

**Project timebase.** The project has its own settings, like a Premiere sequence: resolution, frame rate, audio
rate, length (to the end of the last item). They are taken from the first video dropped in and can be changed in
Project settings; items keep their times when they change. A block stays one project frame, and every track is
conformed to the project grid on its way into a graph. Positions are saved as time, not frames. Item FX snap
to whole frames; audio items are placed to the sample. The render size and `pixel_scale` follow the project's
timebase (done in stage 1).

**Resources.** The Resources panel holds everything a project uses:

| Kind | Native rate | Notes |
|---|---|---|
| Video | its frame rate | one video stream |
| Audio | its sample rate | one audio stream, any channel count |
| Image | none | an item can be any length; every frame is the same picture |
| Raw file | set by the user | any file read byte by byte (text, executables, ISOs, media files opened raw) |
| Automation curve | its layout (audio rate by default) | a signal drawn by hand |
| Graph | none | see *Graphs and ports* |
| Glued item | its source's | an edit list over another resource |

- *Importing* a file with several streams shows "Found multiple tracks in this media" with a checkbox per stream;
  each chosen stream becomes its own resource. Embedding stores the file once.
- *Linked* by default (path relative to the project file when inside its folder). **Embed** copies the file into
  the project file; **Embed all used resources** is a separate command, so normal saves stay fast.
- **Unembed** reads the original path again. If the original is gone, a popup offers to **relocate** it or to
  **save the embedded copy** somewhere first; the data is never dropped without one of these.
- A linked resource missing on open shows an error on the resource and its items, with **Relocate**; its items
  read zeros until found.
- Embedded resources remember the original path, size, modified time and content hash. When the original changes
  they are marked **out of date** with **Re-embed**; a changed linked resource is reloaded. Checked on open and when
  the app regains focus (size and time, confirmed by hash). A changed resource invalidates the cached frames that
  read it.
- *User resources* live in a library in AppData, mostly graphs used as tools. Projects link to them by default
  (editing the library changes every project using it) and can embed them to freeze them. This replaces the
  separate subgraph library planned earlier.
- *Raw files* have interpretation settings: sample format (u8 by default, i8, i16, i32, f32, with endianness),
  channels, rate and a byte offset to skip headers. Unsigned formats map to `0..1`, signed to `-1..1` (advisory
  tags). Presets: *As audio* (project audio rate) and *As video* (each frame takes width × height × channels
  bytes, laid out as a picture). Any file can be opened raw, media files included. Read through a memory map,
  never converted in memory.
- *Audio* is decoded once on import into an uncompressed `f32` file in the AppData cache (named by content hash,
  rebuilt when missing, clearable from Settings) and read through a memory map, the same path as raw files; an
  uncompressed WAV is mapped directly. Video keeps streaming through its decoder.
- **Glue** (as in Reaper) saves selected items of one track as a new resource: an edit list pointing at the source
  with each piece's in/out points and rate. Nothing is re-encoded or copied, for media and automation alike.
  Editing the source changes glued copies; **Make unique** bakes one into an independent resource.

**Tracks and items.**

- **Sections.** The timeline has a **Graphs** section on top, then **Video**, then **Audio**, divided by a thick
  line; an **Automation** section joins with automation curves (stage 5). Each section has its own tracks and its
  own **+ Track** row, and tracks are reordered by dragging their header within their section.
- A track holds items of **any resource of its kind**, cut up and rearranged freely. A stem's layout is the widest
  of its items' files ([Decisions](decisions.md#a-track-takes-any-file-one-item-inspector-november-2026)).
- **Dropping media places its whole source.** Dragging a resource onto the timeline places every resource from the
  same file at the same time: the video on a video track, each audio stream on an audio track, grouped. The track
  under the pointer takes its kind if it can; the others go on the first track of their section that can take
  them, or a new one. Holding **Alt** places only the resource dragged.
- An item has a position, in/out points and a **rate modifier**: video holds or skips frames, audio is resampled so
  its pitch shifts like tape (no pitch-preserving stretch in 1.0). Gaps read as zeros. Audio item edges get a short
  fixed fade against clicks.
- Every item has a **header bar** along its top for dragging and the right-click menu, with a **mute** button (a
  muted item reads as a gap). The area below belongs to the item's content. Items have no solo.
- **Items are grouped**, not tracks linked: select several items, then right-click → *Group* (Ctrl+G) or
  *Ungroup*. Grouped items move, trim, split and delete together, across sections.
- Track headers keep name, mute and volume, plus solo; track height is adjustable.
- A new image or automation item made from the Resources panel is 5 seconds long (a Project setting).
- Editing: move, trim, split at the playhead, delete, Alt+drag an edge to change the rate, snapping (grid, beats,
  item edges, playhead) on by default with a modifier to drag freely, multi-select, copy/paste, glue, undo.

**Automation curves.** The **automation tool** drags out a new item on an automation track and adds its curve to
the Resources panel; a curve made in the panel is dragged in at the default length. Points are edited on the item:
Ctrl+click on the line adds one, dragging moves it, right-click sets its interpolation and its exact time and
value. Points snap like items. As a signal a curve is a generator like Oscillator or Beat, sampled at the shared
generator layout, audio rate by default. Automation tracks are never seen or heard; graphs read them through a
source node, like a stem.

**Mixing and stems.** Video and audio are mixed **inside the renderer**. Video layers: the top track with an item
at that frame wins, stretched to the project size as Video Output stretches (opacity and blend modes come later).
Audio is summed with each track's volume, mute and solo. Every track is also a **stem** a graph can read on its
own, before its volume and mute, so a muted kick track can still drive an effect.

- The master audio is a set of **buses** in the project settings, each with a name and a channel count (default
  *Main*, stereo; 5.1 is *Main* with six channels; stems are extra buses). Audio tracks route to a bus (*Main* by
  default), and each Audio Output picks one. Adding buses or channels breaks nothing; removing them warns first,
  listing the connections and tracks affected.
- While no active graph renders sound, the app's playback mixer and the CLI sum the audio tracks after rendering,
  which sounds the same and keeps playback real-time.

**Graphs and ports.** Graphs are resources; a project can have any number.

- A graph has one Video Output and one Audio Output (the master bus), plus any number of **Video Input** / **Audio
  Input** nodes reading what they name, **Named Outputs** offered to other graphs (for example an oscillator
  exposed as a control signal) and **Named Inputs** reading them. *(Done on graph tracks, see
  [Decisions](decisions.md#six-routing-nodes-october-2026).)*
- **The parent fills the ports, with no fallback.** As a subgraph, the parent graph wires the pins (its Named
  Outputs become the subgraph node's outputs); an unwired pin reads zeros, with a note.
- **New graphs start as the template:** `In: Video` wired to Video Output and `In: Audio` to Audio Output, with
  effects inserted into the wires. Nothing passes through by rule: a graph without an Audio Output is silent, and a
  main output with nothing connected gives black or silence, each with a note.
- **Timeline context generators** read where the render is, not what is on the timeline. **Graph Progress** is new:
  it goes from 0 to 1 across the graph item, also inside subgraphs, and is 0 during pre-roll. Beat and tempo units
  work as today.
- **Subgraphs:** dragging a graph resource into a graph adds it as a node whose ports are pins; double-clicking
  opens it, editing the resource everywhere it is used. A subgraph is a linked reference (**Make unique** copies
  it), each use has its own state, a graph can't contain itself (the compiler rejects the cycle), and subgraphs are
  flattened at compile so latency, warmup, channel settings and modulation work unchanged. Exposed parameters are
  [later](#later).

**Graph tracks.** Graph items sit on graph tracks above the video tracks, like adjustment layers.

- Items on one graph track never overlap: placing or moving one trims what it lands on. An item can be trimmed
  without stretching, muted, and has **pre-roll**, a per-item setting on by default: the graph warms up as if it had
  been running before the item, so trimming the left edge never changes what follows.
- **The topmost active graph item is the output.** Its Video Output and Audio Output are the master picture and
  sound; where no graph item is active, the master is the video mix and the audio mix. A muted graph track is
  skipped.
- **Each input port has a source**, picked in the item inspector: *Below*, the video or audio mix, any track's
  stem, any output port of a graph on a track below, or nothing (zeros, with a note). *Below* is the default for
  the main ports and is matched by kind: `In: Video` reads the main Video Output of the next active graph below, or
  the video mix; `In: Audio` the same for sound. So a graph stacked on another chains onto it unless changed.
  Other ports start on the track of the same name, if there is one. Sources belong to the item, so one graph can
  be used twice reading different tracks, and copying an item keeps them.

**Editor and preview.** Double-clicking a graph resource or a graph item opens it in the editor. The preview always
shows the master output. Hovering a connection in the open graph inspects it even when the graph isn't under the
playhead (the tap renderer renders it on its own).

**Engine.** Track readers read items (position, in/out, rate) conformed to the project grid. Each frame the
renderer reads the stems something needs, makes the video and audio mixes, then runs the graph tracks bottom to
top, filling each active item's ports from its sources; the topmost active item's outputs are the master. Sources
only point down, so there are no loops. The renderer keeps a compiled graph per item and switches at item edges.
Latency is compensated against the timeline (output frame N comes from source frame N + latency), so graphs with
different latencies stay in sync, and graph tracks can run as a pipeline across frames on separate cores. The cache
key becomes what produced the frame: the active graphs' versions, the versions of the resources and tracks they
read, and the preview scale, so editing one graph keeps frames rendered only by others. Each video track needs a
decoder on the render thread, the tap renderer and the thumbnails; benchmark this early.

**Project file.** `.rastersong` becomes a zip: `project.json` (settings, resources with links, embed metadata and
raw settings, the video, audio and graph tracks with their items and sources, project graphs, tempo, loop region)
and `resources/` with embedded files stored uncompressed. Embedded files are extracted on open to the AppData cache
by content hash, so FFmpeg and memory maps read ordinary files. Saving rewrites the zip, copying unchanged entries
raw.

### Stages

1. **Timebase and tracks**
   - [x] **chore** The model underneath *(done: see [Timeline](engine.md#timeline))*: the project has a timebase
     (taken from the first video track until set; length to the end of the last item), separate video and audio
     track lists ([Decisions](decisions.md#video-and-audio-tracks-are-separate-lists-october-2026)), tracks hold
     items (position, in/out, rate, mute), and every track enters the graph by its name. The app still shows one
     item per track.
   - [x] **feature** Project settings (resolution, frame rate) on the Project page of Settings: a Picture section
     shows the timebase in use, and editing it sets the project's own (the reset button follows the video again).
   - [x] **feature** Tracks of items for video and audio, item header bars with mute, track solo and height, linking
     *(done: see [Timeline](app.md#timeline) and
     [Decisions](decisions.md#tracks-of-items-october-2026); the app still opens one video track until the
     Resources panel)*.
   - [x] **feature** Item editing (move, trim, split, delete, rate drag, snapping, multi-select, copy/paste, undo)
     *(done: see [Timeline](app.md#timeline) and [Decisions](decisions.md#item-editing-october-2026))*.
   - [x] **feature** Track mix and output buses, with the warning on removal *(done: see
     [Track mix and output buses](engine.md#track-mix-and-output-buses); with no graph items yet, bypassing the
     graph plays the track mix, and the CLI's `--bus` renders a bus other than the master)*.
   - [x] **feature** Track readers in the engine: video conformed to the project's grid and size, audio placed item
     by item, gaps read zeros.
   - [x] **feature** Audio decoded to cache files and memory-mapped (`Modulator` and the waveform read the mapped
     samples instead of owning copies). *(Done: see [Media](media.md); uncompressed WAVs are still decoded to the
     cache rather than mapped directly, and clearing the cache from Settings waits for the Settings page.)*
   - [x] **feature** Short fixed fades on audio item edges *(5 ms, crossfading where items overlap; see
     [Timeline](engine.md#timeline))*.
   - [x] **chore** New project file contents (still plain JSON at this stage); CLI `render <project> <out>` *(the
     old `render <video> <audio> <graph> <out>` stays, as a project of the two files since
     [One projection](decisions.md#one-projection-the-one-graph-route-is-a-project-november-2026); without graph
     items the CLI writes the mix of the audio tracks)*.
2. **Resources and graphs**
   - [x] **feature** Resources panel (linked resources only) and the multi-stream import dialog *(done: see
     [Resources](app.md#resources) and [Decisions](decisions.md#resources-panel-october-2026))*.
   - [x] **feature** **+ Track**, dropping a resource onto an existing track, and Relocate for missing files *(done:
     see [Timeline](app.md#timeline) and [Decisions](decisions.md#empty-tracks-relocate-and-graph-resources-october-2026))*.
   - [x] **feature** Graphs as resources, with the passthrough template *(done: see [Resources](app.md#resources)
     and [Decisions](decisions.md#empty-tracks-relocate-and-graph-resources-october-2026); one graph is open and
     rendered at a time until graph layers)*.
   - [x] **bug** Resources pane polish: Relocate always clickable, rename field no longer closes its menu, media
     and graphs as one shared card in a grid with Media and Graphs tabs, clearer track outlines *(done: see
     [Resources](app.md#resources))*.
   - [x] **chore** `CONTRIBUTING.md` development rules, and one shared channel-count label *(done)*.
   - Input and Output port nodes *(moved to stage 2b: ports are filled by the host track and receives)*.
   - [x] **feature** Graph layers: items, bindings in the item inspector, stacking, mute/solo, pre-roll setting
     *(done: see [Decisions](decisions.md#graph-layers-october-2026))*. *(Replaced by FX in stage 2b.)*
   - ~~**feature** Graph items in the timeline: copy, cut and paste, box select, and moving an item to another
     layer by dragging.~~ *(Superseded: item FX use the track item editing.)*
   - [x] **feature** Renderer switching graphs at item edges, one renderer state per item, layers as a pipeline
     *(done; carried over to item FX, see [Composition](engine.md#composition); the cache key is still the project
     version, so an edit to one graph re-renders every frame)*.
   - ~~**feature** Layer-below sound under the bottom layer and the track mix sound under frames no item supplies
     sound for~~ *(superseded: stage 2b mixes audio inside the renderer, so FX hear their track or folder)*.

   **2a. Fixes before the routing rebuild.** These don't depend on the model, so they ship first.
   - [x] **bug** Double-clicking a track's resize edge doesn't reset its height, though its hint says it does. The
     edge senses drag only (`Sense::drag()` in `timeline.rs`), which never reports a double-click, and the test
     only drags. Fix: `click_and_drag`, plus a kittest that double-clicks. *(Done: see [Timeline](app.md#timeline).)*
   - [x] **chore** Audit every hint and tooltip in `ui.lang` that promises an interaction (double-click,
     right-click, drag, keys) and add the missing kittests (see the rule in [CONTRIBUTING](../CONTRIBUTING.md)).
     *(Done: see [Testing](testing.md). It found three bugs, fixed below.)*
   - [x] **bug** Clicking a parameter's slider track set the value a little off from where its handle is drawn
     (the value was taken along the whole track, the handle runs along a rail inset 4 px at each end).
   - [x] **bug** A failing graph item's error lost its node, so the error bar couldn't point at the node at fault;
     the failure now names the node and its graph, and the bar shows it when that graph is open.
   - [x] **bug** Clicking the error bar's message did nothing: the message label took the click (it was
     selectable). Only the bar's empty end worked.
   - [x] **feature** A shared **drag bubble** widget (`widgets/`): a rounded pill with an icon and a label that
     follows the pointer during any drag. It plays a short "bloop" scale animation on start and on drop, and
     shrinks back to the source when the drag is cancelled. Resource and graph cards use it first, then item and
     track drags. *(Done: `widgets::drag_bubble`, used by the cards and track headers; see
     [Timeline](app.md#timeline). Items move in place while dragged, so they don't show it.)*
   - [x] **feature** **Drop preview:** while a resource or graph is dragged over the timeline, a ghost item shows
     where it will land (its length and snapped time on the target track), or a ghost track row shows where a new
     track will be made. The drop uses the same snapped time; today it is unsnapped. *(Done: see
     [Timeline](app.md#timeline).)*
   - [ ] **feature** Know a resource's length before a track plays it (read it at import), so its drop ghost
     shows its length rather than only its start.
   - [x] **bug** With no graph items the open graph still renders over the whole timeline, which is an implicit
     graph ([Decisions](decisions.md#timeline-routing-folders-and-graphs-as-fx-october-2026)). With nothing placed,
     play the plain track mix. *(Done: the app and the CLI; see [Composition](engine.md#composition).)*
   - [x] **bug** Only audio tracks can be reordered; video tracks can't, and on audio tracks the header widgets
     cover most of the grip. Make every track draggable from its header background, and test it headless (the only
     reorder test needs a GPU and has stale coordinates). *(Done: header labels no longer select text, so a drag on
     them reaches the header; see [Timeline](app.md#timeline).)*
   - [x] **bug** Video tracks can't be removed from the app: only audio headers have a ×, and the header menu has
     no Remove. *(Done: every header has a ×, and the menu has Remove track.)*
   - [x] **bug** Stale text *(done)*:
     - The `resources.graph.open_now` hint says the open graph is the one rendered, which is only true with no
       graph items.
     - A comment in `timeline.rs` says empty lane space seeks; it box-selects.
     - A comment in `resources.rs` says nothing accepts `DraggedGraph` yet.
   - [x] **bug** About links the LGPL 3.0 text, but the release FFmpeg is LGPL 2.1 or later. *(Done: it links the
     version the loaded build reports; see [App](app.md).)*

   **2b. Routing rebuild** *(replaced by 2c; kept as the record of what was built)*.
   - [x] **chore** One track tree: folder tracks, master send, any track kind anywhere *(replaced by sections in
     2c)*.
   - [x] **feature** Folder mixing inside the renderer (video composite, audio sum). Replaces `@track_mix`. *(The
     mixing inside the renderer carries over to 2c; folders don't.)*
   - [x] **feature** Graphs as FX chains on tracks, folders and the master, with receives *(replaced by graph
     tracks in 2c)*.
   - [x] **feature** Item FX with trim, mute and pre-roll *(trim, mute and pre-roll carry over to graph items)*.
   - [x] **feature** Input port nodes replacing Video Input and Audio Input *(done: the same nodes read a named
     port; see [Decisions](decisions.md#input-ports-october-2026))*.
   - [x] **feature** Item groups (Group / Ungroup, Ctrl+G), replacing track links *(done: see
     [Timeline](app.md#timeline); kept in 2c)*.
   - [x] **feature** Folder rows and the Video / Audio / Control template *(replaced by sections in 2c)*.
   - [x] **feature** The FX button, chain popup and FX window *(removed in 2c)*.

   **2c. Premiere-style timeline** (the model above; see
   [Decisions](decisions.md#premiere-style-timeline-october-2026)).
   - [x] **chore** Video, audio and graph track lists replace the track tree; folders, master sends, FX chains,
     receives and through nodes are removed ([Timeline](app.md#timeline)).
   - [x] **feature** Graph tracks of graph items (no overlap, trim, mute, pre-roll) with a source per input port:
     Below, the mixes, track stems, outputs of graphs below, nothing ([Graph tracks](app.md#graph-tracks)).
   - [x] **feature** Composition in the renderer: stems, video and audio mixes, graph tracks bottom to top, the
     topmost active item as the master ([Composition](engine.md#composition)).
   - [ ] **feature** Output port nodes (plain outputs besides Video Output and Audio Output), read by graphs above
     and later by subgraph pins. *(Not built: `Source::Graph` reads only the main Video and Audio outputs; folded
     into the input/output redesign below.)*
   - [x] **feature** Timeline sections (Graphs, Video, Audio) with a thick divider and reordering within a section
     ([Timeline](app.md#timeline)). *(The + Track rows were dropped; see the feedback below.)*
   - [x] **feature** Linked drops: a resource places every resource of its file, grouped; Alt places one
     ([Timeline](app.md#timeline)).
   - [x] **feature** Graph lanes, graph drops and the graph item inspector with a source picker per port
     ([Graph tracks](app.md#graph-tracks)).
   - [ ] **feature** A cache key made of the active graphs' versions, so editing one graph keeps frames rendered
     only by others.
   - [x] **feature** Graph Progress node ([Nodes](nodes.md#graph_progress)).
   - [ ] **chore** Run graph tracks as a pipeline across frames again, as graph layers did.
   - [ ] **feature** Inspecting connections in a graph that isn't under the playhead.

   **Known gaps in 2c** (found while writing its docs, not yet scheduled):
   - [x] **feature** Drag a graph item to another graph track ([Graph tracks](app.md#graph-tracks)).
   - [ ] **feature** A note on a graph with no Audio Output saying it is silent where it plays.
   - [ ] **chore** The default timeline panel is 300 px tall, so four or more tracks scroll.

   **2c feedback (October 2026, from the first hands-on pass).**
   - [x] **bug** The timeline shows on launch, over a default length, with each empty section naming what to drop in it ([Timeline](app.md#timeline)).
   - [x] **chore** Remove the + Video track / + Audio track / + Graph track rows (visual noise) and with them the
     ability to make an empty track. A track is only created by placing a resource.
   - [x] **feature** New tracks come from the track context menu (New track above / New track below, which need an
     item to place) and from dragging a resource between tracks onto a ghost insertion line (above and below both
     work). The ghost line was lost and must come back.
   - [x] **bug** Clicking in the graph editor deselects timeline items; the two selections share the
     inspector, so a selected graph item hides the node properties even after clicking a node.
   - [x] **bug** Items must be copy-pastable again (graph items had no copy; now they do, cut and paste included) (Ctrl+C / Ctrl+V on timeline items); the feature existed and was
     lost.
   - [x] **feature** Ctrl+A selects every item in the timeline, across all sections.
   - [x] **bug** The Resources panel's cards wrap to the panel's width instead of running off in one row.
   - [x] **feature** Several resources dragged into the timeline at once (select cards with Ctrl or Shift click),
     each on its own track.
   - [x] **bug** A graph can be dropped on the line between graph tracks and below the last one; before, anything
     off a graph track made a new track on top.
   - [ ] **feature** Graph inputs and outputs redesigned: a graph has any number of input and output nodes, and one
     output can be marked as the main video and one as the main audio output, which is what passes up to the master.
     Other outputs expose control video or audio signals to graphs above (supersedes the single Video Output / Audio
     Output design; folds in the output port nodes item above).
   - [ ] **feature** Passes (later): any node can add passes. A pass is a stacked duplicate directly under the node,
     visibly connected to it and owned by it, with every parameter mirrored 1:1 from the original and its own input
     and output taps. One node then processes video and audio identically, or stacks the same effect several times,
     without editing copies or chaining outputs to inputs.
3. **Subgraphs**
   - [ ] **feature** Subgraph nodes with pins, linked references, Make unique, cycle check, flattening at compile.
     Output port nodes (from 2c) become a subgraph's output pins.
4. **Embedding**
   - [ ] **feature** Zip project file, embed / embed all / unembed (with the relocate-or-save popup), change detection
     and Re-embed, relocating missing files, the user library in AppData.
5. **More resource kinds**
   - [ ] **feature** Raw files read as video or audio (interpretation settings, presets, memory-mapped), placed on
     video or audio tracks.
   - [ ] **feature** Images.
   - [ ] **feature** Automation curves and the Automation section: the automation tool, point editing, generator
     layout, automation tracks as a source for graph ports.
   - [ ] **feature** Glue and Make unique for edit lists.
6. **Export**
   - [x] **feature** The Export window: H.264 MP4, ProRes MOV or FFV1 MKV (only the formats whose encoders work on
     this machine), quality or profile, one bus, project or custom size, with progress, time left and Cancel
     ([Export](app.md#export)).
   - [x] **bug** ProRes and FFV1 exported on one core: the encoders kept FFmpeg's default of one thread. They now
     use one per core, about 11× faster for ProRes and 6× for FFV1 at 1080p
     ([Media](media.md), [Benchmarks](benchmarks.md#2026-10-22-export-encoders)).
   - [ ] **feature** Try FFmpeg's `prores` encoder in place of `prores_ks`: about 13× faster on detailed frames,
     with coarser rate control and usually larger files. Compare quality and size before switching.
   - [x] **chore** The release FFmpeg builds the H.264 encoders: Media Foundation, NVENC and AMF on Windows, NVENC
     and AMF on Linux, VideoToolbox on macOS ([Development](development.md)). Quick Sync is left out (it needs
     Intel's C++ dispatcher linked in). macOS and Linux are checked only by the release workflow.
   - [ ] **feature** Buses written as streams in one file or as separate files (separate by default when there is
     more than one bus).
   - [ ] **feature** Export through an FFmpeg the user installed, found in common places or in a folder they pick,
     run as a separate program, for encoders the bundled build can't ship (x264, x265, fdk-aac).
   - [ ] **chore** Widen the bundled FFmpeg with permissively licensed libraries: dav1d (AV1 decoding), libvpx,
     SVT-AV1 and libopus (WebM export for Linux, which has no OS H.264 encoder), and the native DNxHD, PNG, GIF,
     FLAC and Vorbis encoders.

### Workflows to check at the end

These are the acceptance tests for the model, end to end in the app:

1. **No graph:** import media, drag it to the timeline, play the mix like a normal editor.
2. **One effect throughout:** a new graph (the template) with AM inserted on the video wire and an input `Kick` on
   its modulation, placed on a graph track over the whole project with `Kick` reading the muted kick track's stem.
   The sound is untouched and the kick isn't heard.
3. **Effects per section:** graphs A and B as items on one graph track, cut where the effect changes.
4. **A persistent audio chain:** graph C (a compressor on its audio wire) on the lowest graph track for the whole
   project; A and B above it read C's sound through *Below* and use it for their modulation.
5. **Composing graphs:** graph M with inputs `Video`, `Kick`, `Bass` and A and B as subgraphs, `Video` wired into
   both and into two Blends driven by `Kick` and `Bass`; M's item picks the sources.
6. **Building up over a section:** a graph crossfading dry to wet with Graph Progress; stretching the item sets
   how long it takes.
7. **Reusing part of a curve:** automation items cut and arranged, glued into a new curve resource, dragged in
   elsewhere.
8. **Control without output:** an automation track and a raw text file read as audio drive a graph's parameters,
   and neither is seen or heard (the raw file's track muted, its stem still read).
9. **Familiar start:** a new project shows the Graphs, Video and Audio sections. A video dropped in puts its
   picture on a video track and its sound on an audio track, grouped; Alt-dropping places only one.

---

## Nodes

Reference for what exists today is [nodes.md](nodes.md). Items here change that reference; each one needs tests
and a regenerated `nodes.md`.

### Inputs and outputs

- **Audio Output**
  - [x] **feature** Volume control (gain, in dB, with a meter). Applies before sanitizing and clipping.
- **Video Output**
  - [x] **feature** *Implicit stretch* toggle: stretch the incoming signal to the project's video size as if it
    were connected to the Video input node. **Defaults to on**, so the output always shows something whatever the
    signal's layout. Shares its implementation with connection inspection's picture view.

### Generators

- **Beat**
  - [x] **bug** Audio layout never works (see [Shared node settings](#shared-node-settings)).
  - [x] **feature** *Division* defaults to an integer (and is an integer parameter). Slower than the period is the bar period; old fractional divisions are raised to 1.
  - [x] **feature** *Steps* shows only when the mode is Step (conditional parameter).
  - [x] **feature** *Width* is conditional on the modes that use it.
  - [x] **feature** The length is a time signature, *Numerator* / *Denominator* (1/4 a beat, 16/4 sixteen beats,
    1/16 a sixteenth), replacing *Period* and *Division*, so it can repeat slower than a bar
    ([Nodes](nodes.md))
- **Constant**
  - [x] **feature** *Value*'s modulation toggle is off by default (no pin exposed): nobody modulates a constant.
- **Noise**
  - [ ] **feature** Add Gaussian noise and a smooth noise (Perlin or similar) as new types. Smooth noise takes a
    scale in the usual units and is deterministic across seeks.
- **Oscillator**
  - [x] **chore** Remove the Ramp wave; it is a Saw followed by a Flip. Migration rewrites old Ramp oscillators to
    Saw + Flip (so *depends on the Flip rename/split below*).
  - [x] **bug** Audio layout error, same as Beat.
  - [x] **feature** *Pulse width* only shows for the pulse wave (conditional parameter).

### Structure

- **Pack**
  - [x] **feature** *Channels* defaults to an integer and is a real integer parameter. Review related structural
    nodes for the same.
- **Flip**
  - [x] **chore** The node's scope does not match its name. Either rename it to say what it does, or split
    **Transpose** into its own node so Flip only flips. Migration for old graphs (Flip with transpose becomes
    Transpose).

### Effects

- **Distortion**
  - [ ] **feature** Analogue-style types: tube, diode and tape, each with its own transfer curve and
    harmonic character. Needs oversampling or a note about aliasing at low signal rates.
- **Envelope / Slew**
  - [x] **chore** Investigated: they differ (Envelope follows magnitude, Slew limits the signal's own rate), so both stay with cross-referencing descriptions and shared attack/release code (`dsp::AttackRelease`). Original note: Envelope (detector + attack/release, `peak` or `rms`) and Slew (rise/fall rate
    limit) look like the same effect except for RMS. If they are, combine into one node (keeping RMS) and remove
    the other. If they differ (slew limits the signal's own rate; envelope follows its magnitude), document the
    difference in both descriptions and share the smoothing code. Either way it is one smoothing implementation.
- **Equalizer**
  - [x] **feature** Make Equalizer a **single band**: any number of bands in series or parallel are equivalent, so
    users add several nodes instead. A band has a type (peak, low shelf, high shelf, low cut, high cut, notch,
    band pass), adjustable frequency, adjustable Q, and gain where it applies. The old three-band node is replaced by chained bands.
- **Dynamic Equalizer Band** (new)
  - [x] **feature** Same controls as the single-band Equalizer, plus a dynamics response (threshold, ratio,
    attack, release, optional sidechain). Shows its gain change on a gain-reduction meter. Shares the band design
    code with Equalizer and the detector with the Compressor.
- **Frequency Modulation (FM)**
  - [x] **chore** Rename the "Index" parameter to something that explains itself (candidate: *Depth*, with help
    text saying it is how far the modulator pushes the carrier's frequency).
- **Filter**
  - [x] **feature** Adjustable Q **and** a slope in dB/octave for sharper cuts (12, 24, 48, … dB/oct by cascading
    stages). Filter has it; sharing it with Three-Band Split and Equalizer is still to do.
  - [x] **feature** A non-resonant version: either a response option on Filter, or a "resonance off" mode that gives
    a maximally flat (Butterworth) response. Prefer one node with conditional parameters over two nodes.
- **Low Pass**
  - [x] **chore** Redundant in favor of Filter. Deprecate and remove once Filter has a non-resonant mode and a
    slope; migration maps an old Low Pass to a Filter set to low pass. Update the "low pass as blur" examples in
    [Concepts](concepts.md#advanced-effects) and `examples/graphs/`. *Depends on the Filter items above.*
- **DC Filter** (new)
  - [x] **feature** Removes DC offset from a signal (a very low-frequency high pass, with its cutoff exposed and a
    sensible default). Documents when it is needed (after Offset, Distortion, Rectify).
- **Reverb**
  - [ ] **feature** The current reverb makes beautiful patterns but is nearly impossible to use subtly on video.
    Either rework it (a wet-level range that reaches subtle values, a lower-density option, shorter decay range,
    early-reflections-only mode) or add a second, simpler reverb node (a short comb/all-pass or Schroeder-style
    one) with few controls. Prototype both on the example graphs and pick by how usable subtle settings are.
- **Three-Band Split**
  - [x] **feature** Slope in dB/octave on the crossovers (shared filter code; Linkwitz-Riley cascades so the bands
    still sum flat).

### Cross-cutting node items

- [x] **chore** Every length and rate uses the one `Unit` (guard test `every_length_and_rate_starts_in_a_shared_unit`) ([Units](#units-and-parameter-semantics)).
- [x] **chore** Every node with a dry/wet `mix` uses the one shared definition
  ([Units and parameter semantics](#units-and-parameter-semantics)).
- [ ] **feature** Add nodes only after the foundations are in, so new nodes use integer and conditional parameters
  from the start.
- [ ] **chore** Update [Concepts](concepts.md), [Node behavior](node-behavior.md) and the examples when a node they
  mention is renamed or removed.

---

## UI V2

The interface redesign in [UI V2](ui-v2.md). Each stage moves its part of that page into [Desktop app](app.md)
when it ships, with kittests for every gesture its hints name. Stages 1 and 2 come first; the rest are
independent of each other.

1. [x] **feature** Design tokens: the dark palette, type sizes, control heights, radii and spacing in `theme.rs`
   and `apply_style` ([UI V2](ui-v2.md#design-tokens)).
   - [x] **feature** Bundle Inter and JetBrains Mono ([Licensing](licensing.md#fonts)).
   - [x] **bug** Two GPU screenshot tests failed on master: `bypass_screenshots` looked for a "Bypass graph"
     label, and `screenshots` waited for a graph that never compiled (the starter project places no graph, so
     pulling its Output wire couldn't fail). The error shot now places a graph that can't render.
2. [x] **feature** Shell: the top bar with the Export… button, the transport under the preview (two rows, no
   wrapping), Result / Original / Split, and the status bar with pointer hints.
3. [x] **feature** Node graph: the category colour strip, wider nodes and larger text, bypassed and warning
   styles, the error count in the canvas header, the wire legend, the node search palette.
   - [x] **bug** Stages 2 and 3 didn't match the boards' renders: the panels were flat and joined instead of
     rounded cards with gaps, every label was in Inter Regular (the boards use medium buttons and semibold
     titles), buttons had no outline, the canvas header lacked the pill, the + icon and Frame graph, and the graph
     was framed at 65%, too small to read. The wire legend became a hover icon.
   - [x] **bug** A missing file's Relocate… button sat beside its resource card instead of under it, doubling the
     card's width and pushing its neighbour out of the panel.
   - [x] **bug** Text still looked tall and narrow next to the boards: hinting rounded Inter's lowercase height up
     a pixel. The bundled faces are now unhinted, as browsers draw them.
   - [x] **bug** The panels' resize lines were drawn against one card's edge instead of in the gap between the
     cards; they are now invisible, the handle centred in the gap.
   - [x] **bug** A node's colour strip poked out past its rounded corners: as a rect only 5 px tall, its corners
     were clamped to 2.5 px. It is now the node's own shape cut to the strip.
4. [x] **feature** Wire probe drum: wrap-around view wheel turned by Alt+scroll, clicks and ↑/↓.
5. [x] **feature** Inspector: one layout for node, graph item and track selections; the modulation card.
6. [x] **feature** Resources: Media and Graphs together with counts and one filter field.
   - [x] **feature** Media and Graphs became tabs, and resources 4:3 cards in a wrapping grid, renamed in place
     by a double-click on the name, F2 or the menu's Rename ([Resources](app.md#resources)).
   - [ ] **feature** Real thumbnails on video cards (the first frame) instead of the picture icon.
7. [x] **feature** Timeline: calmer headers with remove in the menu, the toolbar's Loop readout.
8. [x] **feature** Tempo mode: the tempo group by the Time/Tempo switch, the two-tier ruler, bar shading, the
   first-beat marker, beat-grid snap and loop, bar.beat in the transport with the beat light.
9. [x] **feature** Export window: two columns, the latest rendered frame, the summary and progress beside the
   settings.
10. [x] **feature** The light theme with the same tokens.
   - [x] **feature** The timeline's section labels, track heights and item colours from the board, left over from
     stage 7.
   - [x] **bug** An output's signal name in the node inspector ran under its layout readout ("1600×1 stereo") when
     the row was narrow; it is now cut short before it.
11. [x] **chore** Internal details out of the UI (November 2026): the node inspector's line under the name is the
    description alone (no repeated type, no node id), its Output section is gone (the probe shows what an
    output carries; the meters have their own section), the probe drops the wire's ends, the tag and the caption
    under each view ([Desktop app](app.md#inspector)).
    - [x] **feature** Listening to a connection plays it in place of the playback; **Playback while listening**
      in Settings mixes some back in ([Desktop app](app.md#node-graph)).
    - [x] **feature** The Metronome works in Time mode too: the Time / Tempo switch changes only the ruler
      ([Desktop app](app.md#timeline)).

## Onboarding (November 2026)

User testing found new users overwhelmed by an empty graph. The answer is graphs to start from that explain
themselves.

- [x] **feature** Node descriptions: a Description field for every node, drawn under it
  ([Desktop app](app.md#comments-notes-and-descriptions)).
- [x] **feature** Comment nodes: a resizable box behind the nodes, its title and description above it, carrying the
  nodes inside when dragged by its title ([Desktop app](app.md#comments-notes-and-descriptions)).
- [x] **feature** Note nodes: sticky notes that can be attached to a node, follow it and point at it.
- [x] **feature** Attaching a note by dragging its tab onto a node, not by picking from a list; comments and notes
  take notes too ([Desktop app](app.md#comments-notes-and-descriptions)).
- [x] **feature** Node names renamed in place like every name (double-click, F2, Rename), with Restore default
  name and the node's type shown under its name ([Desktop app](app.md#inspector)).
- [x] **feature** Presets: factory presets, the user preset folder (the user library) with Open folder and Change…
  in Settings, the New graph picker, and the canvas header's Load preset / Save as preset
  ([Desktop app](app.md#presets)).
- [x] **feature** Eleven annotated factory presets, from Start Here to Datamosh, with the Learn The Basics and
  Learn Control Signals walkthroughs in the *tutorial* category (`crates/rastersong-engine/presets/`).
- [x] **feature** Preset categories: folders in the factory presets and in the preset folder (nested too) are
  submenus in Load preset and sections that open in the New graph picker ([Desktop app](app.md#presets)).
- [ ] **feature** Factory presets in other languages: per-language preset files beside the lang files.
- [ ] **feature** A filter field in the New graph picker once there are many presets.
- [ ] **feature** Attach a note by dropping it on a node, and detach it by dragging it far away.
- [ ] **feature** Collapse a comment to its title, hiding the nodes inside.

## Code health and DRY

The aim: one implementation per idea, so fixes and features land in one place. Known candidates to consolidate:

- [x] **chore** **Units.** One `Unit` enum and one label set in `nodes/support.rs`, used by every node.
- [x] **chore** **Filters.** Filter, Three-Band Split, Equalizer, DC Filter, the Chorus/Flanger/Phaser filtering and
  Low Pass share one biquad / cascaded-stage implementation in `dsp.rs`, with slope and Q designs in one place.
- [x] **chore** **Level detectors and smoothers** (`dsp::AttackRelease`; Slew is a linear rate limiter and keeps its own).** Envelope, Slew, Compressor, Gate, Limiter and the sidechain
  share one detector (peak/RMS, attack/release) and one smoother in `dsp.rs`.
- [ ] **chore** **Layout and generators.** One shared generator layout setting (see above).
- [x] **chore** **Dry/wet.** One shared `mix` definition and helper, not a copy per node.
- [ ] **chore** **Inspector widgets.** One slider+value-box, one integer field, one choice control, one tooltip
  helper, one meter, one number formatter. No widget re-implements these. The inspector, the timeline and the
  editor use the same ones.
- [x] **chore** **Text.** All strings from lang files (see [Text and localization](#text-and-localization)); no
  string literals in widgets.
- [ ] **chore** **Stretch.** One "stretch a signal to the project size" implementation, shared by the Stretch node,
  Video Output and connection inspection's picture view.
- [x] **chore** **Audio sinks.** One resample-sanitize-clip path, shared by Audio Output and the Listen tool.
- [ ] **chore** Add guard tests where practical (the `mix` one is done): a registry test that fails if a node declares its own `unit` list
  or its own `mix`, so duplicates cannot creep back.
- [ ] **chore** Codebase organization and code-quality checkup (not started), run after the foundations land and
  scoped by this list.

---

## Parameters (done)

- [x] **Modulation inputs on parameters** (major feature). The parameter value is the baseline and the connected
  signal modulates it on top, as in Serum 2: one-direction and bidirectional modes, with the connected signal's
  colour. (Being reworked as percentages; see above.)
- [x] Soft-bounded fields like Substance Designer: entering a value outside the bounds widens the slider's range.

## Preview and graph (done)

- [x] 1/8 and 1/16 preview resolutions
- [x] Load button in the preview when no video is loaded
- [x] Audio offset leaves the preview pane (it belongs to the audio track)
- [x] Link colors come from port metadata (red/green/blue from Split Channels, outline and gradient options)
- [x] Audio output is part of the graph (the Audio Output node); audio and video share one workflow
- [x] Colors come from a theme file, with no magic numbers
- ~~Links snap to nearby pins~~: dropped, the grab radius is fine
- ~~Better graph background~~: dropped, the current background is fine
- [x] Effects on RGB signals scramble channels when modulated: effects now have the `channels` setting
- [x] Undo/redo in the editor; asking before closing with unsaved changes

## Bugs fixed

- [x] Playback slows near the end of the video while waiting for more buffer
- [x] Moving a node sets the dirty flag and invalidates the cache (position is editor-only metadata)
- [x] Preview pane layout is wrong until a video is loaded
- [x] Preview pane controls jump to the top while the loading spinner shows
- [x] The node search popup shrinks in height over a long session
- [x] Rarely, dragging a slider resizes it instead of changing the value
- [x] **bug** Picking a graph item's port source from a list wide enough to cover the graph editor deselected the
  item instead ([Graph tracks](app.md#graph-tracks))
- [x] **bug** Renaming an input port lost the sources its items had picked for it
  ([Graph tracks](app.md#graph-tracks))
- [x] **bug** Typing an input node's port name lost the field's focus after each character
- [x] **bug** The starter graph had no Audio Output, so it was silent ([Graph tracks](app.md#graph-tracks))
- [x] **bug** Splitting kept both halves selected, so dragging one moved both ([Timeline](app.md#timeline))
- [x] **bug** Opening another graph invalidated the cache though nothing that renders changed
  ([Engine](engine.md#composition))
- [x] **bug** The preview's Original showed only the first video track, not the video mix
  ([Preview](app.md#preview))
- [x] **bug** A connection dropped while downloading FFmpeg failed the release build: downloads now retry every
  error (`xtask/src/util.rs`)
- [x] **bug** Beat-locked nodes in a graph item that doesn't start at 0 fell off the metronome by the item's
  position ([Composition](engine.md#composition))
- [x] **bug** Sample & Hold with a note-length period ignored the first-beat offset
  ([Signals & units](signals-and-units.md#tempo))
- [x] **bug** Listening to a connection stopped the render-ahead; taps and listening now run on their own thread
  ([Taps and listening](engine.md#taps-and-listening))
- [x] **bug** The wire probe flashed between "not rendered" and "Looking…" as the playhead moved, and opened while
  the pointer was still sliding along a wire ([Node graph](app.md#node-graph))

---

## Later

- Modulator settings beyond direction and amount: custom response curves, and minimum and maximum values. (Revisit
  once percentage-based amounts are in; a min/max clamp may be redundant with them.)
- State snapshots for faster seeking with stateful graphs
- Timeline: item fades, ripple editing, slip, pitch-preserving stretch, crossfades between graph items
- Exposed parameters on subgraphs (knobs on the subgraph node bound to inner parameters)
- Caching each graph track's output separately, if measurements show it is worth the memory
- Per-track opacity and blend modes in the video mix
- A tempo map (tempo changes over time)
- More nodes and interpolation modes
- Fuzzing

## Decisions waiting on the GUI

To settle by trying them in the app. Details in [Decisions](decisions.md#open).

- What `interleave` and `pack` should mean
- Value ranges (video `0..1`, audio `-1..1`) and mono-only modulators
- "Audio to video" / "Video to audio" names
