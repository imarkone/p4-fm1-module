# References

**English** · [Slovenčina](references.sk.md)

Third-party documents are linked, not copied into this repository: their licences do not allow redistribution
under GPL-3.0 or CERN-OHL-S.

## Datasheets

| Part | Link |
|---|---|
| PCM5102A (TI), DAC | [laskakit.cz – pcm5102a.pdf](https://www.laskakit.cz/user/related_files/pcm5102a.pdf) |
| PCM1808 (TI), ADC | [laskakit.cz – pcm1808.pdf](https://www.laskakit.cz/user/related_files/pcm1808.pdf) |
| ESP32-P4-WIFI6-Touch-LCD-4.3 | [Waveshare docs](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-4.3), [schematic and BSP (GitHub)](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-4.3) |

## Guides

| Topic | Link |
|---|---|
| ESP32 + PCM5102 I2S DAC (internet radio) | [hackster.io – ESP32 audio project part I](https://www.hackster.io/esikora/esp32-audio-project-part-i-internet-radio-with-i-s-dac-a5515c) |
| PCM5102 module wiring, SCK and solder bridges | [blog.himbeer.me – PCM5102 on a Raspberry Pi](https://blog.himbeer.me/2018/12/27/how-to-connect-a-pcm5102-i2s-dac-to-your-raspberry-pi/) |
| KY-016 RGB LED module | [iotguider.in – KY-016](https://iotguider.in/arduino/rgb-3-color-led-module-ky-016-arduino/) |
| fm1buddy: ESP32-S3 companion for a real FM-1 (firmware switcher, USB MIDI hub, mapping rules, clock, arpeggiator; GPL-3.0-only) | [konsumer/fm1buddy](https://github.com/konsumer/fm1buddy), [page](https://konsumer.js.org/fm1buddy/) |
| Big Screen: framebuffer over USB MIDI SysEx (MIT) | `lib/fm1core/src/bigscreen.h` in fm1buddy, from [konsumer/foma](https://github.com/konsumer/foma) |
| fm1-dock: one FM-1 firmware with synths as modules in flash slots (GPL-3.0, based on Dinghy) | [joakimeriksson/fm1-dock](https://github.com/joakimeriksson/fm1-dock) |
| fm1-emu: FM-1 emulator, runs firmwares unchanged (MIT); `crates/fm1-map`: MIDI controller as the panel, MIDI learn | [joakimeriksson/fm1-emu](https://github.com/joakimeriksson/fm1-emu) |
