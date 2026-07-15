# Hailey60

A fully custom 60-key ortholinear split keyboard. 5×6 keys per half. Hand-wired. QMK firmware. 3D printed PLA case and keycaps. Everything — firmware, case files, wiring diagram — is open source.

> 📺 A full video build guide is coming soon. This README will be updated with a link when it's available.

---

## Table of Contents

- [Bill of Materials](#bill-of-materials)
- [Printing the Case](#printing-the-case)
- [Generating a Custom Case](#generating-a-custom-case)
- [Wiring](#wiring)
- [Flashing the Firmware](#flashing-the-firmware)
- [Keymap](#keymap)

---

## Bill of Materials

| Item | Quantity | Notes |
|------|----------|-------|
| RP2040-Zero | 2 | One per half |
| Cherry MX compatible switches | 60 | Any MX compatible switch works |
| DUROCK MX Hotswap PCB Sockets | 60 | Amazon listing: "DUROCK MX Hotswap PCB Socket for Mechanical Keyboard Switches" |
| 1N4148 through-hole diodes | 60 | One per switch |
| TRRS jacks (PJ-320A) | 2 | One per half |
| TRRS cable | 1 | Must be TRRS (4-conductor), not TRS |
| USB-C cable | 1 | For connecting the left half to your computer |
| 20 AWG solid core copper wire | ~1m | Used for columns |
| 22 AWG insulated hookup wire | ~1m | Used for microcontroller connections |
| Kapton tape | 1 roll | For insulating column wires |
| PLA filament | ~54m (~160g) | ~27m per half, plate + body |
| Keycap filament | varies | Any color PLA, one model printed 60 times |
| Soldering iron + solder | — | |
| Wire cutters + strippers | — | |

---

## Printing the Case

Each half consists of two parts: the **plate** and the **body**.

- The **plate** holds the switches and all the wiring. Everything electrical attaches to the plate.
- The **body** is a housing for the plate. Because all wiring is on the plate, the body can be swapped out at any time without touching the electronics.

### Print Settings

| Setting | Value |
|---------|-------|
| Material | PLA |
| Layer height | 0.12mm |
| Infill | 15% |
| Supports | None |

I used Orcaslicer and found the default settings to work great, although setting the bottom shell layers to 5 was helpful with filaments that struggle a bit with layer adhesion.

### Important: Print the plate upside down

Flip the plate upside down (180 degrees on the y-axis) and it will not need any supports. If you do not flip it, you will need to enable supports.

The body prints in its natural orientation with the 10-degree tilt already built in.

3MF files for both parts are in the [case/](./case) directory.

---

## Generating a Custom Case

If you want to use a differently sized microcontroller/TRRS, you’d like to change the wedge angle, or you’d like to add an engraving to your case, you can generate a custom one yourself from [this repo](https://github.com/mazjap/SwiftCAD).

Unfortunately, Cadova only supports macOS, so you will need a Mac or a hackintosh.

### Prerequisites

- macOS 14+
- Swift 5.9+

### Setup

```bash
git clone https://github.com/mazjap/SwiftCad
cd SwiftCAD/
swift package resolve
```

### Customization

Open `Sources/main.swift`. The top of the file exposes the parameters you are most likely to want to change:

```swift
await Model("hailey60_plate") {
    Hailey60KeyboardPlate(
        microcontrollerDimensions: .myRp2040, // Replace this with your microcontroller's dimensions
        trrsDimensions: .mine // Replace this with your custom TRRS dimensions, if needed
    )
}

await Model("hailey60_case") {
    Hailey60KeyboardCase(
        microcontrollerDimensions: .myRp2040, // Replace this with your microcontroller's dimensions
        trrsDimensions: .mine, // Replace this with your custom TRRS dimensions, if needed
//        wedgeAngle: .degrees(10), // Replace this with the wedge angle you would like to use
//        engraving: "Hailey60", // Replace this with the engraving text you would like to use
//        inverted: false // Use this to get right half components, if you have an engraving
    )
}
```

Adjust these values, then generate the output files:

```bash
swift run SwiftCad
```

The generated 3MF files will open automatically in Finder.

---

## Wiring

> 📺 A detailed video walkthrough of the wiring process is coming soon.

The Hailey60 uses a COL2ROW matrix. Work with the plate upside down throughout — switches face down, sockets face up. Refer to diagram.txt for the full pin mapping.

> ⚠️ Do not mirror the pin assignments between halves. The row and column GPIO pins are the same on both halves — GP29 is always a row pin and GP2 is always a column pin regardless of which half you're wiring. What changes is the physical position of the microcontroller relative to the keys, not the pin mapping. Refer to diagram.txt for both halves explicitly rather than mirroring what you did on the first half.

![](./images/wiring.jpg)

### Overview

**Step 1: Solder insulated wires to the microcontroller**

Before touching the plate, solder a colored insulated wire to each row and column GPIO pin on the RP2040-Zero, as well as GND, 3v3, TX, and RX. The other ends won't be connected to anything yet. Using different colors per wire here will save you confusion later.

**Step 2: Wire the rows**

Rows are wired using 1N4148 diodes chained directly from switch to switch. There is no separate row wire.

- Trim the anode leg (the side without the black stripe) of each diode very short
- Solder the anode to one pin of the hotswap socket
- Bend the cathode leg into an L-shape
- Solder the cathode of each diode directly to the bent cathode leg of the next diode in the row, chaining them together
- The last diode in each row will be connected to the microcontroller in a later step

```
COL2ROW diode orientation — cathode (black stripe) points away from the current switch:

┌──────┐  ┌──────┐
|switch|  |switch|
|      |  |      |
└─────|┘  └─────|┘
      =         = <- diode
      └---------┴------------...
Only connect cathode sides together!!

          anode    cathode
switch pin --┤   ▮├-------- next switch 
```

**Step 3: Kapton tape over the rows**

Once all rows are done, lay strips of Kapton tape over them. This insulates the rows from the column wires that will sit on top.

**Step 4: Route the microcontroller wires**

Before soldering the columns, route the loose ends of your microcontroller wires into roughly the correct position. The wires connecting to columns should run underneath where the column wire will sit — there is just enough vertical clearance in the case body for the column wire to sit flat on top of the socket pin, so nothing can go above the column wire layer.

**Step 5: Wire the columns**

Columns are 20 AWG solid core copper wire running vertically through one pin of each hotswap socket in a column.

- Choose one pin of the socket consistently across the entire column — which pin you use doesn't matter, but every socket in a column must use the same side
- On the left half, the inner (right-side-up left) pin was used; on the right half, the opposite pin was used — pick whichever leaves the most clearance vertically
- Solder the wire to each socket pin down the column

**Step 6: Connect microcontroller wires to rows and columns**

Solder the loose ends of the insulated microcontroller wires to their respective targets — column wires and the final diode output of each row. Refer to [diagram.txt](./diagram.txt) for which GPIO pin maps to which row and column.

**Step 7 — Install the TRRS jack and finalize**

Solder the TRRS jack into its cutout. Wire TX and RX from the RP2040-Zero to the TRRS jack per the diagram. TX and RX are intentionally swapped between the two halves for full-duplex UART.

---

## Flashing the Firmware

### 1. Set up QMK

Follow the [QMK setup guide](https://docs.qmk.fm/#/newbs_getting_started) for your platform:

- **macOS**: Install via Homebrew — `brew install qmk/qmk/qmk`, then `qmk setup`
- **Linux**: `python3 -m pip install --user qmk`, then `qmk setup`
- **Windows**: Use [QMK MSYS](https://msys.qmk.fm/) — download and run the installer, then run `qmk setup` inside it

### 2. Add the Hailey60 firmware

Copy the `firmware/` folder into your QMK keyboards directory:

```bash
cp -r firmware/ ~/qmk_firmware/keyboards/hailey60
```

> I am working on getting Hailey60 integrated into QMK officially. For now, this is the workaround.

### 3. Flash each half

Put each RP2040-Zero into bootloader mode by holding the BOOT button while connecting it via USB/pressing the RESET button. It will appear as a USB drive.

Flash the **left half**:
```bash
qmk flash -kb mazjap/hailey60 -km default -bl uf2-split-left
```

Flash the **right half**:
```bash
qmk flash -kb mazjap/hailey60 -km default -bl uf2-split-right
```

The side flag (`uf2-split-left` / `uf2-split-right`) writes the handedness to EEPROM. Each half only needs to be flashed once unless you update the firmware.

---

## Keymap

The default keymap has two layers.

### Layer 0 — Base

![](./images/layer_0.jpg)

### Layer 1 — Function / Numpad (hold MO1)

![](./images/layer_1.jpg)

The keymap can be edited in `firmware/mazjap/hailey60/keymaps/default/keymap.json` and imported directly into [QMK Configurator](https://config.qmk.fm) if you prefer a visual editor.

---

## License

MIT. See [LICENSE](./LICENSE) for details.
