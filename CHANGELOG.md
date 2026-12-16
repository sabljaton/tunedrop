# Changelog

User-visible changes in every Tunedrop release, newest first. Installers are on
the [Releases](https://github.com/sabljaton/tunedrop/releases) page.

## [1.3.0] - 2026-12-13

### Added
- **WIDE**: pseudo-stereo (Haas effect). Two copies of the sound, one hard
  left and one hard right, each delayed by its own slider (2–100 ms); the
  WIDE knob (0–100 %) sets their level relative to the original, which stays
  in the centre. 0 % = off.

### Changed
- The window is wider (1160 px) to fit the WIDE panel; the vibrato on/off
  button moved into the VIBRATO panel's header and reads **ON**.

## [1.2.0] - 2026-12-13

### Added
- About panel (the **i** button next to BROWSER): version, licence, the VST
  Compatible logo and the Steinberg trademark notice.
- macOS build: universal (Apple Silicon + Intel) VST3 and Audio Unit with a
  `.pkg` installer, built on GitHub Actions. The browser lists the drives in
  `/Volumes`.

### Changed
- README and both installers carry the VST® trademark notice, as Steinberg's
  usage guidelines require; the README shows the VST Compatible logo.
- Fine-adjust tooltips mention Cmd as well as Ctrl.

## [1.1.0] - 2026-12-12

Tested by zivke in Studio One on Windows: everything works.

### Added
- File browser as a right-hand panel inside the plugin window (the window
  widens), shown with the **BROWSER** button. Click a file to load it, arrow
  keys step through files, double-click opens a folder. The folder and whether
  the browser is open are saved with the project.
- `<` and `>` next to the sample name load the previous / next audio file in
  the sample's folder (natural order, wraps around).
- One-shot start and end (**SAMPLE** panel, `[` `]` markers on the waveform).
  The loop stays inside that range and auto loop only searches it.
- Pitch bend range, separately down and up, 0 to 24 semitones.
- Vibrato with depth (cents), rate (Hz) and delay (ms) from the start of the note.
- When loop mode is on, a newly loaded sample gets its own auto loop.

### Changed
- The interface and the installer are in English.
- **-12 / -1 / +1 / +12** now transpose the sound (**-12** = an octave lower)
  instead of moving the root note.

## [1.0.1] - 2026-12-12

### Added
- **ZERO-X** (on by default): loop start and end snap to rising zero
  crossings. The mouse wheel on the start/end sliders steps from one zero
  crossing to the next. Zero crossings are marked on the waveform when zoomed in.

### Changed
- The X-Fade slider is logarithmic, ranges up to the largest crossfade the loop
  allows and moves 4x slower; Shift and Ctrl make it 10x and 100x finer. Shift
  also fine-tunes the crossfade handle on the waveform.

## [1.0.0] - 2026-12-11

### Added
- VST3 instrument for Windows, installed with an `.exe` into
  `C:\Program Files\Common Files\VST3`.
- Drag and drop of WAV / AIFF / MP3 one-shots.
- Pitch detection; the sample is mapped across the keyboard so every key is in
  tune. Root shown in Studio One notation (C3 = MIDI 60), with Detect and
  root shift buttons.
- Waveform display with draggable loop markers and zoom.
- Loop start, end and crossfade; loop mode Off / Sustain / Release.
- Auto loop: a whole number of pitch periods, so the loop is in tune on every key.
- ADSR, Mono/Poly, Legato with glide time, Gain, Fine tune, Normalize.
- Sustain pedal and pitch bend (±2 semitones).
- The sample is embedded in the project, so it loads even if the file moves.
