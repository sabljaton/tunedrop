# Tunedrop

**Drop a one-shot, play it in tune on every key.**

Tunedrop is a free VST® 3 and Audio Unit sampler instrument for Windows and
macOS. Drop a WAV, AIFF or MP3 one-shot on its window: it detects the pitch
and maps the sample across the keyboard, so every key is exactly in tune. Made
for Studio One, it runs in any VST 3 host; on the Mac there is also an Audio
Unit for Logic Pro and GarageBand.

<img src="docs/VST_Compatible_Logo.png" alt="VST Compatible" width="110">

![Tunedrop](docs/screenshot.png)

## Why Tunedrop

- **Low CPU use.** A note takes about 0.5 % of one CPU core, eight held
  notes with loops and WIDE about 3 %, and an idle Tunedrop next to nothing
  (0.1 %). Pitch detection and auto loop run once, when a sample is loaded
  or changed, never while playing. Measured at 48 kHz with a 512-sample
  buffer on one 2.8 GHz server core.
- **Every key in tune.** The pitch of a steady note from about 30 Hz up is
  measured to within 0.05 cents, and auto loops are a whole number of pitch
  periods long, so they stay in tune on every key. A sound that glides (many
  808s) has no single pitch: Tunedrop then takes its middle and tells you to
  check it by ear.
- **Projects keep their sound.** The sample is saved inside the project.

## Download

**[Latest release](https://github.com/sabljaton/tunedrop/releases/latest)**

| System | File | Installs to |
|---|---|---|
| Windows 10/11, x64 | `Tunedrop-<version>-Setup.exe` | `C:\Program Files\Common Files\VST3\Tunedrop.vst3` |
| macOS 10.13 or later, Apple Silicon and Intel | `Tunedrop-<version>-macOS.pkg` | `/Library/Audio/Plug-Ins/VST3/Tunedrop.vst3` and `/Library/Audio/Plug-Ins/Components/Tunedrop.component` (Audio Unit) |

This is the only official download. Tunedrop is free: if a site asks for
money, a login or a "crack" for it, or offers Tunedrop Pro (which is not
available yet), it is not from us. The installers are not signed, so check that
the file is the one we published: its SHA-256 must match `SHA256SUMS.txt` on the
release page.

```
Windows (PowerShell):  Get-FileHash Tunedrop-<version>-Setup.exe
macOS (Terminal):      shasum -a 256 Tunedrop-<version>-macOS.pkg
```

Every release lists its changes; all of them are in [CHANGELOG.md](CHANGELOG.md).

## Features

- **Pitch detection** accurate to under 0.05 cent on steady notes, also for files
  with no pitch information. The root note is shown in standard notation (A4 =
  440 Hz) with its MIDI number, and you can type it in yourself.
- **Auto loop** exactly a whole number of pitch periods long, so the loop is in
  tune on every key. Loops can be sustain or release loops, with an adjustable
  crossfade.
- **ZERO-X**: loop and sample start/end snap to zero crossings, so there are
  no clicks.
- **ONE SHOT** mode: a short note plays the whole sample, even a whole song.
- ADSR, mono/poly with legato and glide, pitch bend range up to ±24 semitones,
  vibrato with delay, normalize, transpose by octave or semitone.
- **WIDE**: pseudo-stereo from a mono sample (Haas effect), with the right
  copy phase-inverted so it stays clean in mono.
- **PAN**, a **PLUGIN OUTPUT** level for the whole plugin and **Ø** to invert
  its phase.
- **UNDO** for the last load, detection or auto loop.
- A **file browser** inside the plugin window, and `<` `>` to step through the
  sample's folder.
- The sample is **stored inside your project**, so the project opens even if
  the original file is moved or deleted.
- Resizable window (60–200 %).

## Install

The installers show the licence agreement ([LICENSE](LICENSE)) first.

**Windows:** run the `.exe`. The installer is not signed yet, so Windows
SmartScreen asks first: *More info → Run anyway*. It registers an uninstaller
in *Apps & features*.

**macOS:** run the `.pkg`. It is not notarized by Apple, so macOS blocks it the
first time: close the message, then *System Settings → Privacy & Security → Open
Anyway*. To uninstall, quit the DAW and delete `Tunedrop.vst3` and
`Tunedrop.component` from the folders in the table above (in the Finder: *Go →
Go to Folder...*).

**Studio One:** Tunedrop is under *Browser → Instruments → sabljaton → Tunedrop*.
If it doesn't show up, use *Options → Locations → VST Plug-Ins → Reset
Blacklist* and restart Studio One. Other hosts find it after their next plugin
scan.

## Controls

| Control | What it does |
|---|---|
| Drop a file on the window | Loads a WAV / AIFF / MP3 (from your DAW's browser, Explorer or Finder). **Load...** opens a file dialog |
| **< name >** | Previous / next audio file in the current sample's folder (natural order, wraps around) |
| **UNDO** | One step: undoes the last load, **Detect**, **AUTO LOOP** or typed root, and only what that action changed. Knobs and dragged markers are not part of it. Click again to redo |
| **BROWSER** | File browser as a right-hand panel in the same window. Click a file to load it, ↑ ↓ step through files, double-click opens a folder, **UP** goes up. The menu has the sample's folder, Desktop, Documents, Music and the drives. Drives and files that come and go show up by themselves; **REFRESH** reads everything again. Saved with the project |
| **Root** | Detected pitch (A4 = 440 Hz), offset in cents, Hz and the MIDI note number. DAWs name octaves differently (Studio One and Cubase call MIDI 60 "C3", others "C4"); the MIDI number is the same everywhere. It also shows how far the sound was transposed, and says when no pitch was found (then it assumes C4, MIDI 60) or when the result is uncertain. **Double-click** the line to type the root yourself: a note with optional cents (`A2`, `C#3 +12`, where C4 = MIDI 60), a MIDI number (`45`) or a frequency (`110 Hz`). **Detect** measures again |
| **-12 / -1 / +1 / +12** | Transpose the sound: **-12** = an octave lower, **+12** = an octave higher |
| Waveform | Top: loop markers **S** / **E** and the yellow crossfade handle. Bottom: **[** **]** = sample start and end. All draggable. Mouse wheel zooms, dragging pans, double-click shows the whole sample |
| **LOOP Mode** | *Off*: one-shot. *Sustain*: loops while the key is held, then plays on to the end. *Release*: keeps looping through the release |
| **ZERO-X** | On by default: loop and sample start/end snap to rising zero crossings. Zoomed in, the crossings are marked on the waveform |
| **LOOP Start / End** | Drag (Shift = 10x finer, Ctrl/Cmd = 100x finer). The mouse wheel jumps to the next / previous zero crossing |
| **X-Fade** | Loop crossfade. Shift = 10x finer, Ctrl/Cmd = 100x finer. A value in ms can be typed in |
| **SAMPLE Start / End** | Where the sample starts and stops. The loop always stays inside |
| **AUTO LOOP** | Finds a loop exactly *N pitch periods* long, in tune on every key. With loop mode on, every newly loaded sample gets one automatically, and so does a sample whose loop you haven't set yet when you turn the loop on |
| **NORMALIZE** | Raises the sample to -0.3 dBFS (the file is not changed). On by default |
| **A D S R** | Envelope |
| **ONE SHOT** | Releasing the key doesn't stop the sample: it plays to the end. Stopping the transport still stops it |
| **MONO / POLY**, **LEGATO**, **LEGATO GLIDE** | Up to 32 voices in poly mode. In mono legato mode a new note glides to the new pitch (0–2000 ms) without restarting the sample |
| **BEND DOWN / BEND UP** | Pitch wheel range, separately down and up, 0–24 semitones |
| **VIBRATO** | **ON** switches it on. **DEPTH** 0–200 cents, **RATE** 0.1–15 Hz, **DELAY** 0–3000 ms after the note starts. Every new note starts the vibrato again, also a legato note in MONO mode |
| **WIDE** | Pseudo-stereo (Haas effect). The knob (0–100 %) sets the level of two copies of the sound: one hard left, and one hard right with its phase inverted. **DELAY LEFT / DELAY RIGHT** delay each copy by 2–100 ms (Shift = fine). Thanks to the inverted right copy, even equal delays give width, and in mono the copies cancel out instead of colouring the sound. Up to about 35 ms it sounds like width, above that like an echo. 0 % = off |
| **GAIN / FINE / PAN** | Level, fine tuning (±100 cents) and pan of the sample. PAN is a balance for stereo samples; double-click = centre |
| **PLUGIN OUTPUT**, **Ø** | Level of the whole plugin (-48 to +12 dB). **Ø** inverts the phase of the whole output |

Resize the window from its bottom-right corner; the size is saved with the
project. The sustain pedal works. The project also holds the sample file's name
and folder, so whoever gets your project can see them; your user folder is
written as `~`.

## Feedback and bugs

Open an [issue](https://github.com/sabljaton/tunedrop/issues) with your
system, DAW and Tunedrop version. The source code is not public; this
repository holds the releases and this page.

## Support Tunedrop

Tunedrop is free. If it is useful to you, please consider supporting it on
Ko-fi: **https://ko-fi.com/sabljaton**

## Credits

- **Idea:** [sabljaton](https://www.instagram.com/sabljaton/), music producer. Tunedrop started as his idea.
- **Development:** [zivke](https://github.com/zivke).

## Licence

Freeware, closed source. Tunedrop is free to use, also for commercial music;
the sound you make with it is yours. A paid edition, Tunedrop Pro, is planned:
it adds layers (two more samples played with the main one, lined up in phase
automatically), a volume line drawn over the waveform, nine effects and a
sidechain. A licence key will unlock it in the same plugin. The free features
stay free. See [LICENSE](LICENSE) for the end-user
licence agreement and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the
components it is built with.

This software is provided "as is", without warranty of any kind; you use it at
your own risk.

## Trademarks

VST is a registered trademark of Steinberg Media Technologies GmbH. The VST
Compatible logo is Steinberg artwork (MIT licence, see
[docs/VST_Compatible_Logo_LICENSE.txt](docs/VST_Compatible_Logo_LICENSE.txt)).
Studio One, Fender Studio Pro, Cubase, Logic Pro, GarageBand and the other
product names mentioned are trademarks of their respective owners; Tunedrop is
not affiliated with or endorsed by them.
