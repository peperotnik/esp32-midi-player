# ESP32 MIDI Player

[![CI](https://github.com/peperotnik/esp32-midi-player/actions/workflows/ci.yml/badge.svg)](https://github.com/peperotnik/esp32-midi-player/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small music player for the ESP32-C3. Songs are stored as note tables in
flash and played by an 8-voice software synth through a buzzer. A 128x64 OLED
shows the track info and an animation that reacts to the audio. Three buttons
control volume and track selection.

It runs in the [Wokwi](https://wokwi.com) simulator and on real hardware.

## Features

- 8-voice synth at 8 kHz: per-part envelopes, three drum sounds, low-pass
  filter, echo.
- Audio goes out as PWM on one pin (LEDC, 39 kHz carrier, 10-bit duty),
  updated from a hardware timer interrupt.
- 5 built-in songs.
- OLED shows title, artist, progress and volume, plus 40+ animations (equalizer,
  oscilloscope, starfield, Pong, fireworks, ...) driven by the audio signal.
- Volume 0-10, next/previous track, pause.

## Hardware

- ESP32-C3 DevKitM-1
- SSD1306 128x64 OLED (I2C, address 0x3C)
- 3 push buttons (to GND, internal pull-ups)
- Passive buzzer

| Signal      | GPIO | Connected to          |
| ----------- | ---- | --------------------- |
| Audio (PWM) | 3    | Buzzer (other pin GND) |
| VOL +       | 4    | Button to GND         |
| VOL -       | 5    | Button to GND         |
| PLAY / NEXT | 6    | Button to GND         |
| I2C SDA     | 8    | OLED SDA              |
| I2C SCL     | 9    | OLED SCL              |

OLED VCC goes to 3V3 and GND to GND. [`diagram.json`](diagram.json) has the
exact wiring.

```mermaid
flowchart LR
    BTN["Buttons<br/>VOL+ / VOL- / PLAY"] -->|GPIO| MCU
    MCU["ESP32-C3<br/>RISC-V, 160 MHz<br/>8 kHz synth<br/>39 kHz PWM"] -->|I2C| OLED["OLED SSD1306<br/>128x64, 3.3V"]
    MCU -->|GPIO 3 PWM| RC["RC Filter<br/>1 kΩ, 10 nF"]
    RC --> AMP["PAM8403<br/>Class-D, 3W BTL"]
    MCU -->|5V + 470 µF| AMP
    AMP --> SPK["Speaker<br/>4 Ω, 3W"]
```
*For Wokwi or a minimal build, a passive buzzer can be connected directly to GPIO 3 and GND instead of the RC filter and PAM8403.*

<img src="docs/prototype.jpg" alt="Breadboard prototype" width="480" />
(sorry for breadboard ＞﹏＜)

## Controls

| Input                    | Action             |
| ------------------------ | ------------------ |
| VOL + / VOL -            | Volume up / down   |
| PLAY, single click       | Next song          |
| PLAY, double click       | Previous song      |
| PLAY, hold for ~0.6 s    | Pause / resume     |

## Songs

| Title           | Artist          | BPM |
| --------------- | --------------- | --- |
| Blinding Lights | The Weeknd      | 169 |
| LOVESTORY       | Bladee & Ecco2k | 92  |
| Be Nice 2 Me    | Bladee          | 139 |
| Into Dust       | Bladee          | 126 |
| So What         | Bladee & Ecco2k | 252 |

The note tables are short transcriptions of these tracks. The songs belong to
their rights holders; the MIT license covers the code only. If you hold the
rights to one of them and want it removed, open an issue.

## Libraries

- [U8g2](https://github.com/olikraus/u8g2) for the OLED
- `Wire` (ships with the ESP32 core)

The sketch needs arduino-esp32 core 3.x (it uses `timerBegin(freq)`,
`timerAlarm` and `ledcAttachChannel`) and includes `hal/ledc_ll.h` from
ESP-IDF.

## Run in Wokwi

Create an ESP32-C3 project on wokwi.com (or open the one linked in
[`wokwi-project.txt`](wokwi-project.txt)), replace `sketch.ino`,
`diagram.json` and `libraries.txt` with the files from this repo, and start
the simulation. Wokwi wants those three files in the project root, so they
stay there.

<img src="docs/wokwi_example.png" alt="Wokwi simulation" width="360" />

Audio in Wokwi will have noticeable crackling and high-pitched noise regardless of volume. This is a simulator artifact caused by browser emulation jitter and un-filtered 39 kHz PWM aliasing - on real hardware with an RC filter (1 kΩ, 10 nF) the output is clean.

## Build and flash

```sh
arduino-cli core update-index
arduino-cli core install esp32:esp32
arduino-cli lib install U8g2

# arduino-cli wants the sketch folder to match the .ino name
mkdir -p build/sketch && cp sketch.ino build/sketch/

arduino-cli compile --fqbn esp32:esp32:esp32c3 build/sketch
arduino-cli upload  --fqbn esp32:esp32:esp32c3 -p <PORT> build/sketch
```

In the Arduino IDE pick "ESP32C3 Dev Module", install U8g2 and ESP32 core
3.x, and open `sketch.ino`.

## Roadmap

- Move song data out of `sketch.ino`
- Script to convert `.mid` files to note tables
- I2S DAC output
- Split the sketch into synth / UI / animations
- Translate the remaining Ukrainian comments
- PlatformIO config

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described
in [SECURITY.md](SECURITY.md).

## Credits

The original Wokwi project is by Черниченко Олександр and Біляк Остап (see
`diagram.json`).

## License

[MIT](LICENSE)
