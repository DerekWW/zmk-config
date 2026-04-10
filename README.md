# Chocofi ZMK Config

ZMK firmware configuration for the [Chocofi](https://github.com/pashutk/chocofi) split keyboard (3x5+3, 36 keys).

## Hardware

- **Keyboard**: Chocofi by pashutk
- **Controllers**: ProMicro NRF52840 (mounted component-side up on both halves)
- **Firmware**: [ZMK](https://zmk.dev)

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

## Keymap

![Chocofi Keymap](keymap-drawer/chocofi.svg)
