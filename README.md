# FL‑Style Music Studio (Prototype)

This repository contains the source code for a **minimal digital audio workstation (DAW)** built
entirely with Python’s standard library.  It aims to replicate some of the user experience of
commercial tools like FL Studio by providing a **step sequencer**, **piano roll** editor,
**channel rack**, **mixer** and **arrangement/playlist** within a single window.  The
application is designed to be extended—its modular architecture allows you to plug in new
instruments, effects and editing paradigms without rewriting the core.

Although this prototype is feature rich for a pure‑Python app, it is not intended to be a full
replacement for professional software.  Real‑time audio playback and sophisticated MIDI/VST
support are omitted to keep the code portable and dependency free.  However, everything needed
to create multi‑track compositions with pattern‑based sequencing, draw notes in a piano roll,
balance levels in a mixer and export the result to a **16‑bit mono WAV file** is included.

## Features

* **Step sequencer** – Each track can host one or more patterns consisting of 16 step
  toggles.  Each step triggers a note at a user‑selected pitch when exported.
* **Piano roll editor** – Visual grid for drawing notes.  Click to add a note, drag
  horizontally to lengthen it, and drag vertically to change pitch.  The grid spans two
  octaves by default and can be scrolled.
* **Channel rack** – List of all tracks and their patterns.  Patterns can be duplicated,
  renamed or deleted.  The channel rack is integrated with the playlist so you can arrange
  patterns along a timeline.
* **Mixer** – Each track has a dedicated channel strip with volume and pan controls.  A
  master bus allows overall gain adjustment.
* **Playlist (arrangement)** – Arrange patterns on a linear timeline to create a full song.
  Each row corresponds to a track; each colored block represents a pattern instance.
* **Import samples** – Audio clips (WAV files) may be imported onto tracks.  Samples are
  mixed alongside synthesised notes when exporting.
* **Save/Load projects** – Sessions can be serialised to JSON and reloaded.  Projects
  include patterns, piano roll data, mixer settings and sample references.
* **Export to WAV** – Render the entire arrangement to a 44.1 kHz 16‑bit mono file.

## Running the app

Ensure you have **Python 3.11 or later** installed.  Tkinter is used for the graphical user
interface and is included with most Python distributions.  To start the DAW, run:

```
python3 daw_app.py
```

You will be presented with a single window containing the channel rack, piano roll and playlist.
If Tkinter is unavailable (for example, on a headless server) the application falls back to a
command‑line interface for loading projects and exporting WAV files.

## Extending

The core engine (synthesis, mixing and rendering) is implemented in a modular way:

* **Instruments** are defined as callables that accept a frequency and list of times and
  return a list of amplitudes.  Adding a new oscillator is as simple as adding an entry to
  the `INSTRUMENTS` dictionary in `daw_app.py`.
* **Effects** could be inserted into the signal chain by processing the floating‑point
  mix buffer before converting it to 16‑bit PCM.
* **Patterns** and **notes** are plain Python dataclasses.  Feel free to adjust their
  structure or attach additional metadata (e.g. velocity curves, articulation).

## Licensing and third‑party samples

The source code in this repository is licensed under the **MIT Licence** (see
`LICENSE`).  You are free to use, modify and redistribute this software, including in
commercial applications.

If you wish to ship the app with a more realistic instrument library, consider including a
General MIDI SoundFont such as **GeneralUser GS**.  The author of GeneralUser GS allows it to
be used without restriction for your own music creation, including commercial projects【611157034331500†L80-L90】.
However, some samples in the bank originated from other free libraries; if you discover a
restricted source you should replace that particular sample【611157034331500†L92-L100】.

## Contributing

Contributions are welcome!  File an issue or open a pull request on GitHub.  Please ensure
that any external samples or dependencies you add are properly licensed for redistribution.
