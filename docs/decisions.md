# Design decisions

**English** · [Slovenčina](decisions.sk.md)

Each entry: the decision, why, and what was rejected. Newest decisions are added at the end.

## D1. Port the FM-1 firmware, do not write a new synth engine

- **Decision:** add an ESP32-P4 board support layer under the existing FM-1 firmware (Felucca first) and run it unchanged.
- **Why:** Felucca 1.7.0 moved the FM-1 hardware layer into `felucca-bsp`; `fm1-base` already provides a host simulator
  and browser emulator. FM1VST shows the same idea works: firmwares run unmodified behind a panel abstraction.
- **Rejected:** emulating the FM-1 CPU (JieLi AC791N, dual pi32v2 @ 240 MHz) on the P4 with fm1-emu. Not real-time on a
  360 MHz RISC-V.

## D2. Licence: GPL-3.0 for software, CERN-OHL-S-2.0 for hardware

- **Why:** Felucca is GPL-3.0-only, so the combined firmware must be GPL-3.0. The hardware gets the equivalent
  strongly reciprocal hardware licence.

## D3. Main board: Waveshare ESP32-P4-NANO (superseded by D18)

> Replaced by the ESP32-P4-WIFI6-Touch-LCD-4.3 board with a built-in display. Kept for history.

- **Why:** ESP32-P4 + ESP32-C6, 32 MB PSRAM, microSD, MIPI-DSI, USB 2.0 HS OTG on a Type-A port (USB host for the
  controller), pin headers for a carrier board.
- **Rejected:** M5Stack Tab5 (tablet form factor), ESP32-P4 Knob (single encoder, older co-processor),
  Waveshare ESP32-P4-WIFI6-Touch-LCD-4B (720×720 = exact 3× scale, but only 5 free GPIOs and mono ES8311).

## D4. Display: 480×800 MIPI-DSI touch (size changed to 4.3" by D18)

- **Why:** the FM-1 screen is 240×240. At an exact 2× scale it fills 480×480, leaving a 480×320 strip for extra views.
  Touch allows settings (e.g. MIDI channels) without extra controls.

## D5. Front panel = external USB-MIDI controller, mapped by CSV

- **Decision:** no FM-1 keys, encoders or buttons are rebuilt on the module. A USB-MIDI controller plugs into the P4
  USB-A host port. A CSV profile maps MIDI messages to FM-1 panel events (keys, encoders, buttons).
- **Reference controller:** M-VAVE SMK-25 II: 25 velocity keys (FM-1 has 27, octave shift covers the rest),
  8 endless 360° encoders (= FM-1 7 encoders + MASTER), 16 RGB pads (= FM-1 14 buttons + 2 spare).
- **Why:** mechanical keys and velocity pads are the hardest and most expensive part to build; a ready controller is
  durable and cheap. The module stays small.
- **Rules for the mapping layer:**
  - Notes used as FM-1 panel keys and notes played as music must be separated (dedicated MIDI channel or a mode pad),
    otherwise sounds trigger twice.
  - Encoders sending absolute 0–127 values are converted to relative steps; true relative mode is preferred.
- **Not documented, to be measured with a MIDI monitor:** whether the SMK-25 II encoders send relative values, and
  whether pad colours can be set by the host over MIDI.
- **Rejected:**
  - Building the P4 into a cheap MIDI keyboard (re-wiring its matrix is more work than a PCB; usually pots, no LED
    control).
  - NeoTrellis / NeoKey grids (module becomes too wide; no velocity; silicone pads do not survive drumming).
  - Novation Launchkey MK3 as reference: its knobs are pots with end stops (endless encoders came with MK4).
- **Buying note:** "SMK-25" is used for three different products. Only **SMK-25 II** (16 pads, 8 encoders) fits.
  SMK-25 / MVA-25 has 8 pads; the original SMK-25 mini has 1 knob.

## D6. Audio: PCM5102A + PCM1808 modules, not ES8388

| | DAC SNR / THD+N | ADC SNR / THD+N |
|---|---|---|
| ES8388 | 96 dB / −83 dB | 95 dB / −85 dB |
| PCM5102A + PCM1808 | 112 dB / −93 dB | 99 dB / −93 dB |

- **Why:** better figures, no I2C codec driver (hardware-configured), one I2S bus with the P4 as clock master, so
  input and output are sample-synchronous. Both exist as pin-header modules, which keeps the carrier board THT-only.
  ES8388 is QFN-28 and cannot be hand-soldered.
- **Cost:** PCM5102A has no headphone amplifier, hence D7. PCM1808 needs MCLK (256/384/512 fs) from the P4.
- **Open-source risk:** module clones differ in pinout. v1 targets one specific module, documented with photo and
  pinout. A later revision may place the chips directly (JLC SMT assembly) for reproducibility.

## D7. Headphone output: NJM4556AD

- **Why:** DIP-8, 70 mA per channel, a long-standing headphone driver choice. Socketed, so a substitute (e.g. 4580) fits.
- **Limits:** marked "Not For New Designs" by the maker but widely available. On a single 5 V supply the output is
  about 0.8 Vrms: loud enough on 32 Ω headphones, weak on 250 Ω and above. A ±5 V converter is possible later.
- Volume is digital (MASTER encoder via mapping), no potentiometer.

## D8. Connectors: all 3.5 mm, through-hole

Line out, line in, headphones, MIDI IN, MIDI OUT: 5× 3.5 mm TRS jacks, PCB-mounted, on one board edge at one height
so the 3D-printed front panel lines up.

## D9. MIDI: TRS IN and OUT on the carrier board

- **Why:** the FM-1 has TRS MIDI IN only (plus USB and BLE MIDI). OUT adds clock and note output to other gear.
- IN: H11L1 optocoupler (galvanically isolated, MIDI standard). OUT: series resistors per the 3.3 V MIDI spec.
- TRS Type A and Type B both exist in the market; a jumper per jack selects the wiring. Default: Type A (FM-1, MMA RP-054).
- Felucca does not send hardware MIDI OUT by itself; routing to the UART is added in the P4 board layer.

## D10. Input / output protection ("anyone can plug in anything")

| Port | Protection |
|---|---|
| Line in | DC-blocking capacitor, 0 / −12 dB jumper pad, series resistor, 1N4148 clamp diodes. PCM1808 full scale is 3 Vpp (≈1 Vrms), so +4 dBu pro line and Eurorack levels need the pad. |
| Line out | 100 Ω series resistors (short-circuit safe) |
| Headphones | ~10 Ω series resistors on the NJM4556 outputs |
| MIDI IN | Optocoupler isolation |
| MIDI OUT | Series resistors |

## D11. Debug and fallback controls

- EC11 encoder with push button and one RGB status LED, directly on GPIO (no module).
- Uses: hold at boot = safe mode / settings reset; menu navigation if touch fails.
- Real debugging is the serial log over the main board's USB-C UART. The LED shows state when the display is dead
  (boot OK, no audio, no MIDI device, display error).
- Settings and mappings are CSV files on microSD, editable on a PC when everything else fails.

## D12. Carrier board: through-hole only, made by a PCB fab

- No perfboard. KiCad design, ordered from a Chinese PCB fab, hand-soldered. SMD only if a later revision uses
  fab assembly.
- The board sits behind a 3D-printed front panel; KiCad exports STEP so the panel is modelled to the real board.

## D13. Power: USB-C 5 V only

No battery in v1.

## D14. Stage 1 is a wired prototype with ready-made modules

- **Decision:** before any PCB, bring up the ESP32-P4 4.3" display board + PCM5102A + PCM1808 + EC11 + RGB LED + SMK-25 II
  on jumper wires. See [stage1-prototype.md](stage1-prototype.md).
- **Why:** proves display, audio clocking, USB host and controls cheaply; the carrier board follows what works.
- **Pin allocation:** [pinmap.csv](pinmap.csv) is the single source of truth for firmware and KiCad.

## D15. Status LED: common-cathode RGB LED on three PWM pins, not WS2812

- **Why:** the main board has only a power LED. WS2812 needs ≥3.5 V supply and a data level above 3.3 V logic;
  a plain RGB LED runs directly from 3.3 V GPIOs, also as a through-hole part on the carrier board.

## D16. Display 4-DSI-TOUCH-A confirmed for ESP32-P4 (superseded by D18)

> The separate 4" panel is no longer used; the 4.3" panel is part of the D18 board. Kept for history.

- Waveshare's `esp32_p4_platform` BSP lists 4-DSI-TOUCH-A (ST7701, `esp_lcd_st7701`) as tested.
- The panel is natively portrait 480×800: the FM-1 240×240 frame at 2× fills the top 480×480, leaving 480×320 below
  without any rotation.
- Power: 5 V, ≥180 mA.

## D17. Stage 1 without a breadboard: soldered pigtails with Dupont connectors

- **Decision:** no breadboard. Modules connect to the main board header with female–female jumper wires. The RGB LED
  with its resistors and the encoder get soldered pigtails ending in Dupont female contacts; the LED plugs on as one
  2×2 housing on J3 pins 31–34, the encoder as one on pins 37–40.
- **Why:** a breadboard comes apart when carried or knocked and adds unreliable contacts while debugging.
  Soldered pigtails survive transport and testing.
- **Carrier board:** the LED, resistors and encoder are on the PCB; users wire nothing by hand.

## D18. Main board: Waveshare ESP32-P4-WIFI6-Touch-LCD-4.3 (WS-33874)

- **Decision:** replaces the P4-NANO and the separate 4" panel (D3, D16). An ESP32-P4 board fixed to the back of a
  4.3" 480×800 ST7701/GT911 touch panel, with a 40-pin header (J3). The carrier board plugs onto J3 from behind.
- **Why:**
  - one part instead of two, about €19 cheaper (rlx: €36.78 vs €21.19 + €34.32);
  - no DSI ribbon and no separate display power lead;
  - same resolution and the same display controller, so the FM-1 240×240 frame at 2× still fills 480×480;
  - the carrier board just plugs in: a builder does not decide what goes where;
  - Ethernet is not needed.
- **GPIO:** 17 free GPIOs on J3 (3, 4, 5, 21, 22, 28–32, 46–52); the design needs 13 (I2S 5, encoder 3, LED 3,
  MIDI 2). Allocation in [pinmap.csv](pinmap.csv). Onboard and not on J3: ES8311/ES7210 on GPIO9–13, amplifier
  GPIO53, LCD/backlight/touch reset GPIO23/26/27/33, microSD GPIO39–44.
- **USB host:** the OTG Type-C does not output 5 V (its VBUS only feeds the board through an ideal diode,
  AO3401 + MMDT3906). The HS OTG data lines are also on J3 pins 25/27; the carrier board carries a USB-A host port
  with VBUS from the carrier supply. The SMK-25 II is a full-speed device, so routing over the header is not
  critical. Stage 1 uses a powered hub.
- **Power (D13 unchanged):** the carrier feeds 5 V into J3 pins 1/3 (VCC_5V). Every 5 V source on the board enters
  VCC_5V through its own ideal diode, so the USB-UART port can stay connected for flashing without back-feeding.
- **Open point:** a push-button power controller (ECJ23001) sits between VCC_5V and the system supply. Whether the
  board starts on its own when 5 V appears is checked on the first power-up; the carrier design depends on it.
- **Not used:** onboard speaker and amplifier, microphones, camera connector, battery connector (no battery in v1).
- **Source:** Waveshare schematic Rev1.2 and the BSP hardware audit in
  [waveshareteam/ESP32-P4-WIFI6-Touch-LCD-4.3](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-4.3).

## D19. Debug encoder and status LED: on a carrier-board overhang, right of the display

- **Decision:** the carrier board extends past the right edge of the display. The EC11 encoder is mounted on the
  front-facing side of that overhang with its shaft through the front panel; the RGB LED sits directly above it.
- **Why:** the carrier sits behind the display, so anything on its back faces away from the user. The 10 mm
  glass border cannot hold controls. The overhang keeps everything on one plug-in board.
- **Mechanics:** the back of the main PCB is 7.15 mm behind the glass front and J3 adds 5.1 mm, so the carrier
  surface is roughly 15 mm behind the front; an EC11 with a 20 mm shaft reaches through the panel. Exact values
  follow from the KiCad STEP export.
- **Rear edge:** audio jacks, TRS MIDI, USB-A host and USB-C power stay on the carrier's rear-facing side.

## D20. Carrier board takes the ready-made audio modules

- **Decision:** the carrier has 2.54 mm pin rows matching the GY-PCM5102 (PCM5102A) and LaskaKit PCM1808 modules;
  the modules are soldered on as they come. The chips themselves stay as chosen in D6.
- **Why:** the same modules are proven in stage 1, they are cheap and available, and builders solder only
  through-hole pins; no fine-pitch SMD on the carrier.
- **Analog outputs:** the GY-PCM5102 exposes LROUT/ROUT/AGND as pads; the carrier takes audio from those pads to
  its own jacks and the NJM4556 stage (D7, D8). The module's own 3.5 mm jack points along the PCB, so it is not used.
- **Encoder and LED stay discrete THT parts on the carrier (D15, D19);** the stage 1 modules for them are
  prototyping aids only.
- **Open point:** module outlines and pin positions are taken from the delivered modules with a caliper.

## D21. Firmware goals: SD firmware selector, status strip, touch test octave (low priority)

- **Priority:** after the core works (FM-1 firmware running, audio, controller mapping).
- **Firmware selector:** hold the encoder button at power-up, choose a firmware image from the microSD card with the
  encoder, the board reboots into it.
- **Side strip (320 × 480 px next to the 2× FM-1 frame, about 38 × 57 mm):**
  - normal mode: status (MIDI channel, controller connected, MIDI clock and BPM, firmware name, CPU load);
  - test octave: toggled by a long press of the encoder or a tap on the strip; one piano octave with keys across the
    strip (white keys about 8 mm), octave up/down, optional finger glide for glissando; GT911 multi-touch allows chords.
- **Why:** lets the sound be checked without a controller (stage 1 bring-up, USB host not yet working). Physical
  controls stay primary; touch is not meant for live playing.

## D5a. Mapping engine taken from fm1buddy (addendum to D5)

- **Decision:** the MIDI mapping rule engine (`midimap.cpp/.h`) and the USB MIDI hub logic are adapted from
  [konsumer/fm1buddy](https://github.com/konsumer/fm1buddy) (GPL-3.0-only, compatible with this project), with
  attribution in LICENSING.
- **Storage:** one CSV file per controller (`mapping/<controller>.csv`), columns following fm1buddy's rule fields
  (from, channel, type, number or range → to, channel, type, number, transpose, velocity). A converter reads and
  writes fm1buddy's `midimap.txt` format so existing community maps can be used.
- **Shipped maps:** Launchkey Mini 25 MK3 (pots: soft takeover), Launchkey 37 MK4 (endless encoders that send
  absolute 0–127 in custom mode: the DAW-mode relative output is the target), Korg modwave, Novation Circuit
  Tracks; all owned by the maintainer, so tested. SMK-25 II when available.
- **Not taken:** fm1buddy's FM-1 firmware catalogue and flashing (binaries for the FM-1's JieLi CPU, they do not run
  on the P4) and its LVGL UI (320×240).

## D22. Mapping by MIDI learn on the touch screen

- **Edit one control:** tap a control on the FM-1 image on the display; it blinks; move or press the control on the
  keyboard; done. Tapping it again and moving something else replaces only that assignment.
- **First-time wizard:** for a controller with no map, the module offers a wizard that blinks the FM-1 controls one
  by one; move the control you want for each; the module encoder skips a control (it keeps its old assignment).
  The map is saved as CSV at the end (D5a).
- **Automatic, no user knowledge of MIDI needed:**
  - keys are never mapped: notes pass straight through;
  - the controller is recognised by its USB name and its map loads on connect;
  - maps for known controllers ship with the module;
  - the control type is detected from what it sends: pots (absolute, with dead stops) get soft takeover, relative
    encoders are used as they are; Launchkey MK4 is switched to DAW mode for relative encoders (D5a).
- **On screen:** a blinking control and one short line of text from `lang/`. No animations or videos in v1.

## D23. Port target decided by comparing fm1-dock and Felucca first

- **Decision:** before any firmware porting starts, compare the hardware interfaces of
  [fm1-dock](https://github.com/joakimeriksson/fm1-dock) (module API, GPL-3.0) and Felucca's BSP: size, how deep each
  reaches into the hardware, effort to provide it on the P4.
- **Why:** porting fm1-dock's module API would make every open-source fm1-dock module (already 30+ synths) build for
  the P4, instead of one firmware. It also fits the SD firmware selector (D21).
- **Not an option:** emulating the FM-1 (fm1-emu) on the P4. Even with a JIT on Apple silicon, firmwares run only
  about 1–6× real time, some below; the 360 MHz P4 is far slower. Native ports stay the approach (D1).
- **Output:** a short comparison in `docs/`, then the choice recorded as a decision.

## D24. Native P4 synth engine (future phase): portable and scalable from the first line

- **Status:** future phase, after the port (D23), audio path and MIDI work. Nothing is written before that.
- **Idea:** a native wavetable engine with a modwave-like architecture (two wavetable oscillators per voice with
  position morphing, multimode filter, envelopes, LFOs, mod matrix, per-step parameter lanes, an XY pad on the
  touch screen, effects). Selected in the SD firmware selector (D21) next to the ported FM-1 firmwares. It does not
  run on the FM-1 or in RemoteFM1.
- **Not a modwave clone:** the modwave runs on a Raspberry Pi Compute Module 3 (4× Cortex-A53), which is several
  times faster than the P4, so fewer voices and simpler effects. Korg's wavetables are not used; users load their
  own WAV wavetables from SD into PSRAM.
- **Rules, binding from the first line:**
  1. Voice count is a parameter, not a constant: the voice manager adapts to the CPU (configured per target, or
     measured at start-up).
  2. The DSP core does not depend on P4 peripherals (I2S, display, pins); a thin platform layer connects it. The
     same core builds for another chip and on a PC for tests.
  3. No chip-specific optimisation in the core without a plain C fallback (e.g. P4 SIMD).
- **Why:** a faster future Espressif chip (none announced as of 2026-12) then means rebuild and raise the voice
  limit, not a new port.
- **Start point decided later:** from scratch, or a GPL-3.0 wavetable firmware (Carnac OS, Selva1) as a base;
  chosen after a voice-count benchmark on the board.

## D25. Developer build on ESP32-P4-Module-DEV-KIT with a 5" DSI display (temporary)

- **Why:** delivery of the 4.3" board (D18) was pushed to about 12 January 2027. To use the holidays for porting,
  the developer build uses parts in stock in Slovakia (elecom.sk): ESP32-P4-Module-DEV-KIT (base kit) and the
  Waveshare 5-DSI-TOUCH-B display, 5", 720×1280. D18 stays the target board; nothing else is reworked.
- **Display:** 720×1280 shows the FM-1 screen (240×240) at an exact 3× (720×720), leaving a 560×720 strip.
- **Pins:** [pinmap-devkit.csv](pinmap-devkit.csv), checked against the official schematic. Same functions as
  [pinmap.csv](pinmap.csv); I2S WS, encoder B, LED G/B and MIDI RX move because GPIO28–31, 34, 35 and 49–52 are
  Ethernet on this board. Firmware takes pins from a per-board config, so both boards share one code base.
- **USB host:** the board's own USB-A sockets supply 5 V, so no USB-A pigtail is needed for this build.
- **Power:** the display takes 5 V from the 40-pin header (pins 2/4, GND 6), shared with the PCM5102 module.
- **Update 2026-12-10:** the 4.3" boards arrived on time after all. Development continues on the DEV-KIT with the
  5" display as the single bench board; the 4.3" board (D18) is used later to verify the same firmware on the target
  hardware and to design the carrier and enclosure. Stage 1 module sets exist for both boards.

## D26. Toolchain and agent workflow

- **Framework:** ESP-IDF v5.5.4 (the board's ESP32-P4NRW32X is chip revision v3.x, which needs ESP-IDF v5.5.3+;
  Waveshare recommends v5.5.1–v5.5.4). Not Arduino: Waveshare lists Arduino support for the P4 as limited, and all
  vendor display/USB examples are ESP-IDF.
- **Dev machine:** a dedicated Windows 11 sandbox laptop; the maintainer only does physical tests and feedback.
- **Agents:** Claude Code (Opus) plans, splits work and reviews against `CLAUDE.md` and this file; OpenAI Codex CLI
  does the bulk implementation, build, flash and log reading, called by Claude Code through Codex's own MCP server
  (`codex mcp-server`). Reason: Claude Pro usage is shared between chat and Claude Code, the ChatGPT Plus Codex
  quota is used for the heavy work. Other models (e.g. Kimi) only if both quotas run out.
- **Token discipline:** Codex is the only MCP server at the start; every extra MCP server adds tool definitions to
  each session's context. Token-saving tools are evaluated only after real usage is measured.
