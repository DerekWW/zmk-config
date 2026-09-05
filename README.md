# Chocofi ZMK Config

ZMK firmware configuration for the [Chocofi](https://github.com/pashutk/chocofi) split keyboard (3x5+3, 36 keys).

## Hardware

- **Keyboard**: Chocofi by pashutk
- **Controllers**: ProMicro NRF52840 (mounted component-side up on both halves)
- **Firmware**: [ZMK](https://zmk.dev)

## nice!view displays

Both halves build with the `nice_view` shield and its status screen. The
keyboard matrix and keymap retain their existing pin assignments.

Hardwire each display according to the labels on the **red TENSTAR controller**:

| Display label | Controller label | Signal |
| --- | --- | --- |
| GND | GND | Ground |
| 3V–5V | VCC | Display power |
| SCLK | 029 | P0.29 / SPI clock |
| SI | 031 | P0.31 / SPI MOSI |
| SCS | 104 | P1.04 / chip select |

Move any existing SCS wire from `006` to `104`. Verify the physical wiring and
power polarity before connecting a display. The reversible keyboard PCB's
OLED socket labels are not a verified wiring guide for this mirrored
controller installation. Disconnect USB and isolate the battery before soldering.

The custom bus is defined in
`config/boards/shields/chocofi/chocofi_nice_view.dtsi`. Do not add
`nice_view_adapter`: its default clock pin `020` is already used by the key
matrix. The display has no MISO connection.

## Layout

Miryoku-style QWERTY layout with home row mods (GACS order) and six layers:

- **Base** — QWERTY with home row mods (GUI, ALT, CTRL, SHIFT)
- **Nav** — Arrow keys, home/end, page up/down, clipboard shortcuts
- **Num** — Number pad and brackets
- **Sym** — Symbols
- **Fun** — Function keys (F1–F12)
- **Media** — Volume, playback, Bluetooth profile selection

## Building

Firmware is built automatically via GitHub Actions on push. Artifacts (`.uf2` files) are available from the Actions tab.

Download the `firmware` artifact from a successful **Build ZMK firmware** run.
Flash `chocofi_left-nice_nano_v2-zmk.uf2` to the left half and
`chocofi_right-nice_nano_v2-zmk.uf2` to the right half, identified with the key
side facing up in typing position. The separate `settings_reset` image is a
recovery utility, not a normal display update.

## Keymap

![Chocofi Keymap](keymap-drawer/chocofi.svg)
