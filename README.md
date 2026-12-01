# studio-protools-theme

A grey console look for every view of [Studio](https://github.com/FastTrackStudios/studio), in the style of Avid Pro Tools: the track panel, the arrangement (items, automation and comping lanes), the mixer, the MIDI editor, and the transport and progress bars. It is [Frame](https://github.com/FastTrackStudios/frame) documents implementing Studio's theme spec (spec 2: every token set), with a dark and a classic theme. It stands on its own: a folder of readable files, no code, nothing that points back into Studio.

It's a look-alike in style only. Nothing in it is taken from Avid or from the themes it was measured against: no logos, icons, fonts, images or other files. Its type is Inter, which every Frame renderer bundles. Avid and Pro Tools are trademarks or registered trademarks of Avid Technology, Inc.; this pack is not affiliated with or endorsed by them.

<!-- gallery -->
## Gallery

Drawn by the views themselves on the view bench's song (`just gallery`); regenerate it rather than editing it.

<img src="gallery/protools-classic/playing.png" width="480" alt="Classic: the song playing"> <img src="gallery/protools-dark/playing.png" width="480" alt="Dark: the song playing">

| | Classic (`protools-classic`) | Dark (`protools-dark`) |
|---|---|---|
| **Track panel**<br>Folders, track numbers and names, mute, solo, arm, the input and FX fields, a selected track | <a href="gallery/protools-classic/tcp.png"><img src="gallery/protools-classic/tcp.png" width="172" alt="Track panel, protools-classic"></a> | <a href="gallery/protools-dark/tcp.png"><img src="gallery/protools-dark/tcp.png" width="172" alt="Track panel, protools-dark"></a> |
| **Arrangement**<br>The whole song: ruler, regions and markers, items, the edit cursor, a selected item | <a href="gallery/protools-classic/arrangement.png"><img src="gallery/protools-classic/arrangement.png" width="480" alt="Arrangement, protools-classic"></a> | <a href="gallery/protools-dark/arrangement.png"><img src="gallery/protools-dark/arrangement.png" width="480" alt="Arrangement, protools-dark"></a> |
| **Arrangement, automation**<br>The bass's volume and pan envelopes, each in its own lane under the track | <a href="gallery/protools-classic/arrangement-automation.png"><img src="gallery/protools-classic/arrangement-automation.png" width="480" alt="Arrangement, automation, protools-classic"></a> | <a href="gallery/protools-dark/arrangement-automation.png"><img src="gallery/protools-dark/arrangement-automation.png" width="480" alt="Arrangement, automation, protools-dark"></a> |
| **Arrangement, comping lanes**<br>The vocal's two takes on its lanes and the comp's areas outlined across them (the view draws the lanes in the track's row for now) | <a href="gallery/protools-classic/arrangement-comping.png"><img src="gallery/protools-classic/arrangement-comping.png" width="480" alt="Arrangement, comping lanes, protools-classic"></a> | <a href="gallery/protools-dark/arrangement-comping.png"><img src="gallery/protools-dark/arrangement-comping.png" width="480" alt="Arrangement, comping lanes, protools-dark"></a> |
| **Mixer**<br>Every strip: folders, faders, pans, meters, the FX slots, names and numbers | <a href="gallery/protools-classic/mixer.png"><img src="gallery/protools-classic/mixer.png" width="480" alt="Mixer, protools-classic"></a> | <a href="gallery/protools-dark/mixer.png"><img src="gallery/protools-dark/mixer.png" width="480" alt="Mixer, protools-dark"></a> |
| **Transport and progress**<br>The transport bar over the song's progress bar: sections, what has played, tempo and meter | <a href="gallery/protools-classic/transport.png"><img src="gallery/protools-classic/transport.png" width="480" alt="Transport and progress, protools-classic"></a> | <a href="gallery/protools-dark/transport.png"><img src="gallery/protools-dark/transport.png" width="480" alt="Transport and progress, protools-dark"></a> |
| **Arrangement, phone**<br>The arrangement at a phone's width | <a href="gallery/protools-classic/arrangement-phone.png"><img src="gallery/protools-classic/arrangement-phone.png" width="195" alt="Arrangement, phone, protools-classic"></a> | <a href="gallery/protools-dark/arrangement-phone.png"><img src="gallery/protools-dark/arrangement-phone.png" width="195" alt="Arrangement, phone, protools-dark"></a> |

**Sizes.** Each still is drawn at its window's size and shown at half that side by side (whole when a pack has one theme); click one for full size:

- `tcp.png`: 344×480, at most 35 KiB
- `arrangement.png`: 960×540, at most 62 KiB
- `arrangement-automation.png`: 960×540, at most 58 KiB
- `arrangement-comping.png`: 960×440, at most 51 KiB
- `mixer.png`: 960×540, at most 29 KiB
- `transport.png`: 960×380, at most 20 KiB
- `arrangement-phone.png`: 390×844, at most 65 KiB
- `playing.png`: 480×270, 16 frames at 4 a second (an animated PNG), at most 317 KiB

**Not drawn yet** (the old gallery had them):

- The MIDI editor (drum lanes, piano roll, controller lanes, a sung take, stacked lanes, its menu): the rewrite has its view model (whose hues are this pack's tokens) and no editor view yet.
- The FX view's mix phases and macros: no FX view yet.
- The mixer's inserts and Signal rack units, live (performance) strips, meters frozen at chosen levels: the mixer draws its own strip; a pack's Frame pages (`mcp.strip`, `rack.unit`) aren't drawn by the views yet, nor a meter held at a level.
- Track states one by one (solo-safe, polarity, FX bypassed or missing, several selected): the bench's song has no such tracks yet.
- The ruler across tempo and meter changes: the ruler is spaced by the first tempo.

<!-- /gallery -->

## Themes

| Theme | Mode | What it is |
|---|---|---|
| `protools-dark` | `dark` | the current look: charcoal headers `#3a3a3a` with dark name plates `#252525`, playlists `#4e4e4e` on `#292929`, a `#242424` ruler |
| `protools-classic` | `classic` | the lighter grey of the versions before it: headers `#8d8d8d`, playlists `#b6b6b6` on `#868686`, a `#505050` ruler |

Both are the same documents in two modes (`pack.styx`). The mixer is nearly the same in both, as it is in Pro Tools; the edit window is where they part.

## Use

Put this folder in Studio's themes directory (`<data dir>/studio/Themes`, or the config's `themes`, or `STUDIO_THEMES`) as `protools` or `studio-protools-theme`; Studio's `just themes` fetches it there at the commit Studio pins. Then choose a theme while Studio runs:

```text
workspace.set_theme {"theme": {"pack": "protools", "theme": "protools-classic"}}
```

Check it with the theme kit's command, from a Studio checkout:

```sh
cargo run -p theme --bin daw-theme -- check <this folder>   # against the spec
cargo run -p theme --bin daw-theme -- audit <this folder>   # every token set, text readable, track colours told apart, meters in order
```

The gallery is drawn by Studio's own views (`just gallery <this folder>` in a Studio checkout).

## What it looks like

- **The mixer strip**, top to foot: a bar of the track's colour; INSERTS A–E and SENDS A–E as five slots each on charcoal `#313131`; the I/O selectors as light drop-downs with black type; then, on the lower section `#6f6f6f`, the pan knob with its green light walking the rim, a black readout reading `pan 0` or `‹40` in green, input monitoring and record, solo and mute, the fader with its scale beside a two-bar meter in an olive well, the volume readout, and the name on a grey plate `#9a9a9a`, white with blue type when selected. A short strip drops the sends, then the inserts.
- **The track header**: a bar of the track's colour down the left, the name centred on a plate, then record, input, solo and mute. A taller track adds the volume and pan readouts, then the output and the inserts. A short track puts the buttons beside the name. A two-bar meter runs down the right.
- **Buttons** are grey `#636363` with a one-pixel dark outline and a highlight along the top, white glyphs. Lit, they take Pro Tools' colours with a dark glyph: solo yellow `#cab824`, mute orange `#ce6c25`, record red `#ce3225` (dark red `#4d3835` when off), input green `#4cbc2a`, auto orange `#e5994c`.
- **Readouts** are black with green figures (`#9be31d`).
- **Clips** take the track's colour, deep under a bright waveform in `dark` and pale under a saturated one in `classic`. The sixteen-hue clip palette is the bright row of Pro Tools' track colour palette.
- **The MIDI editor** keeps Pro Tools' light note area in both modes: rows `#b7b7b7`, black-key rows a step darker, blue-grey grid lines `#7f98b0`, notes in one blue `#253cf1`. The keyboard is light with dark black keys carrying their names; the ruler is blue-grey with white bar numbers; the velocity lane is light, its name in a selector on a dark column. Counters in the tool bar are black with green figures, and an active tool is blue.

## Files

| File | What it draws | Used by |
|---|---|---|
| `themes/protools/tokens.frame` | every token of spec 2 (colours, type, spacing, radii, track colour rules, each area's colours), in `dark` and `classic` | every view |
| `themes/protools/controls.frame` | the shared controls: `mute`, `solo`, `arm`, `monitor`, `phase`, `pan` (the knob), `volume` (the readout), `fx`, `routing` | every view |
| `themes/protools/tcp.frame` | `tcp.row`, the track header | arrangement |
| `themes/protools/strip.frame` | `mcp.strip`, `mcp.rackback`, `mcp.step` | mixer |
| `themes/protools/editor.frame` | the twelve `editor.*` pages: bar, button, keys, key, keygroup, lane, ruler, tick, marker, strip, menu, menuitem | MIDI editor |

The rails and the FX rack have no page here, so the views draw them natively in this pack's colours.

Studio's views draw every area natively from this pack's tokens. Its pages (`tcp.row`, `mcp.strip`, …) are kept for the views that draw a pack's own pages, which Studio's rewritten views don't yet.

## How it was measured

Three kinds of reference, read for colour and proportion only. None of their images or files are in this repository; every part here is drawn again as vector Frame parts.

- **Pro Tools' own figures**, from Avid's published "What's New" notes and Reference Guide: the Edit and Mix windows in the Dark theme (2020.11, 2021.6), in the Classic theme (2018.1, 2020.3, whose Mix window figure is at 1x and gave the strip's proportions: 80 px wide, 15 px slots on an 18 px pitch, 16 px buttons), and the MIDI Editor window (2025.12).
- **Pro Tools' track colour palette**: the clip palette is sixteen of its bright row's twenty-three hues.
- **Two Pro Tools-style REAPER themes**, decoded for their palettes and measured for their controls: ReaTools (V2.49, its Dark and Classic variants) for the lit button colours, the Classic ruler and rows and the MIDI grid; and ProTools 12.5_MC-edit (by daeavelwyn, on the REAPER stash) for the strip and header proportions.

### What it takes from its references, and what it does not

It takes: the palette (charcoal and mid-grey sections, the light I/O drop-downs, the lit faces, green-on-black readouts, the olive meter well, the name plate and its white selected state), the order of the strip and the header, and the proportions of slots, buttons and the strip.

It does not take: Avid's icons (the tool bar's tool glyphs, the automation and elastic icons), its fonts, its fader-cap art, its knob art, or any bitmap from the REAPER themes. Those are drawn here as plain shapes, so the look is close at a glance and differs up close.

What the pack cannot show, because Studio's views do not hand a page the value (see the spec proposals below): the plug-in name in each insert slot (a slot shows its letter when it holds one), send names and levels, the automation mode (`auto read`), the playlist and track view selectors, the group selector, and the input and output bus names (the output reads `Main` or `no output`).

## Spec proposals

Written up for the theme spec, not implemented by this pack (spec 2 added the drum lane bands, `editor.family_*`, which this pack sets light under its note area):

- **Inserts and sends by slot**: `insert.<n>.name`, `insert.<n>.bypassed`, `send.<n>.name`, `send.<n>.level`, `send.<n>.muted` (n = 0–9, A–J), so a strip can name what is in each slot rather than count them.
- **Automation mode**: `track.automation` (off, read, touch, latch, write, trim) and a token per mode's colour, for the AUTO selector and the header's mode button.
- **Track view and playlist**: `track.view` (waveform, volume, pan, …) and `track.playlist`, for the header's two selectors.
- **Bus names**: `track.output_name` beside `track.input`.
- **Notes by velocity**: `editor.velocity_low`, `editor.velocity_high` and a switch to colour notes by velocity instead of by pitch class, the way Pro Tools can.

## Licence

GPL-3.0-or-later.
