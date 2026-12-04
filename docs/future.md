# Future projects

**English** · [Slovenčina](future.sk.md)

Ideas recorded for after the FM-1 port is finished. Nothing here is scheduled or designed yet.

## Hardware sequencer on ESP32-P4 with a 7" display

- **Goal:** a clear, mobile all-in-one sequencer: tap in drums on pads, then write melodies in a piano roll,
  sequence external synths (FM-1, this module) over USB and TRS MIDI. A readable overview on a large screen is the
  main point; small screens and menu-diving grooveboxes are what it should avoid.
- **Display:** at least 7".
- **Reuse from this project:** USB MIDI host and hub, controller mapping and MIDI learn (D5a, D22), MIDI clock,
  audio chain, enclosure approach.
- **Language:** the UI text lives in `lang/`, Slovak included, so the instrument does not depend on English.
