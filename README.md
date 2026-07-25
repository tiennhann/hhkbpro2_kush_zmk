# KUSH HHKB Pro 2 — ZMK keymap

Custom ZMK config for the [KUSH HHKB Pro 2](https://github.com/CMMS-Freather/KUSH-HHKB-PRO-2-ZMK) (E73-2G4M08S1C / nRF52840).

Same workflow as the Cornix and Go60 configs: edit the keymap, push, download the UF2 from GitHub Actions.

## Keymap

![HHKB Pro 2 keymap](keymap-drawer/hhkb_pro2.svg)

Diagrams regenerate automatically via the **Draw keymap** workflow when you change `config/hhkb_pro2.keymap`.

## Layers

| Layer | How to reach | What it does |
|-------|--------------|--------------|
| **Base** | default | HHKB layout + positional home-row mods on `ASDF` / `JKL;` |
| **Symbol** | hold **Left Cmd** (LGUI) | F-keys on number row, `!@#$…` on Q-row, numbers on home row |
| **Nav** | hold **Fn** | HHKB arrow diamond + vim `hjkl` + macOS tab/browser/select helpers |
| **Magic** | hold **Esc** | BT profiles 0–4, USB/BLE toggle, bootloader / reset |

Home-row mods (hold):

- `A` Ctrl · `S` Alt · `D` Gui · `F` Shift
- `J` Shift · `K` Gui · `L` Alt · `;` Ctrl

BT on Magic: **tap** number row `1`–`5` to select profile 0–4; **double-tap** to clear that bond and re-pair.

## Edit the keymap

Main files:

- [`config/hhkb_pro2.keymap`](config/hhkb_pro2.keymap) — layers / behaviors
- [`config/hhkb_pro2.conf`](config/hhkb_pro2.conf) — Kconfig overrides
- [`build.yaml`](build.yaml) — CI build matrix (`e73_pro2` + `hhkb_pro2`)

Board, shield, and HHKB kscan driver are vendored from KUSH under `config/boards`, `config/dts`, and `config/zephyr`.

## Build (GitHub Actions)

1. Push to GitHub (or run **Actions → Build ZMK firmware → Run workflow**).
2. Open the workflow run → **Artifacts**.
3. Download `hhkb_pro2` (contains `zmk.uf2`).
4. Double-tap reset to enter the bootloader, then drag the UF2 onto the drive.

There is also a `settings_reset` artifact if you need to clear BLE bonds / settings.

## Build locally

```sh
west init -l config
west update
west build -s zmk/app -p -b e73_pro2 -- \
    -DSHIELD=hhkb_pro2 \
    -DZMK_CONFIG=$PWD/config
```

UF2 output: `build/zephyr/zmk.uf2`

## Credits

- Hardware / board definition: [CMMS-Freather/KUSH-HHKB-PRO-2-ZMK](https://github.com/CMMS-Freather/KUSH-HHKB-PRO-2-ZMK)
- Upstream HHKB ZMK work: [kanru/hhkb-zmk](https://github.com/kanru/hhkb-zmk)
- Firmware: [ZMK](https://zmk.dev)
