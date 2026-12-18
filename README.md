# Helmet Bluetooth headset replacement board (BM83)

An open replacement circuit board for the Bluetooth ear-pad headset of a ski helmet.
It was built to repair a headset whose original electronics had died, so that the
ear pads, speakers, microphone and battery did not have to be thrown away.

The board fits the electronics housing of the **POC Obex** communication ear pads
(original board marked `POC-ST-EPH-V5`).

> **Not an official product.** This is a private hobby project. It is not affiliated
> with, endorsed by, or supported by POC, Harman Kardon or Microchip. Brand and
> product names are used only to say what the board is compatible with. All
> trademarks belong to their owners.

## Read this first

- **You build and use this at your own risk.** There is no warranty of any kind (see `LICENSE`).
- The board charges a **lithium polymer battery**. A wrong setting or a soldering
  mistake can damage the battery or start a fire. Do not charge unattended until you
  have checked the charging current yourself.
- Opening and modifying a helmet accessory will void its warranty and may affect
  the approval of the product. Do not modify the protective parts of the helmet.
- The design has been built **once** (revision 1.0). Treat it as a working
  prototype, not as a finished product.

## Status of revision 1.0

Confirmed on the one unit that was built:

- Bluetooth pairing with an Android phone
- Power on / off with the single button
- Both status LEDs
- Battery level shown on the phone

Built in but **not yet checked systematically**: audio quality, microphone level,
charging current, the cold-charging cut-off, and range inside the helmet.
See [Known limitations](#known-limitations).

## What is on the board

| Function | Part |
|---|---|
| Bluetooth audio | Microchip BM83SM1-00AB module (Bluetooth 5.0, A2DP, HFP, multi-link) |
| Charging / data | USB-C socket (USB 2.0), ESD protection |
| Battery | Pads for a single-cell LiPo (the original 3.7 V / 270 mAh cell was reused) |
| Charge protection | 100 kΩ NTC for temperature-dependent charging |
| User interface | One push button, one blue and one red LED |
| Audio | Pads for two 32 Ω speakers (cap-less output) and one electret microphone |

Board: 2 layers, 1.0 mm thick, components on the top side only.

## Repository layout

```
kicad/         KiCad 10 project (schematic, board, project-local symbol and footprint)
fabrication/   Gerber/drill archive, BOM and placement file in JLCPCB format
```

No files from Microchip (firmware, tools) are included. Download them from
Microchip yourself, see below.

## Ordering the board

The fabrication files were used as-is for an order at JLCPCB (5 boards, assembled).
Other manufacturers will work, the file formats may need adapting.

- Upload `fabrication/gerber_JLCPCB.zip`: 2 layers, **1.0 mm**, lead-free HASL or ENIG.
- Assembly: top side, with `BOM_JLCPCB.csv` and `CPL_JLCPCB.csv`.
- In the parts list, make sure the USB-C socket **J1** is selected. It was left
  unselected by default.
- Check the placement preview before paying. **U2** (the 6-pin ESD chip) must sit
  with its long side parallel to the USB socket, pin 1 at the small triangle mark.
- The BM83 module is **not** in the BOM. Order `BM83SM1-00AB` separately and solder
  it by hand. Do not buy the `-00TA` / `-00TB` variants, they carry a different firmware.

## Assembly

1. Solder the BM83 module to its edge pads. The two pads underneath the module are
   extra ground pads and stay unsoldered when you use a soldering iron. Do not put
   solder on them, or the module will not sit flat.
2. Leave the solder jumper **TEST** open.
3. Solder the wires. Pad labels are printed on both sides:

   | Pad | Connects to |
   |---|---|
   | M+ / M- | Electret microphone |
   | R+ / R- | Right speaker |
   | L+ / L- | Left speaker |
   | B+ / B- | Battery |

   `L-` and `R-` are the shared speaker return. **Never connect them to `B-` or ground.**
4. Connect the battery **last**, after the module has been configured (next section).

## Configuration and flashing

The module needs a configuration before it does anything useful on this board.
With the factory settings the button and LEDs did not react at all.

### Tools

Download the **IS2083 Turnkey** package from Microchip's BM83 product page.
Version 1.2.0 was used here. It contains:

- `IS208x_Config_GUI_Tool` v1.3.08
- `isUpdate` v3.02
- firmware `MSPKv2_1.03.0008_SPP.hex` and `MSPK2.0_DSP_FW_V1.04.0006.HEX`

### Settings

In the Config GUI Tool: **Load** the default table, **Edit**, keep **Embedded Mode**,
then change only the following.

| Tab | Setting | Value |
|---|---|---|
| Sys. Setup1 | Power Switch Type | MFB Power ON/OFF |
| Sys. Setup2 | Device Name | your choice |
| Sys. Setup2 | Enable Power On Enter Pairing | Enable |
| Sys. Setup2 | Enter Pairing When Power On Link Back Fail | Enable |
| Sys. Setup3 | Auto Power Off Enable | Enable |
| CODEC Setup | CODEC Type | Internal codec |
| CODEC Setup | Speaker Output | Capless Speaker Output |
| CODEC Setup | Digital Mic | Disable |
| PMU Setup | Battery Detection Enable | Enable |
| PMU Setup | Charger Detect | Enable |
| PMU Setup | 3rd and 4th CC Charging Current | 150 mA (for a 270 mAh cell) |
| PMU Setup | Maximum CV Charging Current | 150 mA |
| PMU Setup | Stop Charging Current | 20 mA |
| PMU Setup | Ambient Temperature Charging Detection | Enable |
| PMU Setup | Stop Charging SAR Max | 0x02B0 (0 °C) |
| PMU Setup | Restart Charging SAR Max | 0x0239 |
| PMU Setup | Stop Charging SAR Min | 0x0092 (45 °C) |
| PMU Setup | Restart Charging SAR Min | 0x00A7 |
| PMU Setup | Working Temperature | keep **Disable** |
| Button Setup | Button registers | delete all except `[MFB]` |

Adjust the charging currents to **your** battery. As a rule of thumb, do not exceed
0.5 C. Keep "Working Temperature" disabled, otherwise the headset switches itself
off in the cold.

Finish, press **Save** in the DSP tool that opens, then **Save** as `.HEX` in the main window.

Hint: the mouse wheel changes drop-down values in this tool when the pointer is
over them. Scroll with the scroll bar.

### Flashing over USB

1. Connect the board to a PC with a USB-C cable. No battery is needed for this.
2. In `isUpdate`, **without connecting**: set *image num* to 3, press the **upper**
   Browse button and select the three files: the firmware, the DSP firmware and your
   configuration.
3. Press **Rehex**, choose **BM83 Full Image for general DFU**, enter a file name, Apply.
4. Set *image num* to 1, port **USB HID**, press **Connect**.
5. Upper Browse, select the generated `*_xxxx.HEX` file, press **Update** and wait
   for `End of Write Memory!`.
6. **Restart the module.** Briefly connect the **RST** test pad to the **GND** test
   pad. Unplugging USB is not enough once a battery is attached, and the module
   only reads its configuration at start-up.

Things that cost a lot of time on the first build:

- The lower Browse / Dump buttons read from the module. They are not needed.
- Never select **Prepare: Erase whole flash**.
- The version lines in the log come from the files you loaded, not from the module.
- If the module seems dead after flashing, it has almost certainly not been
  restarted. Use the RST pad.

If USB flashing fails, the pads **TX**, **RX** and **GND** together with the closed
**TEST** jumper allow recovery with a 3.3 V USB-serial adapter (board TX to adapter
RX, board RX to adapter TX).

### Using it

- Hold the button for 3 to 5 seconds: power on / off. The LEDs blink alternately
  in pairing mode.
- Short press: voice assistant, accept / end a call.

## Known limitations

- **Reset pin:** only a 100 nF capacitor is fitted. Microchip's evaluation board
  also has a 4.7 kΩ pull-up to VDD_IO. The prototype works without it.
- **Single button:** play / pause and volume are controlled from the phone.
- **Antenna:** the copper keep-out around the module antenna is a compromise
  dictated by the board outline. Range has not been measured.
- **Microphone bias** uses 1 kΩ / 1 kΩ. The level may need adjusting in the DSP tool.
- **No ESD diode on the button line**, unlike Microchip's reference design.
- **Cold-charging thresholds** follow Microchip's table for the reference thermistor
  circuit. Verify the cut-off yourself before relying on it.
- **Housing:** the USB-C socket overhangs the board edge by about 2.5 mm. The
  opening in the housing had to be widened by roughly 1 mm.
- One module ground pad (56) is not connected on the board.

## Licence

Design files and documentation are released under the MIT licence, see `LICENSE`.

## Credits

Designed by punkaerzte with the help of Claude (Anthropic).
