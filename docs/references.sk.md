# Zdroje

[English](references.md) · **Slovenčina**

Dokumenty tretích strán sú tu len ako odkazy, nie kópie: ich licencie nedovoľujú šírenie pod GPL-3.0
ani CERN-OHL-S.

## Datasheety

| Diel | Odkaz |
|---|---|
| PCM5102A (TI), DAC | [laskakit.cz – pcm5102a.pdf](https://www.laskakit.cz/user/related_files/pcm5102a.pdf) |
| PCM1808 (TI), ADC | [laskakit.cz – pcm1808.pdf](https://www.laskakit.cz/user/related_files/pcm1808.pdf) |
| ESP32-P4-WIFI6-Touch-LCD-4.3 | [dokumentácia Waveshare](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-4.3), [schéma a BSP (GitHub)](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-4.3) |

## Návody

| Téma | Odkaz |
|---|---|
| ESP32 + PCM5102 I2S DAC (internetové rádio) | [hackster.io – ESP32 audio project part I](https://www.hackster.io/esikora/esp32-audio-project-part-i-internet-radio-with-i-s-dac-a5515c) |
| zapojenie modulu PCM5102, SCK a mostíky | [blog.himbeer.me – PCM5102 na Raspberry Pi](https://blog.himbeer.me/2018/12/27/how-to-connect-a-pcm5102-i2s-dac-to-your-raspberry-pi/) |
| RGB LED modul KY-016 | [iotguider.in – KY-016](https://iotguider.in/arduino/rgb-3-color-led-module-ky-016-arduino/) |
| fm1buddy: ESP32-S3 doplnok k skutočnému FM-1 (prepínač firmvéru, USB MIDI hub, pravidlá mapovania, clock, arpeggiátor; GPL-3.0-only) | [konsumer/fm1buddy](https://github.com/konsumer/fm1buddy), [stránka](https://konsumer.js.org/fm1buddy/) |
| Big Screen: framebuffer cez USB MIDI SysEx (MIT) | `lib/fm1core/src/bigscreen.h` vo fm1buddy, z [konsumer/foma](https://github.com/konsumer/foma) |
| fm1-dock: jeden firmvér FM-1 so syntezátormi ako modulmi vo flash slotoch (GPL-3.0, na základe Dinghy) | [joakimeriksson/fm1-dock](https://github.com/joakimeriksson/fm1-dock) |
| fm1-emu: emulátor FM-1, spúšťa firmvéry bez úprav (MIT); `crates/fm1-map`: MIDI ovládač ako panel, MIDI learn | [joakimeriksson/fm1-emu](https://github.com/joakimeriksson/fm1-emu) |
