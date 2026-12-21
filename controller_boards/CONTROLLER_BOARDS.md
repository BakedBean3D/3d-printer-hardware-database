# Controller Board Mounting Dimensions

**Generated** from the per-manufacturer `*.yaml` in this directory — do not hand-edit; run `python controller_boards/gen.py`. The YAML files are the source of truth.

- **Total boards:** 107
- **Confidence:** 70 high · 26 medium · 11 low
- **Aggregate for code:** `controller_boards.json`
- **License:** data under ODbL-1.0 (database) + DbCL-1.0 (contents), © BakedBean3D. See [`DATA_LICENSE.md`](../DATA_LICENSE.md).

## Conventions

- `pcb_length_mm` = X (longer edge); `pcb_width_mm` = Y (shorter edge).
- `mount_pitch_x/y_mm` = center-to-center hole spacing.
- `mount_holes_xy` (where present) = each hole `[x,y]` from the PCB **bottom-left corner** unless the entry's `notes` say a drawing datum is used — always read the note.
- `mount_hole_dia_mm` is usually inferred from the screw size (M3→3.2) — vendor SIZE drawings rarely annotate the bore. Treat as nominal clearance.
- `null` = genuinely unknown; **never** assume 0. `pcb_thickness_mm` defaults to 1.6 where unstated.
- **Confidence:** `high` = from vendor/community CAD (KiCad/STEP/dimensioned drawing); `medium` = outline firm, hole pitch inferred; `low` = not authoritatively found — **measure before cutting.**

## All boards

| Board | Mfr | Cat | Mounts on | PCB L×W (mm) | Thk | Screw | Pattern | Pitch X×Y | Holes | Conf |
|---|---|---|---|---|---|---|---|---|---|---|
| Adafruit MAX31865 PT100/PT1000 RTD amplifier (PID 3328/3648) | Adafruit | thermocouple_amp | bay | 24.38×22.86 | 1.6 | M2.5 | 2-hole | 22.86×— | 2 | high |
| BTT ADXL345 V2.0 (USB-C, onboard RP2040) | BigTreeTech | accelerometer | toolhead | 28.25×15.5 | 1.6 | M3 | 2-hole | 15.5×— | 2 | high |
| BTT MAX31865 V2.0 PT100/PT1000 RTD amplifier | BigTreeTech | thermocouple_amp | bay | 20.32×15.24 | 1.6 | — | none | 15.24×2.54 | 0 | high |
| BTT Pi V1.2 | BigTreeTech | sbc | bay | 85.01×56.01 | 1.64 | M2.5 | 4-hole | — | 4 | medium |
| BTT Relay V1.2 module | BigTreeTech | relay | bay | 80.32×36.19 | 1.6 | M3 | rectangular | 74.17×29.21 | 4 | high |
| BTT S2DW V1.0 (LIS2DW, USB-C) | BigTreeTech | accelerometer | toolhead | 28.25×15.5 | 1.6 | M3 | 2-hole | 15.5×— | 2 | high |
| BTT Smart Filament Sensor (SFS) V1.0 | BigTreeTech | sensor | frame | 75.0×30.0 | — | M3 | rectangular | 56.75×20.35 | 4 | high |
| BTT Smart Filament Sensor (SFS) V2.0 | BigTreeTech | sensor | frame | 53.1×27.3 | — | M3 | L-shaped | 24.7×12.4 | 3 | high |
| BTT TMC5160T Plus V1.0 external high-power stepper driver | BigTreeTech | driver_module | bay | 50.0×50.0 | 1.6 | M3 | rectangular | 42.0×42.0 | 4 | high |
| CB1 | BigTreeTech | sbc | bay | 55.0×40.0 | 1.6 | M2.5 | rectangular | 48.0×33.0 | 4 | medium |
| CB2 | BigTreeTech | sbc | bay | 55.0×40.0 | 1.6 | M2.5 | rectangular | 48.0×33.0 | 4 | medium |
| EBB SB2209 CAN V1.0 | BigTreeTech | toolhead_can | toolhead | 68.54×42.45 | 1.6 | M3 | linear | 12.78×12.03 | 2 | high |
| EBB SB2209 CAN V1.0 (RP2040) | BigTreeTech | toolhead_can | toolhead | 68.54×42.45 | — | M3 | linear | 12.78×12.02 | 2 | high |
| EBB SB2240 CAN V1.0 | BigTreeTech | toolhead_can | toolhead | 68.54×42.45 | 1.6 | M3 | linear | 12.78×12.02 | 2 | high |
| EBB36 CAN V1.x | BigTreeTech | toolhead_can | toolhead | 51.4×37.0 | 1.6 | M3 | linear | 43.85×— | 2 | medium |
| EBB42 CAN V1.x | BigTreeTech | toolhead_can | toolhead | 40.0×40.0 | 1.6 | M3 | rectangular | 31.0×31.0 | 4 | high |
| KNOMI | BigTreeTech | accessory | toolhead | 37.86×34.53 | 1.6 | — | other | — | 0 | high |
| KNOMI 2 | BigTreeTech | accessory | toolhead | 41.12×38.48 | 1.6 | — | other | — | 0 | high |
| Kraken (V1.0/V1.1) | BigTreeTech | mainboard | bay | 200.0×113.0 | 1.6 | M3 | rectangular | 193.0×106.03 | 4 | medium |
| Manta E3EZ | BigTreeTech | mainboard | bay | 120.0×90.8 | 1.6 | M3 | other | — | 4 | high |
| Manta M4P | BigTreeTech | mainboard | bay | 160.0×95.0 | 1.6 | M3 | other | 97.0×84.2 | 4 | medium |
| Manta M5P | BigTreeTech | mainboard | bay | 137.39×95.0 | 1.6 | M3 | other | — | 4 | high |
| Manta M8P V1.1 | BigTreeTech | mainboard | bay | 169.93×102.74 | 1.6 | M3 | other | — | 4 | high |
| Manta M8P V2.0 | BigTreeTech | mainboard | bay | 169.93×102.74 | 1.6 | M3 | other | — | 4 | high |
| Octopus Max EZ V1.0 | BigTreeTech | mainboard | bay | 160.0×100.0 | 1.6 | M3 | rectangular | 150.0×90.0 | 4 | high |
| Octopus Pro V1.x (V1.0/V1.1) | BigTreeTech | mainboard | bay | 160.0×100.0 | 1.6 | M3 | rectangular | 150.0×90.0 | 4 | high |
| Octopus V1.1 | BigTreeTech | mainboard | bay | 160.0×100.0 | 1.6 | M3 | rectangular | 150.0×90.0 | 4 | high |
| SKR 3 | BigTreeTech | mainboard | bay | 109.67×84.3 | 1.6 | M3 | rectangular | 101.85×76.3 | 4 | high |
| SKR 3 EZ | BigTreeTech | mainboard | bay | 109.67×84.3 | 1.6 | M3 | rectangular | 101.85×76.3 | 4 | high |
| SKR Mini E3 V3 | BigTreeTech | mainboard | bay | 103.75×70.25 | 1.6 | M3 | other | — | 6 | medium |
| SKR Pico | BigTreeTech | mainboard | bay | 85.0×56.0 | 1.6 | M2.5 | rectangular | 58.0×49.0 | 4 | high |
| SKRat V1.0 | BigTreeTech | mainboard | bay | 109.67×84.3 | 1.6 | M3 | rectangular | 101.35×76.1 | 4 | high |
| U2C V2 (V2.0/V2.1) | BigTreeTech | usb_can_bridge | bay | 85.45×25.35 | 1.6 | M3 | rectangular | —×19.23 | 4 | medium |
| U2C V3 | BigTreeTech | usb_can_bridge | bay | — | — | — | — | — | — | low |
| Duet 2 WiFi / Ethernet | Duet3D | mainboard | bay | 123.0×100.0 | 1.6 | M4 | rectangular | 115.0×92.0 | 4 | high |
| Duet 3 Mainboard 6HC | Duet3D | mainboard | bay | 140.0×134.0 | 1.6 | M4 | rectangular | 130.0×124.0 | 4 | high |
| Duet 3 Mainboard 6XD | Duet3D | mainboard | bay | 140.0×115.0 | 1.6 | M4 | rectangular | 130.0×105.0 | 4 | high |
| Duet 3 Mini 5+ | Duet3D | mainboard | bay | 123.0×100.0 | 1.6 | M4 | rectangular | 115.0×92.0 | 4 | high |
| Duet 3 Toolboard 1LC | Duet3D | toolhead_can | toolhead | 54.0×47.0 | 1.6 | M3 | rectangular | 34.0×34.0 | 4 | high |
| Duet3D PT100 temperature daughterboard v1.1 | Duet3D | thermocouple_amp | bay | 31.74×26.16 | 1.6 | — | 2-hole | 5.08×— | 2 | high |
| Fotek SSR-25DA solid state relay (SSR-DA series body) | Fotek | ssr | bay | 57.4×44.8 | 28.0 | M4 | 2-hole | 47.6×— | 2 | medium |
| Catalyst V2.0 | Fysetc | mainboard | bay | 107.23×133.75 | 1.6 | M3 | rectangular | — | 4 | medium |
| Cheetah V2.0 | Fysetc | mainboard | bay | 101.5×72.0 | 1.6 | M3 | rectangular | — | 4 | medium |
| Cheetah V3.0 | Fysetc | mainboard | bay | 101.4×73.41 | 1.6 | M3 | other | — | 5 | high |
| ERB (Enraged Rabbit Burrow Board) | Fysetc | toolhead_can | frame | 91.0×35.0 | 1.6 | M3 | other | — | — | medium |
| Mini12864 Panel (RGB) V2.1 | Fysetc | accessory | housed | 104.99×47.0 | 1.6 | M3 | rectangular | 93.0×41.0 | 4 | high |
| S6 V1.2 | Fysetc | mainboard | bay | 117.0×87.0 | 1.6 | M3 | rectangular | — | — | medium |
| SB CAN Toolhead (V1.1 / V1.3) | Fysetc | toolhead_can | toolhead | 47.32×39.03 | 1.6 | M3 | linear | 11.98×12.77 | 2 | high |
| Spider King V1.0 | Fysetc | mainboard | bay | 177.0×108.0 | 1.6 | M3 | rectangular | — | — | medium |
| Spider Pro V1.2 | Fysetc | mainboard | bay | 179.0×109.0 | 1.6 | M3 | rectangular | 92.0×92.0 | 4 | high |
| Spider V1.x | Fysetc | mainboard | bay | 155.35×76.47 | 1.6 | M3 | rectangular | 142.27×69.47 | 4 | high |
| Spider V2.2 | Fysetc | mainboard | bay | 155.35×76.47 | 1.6 | M3 | rectangular | 142.27×69.47 | 4 | high |
| Spider V3 (V3.0) | Fysetc | mainboard | bay | 155.35×76.47 | 1.6 | M3 | rectangular | 142.27×69.47 | 4 | high |
| Spider V3.0 H7 | Fysetc | mainboard | bay | 155.3×76.5 | 1.6 | M3 | rectangular | — | 4 | medium |
| UCAN V1.0 | Fysetc | usb_can_bridge | bay | 55.0×15.93 | 1.6 | M3 | rectangular | 30.56×12.88 | 4 | high |
| 3D printer heatbed MOSFET power module (25A) | Generic/various | mosfet | bay | 60.0×50.0 | 1.6 | M3 | rectangular | — | 4 | medium |
| GY-291 ADXL345 accelerometer breakout | Generic/various | accelerometer | toolhead | 20.4×15.8 | 1.6 | M3 | 2-hole | 15.0×— | 2 | medium |
| LM2596 adjustable buck converter module | Generic/various | buck_converter | bay | 43.2×21.0 | 1.6 | M3 | 2-hole | — | 2 | medium |
| Mini-360 DC-DC buck converter module | Generic/various | buck_converter | bay | 22.0×17.0 | 1.6 | — | none | — | 0 | medium |
| TMC2208 StepStick driver module | Generic/various | driver_module | bay | 20.32×15.24 | 1.6 | — | none | 15.24×2.54 | 0 | high |
| TMC5160 plug-in StepStick driver module | Generic/various (FYSETC, BTT plug-in) | driver_module | bay | 20.32×15.24 | 1.6 | — | none | 15.24×2.54 | 0 | medium |
| 1-channel 5V relay module | Generic/various (SONGLE SRD-05VDC-SL-C) | relay | bay | 50.0×26.0 | 1.6 | M3 | 2-hole | — | 2 | low |
| 2-channel 5V relay module | Generic/various (SONGLE SRD-05VDC-SL-C) | relay | bay | 50.5×38.5 | 1.6 | M3 | rectangular | — | 4 | low |
| 4-channel 5V relay module | Generic/various (SONGLE SRD-05VDC-SL-C) | relay | bay | 71.0×45.0 | 1.6 | M3 | rectangular | 66.7×40.0 | 4 | medium |
| TMC2209 StepStick / SilentStepStick driver module | Generic/various (Watterott SilentStepStick, BTT, FYSETC, etc.) | driver_module | bay | 20.32×15.24 | 1.6 | — | none | 15.24×2.54 | 0 | high |
| HartK Stealthburner Toolhead PCB (2-piece main, rev 4) | HartK | accessory | toolhead | 47.3×39.38 | — | M3 | 2-hole | 11.98×12.77 | 2 | high |
| Daylight on a Matchstick (LED bar, V0) | HartK / VoronDesign | accessory | frame | 158.0×11.0 | 1.6 | M3 | 2-hole | 98.9×— | 2 | high |
| Daylight on a Stick (LED bar) | HartK / VoronDesign | accessory | frame | 270.0×11.0 | 1.6 | M3 | 2-hole | 197.82×— | 2 | high |
| Hall Effect XY Endstop | HartK / VoronDesign | sensor | housed | 56.0×20.0 | 1.6 | M3 | 2-hole | 39.25×— | 2 | high |
| Microswitch XY Endstop | HartK / VoronDesign | sensor | housed | 51.5×16.6 | 1.6 | M4 | 2-hole | 33.5×— | 2 | high |
| PT100 Stick (thermocouple amp) | HartK / VoronDesign | thermocouple_amp | bay | 15.24×20.32 | 1.6 | — | none | — | 0 | high |
| V0 Umbilical Toolhead PCB | HartK / VoronDesign | toolhead_can | toolhead | 49.04×23.13 | 1.6 | M3 | 2-hole | 43.84×— | 2 | high |
| Voron Klipper Board (Taco Raven) | HartK / VoronDesign | mainboard | bay | 120.0×113.0 | 1.6 | M3 | other | 110.0×— | 4 | high |
| Huvud (original) | Huvud | toolhead_can | toolhead | 48.0×45.0 | 1.6 | M3 | rectangular | 37.0×40.0 | 4 | high |
| HuvudTiny | Huvud | toolhead_can | toolhead | 42.0×42.0 | 1.6 | M3 | rectangular | 31.0×31.0 | 4 | high |
| AFC-Lite (Box Turtle controller) | Isik's Tech | ercf | frame | 100.0×60.0 | 1.6 | M3 | rectangular | 92.0×52.0 | 4 | high |
| LDO Leviathan (V1.2/V1.3) | LDO Motors | mainboard | bay | 170.0×100.0 | 1.6 | M3 | rectangular | 160.0×90.0 | 4 | high |
| LDO Nitehawk-36 | LDO Motors | toolhead_can | toolhead | — | 1.6 | M3 | other | 43.84×— | — | low |
| LDO Nitehawk-SB | LDO Motors | toolhead_can | toolhead | 47.5×39.62 | 1.6 | M3 | linear | 12.1×12.69 | 2 | high |
| MKS CANable V2.0 | Makerbase | usb_can_bridge | bay | 45.0×16.2 | 1.6 | M2 | rectangular | 34.7×12.6 | 4 | high |
| MKS Monster8 V2.0 | Makerbase | mainboard | bay | 160.0×90.0 | 1.6 | M3 | rectangular | 152.0×82.0 | 4 | medium |
| MKS Robin Nano V3.x | Makerbase | mainboard | bay | 110.0×84.0 | 1.6 | M3 | rectangular | 102.0×76.5 | 4 | high |
| MKS SKIPR V1.0 | Makerbase | mainboard | bay | 160.0×100.0 | 1.6 | M3 | rectangular | 152.0×92.0 | 4 | high |
| MKS THR42 V1.0 | Makerbase | toolhead_can | toolhead | 42.0×42.0 | 1.6 | M3 | rectangular | 31.0×31.0 | 4 | high |
| FLY-CDY (and Fly Gemini family) | Mellow | mainboard | bay | — | 1.6 | M3 | rectangular | — | — | low |
| FLY-RRF-E3 | Mellow | mainboard | bay | 100.838×70.358 | 1.6 | M3 | other | — | 4 | medium |
| Fly Gemini V2/V3 (formerly Fly-CDY) | Mellow | mainboard | bay | — | 1.6 | M3 | rectangular | 143.0×78.0 | 4 | low |
| Fly Super8 | Mellow | mainboard | bay | 155.58×109.68 | 1.6 | M3 | rectangular | 149.38×103.45 | 4 | high |
| Fly-D5 | Mellow | mainboard | bay | — | 1.6 | M3 | rectangular | — | — | low |
| Fly-RRF-36 | Mellow | toolhead_can | toolhead | — | 1.6 | M3 | rectangular | — | — | low |
| Fly-SB2040 V2 | Mellow | toolhead_can | toolhead | 47.05×40.07 | 1.6 | M3 | 2-hole | — | 2 | high |
| Fly-SHT36 (v1) | Mellow | toolhead_can | toolhead | 51.27×36.26 | 1.6 | M3 | linear | 43.84×— | 2 | high |
| Fly-SHT36 v2.0 | Mellow | toolhead_can | toolhead | 51.27×45.67 | 1.6 | M3 | linear | 43.84×— | 2 | high |
| Fly-SHT42 | Mellow | toolhead_can | toolhead | 42.0×42.0 | 1.6 | M3 | rectangular | 31.0×31.0 | 4 | high |
| Fly-UTOC (UTOC-1 / UTOC-3) | Mellow | usb_can_bridge | bay | 85.45×19.23 | 1.6 | M2 | rectangular | 79.33×— | 4 | low |
| Omron G3NA-210B solid state relay (G3NA-205B to 225B body) | Omron | ssr | bay | 58.0×43.0 | 27.0 | M4 | 2-hole | 47.5×— | 2 | medium |
| Omron G3NB-220B-1 solid state relay (G3NB-205B to 225B body) | Omron | ssr | bay | 58.0×43.0 | 27.0 | M4 | 2-hole | 47.5×— | 2 | medium |
| Raspberry Pi 3 Model B+ | Raspberry Pi | sbc | bay | 85.0×56.0 | 1.6 | M2.5 | rectangular | 58.0×49.0 | 4 | high |
| Raspberry Pi 4 Model B | Raspberry Pi | sbc | bay | 85.0×56.0 | 1.6 | M2.5 | rectangular | 58.0×49.0 | 4 | high |
| Raspberry Pi 5 | Raspberry Pi | sbc | bay | 85.0×56.0 | 1.6 | M2.5 | rectangular | 58.0×49.0 | 4 | high |
| Sabrent HB-UMP3 4-port USB 3.0 hub with individual power switches | Sabrent | usb_hub | bay | 87.4×37.6 | 15.7 | — | none | — | — | medium |
| Slice Engineering PT1000/PT100 RTD amplifier (does not exist as a PCB) | Slice Engineering | thermocouple_amp | bay | — | — | — | other | — | 0 | low |
| ERCF EASY-BRD | Tircown | ercf | housed | 90.8×35.56 | 1.6 | M3 | L-shaped | — | 3 | high |
| Stealthburner Neopixel LED (Mini Button PCB) | VoronDesign | accessory | toolhead | — | 1.6 | none | none | — | 0 | low |
| ESP32 WLED Hub | bartlammers | accessory | bay | 70.0×60.0 | 1.6 | M3 | rectangular | 60.0×50.0 | 4 | high |
| Binky ERCF Encoder | mneuhaus | sensor | housed | 34.0×10.0 | — | M2 | other | — | 1 | high |
| Klipper Expander (STM32) | timmit99 | expander | bay | 100.0×24.0 | 1.6 | M3 | linear | 92.0×— | 2 | high |

## Adafruit

### Adafruit MAX31865 PT100/PT1000 RTD amplifier (PID 3328/3648)  ·  `adafruit_max31865`

- **Category:** thermocouple_amp · **Mounts on:** bay · **Confidence:** high · **Source file:** `modules.yaml`
- **PCB:** 24.38 × 22.86 mm, 1.6 mm thick
- **Mounting:** 2× M2.5 (Ø2.54), 2-hole, pitch 22.86×— mm
  - holes (x,y mm): [[1.27, 2.54], [24.13, 2.54]]
- **Clearance:** standoff — mm, top component 3.0 mm
- **Connectors:** Two 2-pin 3.5 mm screw terminals (RTD); 9-pin 0.1in breakout header (VIN/3V3/GND/CLK/SDO/SDI/CS/RDY).
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (2.54 mm, per holes_xy), a collinear 2-hole pattern, so a y-pitch does not exist. Confidence high — Tier-1 (vendor CAD/drawing). Outline and Ø2.54 holes from Adafruit fab print p.30 (high). Screw size medium: Adafruit/distributor text inconsistent (M2.5 vs M3); physical bore = 2.54 mm => M2.5. PT1000 sibling 3648 is the identical PCB. Mounting: Two mounting tabs at the screw-terminal end. PCB body 24.38 x 22.86 mm; OVERALL incl. tabs 27.94 x 25.4 mm. Decide whether your mount uses the body or the tabbed outline. Holes Ø2.54 mm = M2.5, NOT M3. Source: https://cdn-learn.adafruit.com/downloads/pdf/adafruit-max31865-rtd-pt100-amplifier.pdf
- src: https://cdn-learn.adafruit.com/downloads/pdf/adafruit-max31865-rtd-pt100-amplifier.pdf
- src: https://www.adafruit.com/product/3328

## BigTreeTech

### BTT ADXL345 V2.0 (USB-C, onboard RP2040)  ·  `btt_adxl345_v2`

- **Category:** accelerometer · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 28.25 × 15.5 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø—), 2-hole, pitch 15.5×— mm
- **Connectors:** USB-C (USB 2.0), onboard RP2040, BOOT button, reserved solder pads. No accelerometer pin header.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Board size (28.25 x 15.5 / 33.25 overall) and 15.5 mm hole pitch high (official manual p.5). Exact hole diameter low (not stated). Absolute hole coords medium. Mounting: 2-hole M3 mount at 15.5 mm spacing (GY-291 compatible). Ships with M3 screws + rubber rings. Exact hole diameter not given in manual; the separate "...V2.0-SIZE.pdf" in the repo has full coords if needed. Source: https://github.com/bigtreetech/ADXL345
- src: https://github.com/bigtreetech/ADXL345
- src: https://global.bttwiki.com/ADXL345.html

### BTT MAX31865 V2.0 PT100/PT1000 RTD amplifier  ·  `btt_max31865`

- **Category:** thermocouple_amp · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 20.32 × 15.24 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch 15.24×2.54 mm
- **Connectors:** 2x 1x8 0.1in headers; screw terminal for RTD wires; DIP switch for 2/3/4-wire & PT100/PT1000.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 15.24 x 20.32 from official manual p.5; header-mounted, no screw holes. Mounting: NO mounting holes. Uses the standard StepStick/stepper-driver footprint (manual states it "adopts the same package of motor drive module") and plugs into a spare SPI-capable stepper-driver socket via 2x 1x8 headers. Do NOT design a screw bracket for this board. Source: https://github.com/bigtreetech/BIGTREETECH-MAX31865
- src: https://github.com/bigtreetech/BIGTREETECH-MAX31865
- src: https://raw.githubusercontent.com/bigtreetech/BIGTREETECH-MAX31865/master/BIGTREETECH%20MAX31865%20V2.0/BIGTREETECH%20MAX31865%20V2.0%20Manual.pdf

### BTT Pi V1.2  ·  `btt_pi_v1_2`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 85.01 × 56.01 mm, 1.64 mm thick
- **Mounting:** 4× M2.5 (Ø2.5), 4-hole, pitch —×— mm
  - holes (x,y mm): [[17.65, 2.05], [23.46, 51.45], [81.7, 2.05], [81.7, 51.45]]
- **Clearance:** standoff 2.16 mm, top component 16.3 mm
- **Connectors:** Full PCB assembly (BIGTREETECH_Pi_V1.2.step, 88.8 MB, in the 3D/ zip) measures 56.0 x 85.0 mm and 1.64 mm thick -- matches the marketed "85x56mm" outline. A component/connector overhangs the board's far length-edge by ~2.95 mm (full assembly Y extends to 87.95 vs the bare board's 85.00), and minor overhangs of ~1.0-1.4 mm exist on both width-axis edges (USB-C/ports). Underside components protrude ~2.16 mm below the PCB's own bottom face -- minimum standoff clearance needed beneath the board. Tallest component/connector above the board top face measures 16.3 mm.
- **Notes:** Confidence medium -- Tier-1 artifact (vendor STEP, BIGTREETECH_Pi_V1.2.step, the full board assembly inside 3D/BIGTREETECH_Pi_V1.2.zip -- NOT the case-only STEPs in 3D/BTT_PI_V1.2_Model/step/, which model the enclosure's own assembly-screw bosses and do not expose the bare board's mount holes at all). Measured directly with build123d/OCCT, 2026-09-05, by isolating the largest axis-aligned planar face pair (the bare PCB top/bottom copper layer, z=0/-1.64) to get the true board outline (56.00 x 85.01 mm, matching the marketed "85x56mm" claim) and then clustering all cylindrical faces in the M2/M2.5/M3 clearance range (r 1.0-2.2mm) for 4-corner-symmetric candidates. FOUND: 4 holes, all identical r=1.250 (d=2.500mm), single-face (plain through-holes, not threaded). Recorded here in the repo's length=longer-edge convention (record X = the STEP's native Y/85mm axis; record Y = the STEP's native X/56mm axis -- i.e. axes are SWAPPED from the raw STEP frame, done deliberately and stated here to avoid a silent transcription error). CRITICAL FINDING: the pattern is NOT a clean rectangle. Both holes on the record-Y=2.05 mm edge and both on record-Y=51.45 mm edge share an identical width-axis pitch (49.40 mm, verified to 3 decimal places on both edges), but the record-X (length-axis) positions are NOT symmetric: one pair sits at record-X=81.70/81.70 (a clean matched pair), while the other pair is STAGGERED at record-X=17.65 vs 23.46 (a 5.81 mm offset) -- i.e. a right-trapezoid, not a rectangle. mount_pitch_x/y_mm are therefore left null (no single scalar pitch describes this shape); mount_holes_xy carries the true geometry and must be used directly. mount_pattern is set to "4-hole" (exact count, no rectangular/L-shaped/linear claim). This asymmetric finding CORROBORATES a community report (the Printables "BTT Pi V1.2 Mount" listing and a VoronDesign-forum note) that standard Raspberry-Pi mounting clips/STLs do NOT fit the BTT Pi V1.2, despite retailer copy (biqu.equipment et al.) advertising "the same mounting holes as a standard Raspberry Pi" -- that retailer claim is CONTRADICTED by this measurement and should not be trusted (same defect class as the LRS-50/UHP-350 retailer-blurb errors this database exists to catch). mount_screw=M2.5 is an INFERENCE, not vendor-confirmed: the measured 2.5 mm bore is ambiguous between a snug M2.5 (nominal 2.5mm OD, tighter than typical clearance) and a looser M2 clearance fit -- M2.5 is chosen for consistency with the RPi/CM4-adjacent ecosystem this board targets, but verify before cutting a tight-tolerance mount. pcb_thickness_mm=1.64 and standoff_height_mm=2.16 and component_height_top_mm=16.30 are all direct STEP bounding-box measurements (not vendor-quoted). Source: https://github.com/bigtreetech/BTT-Pi/blob/master/3D/BIGTREETECH_Pi_V1.2.zip
- src: https://github.com/bigtreetech/BTT-Pi/blob/master/3D/BIGTREETECH_Pi_V1.2.zip
- src: https://biqu.equipment/products/bigtreetech-btt-pi-v1-2
- src: https://www.printables.com/model/565278-btt-pi-v12-mount

### BTT Relay V1.2 module  ·  `btt_relay_v1_2`

- **Category:** relay · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 80.32 × 36.19 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 74.17×29.21 mm
  - holes (x,y mm): [[3.075, 3.49], [77.245, 3.49], [3.075, 32.7], [77.245, 32.7]]
- **Connectors:** LV side: 5V_IN/GND, two S/G signal pairs, 5V+RST, GND/TX/RX upload header (STC15W201S MCU). HV side: AC in (L/N), switched AC out (LOT), +Vo/-Vo 5V/3W.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). L x W and 74.17 x 29.21 mm hole pitch from official manual (high). Screw size M3 inferred (medium); hole diameter + thickness inferred (low). Corner coords derived. Mounting: 80.32 x 36.19 mm, 4 holes at 74.17 x 29.21 mm pitch (from official drawing). HIGH-VOLTAGE board (85-265 VAC) - keep mount clear of AC conductors. Corner coords derived by centering the hole rectangle in the outline. Source: https://github.com/bigtreetech/BIGTREETECH-Relay-V1.2
- src: https://github.com/bigtreetech/BIGTREETECH-Relay-V1.2
- src: https://raw.githubusercontent.com/bigtreetech/BIGTREETECH-Relay-V1.2/master/BIGTREETECH%20Relay%20V1.2/BIGTREETECH%20Relay%20V1.2/Relay%20V1.2-Operating%20Instruction.pdf

### BTT S2DW V1.0 (LIS2DW, USB-C)  ·  `btt_s2dw_v1`

- **Category:** accelerometer · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 28.25 × 15.5 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø—), 2-hole, pitch 15.5×— mm
- **Connectors:** USB-C (USB 2.0), RP2040, BOOT button, reserved solder pads.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Shares dimension drawing with ADXL345 V2.0 (high on size + 15.5 mm pitch). Hole diameter not stated (low). Generic/Annex "LIS2DW USB board" is effectively this board - no distinct Annex-branded LIS2DW PCB exists. Mounting: Mechanically interchangeable with the BTT ADXL345 V2.0 - identical PCB outline and 15.5 mm 2-hole M3 mount; only the sensor IC differs (LIS2DW). Source: https://github.com/bigtreetech/LIS2DW
- src: https://github.com/bigtreetech/LIS2DW

### BTT Smart Filament Sensor (SFS) V1.0  ·  `btt_sfs_v1`

- **Category:** sensor · **Mounts on:** frame · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 75.0 × 30.0 mm, — mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 56.75×20.35 mm
  - holes (x,y mm): [[9.125, 4.825], [65.875, 4.825], [9.125, 25.175], [65.875, 25.175]]
- **Clearance:** standoff — mm, top component 29.55 mm
- **Connectors:** Inline 1.75 mm filament path, PC4-M6 push-fit couplings top+bottom (bowden). Encoder/motion sensor, 7 mm detection length. 3.3-5V, 3-wire JST output.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Overall size, M3, 20.35 mm fixed hole spacing, 56.75 mm and 13.99 mm filament offset all from the official dimensional drawing (high). Corner coords derived. Mounting: Enclosed module 75 x 30 x 29.55 mm. 4 M3 holes at 56.75 x 20.35 mm pitch. Filament inlet/throat axis at 13.99 mm from the left mounting-hole line. Often mounted via just 2 of the 4 holes. Corner coords derived (centered). Source: https://github.com/bigtreetech/smart-filament-detection-module Interface (2026-12-20, measured from the vendor V1.0 housing STLs, V1.0/STL shell 0918 and bottom cover 0729): the four recorded holes are the bottom cover's screws, not through-holes. Each is a Ø3.0 hole with a Ø6 counterbore through the 4.55 mm cover into a blind Ø2.5 self-tapping pilot in the shell, 8.24 mm deep (ray-cast on the hole axis). threaded_case; max penetration past the cover's outer face 4.55 + 8.24 = 12.79, recorded as 12.7. The cover has two more screws on the filament-axis column (x 23.1) that the record does not list.
- src: https://github.com/bigtreetech/smart-filament-detection-module
- src: https://raw.githubusercontent.com/bigtreetech/smart-filament-detection-module/master/V1.0/manual/smart%20filament%20sensor%20module%20manual201125.pdf

### BTT Smart Filament Sensor (SFS) V2.0  ·  `btt_sfs_v2`

- **Category:** sensor · **Mounts on:** frame · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 53.1 × 27.3 mm, — mm thick
- **Mounting:** 3× M3 (Ø2.7), L-shaped, pitch 24.7×12.4 mm
  - holes (x,y mm): [[14.13, 8.1], [38.83, 8.1], [38.83, 20.5]]
- **Clearance:** standoff — mm, top component 30.3 mm
- **Connectors:** Enclosed photoelectric motion and runout sensor, 1.75 mm filament, bi-directional. The filament path runs along y (the 27.3 mm side) at x 26.0. Two signal outputs.
- **Notes:** Confidence high: Tier-1 vendor solid, measured 2026-12-20 with OCCT (cylinder axes, not face centroids) from SFS V2.0 Model.STEP, and cross-checked against the manual's "Dimensions: 53.1 x 30.3 x 27.3 mm" and "Mounting Hole Spacing: 12.4 x 24.7 mm" (both exact). Weight 36 g (manual). The mounting face is the 53.1 x 27.3 face that carries three M3 threaded inserts (modelled threads, minor Ø2.7, 5.0 mm long, flush with the face) on three corners of the 24.7 x 12.4 rectangle (the fourth corner has none). Frame: viewed from outside that face, x = 0 at the end nearest the PCB's Ø3.4 screws and the connector body (STEP X min, -75.83), y = 0 at STEP Z max (14.8): x along STEP +X and y along STEP -Z, right-handed with the face normal toward the viewer. Inserts at STEP (X, Z) = (-61.7, 6.7), (-37.0, 6.7), (-37.0, -5.7). threaded_case; max penetration 5.0 = the insert's threaded length (the housing bore past the insert is not resolved in the STEP). BTT's V2.0 Voron 2.4 bracket (V2.0/Community Mods/Voron2.4) fastens the sensor by ONE M3 through-hole into one of these inserts, with two counterbored M3 holes to the extrusion. Owner 2026-12-20: "all that it needs is a 2-point extrusion mount, with a single through-hole (m3) to screw into the M3 thread".
- src: https://github.com/bigtreetech/smart-filament-detection-module
- src: https://raw.githubusercontent.com/bigtreetech/smart-filament-detection-module/master/V2.0/CAD/SFS%20V2.0%20Model.STEP
- src: https://raw.githubusercontent.com/bigtreetech/smart-filament-detection-module/master/V2.0/Manual/SFS%20V2.0%20User%20Manual_20231123.pdf

### BTT TMC5160T Plus V1.0 external high-power stepper driver  ·  `btt_tmc5160t_plus`

- **Category:** driver_module · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 50.0 × 50.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 42.0×42.0 mm
  - holes (x,y mm): [[4.0, 4.0], [46.0, 4.0], [4.0, 46.0], [46.0, 46.0]]
- **Clearance:** standoff — mm, top component 28.0 mm
- **Connectors:** 5-pole screw terminal (MOTOR 1B/2B/1A/2A + HVIN GND/8-60V); 16-pin drive connector + FFC EZ-driver connector on bottom edge; 2-pin 24V fan header; SPI/UART/standalone jumpers. Two large 560uF caps. VIO must not exceed 24V despite 60V motor supply.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 50x50 PCB and 4.0 mm corner inset are from the official drawing (high). Derived 42 mm pitch and M3 are medium; hole diameter and 1.6 mm thickness inferred (low). STEP file in repo can confirm exact hole coords. Mounting: Bare PCB 50 x 50 mm, four corner holes inset 4.0 mm per the official dimensional drawing. Overall with integrated heatsink ~58 x 50 x 28 mm; with case ~64 x 56 x 32.55 mm. Ships with M3x8 hardware. Source: https://github.com/bigtreetech/BIGTREETECH-Stepper-Motor-Driver/blob/master/TMC5160T%20Plus/BIGTREETECH%20TMC5160T%20Plus%20User%20Manual.pdf
- src: https://github.com/bigtreetech/BIGTREETECH-Stepper-Motor-Driver/blob/master/TMC5160T%20Plus/BIGTREETECH%20TMC5160T%20Plus%20User%20Manual.pdf
- src: https://bttwiki.com/TMC5160TPlus.html

### CB1  ·  `btt_cb1`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 55.0 × 40.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.7), rectangular, pitch 48.0×33.0 mm
  - holes (x,y mm): [[3.5, 3.5], [51.5, 3.5], [3.5, 36.5], [51.5, 36.5]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Underside: two 100-pin micro BTB connectors mating to a CM4-style carrier (Manta, Pi4B adapter). 40-pin GPIO header on top edge.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). Board size 40 x 55 and mounting 33 x 48 authoritative (BTT wiki). Hole diameter, M2.5, 3.5 mm inset, 1.6 mm thickness inferred from CM4 compatibility, NOT explicitly published by BTT. holes_xy computed. Mounting: BTT wiki: product size 40 x 55 mm, "mounting size" 33 x 48 mm. The 33 x 48 rectangle IS the mounting-hole pitch and is the Raspberry Pi CM4 standard 4-hole pattern (CB1 is CM4-form-factor compatible). 3.5 mm inset on all sides is self-consistent ((55-48)/2 and (40-33)/2). hole_dia 2.7 and M2.5 from the RPi CM4 datasheet. holes_xy computed (origin = bottom-left). FORM FACTOR: board-to-board / CM4-style module (two 100-pin BTB connectors on underside), NOT a SODIMM edge card. Source: https://global.bttwiki.com/CB1.html
- src: https://global.bttwiki.com/CB1.html
- src: https://datasheets.raspberrypi.com/cm4/cm4-datasheet.pdf

### CB2  ·  `btt_cb2`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 55.0 × 40.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.7), rectangular, pitch 48.0×33.0 mm
  - holes (x,y mm): [[3.5, 3.5], [51.5, 3.5], [3.5, 36.5], [51.5, 36.5]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Underside: two 100-pin high-speed BTB connectors (CM4-compatible carrier). Same mating as CB1.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). 40 x 55 and 33 x 48 authoritative (BTT wiki). Hole dia 2.7, M2.5, 3.5 mm inset, 1.6 mm thickness inferred from CM4 compatibility, not explicitly published by BTT. Mounting: BTT wiki: product size 40 x 55 mm, "mounting size" 33 x 48 mm, explicitly "compatible with Raspberry Pi CM4 form factor". Same footprint as CB1. RK3566 SoC. Board-to-board module, NOT SODIMM. hole_dia / M2.5 / inset from CM4 datasheet; holes_xy computed. Source: https://global.bttwiki.com/CB2.html
- src: https://global.bttwiki.com/CB2.html
- src: https://github.com/bigtreetech/docs/blob/master/docs/CB2.md
- src: https://datasheets.raspberrypi.com/cm4/cm4-datasheet.pdf

### EBB SB2209 CAN V1.0  ·  `btt_ebb_sb2209_can`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 68.54 × 42.45 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 12.78×12.03 mm
  - holes (x,y mm): [[17.62, 17.19], [30.4, 29.22]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Top edge: VIN/GND/CAN-H/CAN-L + HE0 heater; near-top RST/BOOT/DC_IN/ USB_5V/USB-C. Left/lower edges: SPI_OUT, NPN/Proximity, FAN headers, TH0 thermistor, 120R term jumper. Datum/accel reference at bottom-right.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 68.54 x 42.45 mm and both hole centers (17.62,17.19 and 30.40,29.22 from drawing datum) read from official SIZE PDF. Hole-to-hole dX 12.78 / dY 12.03 matches SB2240. DATUM is the drawing's +X/+Y origin (bottom-right), NOT a board corner - verify orientation. thickness and hole_dia assumed. Mounting: Two M3 holes in a diagonal pattern matching the Voron StealthBurner toolhead PCB mount. Coordinates are relative to the board's DRAWING DATUM (+X/+Y origin marked bottom-right of the SIZE drawing), NOT a board corner - sign/orientation must be reconciled with your CAD origin. The hole-to-hole vector dX=12.78, dY=12.03 is the reliable invariant and matches SB2240. Source: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/SB2209/Hardware/BIGTREETECHEBB%20SB2209%20CAN%20V1.0_SIZE.pdf
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/SB2209/Hardware/BIGTREETECHEBB%20SB2209%20CAN%20V1.0_SIZE.pdf
- src: https://global.bttwiki.com/EBB%202240%202209%20CAN.html

### EBB SB2209 CAN V1.0 (RP2040)  ·  `btt_ebb_sb2209_rp2040`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 68.54 × 42.45 mm, — mm thick
- **Mounting:** 2× M3 (Ø3.7), linear, pitch 12.78×12.02 mm
  - holes (x,y mm): [[17.66, 17.22], [30.44, 29.24]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Same family layout as SB2209 CAN: top edge VIN/GND/CAN-H/CAN-L + HE0; sides carry SPI_OUT, Proximity, FAN, endstop, PT100/TH0; ADXL345 onboard (RP2040 variant). USB-C present.
- **Notes:** Confidence high — Tier-1 (vendor CAD). Measured 2026-10-27 from BTT's own STEP, `3D/BIGTREETECH EBB SB2209 CAN V1.0(RP2040).step` (repo bigtreetech/EBB, last changed 2023-06-06, commit 0965893), with OCCT/build123d. PCB solid bounding box 68.543 x 42.453 mm, confirming the outline previously only inferred from the SB2209 CAN sibling. The outline is NOT a rectangle: it is a T shape with notched corners (the narrow end, the last ~17 mm of the length, is only 22.7 mm wide), so pcb_length_mm x pcb_width_mm is the envelope, not the footprint, and mount_hole_frame is deliberately unset (pcb_corner would claim the rectangle is the board). Mounting: the two M3 holes are the PCB's only Ø3.7 bores (cylinder axes, not face centroids). mount_holes_xy are in the SAME frame as the SB2209 CAN SIZE drawing's datum: origin at the envelope corner that drawing marks as its +X/+Y datum, x along the 42.45 width, y along the 68.54 length. Measured (17.658, 17.217) and (30.435, 29.241) against the sibling drawing's (17.62, 17.19) and (30.40, 29.22), agreeing within 0.04 mm, so the RP2040 variant shares the SB2209 CAN pattern; hole-to-hole dX 12.777 / dY 12.024. Corrections from the prior inferred record: mount_hole_dia_mm 3.2 (assumed) -> 3.7 (STEP bore); mount_pitch_y_mm 12.0 -> 12.02; mount_holes_xy null -> measured. pcb_thickness_mm 1.6 (assumed, never sourced) -> null: the STEP models the board as 0.624 mm, which contradicts the 1.6 mm typical of BTT boards, so neither figure is recorded; measure a real board. The repo's Hardware folder has no SIZE drawing for this variant (schematic and pinout only); the STEP is the dimensional source. standoff_height_mm (5) is not in the STEP and is unchanged.
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2209%20CAN%20(RP2040)/3D/BIGTREETECH%20EBB%20SB2209%20CAN%20V1.0(RP2040).step
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2209%20CAN%20(RP2040)/Hardware/EBB%20SB2209%20CAN%20V1.0%EF%BC%88RP2040%EF%BC%89-Pin.pdf
- src: https://global.bttwiki.com/EBB%202209%20CAN%20RP2040.html

### EBB SB2240 CAN V1.0  ·  `btt_ebb_sb2240`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 68.54 × 42.45 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 12.78×12.02 mm
  - holes (x,y mm): [[12.02, 17.22], [24.8, 29.24]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Identical family layout to SB2209 CAN (top: VIN/GND/CAN-H/CAN-L + HE0; sides: SPI_OUT, Proximity, FAN, TH0, 120R).
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 68.54 x 42.45 mm and hole centers (12.02,17.22 and 24.80,29.24 from drawing datum) read from official SIZE PDF. Hole-to-hole dX 12.78 / dY 12.02 matches SB2209 CAN exactly (confirms interchangeable mount). Absolute X offset differs due to datum placement only. thickness/hole_dia assumed. Mounting: Same physical outline and StealthBurner 2-hole mount as SB2209 CAN. Absolute hole X-values differ from SB2209 (12.02/24.80 vs 17.62/30.40) ONLY because the drawing datum is placed at a different X reference; the hole-to-hole vector (dX=12.78, dY=12.02) is IDENTICAL to SB2209 CAN, so the boards are interchangeable on the StealthBurner. Reconcile datum before using absolute coords. Difference vs SB2209 is the integrated TMC2240 driver (vs TMC2209). Source: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/SB2240/Hardware/BIGTREETECH%20EBB%20SB2240%20CAN%20%20V1.0_SIZE.pdf
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20SB2240_2209%20CAN/SB2240/Hardware/BIGTREETECH%20EBB%20SB2240%20CAN%20%20V1.0_SIZE.pdf
- src: https://global.bttwiki.com/EBB%202240%202209%20CAN.html

### EBB36 CAN V1.x  ·  `btt_ebb36_can_v1`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 51.4 × 37.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 43.85×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Bottom edge carries main connectors (HE0, FAN, etc.); USB and CAN/power on board. I2C/PT1000/RST/BOOT labeled on PCB. Stepper connects via a separate edge.
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0 -> null. This is a genuine 2-hole LINEAR pattern (collinear holes, no second row) so a y-pitch does not exist -- 0 read as a real zero-mm dimension, null correctly marks it as not-applicable/unknown. Confidence medium — Tier-2/3 (outline firm, pitch inferred). 51.40 mm width and 43.85 mm hole spacing confirmed (official SIZE PDF + wiki). Exact hole XY NOT extractable (only c-to-c published). thickness 1.6 and hole_dia 3.2 assumed. Mounting: NEMA-style rounded/keyed outline. BTT publishes only 2x M3 holes at 43.85 mm center-to-center spacing (per official SIZE PDF + wiki). Holes sit on lower ears flanking the connector edge; absolute hole XY is NOT published (only c-to-c). Width 51.40 mm (wiki nominal 51.5 x 37). Source: https://github.com/bigtreetech/EBB/blob/master/EBB%20CAN%20V1.1%20and%20V1.2%20(STM32G0B1)/EBB36%20CAN%20V1.1%20and%20V1.2/Hardware/BIGTREETECH%20EBB36%20CAN%20V1.1-SIZE.pdf
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20CAN%20V1.1%20and%20V1.2%20(STM32G0B1)/EBB36%20CAN%20V1.1%20and%20V1.2/Hardware/BIGTREETECH%20EBB36%20CAN%20V1.1-SIZE.pdf
- src: https://global.bttwiki.com/EBB%2036%20CAN.html

### EBB42 CAN V1.x  ·  `btt_ebb42_can_v1`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 40.0 × 40.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 31.0×31.0 mm
  - holes (x,y mm): [[4.5, 4.5], [35.5, 4.5], [4.5, 35.5], [35.5, 35.5]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Bottom edge: HE0, FAN1 outputs. Top edge: VBUS/USB and CAN. Endstop/ PT100/I2C/BLTouch labeled around perimeter. Stepper via dedicated connector.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 40 x 40, 31 x 31 four-hole pattern, 4x M3, 4.00 mm edge dim all annotated on official SIZE PDF + wiki. RESOLVED 2026-09-24 AGAINST THE VENDOR SOLID -- the drawing-only ambiguity previously recorded here is closed. BTT publishes a STEP in the same repo this record already cited; measured with OCCT (least-squares cylinder axes, NOT face extents), the PCB solid is exactly 40.000 x 40.000 and its four r=1.550 through-hole axes sit at (4.500, 4.500), (4.500, 35.500), (35.500, 4.500) and (35.500, 35.500) -- i.e. 4.5 mm from EVERY edge, confirming holes_xy exactly and settling the inset at 4.5. The SIZE drawing's printed "4.00 mm" is therefore NOT edge-to-centre; mount_inset_from_edge_mm was 4.0 and is corrected to 4.5. The retracted alternative reading in the old note ("holes at 4.0/35.0, span 32") was also self-inconsistent: 4.0/35.0 spans 31, not 32. Pitch 31.0 x 31.0 was correct throughout and is unaffected. Measured hole dia in the solid is 3.10; the recorded 3.2 is a clearance figure, left as-is and flagged here rather than silently changed. Mounting: clean 40 x 40 board, 4x M3 on a 31 x 31 square grid (a NEMA17-ish bolt grid). thickness assumed. Source: https://github.com/bigtreetech/EBB/blob/master/EBB%20CAN%20V1.1%20and%20V1.2%20(STM32G0B1)/EBB42%20CAN%20V1.1%20and%20V1.2/Hardware/BIGTREETECH%20EBB42%20CAN%20V1.1-SIZE.pdf
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20CAN%20V1.1%20and%20V1.2%20(STM32G0B1)/EBB42%20CAN%20V1.1%20and%20V1.2/Hardware/BIGTREETECH%20EBB42%20CAN%20V1.1-SIZE.pdf
- src: https://global.bttwiki.com/EBB%2042%20CAN.html
- src: https://github.com/bigtreetech/EBB/blob/master/EBB%20CAN%20V1.1%20and%20V1.2%20(STM32G0B1)/EBB42%20CAN%20V1.1%20and%20V1.2/3D/BIGTREETECH%20EBB42%20CAN%20V1.1.step

### KNOMI  ·  `btt_knomi`

- **Category:** accessory · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 37.86 × 34.53 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), other, pitch —×— mm
- **Connectors:** USB-C (UART-to-USB, DC 5V in) and a power-in header (DC 5~24V, +/-); BOOT button. 1.28in 240x240 round LCD (non-touch).
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline 34.53 x 37.86 mm read directly from official v1.0-SIZE.pdf. Minor width conflict: SIZE.pdf=34.53 vs manual=34.59 (~0.06 mm rounding). thickness assumed. No standoff/hole data because design is snap-fit (confirmed in manual + assembly drawings). Mounting: ROUND PCB (~34.53 mm dia body) with a small flat tab at the bottom (two 10.97 mm edge segments flanking a connector notch). NO mounting holes on the PCB. The board SNAP-FITS into a printed "Mounting Plate" that clips onto the StealthBurner (BTT provides STLs). Overall bounding box 34.53 (W) x 37.86 (H) mm per v1.0-SIZE drawing; manual also cites 34.59 mm width and ~39.5 mm assembled depth. Model as a round board that drops into a snap-fit cradle, NOT a screw pattern. Source: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI1/Hardware/BIGTREETECH%20KNOMI%20v1.0-SIZE.pdf
- src: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI1/Hardware/BIGTREETECH%20KNOMI%20v1.0-SIZE.pdf
- src: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI1/KNOMI%201%20User%20Manual%2020241214.pdf
- src: https://global.bttwiki.com/KNOMI.html

### KNOMI 2  ·  `btt_knomi2`

- **Category:** accessory · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 41.12 × 38.48 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), other, pitch —×— mm
- **Connectors:** USB-C (UART-to-USB, DC 5V in) and power-in header (DC 5V, +/-); BOOT button. 1.28in round LCD, display area 32.4 x 32.4 mm, 240x240, 5-point capacitive touch.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Four dims read directly from the official manual overview drawing: 38.48 mm (max width incl tabs), 35.65 mm (round body dia), 41.12 mm (overall height incl tabs), 38.42 mm (round-portion height). Hardware TOP.pdf has no dimension callouts. thickness assumed. Snap-fit, no PCB holes (confirmed in manual + assembly pages). Mounting: ROUND PCB; round body diameter ~35.65 mm (~38.42 mm tall round portion), with small bottom tabs extending the overall bounding box to 38.48 (W) x 41.12 (H) mm per the official manual overview drawing. NO mounting holes - SNAP-ON into a printed Mounting Plate (the v1.1 carrier increased the gap). BTT provides StealthBurner Main Body + Mounting Plate STLs. Source: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI2/Manual/KNOMI%202%20User%20Manual%2020240109.pdf
- src: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI2/Manual/KNOMI%202%20User%20Manual%2020240109.pdf
- src: https://github.com/bigtreetech/KNOMI/blob/master/KNOMI2/Hardware/BIGTREETECH%20knomi%20v2.0-TOP.pdf
- src: https://global.bttwiki.com/KNOMI2.html

### Kraken (V1.0/V1.1)  ·  `btt_kraken_v1_x`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 200.0 × 113.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 193.0×106.03 mm
  - holes (x,y mm): [[5.0, 4.0], [198.0, 4.0], [5.0, 110.03], [198.0, 110.03]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** 8-axis high-current board. Stepper headers (MOTOR0-7) + large bulk caps along one long edge. MOTOR-POWER, POWER, BED-POWER, BED-OUT high-current screw terminals on one short edge. USB-C, RJ45, SD, Vbat and fan/endstop headers on the opposite long edge / right side. Heater outputs (HE0-3) along bottom edge.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). Overall 200 x 113 and pitch 193.00 x 106.03 read from official SIZE.png (matches wiki). MEDIUM because per-corner insets are asymmetric and not fully dimensioned (holes_xy reconstructed - verify before drilling); drawing height 113.41 vs wiki 113. V1.0/V1.1 share this drawing. Mounting: Larger than Octopus. Overall 200.00 x 113.41 mm (wiki rounds 200 x 113). Mounting pitch X = 193.00, Y = 106.03 mm, 4 corner holes. Insets are slightly ASYMMETRIC (~5 mm left long edge, ~4 mm right). holes_xy are RECONSTRUCTED, not all individually dimensioned. The 52.02/65.20/26.39/ 30.86 mm callouts on the drawing are connector positions, NOT mounting holes. hole_dia 3.2 = M3 convention. Source: https://github.com/bigtreetech/BIGTREETECH-Kraken/blob/master/Hardware/BIGTREETECH%20Kraken%20V1.0-SIZE.png
- src: https://github.com/bigtreetech/BIGTREETECH-Kraken/blob/master/Hardware/BIGTREETECH%20Kraken%20V1.0-SIZE.png
- src: https://global.bttwiki.com/Kraken.html

### Manta E3EZ  ·  `btt_manta_e3ez`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 120.0 × 90.8 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.1), other, pitch —×— mm
  - holes (x,y mm): [[21.79, 42.05], [39.65, 77.03], [53.59, 39.41], [101.8, 77.23]]
- **Connectors:** Motor headers (X/Y/Z1/Z2/E0/E1) across the top; CM4/CB1 SODIMM socket, CPU/RAM and HDMI at center/right; USB, power and bed/hotend terminals bottom-left edge.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from the vendor STEP (BIGTREETECH Manta E3EZ V1.0.step) and confirmed against the vendor dimension drawing, whose printed callouts (x 21.79 / 39.65 / 53.59 / 101.80 against 120.00 overall; y 42.05 / 77.03 / 39.41 / 77.23 against 90.80) land on exactly the four hole centres the solid gives. Four Ø3.1 through-holes; hole count 4 was already right, the coordinates were missing. The solid also carries Ø3.4, Ø3.0 and Ø2.2 holes that are component footprints, not mounts - the drawing callouts are what separate them. Irregular layout, so pitch_x/pitch_y stay null. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. pcb_thickness_mm left untouched: BTT STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. Sources: https://raw.githubusercontent.com/bigtreetech/Manta-E3EZ/master/3D/BIGTREETECH%20Manta%20E3EZ%20V1.0.step ; https://raw.githubusercontent.com/bigtreetech/Manta-E3EZ/master/Hardware/BIGTREETECH%20Manta%20E3EZ%20V1.0-SIZE.pdf
- src: https://github.com/bigtreetech/Manta-E3EZ/blob/master/Hardware/BIGTREETECH%20Manta%20E3EZ%20V1.0-SIZE.pdf
- src: https://github.com/bigtreetech/Manta-E3EZ

### Manta M4P  ·  `btt_manta_m4p`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 160.0 × 95.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), other, pitch 97.0×84.2 mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Bottom edge carries power input, USB-C, USB-A, and RJ45/Ethernet. Stepper driver sockets (4x) and motor/endstop headers along the top/right. CB1/CM4 SBC mounts on top via board-to-board connector.
- **Notes:** Confidence medium - Tier-2/3, re-read 2026-09-09; still NOT buildable and deliberately so. PCB size 160 x 95 HIGH (vendor SIZE.png + wiki). CORRECTION to the prior note, which said the top-left hole 'sits at X=48 mm, top-right hole 97 mm to its right (X=145)': the 48 mm callout on the vendor drawing dimensions the Raspberry Pi CM4 socket holes, not the board's own mounting holes. The CM4 pattern is 48 x 33 and the same rectangle was measured independently in the M5P and M8P solids. So X=48/X=145 is a misattribution and no absolute hole coordinate should be derived from it. What the drawing DOES anchor: 97 mm between the two top mounting holes and 84.2 mm vertically on the right pair, which is why those two pitches stay. The four mounting holes are irregular (the top-left one is well inboard), so the pitches alone cannot place them. The vendor STEP does not help - it models the board as a plain 160 x 95 outline with R2.0 rounded corners and NO drilled holes at all, and those corner fillets read as four 'Ø4.0 holes' tangent to the edges if a scan does not test concavity. Needs either calipers or a vector extraction of the BOTTOM/TOP layer PDFs; the SIZE artifact is raster only. Sources: https://raw.githubusercontent.com/bigtreetech/Manta-M4P/master/Hardware/BIGTREETECH_Manta_M4P_V2.1_220608%20SIZE.png ; https://raw.githubusercontent.com/bigtreetech/Manta-M4P/master/3D/BIGTREETECH_Manta_M4P_V2.1_220608_3D.step
- src: https://github.com/bigtreetech/Manta-M4P/blob/master/Hardware/BIGTREETECH_Manta_M4P_V2.1_220608%20SIZE.png
- src: https://global.bttwiki.com/M4P.html

### Manta M5P  ·  `btt_manta_m5p`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 137.39 × 95.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.5), other, pitch —×— mm
  - holes (x,y mm): [[4.5, 4.5], [4.5, 69.0], [132.89, 4.5], [132.89, 91.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Bottom edge: power, USB-C, USB-A, RJ45/Ethernet. 5x stepper driver sockets and motor/endstop headers across the right side. CB1/CM4 SBC mounts on top via board-to-board connector.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from the vendor STEP (BIGTREETECH MANTA M5P-step.rar, RAR5, opened with bsdtar). CORRECTION: the prior record said 'rectangular' with mount_pitch_y_mm 86.5. The layout is NOT rectangular - the left column holes sit at y 4.5 and 69.0, the right column at y 4.5 and 91.0, so 86.5 described one column only and a rectangular plate would have missed a hole. Four Ø3.5 through-holes from the cylinder axes of the PCB solid; dia 3.5 measured (prior 3.2 was assumed). Do NOT confuse these with the Ø4.2 rectangle at 33 x 48 in the same solid: that is the Raspberry Pi CM4 socket pattern, which appears on the M8P and is dimensioned as the 48/33 pair on the M4P drawing. The vendor SIZE-bot drawing shows this asymmetry mirrored because it is a BOTTOM view; the coordinates here are the top view. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. pcb_thickness_mm left untouched: BTT STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. Source: https://raw.githubusercontent.com/bigtreetech/Manta-M5P/master/3D/BIGTREETECH%20MANTA%20M5P-step.rar
- src: https://github.com/bigtreetech/Manta-M5P/blob/master/Hardware/BIGTREETECH%20MANTA%20M5P%20V1.0-SIZE-top.pdf
- src: https://global.bttwiki.com/M5P.html

### Manta M8P V1.1  ·  `btt_manta_m8p_v1_1`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 169.93 × 102.74 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.3), other, pitch —×— mm
  - holes (x,y mm): [[5.0, 8.0], [5.0, 98.0], [155.0, 98.0], [165.5, 5.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Top/left edges carry the 8 stepper driver sockets and motor power screw terminals. Right edge: USB-C, USB-A, RJ45/Ethernet (and HDMI with CM4). CB1/CM4 SBC mounts on top via board-to-board connector.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from this revision's own vendor STEP (https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V1.0_V1.1/3D/BIGTREETECH%20MANTA%20M8P%20V1.1.step.zip) and independently confirmed against the vendor dimension drawing, which prints every callout: 169.93 overall, 5.00 from the left edge, 4.74 below the top, 14.93 from the right, 4.43 from the right and 5.00 above the bottom, 8.00 above the bottom. Those resolve to exactly the four hole centres the solid gives, to 0.00 mm. CORRECTION: mount_hole_count was 6; the board has FOUR mounting holes. The two extra Ø3.25 holes near the right edge (y 63.4 and 74.83, 11.43 apart) carry no callout on the drawing and are a connector footprint, not a mount. Hole dia 3.3 measured (prior 3.2 was assumed). The layout is irregular - three different edge insets - so pitch_x/pitch_y stay null and mount_holes_xy is the only honest form. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. pcb_thickness_mm left untouched: BTT STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. V1.1 and V2.0 were measured from SEPARATE STEP files and agree exactly, which is the cross-check for both. Sources: https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V1.0_V1.1/3D/BIGTREETECH%20MANTA%20M8P%20V1.1.step.zip ; https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V2.0/Hardware/BIGTREETECH%20MANTA%20M8P%20V2.0-SIZE.pdf
- src: https://github.com/bigtreetech/Manta-M8P/blob/master/V1.0_V1.1/Hardware/BIGTREETECH%20MANTA%20M8P%20V1.0-SIZE-top.pdf
- src: https://global.bttwiki.com/M8P.html

### Manta M8P V2.0  ·  `btt_manta_m8p_v2`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 169.93 × 102.74 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.3), other, pitch —×— mm
  - holes (x,y mm): [[5.0, 8.0], [5.0, 98.0], [155.0, 98.0], [165.5, 5.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Top edge: 8 stepper driver sockets, motor power screw terminals. Right edge: USB-C, USB-A, RJ45/Ethernet (HDMI with CM4). CB1/CM4 SBC mounts on top via board-to-board connector.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from this revision's own vendor STEP (https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V2.0/3D/BIGTREETECH%20MANTA%20M8P%20V2.0.zip) and independently confirmed against the vendor dimension drawing, which prints every callout: 169.93 overall, 5.00 from the left edge, 4.74 below the top, 14.93 from the right, 4.43 from the right and 5.00 above the bottom, 8.00 above the bottom. Those resolve to exactly the four hole centres the solid gives, to 0.00 mm. CORRECTION: mount_hole_count was 6; the board has FOUR mounting holes. The two extra Ø3.25 holes near the right edge (y 63.4 and 74.83, 11.43 apart) carry no callout on the drawing and are a connector footprint, not a mount. Hole dia 3.3 measured (prior 3.2 was assumed). The layout is irregular - three different edge insets - so pitch_x/pitch_y stay null and mount_holes_xy is the only honest form. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. pcb_thickness_mm left untouched: BTT STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. V1.1 and V2.0 were measured from SEPARATE STEP files and agree exactly, which is the cross-check for both. Sources: https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V2.0/3D/BIGTREETECH%20MANTA%20M8P%20V2.0.zip ; https://raw.githubusercontent.com/bigtreetech/Manta-M8P/master/V2.0/Hardware/BIGTREETECH%20MANTA%20M8P%20V2.0-SIZE.pdf
- src: https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/Hardware/BIGTREETECH%20MANTA%20M8P%20V2.0-SIZE.pdf
- src: https://global.bttwiki.com/M8P-V2_0.html

### Octopus Max EZ V1.0  ·  `btt_octopus_max_ez`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 160.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.3), rectangular, pitch 150.0×90.0 mm
  - holes (x,y mm): [[5.0, 5.0], [155.0, 5.0], [5.0, 95.0], [155.0, 95.0]]
- **Clearance:** standoff — mm, top component 20.0 mm
- **Connectors:** Eight stepper driver sockets (5.08mm-pitch screw terminals at x=7.62 on 9.5mm centres along one long edge, with their 2.0mm-dia through-holes at x=13.82 on the same 9.5mm pitch). A second connector bank sits along the y=5.2 edge on 5.0mm centres. Components stand 20.0mm above the board top and 2.96mm below the board bottom, so a mount must clear the underside as well as the fasteners.
- **Notes:** Confidence high -- NEW RECORD 2026-09-08, measured from the VENDOR 3D STEP (BIGTREETECH Octopus MAX EZ V1.0.step, 125MB, from step.rar in the vendor repo) via OCCT extraction. This is a Tier-1 solid reading, not a drawing inference: the PCB outline is the largest planar face on the board plane and measures 160.000 x 100.000 EXACTLY, and the four mounting holes are the only Ø3.30 cylinders whose axial extent spans the board, at (5.0, 5.0), (155.0, 5.0), (5.0, 95.0) and (155.0, 95.0) -- a true rectangle, 150.0 x 90.0 pitch, 5.0 inset on all four sides. Hole axes were taken from each cylindrical face's AXIS, never its centroid. Origin: x=0/y=0 at the PCB corner, z=0 at the board TOP face (the STEP's own datum; the board runs to z=-1.12). mount_hole_dia_mm 3.30 is MEASURED, and is the one number here that differs from the sibling Octopus records, where 3.2 is recorded as an explicit M3-clearance assumption -- if those are ever re-verified against their own solids, expect 3.30. mount_hole_dia is a CLEARANCE hole through the PCB, not a threaded pilot: the fastener passes through and lands in whatever the board is mounted to. pcb_thickness_mm follows the repo-convention nominal 1.6; the STEP models a 1.12mm carrier layer (top z=0.00, bottom z=-1.12), which is a model simplification and not a board spec -- the same convention already applied to the 0.62mm carrier in another record here. standoff_height_mm null (unknown, never 0): no standoff spec is published for this board. Mechanically this shares the Octopus V1.1 / Octopus Pro footprint exactly (160 x 100, 150 x 90, 5mm inset), which is consistent with BTT holding the form factor across the line, and means a mount that fits one fits all three. STEP bounding box is 161.10 x 100.17 x 24.09, larger than the PCB because a connector overhangs the +x edge by 1.10 and the +y edge by 0.17 -- the OUTLINE is the recorded dimension, not the bounding box. NOT YET PHYSICALLY VALIDATED: no print has threaded onto a real Octopus Max EZ.
- src: https://github.com/bigtreetech/Octopus-Max-EZ/blob/master/3D/BIGTREETECH%20Octopus%20MAX%20EZ%20V1.0.step.rar
- src: https://github.com/bigtreetech/Octopus-Max-EZ/blob/master/Hardware/BIGTREETECH%20Octopus%20MAX%20EZ%20V1.0-SIZE.pdf

### Octopus Pro V1.x (V1.0/V1.1)  ·  `btt_octopus_pro_v1_x`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 160.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 150.0×90.0 mm
  - holes (x,y mm): [[5.0, 5.0], [155.0, 5.0], [5.0, 95.0], [155.0, 95.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Same layout as standard Octopus: MOTOR0-7 stepper headers + caps along one long edge, power input at corner, heaters/endstops/USB/network on opposite edges.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 160 x 100 outline and 150 x 90 pitch read directly from official Pro SIZE.pdf - matches standard Octopus exactly. Single SIZE.pdf covers both V1.0 and V1.1 (no mechanical change). thickness/hole_dia conventions. Mounting: Footprint and mounting pattern VERIFIED IDENTICAL to the non-Pro Octopus from the official Octopus Pro SIZE.pdf (160 x 100 overall, 150 x 90 pitch). Pro adds higher-current drivers; mechanical layout unchanged. hole_dia 3.2 = M3 clearance convention. Source: https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-Pro/blob/master/Hardware/BIGTREETECH%20Octopus%20Pro%20-%20SIZE.pdf mount_hole_frame pcb_corner (2026-10-01): the SIZE.pdf dimensions the four holes 5 mm in from the 160 x 100 outline corners, so mount_holes_xy is in the PCB-corner frame and the exact board footprint can be drawn around them.
- src: https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-Pro/blob/master/Hardware/BIGTREETECH%20Octopus%20Pro%20-%20SIZE.pdf

### Octopus V1.1  ·  `btt_octopus_v1_1`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 160.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 150.0×90.0 mm
  - holes (x,y mm): [[5.0, 5.0], [155.0, 5.0], [5.0, 95.0], [155.0, 95.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Stepper connectors (MOTOR0-7) + bulk capacitors along one long edge. Power input (MOTOR_POWER) at one corner. USB-C / network / heater outputs (HE0-3) and endstops along the opposite long edge and short edges.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 160 x 100 outline and 150 x 90 pitch read directly from official PDF. thickness and hole_dia are conventions. V1.0 and V1.1 share identical mechanics per BTT readme. Mounting: 4 corner holes, symmetric. Pitch (150 x 90) confirmed from official SIZE.pdf; overall PCB 160 x 100. Inset = (160-150)/2 = 5 mm and (100-90)/2 = 5 mm on all sides; holes_xy computed from symmetric inset. hole_dia 3.2 is the M3 clearance assumption (corner 'M12' silkscreen label is a ref-designator, not a diameter). V1.1 vs V1.0 differ only in silkscreen / power-IC package; mechanically identical. Source: https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0/blob/master/Hardware/BIGTREETECH%20Octopus%20-%20SIZE.pdf
- src: https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0/blob/master/Hardware/BIGTREETECH%20Octopus%20-%20SIZE.pdf
- src: https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0/blob/master/Hardware/readme.txt

### SKR 3  ·  `btt_skr_3`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 109.67 × 84.3 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 101.85×76.3 mm
- **Connectors:** Motor (X/Y/Z/Z1/E)/fan headers along top edge; USB, SD card, WiFi module and SERVO/Probe/TFT/EXP headers bottom edge; power and bed/hotend terminals on left edge.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Overall dims and rectangular pitch (101.85 x 76.30) HIGH confidence from official SIZE PDF. Hole diameter and thickness assumed. In-repo STEP file (BIGTREETECH SKR 3.step) has exact hole centers. Mounting: 4 corner holes forming a rectangle. Center-to-center pitch 101.85 mm (X) x 76.30 mm (Y), read from official SIZE drawing (overall board 109.67 x 84.30 mm). Screw size M3 and 3.2 mm clearance are family convention, not explicitly labeled. Source: https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203)/BIGTREETECH%20SKR%203-SIZE.pdf
- src: https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203)/BIGTREETECH%20SKR%203-SIZE.pdf
- src: https://github.com/bigtreetech/SKR-3

### SKR 3 EZ  ·  `btt_skr_3_ez`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 109.67 × 84.3 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 101.85×76.3 mm
- **Connectors:** Motor/fan headers (XM/YM/ZM/Z1M/EOM/E1M) top edge; USB, SD-M, CAN-FD, TFT, PS-ON, EXP1/EXP2 and SERVOS/Probe bottom edge; power & bed/hotend terminals on left edge.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Footprint identical to SKR 3, confirmed from the SKR 3 EZ SIZE PDF. Hole diameter and thickness assumed. STEP file in-repo for exact coordinates. Mounting: Same PCB footprint and mounting pattern as the SKR 3 (the EZ is the EZ-driver variant on the identical board outline). Official SIZE drawing confirms 109.67 x 84.30 mm with the 4-corner-hole rectangle, pitch 101.85 (X) x 76.30 (Y). Source: https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203%20EZ)/BIGTREETECH%20SKR%203%20EZ%20V1.0-SIZE.pdf
- src: https://github.com/bigtreetech/SKR-3/blob/master/Hardware%20(SKR%203%20EZ)/BIGTREETECH%20SKR%203%20EZ%20V1.0-SIZE.pdf

### SKR Mini E3 V3  ·  `btt_skr_mini_e3_v3`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 103.75 × 70.25 mm, 1.6 mm thick
- **Mounting:** 6× M3 (Ø3.2), other, pitch —×— mm
- **Connectors:** Stepper/endstop/fan headers along top edge (XM/YM/ZM/EM); POWER, heated- bed and hotend screw terminals on bottom-left edge; USB-C, TFT/EXP and thermistor/probe headers clustered bottom and right. Right edge has a tab carrying the I/O / display connector.
- **Notes:** Confidence medium - NOT buildable, and 2026-09-09 turned up a CONFLICT between the two vendor artifacts that has to be resolved before this record is trusted. The vendor SIZE drawing (BTT E3 SKR MINI V3.0_SIZE_20220301.pdf) is properly dimensioned and shows FIVE ringed mounting holes, with edge callouts 23.39/3.22, 18.20/3.02, 5.53/32.05, 37.34/29.41 and 2.56/2.53 against a 103.75 x 70.25 outline. The vendor STEP models only TWO holes of mount size (Ø3.1, 40.0 mm apart on one y), and neither matches a drawing callout under any reflection of the board frame. The record's mount_hole_count of 6 matches neither artifact. Board outline 103.75 x 70.25 is confirmed by both. Hole count and coordinates are left as they were rather than half-corrected from an unreliable read: the drawing's dimension text is vector-outlined rather than extractable text, so the five callouts were read visually and have not been fitted. Resolve by circle-fitting the drawing's rings against the printed chain, or with calipers. Sources: https://raw.githubusercontent.com/bigtreetech/BIGTREETECH-SKR-mini-E3/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0/Hardware/BTT%20E3%20SKR%20MINI%20V3.0_SIZE_20220301.pdf ; https://raw.githubusercontent.com/bigtreetech/BIGTREETECH-SKR-mini-E3/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0/3D/BTT%20E3%20SKR%20MINI%20V3.0.step
- src: https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V3.0/Hardware/BTT%20E3%20SKR%20MINI%20V3.0_SIZE_20220301.pdf
- src: https://global.bttwiki.com/SKR%20MINI%20E3.html

### SKR Pico  ·  `btt_skr_pico`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 85.0 × 56.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.75), rectangular, pitch 58.0×49.0 mm
  - holes (x,y mm): [[3.5, 3.5], [61.5, 3.5], [3.5, 52.5], [61.5, 52.5]]
- **Connectors:** Stepper driver sockets (E/X/Y/Z) across the top; USB-C and VBED/I-O on the left edge; motor, endstop (X/Y/Z-STOP), heater/fan and thermistor terminals/headers along the bottom and right edges.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Overall dims, 58 x 49 pitch and 3.50 mm inset HIGH confidence from official SIZE PDF (corroborated by RPi-compatible-mount note). M2.5 / 2.75 mm hole dia inferred from RPi standard (not labeled). holes_xy computed, not directly dimensioned. Mounting: Deliberately matches the Raspberry Pi Model B / Pi 4 mounting footprint: 58.00 x 49.00 mm hole rectangle, M2.5 screws, 3.50 mm in from two edges. Read from official SIZE PDF (overall 85.00 x 56.00 mm). holes_xy computed from the inset+pitch (origin = bottom-left PCB corner); board outline has castellated/notched edges so corner is nominal. hole_dia 2.75 mm is the RPi-standard M2.5 clearance. Source: https://github.com/bigtreetech/SKR-Pico/blob/master/Hardware/BTT%20SKR%20Pico%20V1.0-SIZE.pdf mount_hole_frame pcb_corner (2026-10-10): the SIZE.pdf dimensions the left-column holes 3.50 mm in from the left edge and 3.50 mm in from the top and bottom edges of the 85.00 x 56.00 mm outline (58.00 mm horizontal and 49.00 mm vertical pitch), so mount_holes_xy is in the PCB-corner frame and the board footprint can be drawn around them.
- src: https://github.com/bigtreetech/SKR-Pico/blob/master/Hardware/BTT%20SKR%20Pico%20V1.0-SIZE.pdf
- src: https://github.com/bigtreetech/SKR-Pico

### SKRat V1.0  ·  `btt_skrat_v1_0`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `bigtreetech.yaml`
- **PCB:** 109.67 × 84.3 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 101.35×76.1 mm
- **Connectors:** Motor headers (XM/YM/ZMA/ZMB/E0M/E1M) along top edge above the driver sockets; power (DCIN/VBED/HB) and heater screw terminals on left edge; fan (FAN0-3), thermistor (TH0-3) and USB along bottom edge; EXP1/EXP2, CAN, endstop and RGB headers on right edge.
- **Notes:** Confidence high — Tier-1 (vendor drawing, read 2026-07-27). Same 109.67 x 84.30 outline as the SKR 3 but the hole pitch is NOT identical: 101.35 (X) x 76.10 (Y) vs the SKR 3's 101.85 x 76.30 — 0.50/0.20 mm narrower. An SKR 3 clearance-hole mount fits by hole slop (field-confirmed on a physical print 2026-07-27), but tap/heat-set standoffs must use these SKRat numbers. Bottom hole centers 4.00 mm above the bottom edge (top offset 4.20 — the pattern sits 0.10 mm below the outline centreline; negligible for plate sizing). Hole diameter and screw size are not dimensioned on the drawing — M3 / 3.2 mm are SKR-family convention. Thickness assumed. In-repo STEP (Hardware/) has exact centers. Source: https://github.com/bigtreetech/SKRat/blob/master/Hardware/BTT_SKRat_V1.0_SIZE.pdf
- src: https://github.com/bigtreetech/SKRat/blob/master/Hardware/BTT_SKRat_V1.0_SIZE.pdf
- src: https://global.bttwiki.com/SKRat.html

### U2C V2 (V2.0/V2.1)  ·  `btt_u2c_v2`

- **Category:** usb_can_bridge · **Mounts on:** bay · **Confidence:** medium · **Source file:** `bigtreetech.yaml`
- **PCB:** 85.45 × 25.35 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø—), rectangular, pitch —×19.23 mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Left short edge: USB Type-C (CAN_IN to host). Right short edge: 4-pin screw terminal (Power + CAN_OUT). Mid-board: additional CAN_OUT JST headers (3 CAN outputs on the '-3' variant). Connectors exit both short ends.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). Overall L/W (85.45 x 25.35), 19.23 mm vertical hole pitch and 2.00 mm edge inset read directly from the official dimension drawing (HIGH on those). Hole diameter, X-pitch, screw size, thickness NOT published. Overall MEDIUM because hole geometry is incomplete. Mounting: Official BTT dimension drawing: overall 85.45 x 25.35 mm. Four mounting holes, one near each corner. Drawing labels a 2.00 mm inset from the right edge to the hole centers and a 19.23 mm vertical pitch. The horizontal (X) pitch and hole diameter are NOT labeled -> null. M3 is the community-standard screw (not BTT-stated). Source: https://global.bttwiki.com/U2C.html
- src: https://global.bttwiki.com/U2C.html
- src: https://global.bttwiki.com/img/U2C/U2C_Dimension.webp
- src: https://github.com/bigtreetech/docs/blob/master/docs/U2C.md

### U2C V3  ·  `btt_u2c_v3`

- **Category:** usb_can_bridge · **Mounts on:** bay · **Confidence:** low · **Source file:** `bigtreetech.yaml`
- **PCB:** — × — mm, — mm thick
- **Mounting:** —× — (Ø—), —, pitch —×— mm
- **Connectors:** N/A - product not confirmed to exist.
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). DO NOT generate geometry for this entry. No U2C V3 found in BTT wiki, BTT docs GitHub, or community klipper_canbus docs (as of 2026-06). If a BOM truly needs a V3, confirm the SKU with BTT first - the part likely does not exist or is mislabeled. Mounting: NO authoritative evidence that a "U2C V3" product exists. BTT's official lineage is V1.0/V1.1 (STM32F072C8) and V2.0/V2.1 (STM32G0B1C8). The "U2C 3" / "V2.1-3" naming seen in listings refers to "3 CAN OUTPUTS", NOT hardware version 3. Treat as nonexistent unless a new revision is confirmed. Use the btt_u2c_v2 entry for all current U2C dimensional data. Source: https://global.bttwiki.com/U2C.html
Re-verified 2026-10-12: global.bttwiki.com is network-egress-blocked this session, but fetched https://github.com/bigtreetech/U2C directly (reachable) -- the repo's README/datasheets only document V1.0 and V1.1 hardware (BIGTREETECH U2C V1.0.pdf / V1.1.pdf), with no V3 (or V2) hardware folder, release, or mention anywhere in the repo. A web search for "BIGTREETECH U2C V3 CAN bridge board" likewise returned nothing beyond V1.0/V1.1/V2.0/V2.1 retailer listings and BTT's own wiki pages. This is a second, independent primary source (BTT's own GitHub repo, not just the wiki) corroborating that no U2C V3 exists. No change made; confidence stays low/Tier-3; non-existence conclusion stands.
- src: https://global.bttwiki.com/U2C.html
- src: https://github.com/bigtreetech/docs/blob/master/docs/U2C.md
- src: https://maz0r.github.io/klipper_canbus/controller/u2c.html
- src: https://github.com/bigtreetech/U2C

## Duet3D

### Duet 2 WiFi / Ethernet  ·  `duet2_wifi_ethernet`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 123.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M4 (Ø4.2), rectangular, pitch 115.0×92.0 mm
  - holes (x,y mm): [[4.0, 4.0], [119.0, 4.0], [4.0, 96.0], [119.0, 96.0]]
- **Clearance:** standoff 6 mm, top component — mm
- **Notes:** CORRECTED 2026-07-24: pitch_x/pitch_y (and holes_xy axes) were swapped relative to this record's pcb_length_mm(123)/pcb_width_mm(100) convention -- old pitch_y=115 exceeded the 100 mm width outright, and old holes_xy put y up to 119, 19 mm outside the claimed width. Re-derived from the official KiCad source (Duet2.kicad_pcb): 4x "complib:Fixing_M4" (np_thru_hole, drill 4.20116 mm) at absolute (176.21,155.862),(84.211,40.8635),(84.211,155.862),(176.21,40.8635); Edge.Cuts bbox (80.21066,36.86302)-(180.21046,159.86252) = 100 x 123 mm, confirming pcb_length=123/pcb_width=100 were already correct. Relative to the board corner, using this DB's x=along-length/y=along-width convention: (4,4),(119,4),(4,96),(119,96) -- pitch_x=115 (along the 123 mm length, 4 mm inset each side), pitch_y=92 (along the 100 mm width, 4 mm inset each side); this is the byte-for-byte-identical pattern found on the Duet 3 Mini 5+. Confidence high — Tier-1 (vendor CAD/drawing). Thickness 1.6 mm standard, not annotated. Mounting: WiFi and Ethernet variants share one PCB. Hole pattern is identical to the Duet 3 Mini 5+ (the Mini uses Ø4.3 mm; Duet 2 uses Ø4.2 mm -- negligible 0.1 mm, both clear M3 and M4). Commonly mounted with M3. Source: https://raw.githubusercontent.com/Duet3D/Duet-2-Hardware/master/Duet2/Duet2v1.06/Duet2.kicad_pcb
- src: https://github.com/Duet3D/Duet-2-Hardware/blob/master/Duet2/Duet2v1.06/Duet2.kicad_pcb
- src: https://docs.duet3d.com/Duet3D_hardware/Duet_2_family/Duet_2_WiFi_Ethernet_Hardware_Overview

### Duet 3 Mainboard 6HC  ·  `duet3_6hc`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 140.0 × 134.0 mm, 1.6 mm thick
- **Mounting:** 4× M4 (Ø4.3), rectangular, pitch 130.0×124.0 mm
  - holes (x,y mm): [[5.0, 5.0], [135.0, 5.0], [5.0, 129.0], [135.0, 129.0]]
- **Clearance:** standoff 8 mm, top component — mm
- **Connectors:** USB + RJ45/Ethernet on one short edge; CAN_OUT on a long edge. PT100/ thermocouple daughterboard header (2.54 mm) interior at approx [84,81].
- **Notes:** CORRECTED 2026-07-24: pitch_x/pitch_y (and the matching holes_xy axes) were swapped relative to this record's own pcb_length_mm(140)/pcb_width_mm(134) convention -- the old holes_xy put y up to 135, 1 mm outside the claimed 134 mm width. Re-derived from the official KiCad source (Duet3_MB_6HC.kicad_pcb): 4x MountingHole_4.3mm_M4 footprints at absolute (149,115),(149,245),(25,245),(25,115); Edge.Cuts bbox (20,110)-(154,250) = 134 x 140 mm, confirming pcb_length=140/pcb_width=134 were already correct. Relative to the board corner (using this DB's x=along-length, y=along-width convention) the holes are (5,5),(135,5),(5,129),(135,129) -- pitch_x=130 (along the 140 mm length, 5 mm inset each side), pitch_y=124 (along the 134 mm width, 5 mm inset each side). Confidence high — Tier-1 (vendor CAD/drawing), outline + holes confirmed via KiCad. Thickness 1.6 mm is standard but not explicitly annotated in the drawings. Holes are isolated (non-plated) with a ~2.2 mm keep-out ring. Drilled Ø4.3 mm (M4 clearance) but Duet's own guides specify M3 screws. Source: https://raw.githubusercontent.com/Duet3D/Duet3-Mainboard-6HC/master/Duet3_Mainboard_6HC_v1.02/CAD/Duet3_MB_6HC.kicad_pcb
- src: https://github.com/Duet3D/Duet3-Mainboard-6HC/blob/master/Duet3_Mainboard_6HC_v1.0/Duet3_MB_6HC_v0.6%26later_Dimensions.svg
- src: https://github.com/Duet3D/Duet3-Mainboard-6HC/blob/master/Duet3_Mainboard_6HC_v1.02/CAD/Duet3_MB_6HC.kicad_pcb
- src: https://docs.duet3d.com/Duet3D_hardware/Duet_3_family/Duet_3_Mainboard_6HC_Hardware_Overview

### Duet 3 Mainboard 6XD  ·  `duet3_6xd`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 140.0 × 115.0 mm, 1.6 mm thick
- **Mounting:** 4× M4 (Ø4.3), rectangular, pitch 130.0×105.0 mm
  - holes (x,y mm): [[5.5, 5.5], [135.0, 5.0], [5.0, 110.0], [135.0, 110.0]]
- **Clearance:** standoff 8 mm, top component — mm
- **Connectors:** External-driver mainboard; differential driver outputs.
- **Notes:** CORRECTED 2026-07-24: pitch_x/pitch_y (and holes_xy axes) were swapped relative to this record's pcb_length_mm(140)/pcb_width_mm(115) convention -- old pitch_y=129.5 exceeded the 115 mm width outright, and old holes_xy put y up to 135, 20 mm outside the claimed width. Re-derived from the official KiCad source (Duet3_MB_6XD.kicad_pcb): 4x MountingHole_4.3mm_M4 at absolute (130,115),(130,245),(25,245),(25.5,115.5); Edge.Cuts bbox (20,110)-(135,250) = 115 x 140 mm, confirming pcb_length=140/pcb_width=115 were already correct. Relative to the board corner, using this DB's x=along-length/y=along-width convention: (5.5,5.5),(135,5),(5,110),(135,110) -- pitch_x=130 (along the 140 mm length; same 130 mm rail spacing as the 6HC, sharing an enclosure family), pitch_y=105 (along the 115 mm width, from the 3 holes on a clean grid). The 4th hole (bottom-left) sits at [5.5,5.5], a real ~0.5 mm offset from the 5 mm grid of the other three, confirmed in the KiCad source -- treat that corner as medium confidence. Two interior Ø2.5 mm holes are a daughterboard mount, not chassis mounting. Source: https://raw.githubusercontent.com/Duet3D/Duet3-Mainboard-6XD/master/v1.01/CAD/Duet3_MB_6XD.kicad_pcb
- src: https://github.com/Duet3D/Duet3-Mainboard-6XD/blob/master/v1.01/CAD/Duet3_MB_6XD.kicad_pcb
- src: https://docs.duet3d.com/Duet3D_hardware/Duet_3_family/Duet_3_Mainboard_6XD_Hardware_Overview

### Duet 3 Mini 5+  ·  `duet3_mini5plus`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 123.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M4 (Ø4.3), rectangular, pitch 115.0×92.0 mm
  - holes (x,y mm): [[4.0, 4.0], [119.0, 4.0], [4.0, 96.0], [119.0, 96.0]]
- **Clearance:** standoff 6 mm, top component — mm
- **Connectors:** Stepper-driver connectors mirrored to the opposite side vs Duet 2.
- **Notes:** CORRECTED 2026-07-24: pitch_x/pitch_y (and holes_xy axes) were swapped relative to this record's pcb_length_mm(123)/pcb_width_mm(100) convention -- old pitch_y=115 exceeded the 100 mm width outright, and old holes_xy put y up to 119, 19 mm outside the claimed width. Re-derived from the official KiCad source (Duet3_5+_Wifi.kicad_pcb): 4x MountingHole_4.3mm_M4 at absolute (24,131),(116,246),(24,246),(116,131); Edge.Cuts bbox (20,127)-(120,250) = 100 x 123 mm, confirming pcb_length=123/pcb_width=100 were already correct. Relative to the board corner, using this DB's x=along-length/y=along-width convention: (4,4),(119,4),(4,96),(119,96) -- pitch_x=115 (along the 123 mm length, 4 mm inset each side), pitch_y=92 (along the 100 mm width, 4 mm inset each side). Confidence high — Tier-1 (vendor CAD/drawing). Thickness 1.6 mm standard, not annotated. Mounting: Footprint is byte-for-byte identical to the Duet 2 WiFi/Ethernet (same 100x123 outline, 115x92 pitch, 4 mm inset) -- one mount fits both. Drilled Ø4.3 mm (M4 clearance); Duet documents fixing with 4x M3 6mm screws. The commonly cited "117x89" figure is WRONG. Source: https://raw.githubusercontent.com/Duet3D/Duet3-Mini5plus/main/v1.02_wifi/Duet3_5+_Wifi_v1.02_KiCAD/Duet3_5+_Wifi.kicad_pcb
- src: https://github.com/Duet3D/Duet3-Mini5plus/blob/main/v1.02_wifi/Duet3_5+_Wifi_v1.02_KiCAD/Duet3_5+_Wifi.kicad_pcb
- src: https://docs.duet3d.com/Duet3D_hardware/Duet_3_family/Duet_3_Mini_5+_Hardware_Overview

### Duet 3 Toolboard 1LC  ·  `duet3_toolboard_1lc`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 54.0 × 47.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 34.0×34.0 mm
  - holes (x,y mm): [[13.0, 4.0], [47.0, 4.0], [13.0, 38.0], [47.0, 38.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Heater/CAN/5V on top edge; VIN top-right; DRIVER bottom-right; IO on left.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). From official dimension SVG. Thickness 1.6 mm standard, not annotated. Mounting: Square 34x34 mm hole pattern, but offset toward the lower-left of the board (NOT centred): 13 mm from left edge / 7 mm from right; 4 mm from bottom / 9 mm from top. Source: https://github.com/Duet3D/Duet3-Toolboard-1LC/blob/master/ToolBoard_1LC_v1.0/Duet3_TB_1LC_v1.0_Dimensions.svg
- src: https://github.com/Duet3D/Duet3-Toolboard-1LC/blob/master/ToolBoard_1LC_v1.0/Duet3_TB_1LC_v1.0_Dimensions.svg
- src: https://docs.duet3d.com/Duet3D_hardware/Duet_3_family/Duet_3_Toolboard_1LC

### Duet3D PT100 temperature daughterboard v1.1  ·  `duet3d_pt100_daughterboard`

- **Category:** thermocouple_amp · **Mounts on:** bay · **Confidence:** high · **Source file:** `duet3d.yaml`
- **PCB:** 31.74 × 26.16 mm, 1.6 mm thick
- **Mounting:** 2× — (Ø2.54), 2-hole, pitch 5.08×— mm
  - holes (x,y mm): [[9.76, 13.05], [4.68, 13.05]]
- **Connectors:** 2x5 (10-pin) 2.54 mm header plugs into Duet expansion/SPI header; screw terminals for PT100 wires.
- **Notes:** CORRECTED 2026-07-24: previous record had mount_pitch_x_mm=38.5 with holes at y=0/38.5 -- physically impossible (38.5 mm exceeds the 31.74 mm board length AND the 26.16 mm width). Re-extracted directly from the official KiCad source (MAXTempRTD.kicad_pcb): footprint P3 (F.Cu) at (72.64456,56.41594) carries a non-plated pillar hole at local (0,-19.25066); footprint P4 (B.Cu, MAX_TEMP_DB_inv, rotated 180) at (72.64456,51.33594) carries one at local (0,19.25066). Board Edge.Cuts bbox is (59.59856,27.40444)-(85.76056,59.14644) = 26.162 x 31.742 mm, confirming pcb_length/width were already correct. Relative to the board corner the two pillar holes sit at (13.05, 9.76) and (13.05, 4.68) -- collinear, 5.08 mm apart (exactly 2x the 2.54 mm header pitch), NOT 38.5 mm apart. Confidence high — Tier-1 (vendor CAD), holes Ø2.54 mm NPTH confirmed. Mounting is a supplied plastic snap-in pillar through these two NPTH holes, not an M-screw. Source: https://raw.githubusercontent.com/Duet3D/TempDaughterboards/master/MAXTempRTD/MAXTempRTD.kicad_pcb
- src: https://github.com/Duet3D/TempDaughterboards/tree/master/MAXTempRTD
- src: https://docs.duet3d.com/Duet3D_hardware/Accessories/PT100_Temperature_Daughterboard

## Fotek

### Fotek SSR-25DA solid state relay (SSR-DA series body)  ·  `fotek_ssr_25da`

- **Category:** ssr · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 57.4 × 44.8 mm, 28.0 mm thick
- **Mounting:** 2× M4 (Ø4.8), 2-hole, pitch 47.6×— mm
  - holes (x,y mm): [[4.9, 22.4], [52.5, 22.4]]
- **Connectors:** 4 screw terminals: input 3-32 VDC (terminals 3,4), output 24-480 VAC (terminals 1,2).
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (22.4, per holes_xy) on the long axis, a collinear 2-hole pattern, so a y-pitch does not exist. Confidence medium — Tier-2/3 (outline firm, pitch inferred). SSR-DA series body ~57.4 x 44.8 x 28 mm and ~47.6 mm hole spacing for M4 are the well-known Fotek standard, but the exact figures were NOT read off the datasheet drawing directly (datasheet sites returned 403/were not fetched). Multiple distributor listings give ~63 x 45 x 23 mm overall incl. terminals; housing footprint vs overall differs. CONFIRM hole spacing on the actual unit before a tight-tolerance bracket. SSR-40DA = same housing. Mounting: Standard Fotek SSR-DA series housing ~57.4 x 44.8 x 28 mm. Two Ø4.8 mm mounting holes (M4) ~47.6 mm apart on the long axis. SSR-40DA shares the SAME housing and hole pattern (only current rating differs). Source: https://www.fotek.com.tw/en-gb/product-category/143
- src: https://www.fotek.com.tw/en-gb/product-category/143
- src: https://www.alldatasheet.com/datasheet-pdf/pdf/1132522/FOTEK/SSR-25DA.html

## Fysetc

### Catalyst V2.0  ·  `fysetc_catalyst_v2_0`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 107.23 × 133.75 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch —×— mm
- **Connectors:** CM68 (RK3568) SBC carrier + STM32 motion MCU, 4x driver, 15A bed MOS, multi-voltage fans. Mounts in Voron 0 with a printed mount/shim (community mounts exist on Printables).
- **Notes:** Confidence medium — Tier-1 outline, hole pattern still unconfirmed. Re-verified 2026-12-21: extracted hardware/CATALYST Board V2.0 STEP.rar (unrar) and loaded CATALYST Board V2.0.step with OCCT (OCP bindings). PCB solid bounding box 107.229 x 133.750 mm (not a rectangle — a hexagon with two clipped top corners, matching the chamfers visible on PinsOut.png); pcb_length_mm/pcb_width_mm null -> 107.23 / 133.75 (envelope, not exact footprint — mount_hole_frame deliberately left unset). pcb_thickness_mm 1.6 confirmed (solid measured 1.607 mm). Mount holes: the STEP contains EIGHT Ø3.2 mm through-holes (full-depth cylindrical bores, M3 clearance), not four. Four of them — local coords (13.75, 87.61), (82.75, 87.61), (13.75, 124.53), (82.75, 124.53) in the PCB bounding-box frame — form a clean axis-aligned rectangle (pitch_x 69.00 mm, pitch_y 36.92 mm) and are the strongest candidate for the "4 corner" mounting pattern PinsOut.png shows (two visibly larger copper-ringed pads near the top edge and two at mid-height). The other four Ø3.2 holes — (13.75, 22.94), (82.75, 3.55), (37.16, 128.41), (59.86, 128.41) — are the same diameter but do not form a second clean rectangle and may be SBC-module or thermal/ground vias rather than case-mount screws. Could not disambiguate with certainty from CAD + PinsOut.png alone (no vendor dimensioned drawing, board not in hand) — left mount_pitch_x_mm/ mount_pitch_y_mm/mount_holes_xy null rather than commit to the candidate rectangle; flagging the 69.00 x 36.92 mm figures here for a human to confirm against the physical board before cutting a mount. DO NOT design a mount hole pattern from this entry without that confirmation. Source: https://github.com/FYSETC/Catalyst_Kit_V2.0 (hardware/CATALYST Board V2.0 STEP.rar, extracted and measured 2026-12-21).
- src: https://github.com/FYSETC/Catalyst_Kit_V2.0 (hardware/CATALYST Board V2.0 STEP.rar, PinsOut.png)
- src: https://www.fysetc.com/products/fysetc-catalyst-motherboard-based-on-arm-a55-m4-support-spi-and-uart-for-tmc2209-voron-v0-high-quality-3d-printer-parts

### Cheetah V2.0  ·  `fysetc_cheetah_v2_0`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 101.5 × 72.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch —×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F401, 4x onboard 2209, EXP display headers, used on Voron 0.1.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). PCB size high-confidence. Hole pattern = Creality Ender 3 footprint (vendor-stated compatibility) but exact coordinates not given by FYSETC — cross-check against an Ender 3 board template before cutting. Mounting: Wiki: "101.5mm x 72mm, Compatible with the Creality ender 3 motherboard size". COPIES the Creality Ender 3 / Ender 5 mounting footprint (4 holes), so Ender 3 board mounts fit. FYSETC does not restate the Ender 3 hole coordinates; use the documented Ender 3 board pattern. STM32F401, 4x onboard TMC2209. Source: https://wiki.fysetc.com/Cheetah_Board_V20/
- src: https://wiki.fysetc.com/Cheetah_Board_V20/
- src: https://github.com/FYSETC/FYSETC-Cheetah-v2

### Cheetah V3.0  ·  `fysetc_cheetah_v3_0`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 101.4 × 73.41 mm, 1.6 mm thick
- **Mounting:** 5× M3 (Ø3.2), other, pitch —×— mm
  - holes (x,y mm): [[3.51, 35.05], [21.44, 70.12], [35.28, 32.44], [83.44, 70.12], [98.96, 5.58]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F446 180MHz, BLTouch + CAN headers, 5V@SBC power, multi-voltage fans, EXP1/EXP2.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from the vendor STEP (Cheetah_V3.0.step). THREE CORRECTIONS to the prior record, all of which would have produced a wrong plate had the pitches ever been filled in: the board has FIVE mount holes, not four; the layout is irregular, not 'rectangular'; and the outline is 101.396 x 73.406, not 101.5 x 72.0 (the width was off by 1.4 mm). Five Ø3.2 through-holes taken from the cylinder axes of the PCB solid. pitch_x/pitch_y stay null because no pair of pitches describes this layout - mount_holes_xy is the only honest form. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. Not transferred to fysetc_cheetah_v2_0, which has no vendor CAD of its own. Source: https://raw.githubusercontent.com/FYSETC/Cheetah_V3.0/main/Hardware/Cheetah_V3.0.step
- src: https://wiki.fysetc.com/Cheatah_Board_V30/
- src: https://github.com/FYSETC/Cheetah_V3.0 (Hardware/CHEETAH V3.0 Position.pdf, Cheetah_V3.0.step)

### ERB (Enraged Rabbit Burrow Board)  ·  `fysetc_erb`

- **Category:** toolhead_can · **Mounts on:** frame · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 91.0 × 35.0 mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø—), other, pitch —×— mm
- **Connectors:** RP2040-based ERCF controller (the 'Burrow' board). V2 adds CANBUS, 20x30 heatsink, 4-pin Power+USB/CAN connector. Drives ERCF steppers/servo/sensors. Designed as drop-in replacement footprint compatible with the ERCF EASY-BRD 'Rabbit Burrow' mount.
- **Notes:** No .kicad_pcb published: repo ships only DWG (binary), 3D PDF, GERBER.rar and STEP. Outline 91x35mm from vendor listing (Amazon FYSETC V1.0 '91x35mm'); matches EASY-BRD measured 90.8x35.56mm since both use the shared 'Rabbit Burrow' mount, so outline is firm. Mounting hole positions/diameter NOT authoritatively measured -- assume same pattern as ERCF EASY-BRD (3x M3) but VERIFY by parsing V2.0/CAD/'ERB V2.0.DWG' or V2.0/CAD/'ERB V2.0.step' before trusting hole coords.
- src: https://github.com/FYSETC/FYSETC-ERB
- src: https://www.amazon.com/FYSETC-91x35mm-Motherboard-Compatible-Accessories/dp/B0BKKMYN4J

### Mini12864 Panel (RGB) V2.1  ·  `fysetc_mini12864_rgb_v2_1`

- **Category:** accessory · **Mounts on:** housed · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 104.99 × 47.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 93.0×41.0 mm
  - holes (x,y mm): [[6.0, 3.0], [99.0, 3.0], [6.0, 44.0], [99.0, 44.0]]
- **Connectors:** Sitronix ST7567 128x64 LCD with RGB indicator, SD card slot (side or vertical), SPI to host, 2x EXP ribbon headers. 3D-printable case/mount STLs available.
- **Notes:** Location housed (owner ruling 2026-12-19): the display seats in the printer's own printed display case, so no separate mount is made for it. CORRECTED 2026-07-24: pitch_x/pitch_y were swapped relative to this record's own pcb_length_mm(104.99)/pcb_width_mm(47) convention -- old pitch_y=93 exceeded the 47 mm width outright (impossible). Re-read the vendor dimension drawing (12864mini(RGB)_V2.1_dwg.pdf): the panel is drawn tall/narrow, with "93" dimensioning the VERTICAL (long-axis) hole spacing and "41" the HORIZONTAL (short-axis) spacing -- i.e. pitch_x=93 (along the 104.99 mm length), pitch_y=41 (along the 47 mm width). Both headline numbers (41, 93) were already correct in the prior record; only the x/y axis assignment was backwards. holes_xy added (medium confidence, assumed symmetric centering): x margins (104.99-93)/2=5.995≈6.0 mm, y margins (47-41)/2=3.0 mm exact -> corners (6,3),(99,3),(6,44),(99,44). Confidence high on length/width/pitch magnitudes (read directly off the vendor drawing); medium on the exact holes_xy corner precision (inset symmetry assumed, not separately dimensioned on the drawing). Standard Mini12864 footprint — interchangeable with BTT/Voron Mini12864 mounts. Hole diameter (3.2) inferred, not annotated. V2.0 shares the same outline (separate dwg in repo). Source: https://raw.githubusercontent.com/FYSETC/FYSETC-Mini-12864-Panel/master/hardware/V2.1/12864mini%EF%BC%88RGB%EF%BC%89_V2.1_dwg.pdf
- src: https://github.com/FYSETC/FYSETC-Mini-12864-Panel (hardware/V2.1/12864mini(RGB)_V2.1_dwg.pdf)
- src: https://wiki.fysetc.com/Mini12864_Panel/

### S6 V1.2  ·  `fysetc_s6_v1_2`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 117.0 × 87.0 mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø3.2), rectangular, pitch —×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F446VET6, 6 driver sockets, XH connectors.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). PCB size high-confidence (wiki). Hole pattern unverified (null). Shares footprint with FYSETC F6. Mounting: Wiki: "Compact size: 117mm x 87mm, Same as F6" — shares the FYSETC F6 PCB outline, so F6 mounts/holders fit. Mounting hole count and spacing not published by FYSETC; many Thingiverse F6 cases work. V1.2 and V2.1 share this outline. Source: https://wiki.fysetc.com/FYSETC_S6/
- src: https://wiki.fysetc.com/FYSETC_S6/
- src: https://github.com/FYSETC/FYSETC-S6

### SB CAN Toolhead (V1.1 / V1.3)  ·  `fysetc_sb_can_toolhead`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 47.32 × 39.03 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 11.98×12.77 mm
  - holes (x,y mm): [[10.19, 14.3], [22.17, 27.07]]
- **Connectors:** STM32F072, onboard 2209, ADXL345, Micro-USB (firmware/DFU), HE0 (XH2.54 2P, 4A), CAN. Mounts behind the Stealthburner front; 2.5 m 4-core CAN cable included.
- **Notes:** Confidence high — Tier-1 (vendor CAD). Re-verified 2026-12-21: loaded SB CAN TOOLHEAD V1.1.step (repo FYSETC/FYSETC_SB_CAN_TOOLHEAD) with OCCT (OCP bindings) rather than relying on the DXF/Position.pdf, which (confirmed again this session) carries no printed dimensions. PCB solid bounding box 47.316 x 39.031 mm — pcb_length_mm/pcb_width_mm null -> 47.32 / 39.03. Outline is an octagon with clipped corners (9-point convex hull), not a rectangle, so mount_hole_frame is deliberately left unset (pcb_corner would overclaim a rectangular footprint). The board's only two Ø3.2 mm through-holes (cylinder bores, full 1.804 mm depth) sit on a DIAGONAL, not a shared row/column: local coords (10.19, 14.30) and (22.17, 27.07) in the PCB bounding-box frame, i.e. dX 11.98 / dY 12.77 — mount_pattern "rectangular" -> "linear" to match (same convention as the sibling btt_ebb_sb2209_rp2040 record for this HartK-derived Stealthburner toolhead PCB family). mount_pitch_x/y_mm and mount_holes_xy null -> measured; mount_hole_dia_mm 3.2 confirmed exactly. pcb_thickness_mm kept at 1.6 (standard FR4, consistent with the rest of this dataset) though the STEP's modeled slab measures 1.804 mm — likely solder-mask/conformal allowance baked into the exported solid rather than a true substrate change; flagging the discrepancy rather than silently changing a long-established value. mount_inset_from_edge_mm left null: the two holes have different insets (the diagonal pair is not symmetric), so no single scalar describes it. Confirms the wiki's "two holes with heat inserts" / Stealthburner SB-board footprint claim. Source: https://github.com/FYSETC/FYSETC_SB_CAN_TOOLHEAD (SB CAN TOOLHEAD V1.1.step, measured 2026-12-21).
- src: https://github.com/FYSETC/FYSETC_SB_CAN_TOOLHEAD (SB CAN TOOLHEAD V1.1.step, DXF, Position.pdf)
- src: https://wiki.fysetc.com/SB%20CAN%20ToolHead/

### Spider King V1.0  ·  `fysetc_spider_king_v1`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 177.0 × 108.0 mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø3.2), rectangular, pitch —×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Up to 10 stepper drivers, isolated CAN, ESP32/WiFi, multiple Pi links. Large board.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). PCB size high-confidence (wiki "177mm*108mm"). Hole pattern entirely unverified — null. thickness_mm assumed 1.6 (typical), not vendor-stated. Mounting: 10-axis industrial mainboard with swappable "King" MCU core (RP2040 / F446 / F407 / H7xx). Wiki states "very small size of 177mm*108mm". Mounting hole count/pattern not published. Source: https://wiki.fysetc.com/FYSETC-SPIDER-KING/
- src: https://wiki.fysetc.com/FYSETC-SPIDER-KING/
- src: https://github.com/FYSETC/FYSETC-SPIDER-KING

### Spider Pro V1.2  ·  `fysetc_spider_pro_v1_2`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 179.0 × 109.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 92.0×92.0 mm
  - holes (x,y mm): [[33.76, 14.2], [33.76, 106.2], [125.76, 14.2], [125.76, 106.2]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Spider Pro is the higher-spec Spider with onboard isolated CAN etc.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). length/width and the 92x92 mm 4-hole pattern measured from vendor DXF (high). Hole-center origin is the DXF frame, not necessarily PCB corner — re-zero to the OUTLINE bbox before use. Mounting: Measured directly from the vendor CAD file SPIDER_PRO_V1.2_CAD.dxf. PCB OUTLINE layer bbox = 179.0 x 109.0 mm. Four mounting holes form a 92 x 92 mm rectangular pattern at the listed centers (origin = DXF coordinate frame, NOT guaranteed to be the bottom-left PCB corner; the outline starts near X=26.8/Y=5.7 in the same frame, so subtract that offset if you need corner-relative coords). The hole circles read r=3.1 mm (copper ring/keepout); actual drill is M3 clearance (~3.2 mm). Two additional r=3.0 holes near the right edge at ~(201.7,18.3)/(201.7,102.1) appear to be secondary fixings. Spider Pro is a LARGER board than the standard Spider (155.3x76.5) — do not interchange mounts. Source: https://github.com/FYSETC/Spider_Pro/blob/main/Hardware/SPIDER_PRO_V1.2_CAD.dxf
- src: https://github.com/FYSETC/Spider_Pro/blob/main/Hardware/SPIDER_PRO_V1.2_CAD.dxf

### Spider V1.x  ·  `fysetc_spider_v1_x`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 155.35 × 76.47 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.0), rectangular, pitch 142.27×69.47 mm
  - holes (x,y mm): [[9.57, 3.5], [9.57, 72.97], [151.84, 3.5], [151.84, 72.97]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F446 mainboard for Voron 2.4 / Trident; 8 driver sockets. Tallest components are the driver heatsinks and electrolytic caps; top clearance not vendor-specified.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from the vendor STEP (Spider V1.0C STEP.rar, extracted with bsdtar). Four M3 through-holes on a true rectangle, 142.27 x 69.47, taken from the cylinder AXES of the PCB solid (never face centroids). Pitches were null before this pass and the record was unbuildable despite already saying 'rectangular'. Outline 155.345 x 76.471 measured off the same solid. Hole dia 3.0 is the modelled drill (the prior 3.2 was assumed). pcb_thickness_mm left untouched: BTT/Fysetc STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. Identical hole centres measured independently in the V2.2 and V3.0 STEPs, so the three revisions share one mount pattern. Source: https://raw.githubusercontent.com/FYSETC/FYSETC-SPIDER/main/hardware/V1.x/Spider%20V1.0C%20STEP.rar
- src: https://wiki.fysetc.com/Spider/
- src: https://github.com/FYSETC/FYSETC-SPIDER (hardware/V1.x designator diagrams)

### Spider V2.2  ·  `fysetc_spider_v2_2`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 155.35 × 76.47 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.0), rectangular, pitch 142.27×69.47 mm
  - holes (x,y mm): [[9.57, 3.5], [9.57, 72.97], [151.84, 3.5], [151.84, 72.97]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F446 180MHz. 8 driver sockets. Identical footprint family to other Spider revs.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from this revision's OWN vendor STEP (Spider V2.2_WithLOGO.step.zip), not transferred from V1.x. Four M3 through-holes, 142.27 x 69.47. The measurement agrees with the V1.0C and V3.0 solids to within 0.005 mm. Outline 155.345 x 76.471 measured off the same solid. Hole dia 3.0 is the modelled drill (the prior 3.2 was assumed). pcb_thickness_mm left untouched: BTT/Fysetc STEPs model finish layers and report 0.80-1.76 mm for a 1.6 mm board, so modelled thickness is not a measurement. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. Source: https://raw.githubusercontent.com/FYSETC/FYSETC-SPIDER/main/hardware/V2.2/Spider%20V2.2_WithLOGO.step.zip
- src: https://wiki.fysetc.com/Spider/
- src: https://github.com/FYSETC/FYSETC-SPIDER (hardware/V2.2)

### Spider V3 (V3.0)  ·  `fysetc_spider_v3_0`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 155.35 × 76.47 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.0), rectangular, pitch 142.27×69.47 mm
  - holes (x,y mm): [[9.57, 3.5], [9.57, 72.97], [151.84, 3.5], [151.84, 72.97]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32F446 V3.0. Same mounting footprint as V1.x/V2.x Spider per shared Voron wiring docs.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from the V3.0 vendor STEP (Spider V3.0 3D STEP.rar). METHOD DIFFERS from V1.x/V2.2 and is recorded on purpose: the V3.0 file models the board as two 0.013 mm copper sheets rather than a solid slab, so the hole centres come from the Ø6.0 annular PADS around each mount hole, not from a drilled cylinder. Pad centres are concentric with the hole, and all four land within 0.005 mm of the centres measured in the V1.0C and V2.2 SOLIDS - that agreement is what carries the record. Hole dia 3.0 is carried from those solids, not measured here. Outline 155.344 x 76.469 from the same sheets. Origin = PCB outline min corner, x right / y up in the TOP view; +Z was proved to be the component side by solid volume above vs below the board plane, so the pattern is not mirrored. Does NOT extend to fysetc_spider_v3_h7, which publishes no CAD and still needs calipers. Source: https://raw.githubusercontent.com/FYSETC/FYSETC-SPIDER/main/hardware/V3.0/Spider%20V3.0%203D%20STEP.rar
- src: https://wiki.fysetc.com/Spider/
- src: https://github.com/FYSETC/FYSETC-SPIDER (hardware/V3.0)

### Spider V3.0 H7  ·  `fysetc_spider_v3_h7`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `fysetc.yaml`
- **PCB:** 155.3 × 76.5 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch —×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** STM32H723VGT6. Same Spider footprint as F446 versions.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). PCB size inherited from Spider line (high-confidence). Pitch unverified. Included because the task asked for "king/v3" and notable current Spider variants. Mounting: STM32H723 550MHz variant of the Spider, same Spider PCB outline and Voron mounting. Separate hardware repo (FYSETC-SPIDER-H7) but FYSETC markets it as form-factor compatible with the standard Spider. Hole coordinates not published. Source: https://www.fysetc.com/products/fysetc-spider-v3-0-h7-32-bit-motherboard
- src: https://www.fysetc.com/products/fysetc-spider-v3-0-h7-32-bit-motherboard
- src: https://github.com/FYSETC/FYSETC-SPIDER-H7

### UCAN V1.0  ·  `fysetc_ucan_v1_0`

- **Category:** usb_can_bridge · **Mounts on:** bay · **Confidence:** high · **Source file:** `fysetc.yaml`
- **PCB:** 55.0 × 15.93 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 30.56×12.88 mm
  - holes (x,y mm): [[10.46, 1.52], [41.02, 1.52], [41.02, 14.4], [10.46, 14.4]]
- **Connectors:** USB-C (PA11/PA12) one end, CAN (PA8/PA9) the other, status LEDs. 4x M3 mounting holes (corrected 2026-12-21 — see notes; it is NOT a free-floating dongle).
- **Notes:** Confidence high — Tier-1 (vendor CAD); CORRECTS a prior wrong conclusion. Re-verified 2026-12-21: loaded CAD/UCAN_ V1.0.step (repo FYSETC/UCAN) with OCCT (OCP bindings) instead of trusting the Component Position.pdf schematic alone, which the previous pass had (wrongly) read as showing no mounting holes. PCB solid bounding box 54.998 x 15.926 mm — pcb_length_mm/pcb_width_mm null -> 55.0 / 15.93 (prior note's "~36 x 12 mm, not vendor-confirmed" guess was wrong on length; this is the real vendor dimension). Outline is very close to a rectangle (one small corner notch near one end) but not exact, so mount_hole_frame is deliberately left unset. The STEP shows FOUR Ø3.2 mm through-holes (full 1.590 mm depth, M3 clearance) at local coords (10.46, 1.52), (41.02, 1.52), (41.02, 14.40), (10.46, 14.40) in the PCB bounding-box frame — a clean axis-aligned rectangle, pitch_x 30.56 mm / pitch_y 12.88 mm. This directly contradicts the prior note's claim ("no dedicated screw mounting holes... free-floating dongle, not a panel-mount board") — that conclusion was drawn from the Component Position.pdf's large silk-art circles without checking the actual 3D solid, exactly the failure mode AGENTS.md warns about. Independent corroboration (medium-tier, community, 2026-12): community Voron 0 mounts for this exact board (e.g. a Printables panel replacement incorporating "a Fysetc UCAN board") use M3 screws (M3x4/M3x6) with heatset inserts, consistent with a real M3 mounting pattern rather than a bare dongle. mount_screw null -> M3; mount_hole_dia_mm null -> 3.2; mount_pattern other -> rectangular; mount_hole_count 0 -> 4; mount_pitch_x/y_mm and mount_holes_xy null -> measured. mount_inset_from_edge_mm left null: y-inset is uniform (1.52 mm both long edges) but x-inset is not (10.46 mm vs 13.98 mm to the short edges), so no single scalar fits. pcb_thickness_mm 1.6 confirmed (solid measured 1.590 mm). Source: https://github.com/FYSETC/UCAN (CAD/UCAN_ V1.0.step, measured 2026-12-21).
- src: https://github.com/FYSETC/UCAN (CAD/UCAN_%20V1.0.step, Hardware/UCAN V1.0 Component Position.pdf)
- src: https://wiki.fysetc.com/UCAN/
- src: https://www.fysetc.com/products/fysetc-ucan-board

## Generic/various

### 3D printer heatbed MOSFET power module (25A)  ·  `heatbed_mosfet_module`

- **Category:** mosfet · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 60.0 × 50.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch —×— mm
- **Clearance:** standoff — mm, top component 30.0 mm
- **Connectors:** Input screw terminal (12/24V + trigger from board heater output), output screw terminal to bed. Switches via power MOSFET (allows PID).
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). ~60 x 50 mm outline and Ø3.2 mm M3 corner holes corroborated across vendor listings (medium). Hole PITCH not authoritatively published and varies between clones - low confidence on exact spacing; measure the actual board. Mounting: Common heatbed MOSFET board ~60 x 50 mm (overall incl. heatsink ~30 mm tall), 4 corner holes Ø3.2 mm for M3. Exact hole pitch varies by clone and is NOT consistently published - MEASURE before a tight mount. Source: https://reprap.org/wiki/Heated_Bed_MOSFET_Power_Expansion_Module
- src: https://reprap.org/wiki/Heated_Bed_MOSFET_Power_Expansion_Module
- src: https://www.th3dstudio.com/product/high-amp-12v-24v-mosfet-heated-bed-or-hotend/

### GY-291 ADXL345 accelerometer breakout  ·  `gy291_adxl345`

- **Category:** accelerometer · **Mounts on:** toolhead · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 20.4 × 15.8 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.0), 2-hole, pitch 15.0×— mm
- **Connectors:** 8-pin (or 7-pin) 2.54 mm header: GND/VCC/CS/SDO/SDA/SCL/INT1/INT2. SPI or I2C.
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null (collinear 2-hole pattern -- see "2 collinear Ø3mm holes" below -- so a y-pitch does not exist). Confidence medium — Tier-2/3 (outline firm, pitch inferred). 2-hole / Ø3 / 15 mm spacing corroborated by an authoritative vendor and the community-standard layout. Exact outline varies slightly by clone; thickness assumed 1.6 mm. NOT a 4-hole board. Mounting: The de-facto standard mount: 2 collinear Ø3 mm holes, 15 mm apart, on the edge opposite the pin header. The BTT USB boards copy this at 15.5 mm so they are mount-compatible. NO 4-corner hole pattern exists on this board. Source: https://www.bastelgarage.ch/acceleration-sensor-adxl345-gy-291
- src: https://www.bastelgarage.ch/acceleration-sensor-adxl345-gy-291

### LM2596 adjustable buck converter module  ·  `lm2596_buck`

- **Category:** buck_converter · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 43.2 × 21.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø—), 2-hole, pitch —×— mm
- **Clearance:** standoff — mm, top component 14.0 mm
- **Connectors:** IN+/IN- and OUT+/OUT- solder pads; multiturn trimpot for output voltage.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). 43.2 x 21 x 14 mm corroborated; 2 holes confirmed. Exact hole spacing and diameter not published - measure before designing a tight mount. Mounting: ~43.2 x 21 x 14 mm. 2 mounting holes (diagonal corners) for small M3/M2.5 screws. Hole spacing not authoritatively published - measure the unit. Source: https://components101.com/modules/mini360-dc-dc-buck-converter-module
- src: https://components101.com/modules/mini360-dc-dc-buck-converter-module
- src: https://www.theengineeringprojects.com/2020/09/lm2596-buck-converter-datasheet-pinout-features-applications.html

### Mini-360 DC-DC buck converter module  ·  `mini360_buck`

- **Category:** buck_converter · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 22.0 × 17.0 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch —×— mm
- **Clearance:** standoff — mm, top component 4.0 mm
- **Connectors:** IN+/IN- and OUT+/OUT- solder pads; trimpot for output voltage.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). ~22 x 17 x 4 mm corroborated; no mounting holes (pocket/glue mount). Mounting: Tiny ~22 x 17 x 4 mm module with NO mounting holes - typically hot-glued or pocketed/zip-tied in place. Design a friction pocket, not a screw mount. Source: https://components101.com/modules/mini360-dc-dc-buck-converter-module
- src: https://components101.com/modules/mini360-dc-dc-buck-converter-module

### TMC2208 StepStick driver module  ·  `stepstick_tmc2208`

- **Category:** driver_module · **Mounts on:** bay · **Confidence:** high · **Source file:** `modules.yaml`
- **PCB:** 20.32 × 15.24 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch 15.24×2.54 mm
- **Connectors:** 2x 1x8 0.1in male pin headers.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Same 0.6 x 0.8 in StepStick standard as TMC2209. Mounting: Identical StepStick footprint to TMC2209; header-mounted, no screws. Source: https://reprap.org/wiki/StepStick
- src: https://reprap.org/wiki/StepStick
- src: https://www.pololu.com/product/1182

## Generic/various (FYSETC, BTT plug-in)

### TMC5160 plug-in StepStick driver module  ·  `stepstick_tmc5160`

- **Category:** driver_module · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 20.32 × 15.24 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch 15.24×2.54 mm
- **Connectors:** 2x 1x8 0.1in male pin headers; taller components/caps on top.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). Plug-in TMC5160 modules follow the StepStick footprint, but some vendor variants are slightly wider or taller due to larger caps. Confidence medium on exact outline for a specific vendor part; header pitch is standard. Mounting: The StepStick-form-factor TMC5160 (plug-in) shares the 15.24 x 20.32 mm footprint. NOTE: this is the plug-in module ONLY; the high-power external TMC5160T Plus is a separate entry below. Source: https://reprap.org/wiki/StepStick
- src: https://reprap.org/wiki/StepStick

## Generic/various (SONGLE SRD-05VDC-SL-C)

### 1-channel 5V relay module  ·  `relay_module_1ch`

- **Category:** relay · **Mounts on:** bay · **Confidence:** low · **Source file:** `modules.yaml`
- **PCB:** 50.0 × 26.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.1), 2-hole, pitch —×— mm
- **Clearance:** standoff — mm, top component 19.0 mm
- **Connectors:** 3-pin control header (VCC/GND/IN); screw terminal NO/COM/NC; jumper for opto-isolation.
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). 1-channel boards are not standardized; ~50 x 26 mm is typical but outline and hole pitch vary widely between vendors. Treat as low confidence and measure the actual board. Mounting: Common 1-channel board ~50 x 26 mm with 2 corner holes for M3. Exact outline and hole spacing vary by clone - measure the specific unit. Source: https://components101.com/switches/5v-single-channel-relay-module-pinout-features-applications-working-datasheet
- src: https://components101.com/switches/5v-single-channel-relay-module-pinout-features-applications-working-datasheet
- src: https://www.handsontec.com/dataspecs/relay/SRD-05VDC-SL-C.pdf

### 2-channel 5V relay module  ·  `relay_module_2ch`

- **Category:** relay · **Mounts on:** bay · **Confidence:** low · **Source file:** `modules.yaml`
- **PCB:** 50.5 × 38.5 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.1), rectangular, pitch —×— mm
- **Clearance:** standoff — mm, top component 19.0 mm
- **Connectors:** 4-pin control header (VCC/GND/IN1/IN2) or 6-pin with JD-VCC; 2x screw terminals NO/COM/NC.
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). 2-channel boards not standardized; ~50.5 x 38.5 mm typical. SainSmart/clone variants differ. Low confidence on exact outline and hole pitch - measure. Mounting: Common 2-channel board ~50.5 x 38.5 mm, 4 corner holes for M3. Outline and hole spacing vary by clone - measure the specific unit. Source: https://components101.com/switches/5v-dual-channel-relay-module-pinout-features-applications-working-datasheet
- src: https://components101.com/switches/5v-dual-channel-relay-module-pinout-features-applications-working-datasheet
- src: https://www.sainsmart.com/products/2-channel-5v-relay-module

### 4-channel 5V relay module  ·  `relay_module_4ch`

- **Category:** relay · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 71.0 × 45.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.1), rectangular, pitch 66.7×40.0 mm
  - holes (x,y mm): [[2.15, 2.5], [68.85, 2.5], [2.15, 42.5], [68.85, 42.5]]
- **Clearance:** standoff — mm, top component 19.0 mm
- **Connectors:** 6-pin control header (VCC/GND/IN1-IN4) + JD-VCC jumper; 4x screw terminals NO/COM/NC.
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). 71 x 45 mm outline and 66.7 x 40 mm hole spacing corroborated across multiple vendor listings (medium-high). Hole diameter 3.0-3.1 mm. Corner hole coords are derived (centered rectangle) - confirm inset on the unit. Mounting: Most standardized of the blue relay boards: 71 x 45 mm, 4 corner holes Ø3.0-3.1 mm, hole rectangle 66.7 x 40 mm. Hole coords derived by centering that rectangle in the outline (verify on actual board). Source: https://components101.com/switches/5v-four-channel-relay-module-pinout-features-applications-working-datasheet
- src: https://components101.com/switches/5v-four-channel-relay-module-pinout-features-applications-working-datasheet
- src: http://wiki.sunfounder.cc/index.php?title=4_Channel_5V_Relay_Module
- src: https://www.circuitbasics.com/wp-content/uploads/2015/11/SRD-05VDC-SL-C-Datasheet.pdf

## Generic/various (Watterott SilentStepStick, BTT, FYSETC, etc.)

### TMC2209 StepStick / SilentStepStick driver module  ·  `stepstick_tmc2209`

- **Category:** driver_module · **Mounts on:** bay · **Confidence:** high · **Source file:** `modules.yaml`
- **PCB:** 20.32 × 15.24 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch 15.24×2.54 mm
- **Connectors:** 2x 1x8 0.1in male pin headers (plugs into stepper-driver socket).
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 15.24 x 20.32 mm is the industry-standard StepStick/Pololu carrier size, corroborated by the TMC2209 SilentStepStick datasheet and the BTT MAX31865 manual (which states it copies the stepper-driver footprint at exactly this size). Header-mounted only; no screw holes. Top heatsink height varies. Mounting: Standard Pololu/StepStick footprint 0.6 in x 0.8 in. Mounts via two 1x8 (16-pin total) 0.1 in (2.54 mm) male headers, NOT screws. The two header rows sit 0.6 in (15.24 mm) apart, each row spanning 7 x 2.54 = 17.78 mm. TMC2208 plug-in module is the SAME footprint. Source: https://www.mouser.com/pdfDocs/TMC2209_SilentStepStick_Rev110.pdf
- src: https://www.mouser.com/pdfDocs/TMC2209_SilentStepStick_Rev110.pdf
- src: https://reprap.org/wiki/TMC2209
- src: https://www.pololu.com/product/1182

## HartK

### HartK Stealthburner Toolhead PCB (2-piece main, rev 4)  ·  `hartk_stealthburner_toolhead_pcb`

- **Category:** accessory · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 47.3 × 39.38 mm, — mm thick
- **Mounting:** 2× M3 (Ø3.3), 2-hole, pitch 11.98×12.77 mm
  - holes (x,y mm): [[10.22, 14.1], [22.2, 26.87]]
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (designer fab files + CAD). Measured 2026-10-28 from the rev 4 2-piece MAIN board's fab outputs in VoronDesign/Voron-Hardware (Gerber_Stealthburner-2PC-Main-rev4.zip, EasyEDA v6.5.22, 2023-01-17): outline from Gerber_BoardOutlineLayer.GKO, holes from the Excellon drill files. Cross-checked against `CAD/Toolhead PCBs.step` (commit 7a67bcf, 2023-01-18): of its six unlabelled board solids, the one measuring 47.366 x 39.362 mm carries the same holes within 0.05 mm, in the same orientation. Frame: Gerber top view, origin at the outline's bounding-box minimum, x along the 47.3 length, y along the 39.38 width. The outline is NOT a rectangle (stepped, notched edges), so these are envelope dimensions and mount_hole_frame is deliberately unset. Mounting: the two plated Ø3.301 holes (M3, the M3x8 SHCS + M3x6 BHCS of the Voron docs) are the board's only plated holes over 2 mm, a diagonal pair 11.98 x 12.77 mm apart: the Stealthburner toolhead-board pattern, the same pair BTT's SB2209 uses (12.78 x 12.02, rotated 90 degrees). Other holes over 2 mm are non-plated, purpose not stated by the source: Ø3.0 at (18.64, 18.11), (29.69, 18.11), (43.84, 31.19) and Ø2.5 at (43.85, 21.42), (43.86, 6.72). Corrections from the prior unmeasured record: name -> names the measured board; category toolhead_can -> accessory (passive wiring breakout: the rev 4 BOM is connectors plus one BAT85 diode, no MCU, no CAN); outline null -> 47.3 x 39.38; mount_hole_dia_mm 3.2 (assumed) -> 3.3; mount_pattern other -> 2-hole; hole count/pitches/XY null -> measured; pcb_thickness_mm 1.6 (assumed) -> null (the fab files do not fix a thickness; the STEP models 1.65). The 1-piece Standard board (Gerber_Stealthburner.zip, 42.675 x 40.193 envelope, Ø3.301 pair at (5.22, 14.56) / (17.20, 27.33), same 11.98 x 12.77 pitch) is a different outline and is not this record. standoff_height_mm (5) is not in the sources and is unchanged.
- src: https://github.com/VoronDesign/Voron-Hardware/blob/master/Stealthburner_Toolhead_PCB/Production%20Files/StealthburnerPCB/2%20Piece/Gerber_Stealthburner-2PC-Main-rev4.zip
- src: https://github.com/VoronDesign/Voron-Hardware/blob/master/Stealthburner_Toolhead_PCB/CAD/Toolhead%20PCBs.step
- src: https://github.com/VoronDesign/Voron-Hardware/tree/master/Stealthburner_Toolhead_PCB
- src: https://github.com/hartk1213/MISC/tree/main/PCBs/Stealthburner_Toolhead_PCB

## HartK / VoronDesign

### Daylight on a Matchstick (LED bar, V0)  ·  `voron_daylight_on_a_matchstick`

- **Category:** accessory · **Mounts on:** frame · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 158.0 × 11.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), 2-hole, pitch 98.9×— mm
- **Connectors:** Shorter LED bar (10 LEDs) for V0.1 / printers-for-ants. Holes on centerline.
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (raw source coords [[29.55,5.5],[128.45,5.5]], collinear 2-hole pattern on the board centerline), so a y-pitch does not exist. Tier-1: Edge.Cuts bbox 158.0 x 11.0 mm; 2x MountingHole_3.2mm_M3 at raw (79.05,69.5),(177.95,69.5). chain_length=10 LEDs per README. (raw hole coords from source: [[29.55, 5.5], [128.45, 5.5]])
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Daylight/Daylight_on_a_matchstick/Daylight_Matchstick.kicad_pcb

### Daylight on a Stick (LED bar)  ·  `voron_daylight_on_a_stick`

- **Category:** accessory · **Mounts on:** frame · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 270.0 × 11.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), 2-hole, pitch 197.82×— mm
- **Connectors:** Long LED illumination bar (18 LEDs) for 250mm+ Vorons; mounts to extrusion via printed 1515/2020 brackets. Holes on board centerline.
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (raw source coords [[36.0,5.5],[233.82,5.5]], collinear 2-hole pattern on the board centerline), so a y-pitch does not exist. Tier-1: Edge.Cuts bbox 270.0 x 11.0 mm; 2x MountingHole_3.2mm_M3_Pad_Via at raw (49,33),(246.82,33). chain_length=18 LEDs per README. Disco variant same outline. (raw hole coords from source: [[36.0, 5.5], [233.82, 5.5]])
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Daylight/Daylight_on_a_stick/Daylight.kicad_pcb

### Hall Effect XY Endstop  ·  `voron_hall_xy_endstop`

- **Category:** sensor · **Mounts on:** housed · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 56.0 × 20.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), 2-hole, pitch 39.25×— mm
- **Connectors:** Hall-effect XY endstop for Voron gantry. 2x M3 holes pitch 39.25 mm.
- **Notes:** Location housed (owner ruling 2026-10-31): the endstop seats in a printed part of the printer designed for it, so no separate mount is made for it. CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (raw source coords [[5.75,12.25],[45.0,12.25]], collinear 2-hole pattern), so a y-pitch does not exist -- null correctly marks it not-applicable rather than a real zero-mm dimension. Tier-1 (KiCad v5 'module' fmt): Edge.Cuts bbox 56.0 x 20.0 mm; 2x MountingHole_3.2mm_M3 at raw (127.75,98.75),(167,98.75). (raw hole coords from source: [[5.75, 12.25], [45.0, 12.25]])
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Hall_Effect_XY_Endstop/KiCad/HallEffectXY-Endstop.kicad_pcb

### Microswitch XY Endstop  ·  `voron_microswitch_xy_endstop`

- **Category:** sensor · **Mounts on:** housed · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 51.5 × 16.6 mm, 1.6 mm thick
- **Mounting:** 2× M4 (Ø4.3), 2-hole, pitch 33.5×— mm
- **Connectors:** Mechanical microswitch XY endstop. NOTE: M4 mount holes (4.3mm) — not M3.
- **Notes:** Location housed (owner ruling 2026-10-31): the endstop seats in a printed part of the printer designed for it, so no separate mount is made for it. CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (raw source coords [[8.5,8.1],[42.0,8.1]], collinear 2-hole pattern), so a y-pitch does not exist. Tier-1 (KiCad v5): Edge.Cuts bbox 51.5 x 16.6 mm; 2x MountingHole_4.3mm_M4_DIN965 at raw (134.5,61.5),(168,61.5). (raw hole coords from source: [[8.5, 8.1], [42.0, 8.1]])
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Microswitch_Endstop/KiCad/MicroswitchXY-Endstop.kicad_pcb

### PT100 Stick (thermocouple amp)  ·  `voron_pt100stick`

- **Category:** thermocouple_amp · **Mounts on:** bay · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 15.24 × 20.32 mm, 1.6 mm thick
- **Mounting:** 0× — (Ø—), none, pitch —×— mm
- **Connectors:** Tiny PT100 amplifier stick (MAX31865-class). NO mounting holes — supported by its pin header / wiring, not screwed down.
- **Notes:** Tier-1: Edge.Cuts bbox 15.24 x 20.32 mm (0.6in x 0.8in). Zero MountingHole footprints in KiCad.
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/PT100Stick/KiCad/pt100stick.kicad_pcb

### V0 Umbilical Toolhead PCB  ·  `voron_v0_umbilical_toolhead_pcb`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 49.04 × 23.13 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), 2-hole, pitch 43.84×— mm
- **Connectors:** Toolhead-side breakout for V0 umbilical wiring (pairs with the Frame_PCB). Non-CAN wiring breakout despite category.
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes share the same y (raw source coords [[2.6,10.0],[46.44,10.0]], collinear 2-hole pattern), so a y-pitch does not exist. Tier-1: Edge.Cuts bbox 49.04 x 23.13 mm (non-rectangular outline; bbox of arcs+lines). 2x MountingHole_3.2mm_M3 at raw (78.08,100),(121.92,100). Holes very close to short edges (inset 2.6mm). (raw hole coords from source: [[2.6, 10.0], [46.44, 10.0]])
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/V0-Umbilical/Kicad/Toolhead_PCB/Toolhead_PCB.kicad_pcb

### Voron Klipper Board (Taco Raven)  ·  `voron_klipper_board_taco_raven`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 120.0 × 113.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), other, pitch 110.0×— mm
  - holes (x,y mm): [[5.0, 28.0], [5.0, 109.0], [115.0, 109.0], [115.0, 5.025]]
- **Connectors:** Standalone STM32 Klipper controller board. 4x M3 holes; NOTE one hole (right-bottom) is offset from a clean rectangle — verify against board before printing a 4-post mount.
- **Notes:** Confidence high - Tier-1, measured 2026-09-09 from TWO independent artifacts in the same repo that agree to 0.025 mm: the vendor STEP (Voron_Klipper_Board.step, holes from cylinder axes) and the KiCad source (Voron_Klipper_Board.kicad_pcb, Edge.Cuts outline plus four MountingHole_3.2mm_M3_DIN965 footprints - the footprint name is where M3/Ø3.2 comes from). TWO CORRECTIONS. pcb_width_mm was 85.0; Edge.Cuts measures 120.000 x 113.000, so the width was wrong by 28 mm. And the pattern is NOT the '4-hole 110.0 x 81.0' the record claimed: 110 is the x pitch of both columns, but 81 is the LEFT column only - the right column spans 103.975 (y 5.025 to 109.0). docs/09 flagged this record as one whose data looked complete enough to widen the buildability filter for; it is the opposite case, and widening the filter would have generated a rectangular plate that misses two holes. mount_pitch_y_mm is therefore null and mount_holes_xy is the only honest form. Origin = PCB outline min corner, x right / y up in the TOP view (KiCad y inverted to match; +Z confirmed the component side in the STEP). Sources: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Taco_Raven/KiCad/Voron_Klipper_Board.step ; https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Taco_Raven/KiCad/Voron_Klipper_Board.kicad_pcb
- src: https://raw.githubusercontent.com/VoronDesign/Voron-Hardware/master/Taco_Raven/KiCad/Voron_Klipper_Board.kicad_pcb

## Huvud

### Huvud (original)  ·  `huvud_original`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 48.0 × 45.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 37.0×40.0 mm
  - holes (x,y mm): [[4.0, 4.0], [41.0, 4.0], [4.0, 44.0], [41.0, 44.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Connector notch on the top edge.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline + 37x40 pattern from KiCad. holes_xy derived from pitch/inset. Mounting: Open-hardware Klipper toolhead board. 37x40 mm rectangular pattern -- does NOT match the NEMA17 31 mm bolt circle; mounts via a printed bracket, not directly on a stepper face. Parsed from KiCad source (small connector notch on top edge). holes_xy derived from outline + pitch (4 mm inset). Source: https://github.com/bondus/KlipperToolboard/blob/master/PCB/Huvud/Huvud.kicad_pcb
- src: https://github.com/bondus/KlipperToolboard/blob/master/PCB/Huvud/Huvud.kicad_pcb

### HuvudTiny  ·  `huvud_tiny`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 42.0 × 42.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 31.0×31.0 mm
  - holes (x,y mm): [[5.5, 5.5], [36.5, 5.5], [5.5, 36.5], [36.5, 36.5]]
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline + centred 31x31 NEMA17 pattern confirmed from KiCad geometry. Mounting: 42x42 mm board; 31x31 mm square pattern = exactly the NEMA17 bolt circle, perfectly centred (5.5 mm inset all sides). Bolts directly onto the back face of a NEMA17 stepper with M3 screws. Plated holes (via). Parsed from KiCad source. Source: https://github.com/bondus/KlipperToolboard/blob/master/PCB/HuvudTiny/Huvud.kicad_pcb
- src: https://github.com/bondus/KlipperToolboard/blob/master/PCB/HuvudTiny/Huvud.kicad_pcb

## Isik's Tech

### AFC-Lite (Box Turtle controller)  ·  `box_turtle_afc`

- **Category:** ercf · **Mounts on:** frame · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 100.0 × 60.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.6), rectangular, pitch 92.0×52.0 mm
  - holes (x,y mm): [[4.0, 4.0], [96.0, 4.0], [4.0, 56.0], [96.0, 56.0]]
- **Connectors:** The 4-lane Box Turtle controller (xbst / Isik's Tech), designed for ArmoredTurtle's Box Turtle AFC. STM32H723, USB and CAN, 4x StepStick (TMC2209) sockets in a row across the +Y half, 4x brushed DC motor drivers, 4x RGB LED, 12x endstop and one 5 V fan connector, onboard 5 V buck. The larger 8-lane AFC-Pro is a different board and is not this record.
- **Notes:** Confidence high, Tier-1 (designer fab files and designer STEP, which agree). Measured 2026-10-31 from xbst/AFC-Lite at c7bba8e (EasyEDA Pro v2.2.39.2 output, 2025-06-19). Outline from Gerber_BoardOutlineLayer.GKO: a 100.0 x 60.0 mm rectangle, corners chamfered 2.5 mm, origin at its lower-left corner. Holes from Drill_PTH_Through.DRL: the only drill over 1.2 mm is T09 Ø3.6 plated, at (4, 4), (96, 4), (4, 56) and (96, 56) - a 92 x 52 grid inset 4.0 mm. The CAD/AFC-Lite.step board solid gives the same outline (99.97 x 59.97 at 0.0127 from the origin) and the same four Ø3.6 hole axes to 0.01 mm, and is 1.586 mm thick (1/16 in); 1.6 is the nominal. Frame: pcb_corner, origin at the Gerber origin, x along the 100 mm length, y along the 60 mm width, top view (component side). Cross-check: the Box Turtle repo's own MCU mount (STLs/Chassis/MCU/afc_mount.stl at 5adb11f) carries four Ø6 standoffs on the same 92 x 52 grid. Heights, from the STEP: tallest top-side part as modelled is 10.1 mm above the board (a connector at x 34-38, y 2-6); the four StepStick sockets are 8.7 mm, but the plug-in driver modules and any heatsinks are not modelled, so component_height_top_mm stays null. Underside: through-hole leads reach 1.81 mm below the board, except one 3-pin header at x 31.7-41.9, y 3.2-4.5 modelled with 5.41 mm tails. The designer's mount leaves 2.6 mm under the board (standoff tops at 5.0, plate top at 2.4), so those tails are trimmed in practice; no standoff height is published, so standoff_height_mm stays null. Corrections from the prior record: it said Box Turtle has no bespoke PCB; AFC-Lite is that PCB. Outline, hole size, pattern, count and positions null -> measured; manufacturer ArmoredTurtle -> Isik's Tech (the board's designer and seller); confidence low -> high. mount_location stays frame (owner ruling 2026-10-31: plate-mounted, with DIN, screw and 2020 side options).
- src: https://github.com/xbst/AFC-Lite/tree/c7bba8efd0d1b4fb313be4b2d3db731ec13781e3
- src: https://github.com/xbst/AFC-Lite/blob/c7bba8efd0d1b4fb313be4b2d3db731ec13781e3/Gerbers/Gerber.zip
- src: https://github.com/xbst/AFC-Lite/blob/c7bba8efd0d1b4fb313be4b2d3db731ec13781e3/CAD/AFC-Lite.zip
- src: https://github.com/ArmoredTurtle/BoxTurtle/blob/5adb11f33c3e555dbb81634ec1951a15d542eabf/STLs/Chassis/MCU/afc_mount.stl

## LDO Motors

### LDO Leviathan (V1.2/V1.3)  ·  `ldo_leviathan`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `ldo.yaml`
- **PCB:** 170.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 160.0×90.0 mm
  - holes (x,y mm): [[5.0, 5.0], [165.0, 5.0], [5.0, 95.0], [165.0, 95.0]]
- **Clearance:** standoff 6 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline, holes, AND thickness (1.6 mm from board stackup) all confirmed directly from KiCad source. Mounting: Voron-oriented all-in-one mainboard. Rounded-rect, 5 mm corner radius; holes 5 mm in from all edges, concentric with the corner arcs. Holes are plated top+bottom (grounding). V1.2 and V1.3 share this form factor. Parsed from KiCad source -- all four numbers confirmed from geometry. Source: https://github.com/MotorDynamicsLab/Leviathan/blob/main/KiCad/V1.3/Leviathan_V1.3.kicad_pcb
- src: https://github.com/MotorDynamicsLab/Leviathan/blob/main/KiCad/V1.3/Leviathan_V1.3.kicad_pcb

### LDO Nitehawk-36  ·  `ldo_nitehawk_36`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** low · **Source file:** `ldo.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø3.2), other, pitch 43.84×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). 43.84 mm X hole spacing and 1.6 mm thickness are firm; PCB outline, full hole count/pattern, and Y pitch UNVERIFIED. Extract from the repo DXF/STEP in CAD before cutting. Often mounted via a printed adapter rather than directly. Mounting: Toolhead board for the 36 mm NEMA14 standard; commonly mounted via a printed adapter (repo ships Universal/Rigid/Flex, G2SA, WWG2, O2, Orbiter mounts). Two Ø3.2 mm (M3) mounting circles in the source geometry are spaced 43.84 mm in X (same toolhead-PCB hole spacing as the Mellow SHT36 -- a useful cross-check that 43.84 mm is a real standard). PCB 1.6 mm thick (STEP z-layer). Full hole set / outline could not be cleanly extracted because the shipped STEP is a full assembly. Source: https://github.com/MotorDynamicsLab/Nitehawk-36
- src: https://github.com/MotorDynamicsLab/Nitehawk-36
- src: https://github.com/MotorDynamicsLab/Nitehawk-36/blob/master/CAD/NH36-outline.dxf
- src: https://github.com/MotorDynamicsLab/Nitehawk-36/blob/master/Hardware/Nitehawk-36%20V1.2/Nitehawk-36_V1.2_3D%20Layout.pdf

### LDO Nitehawk-SB  ·  `ldo_nitehawk_sb`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `ldo.yaml`
- **PCB:** 47.5 × 39.62 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 12.1×12.69 mm
  - holes (x,y mm): [[10.29, 14.22], [22.39, 26.91]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** Mounts behind the Stealthburner front; USB adapter is a separate PCB.
- **Notes:** Confidence high — Tier-1 (vendor CAD). Re-verified 2026-12-21: loaded Hardware/Nitehawk-SB_V1.5_3D Model.step with OCCT (OCP bindings) rather than the "3D Layout.pdf", which turns out to be an Altium PDF3D export (an embedded interactive U3D model, not a flat dimensioned drawing — confirmed by inspecting the PDF's object stream) and so was never going to yield numbers by inspection alone. PCB solid bounding box 47.498 x 39.624 mm — pcb_length_mm/pcb_width_mm null -> 47.5 / 39.62. pcb_thickness_mm 1.6 CONFIRMED exactly (solid measured 1.600 mm) — the prior "firm" claim holds. Outline is a 7-point hull with two clipped corners, not a rectangle, so mount_hole_frame is deliberately left unset. The board's only two Ø3.2 mm through-holes (full-depth cylinder bores) sit on a diagonal: local coords (10.29, 14.22) and (22.39, 26.91) in the PCB bounding-box frame, dX 12.10 / dY 12.69 mm — essentially the same hole geometry (within ~0.7 mm) as the sibling fysetc_sb_can_toolhead record measured the same session, which cross-confirms both: this really is the shared "HartK two-piece Stealthburner toolhead PCB" de-facto standard footprint both notes already named. mount_pattern other -> linear (matches the diagonal-pair convention used for this board family elsewhere in the dataset). mount_pitch_x/y_mm and mount_holes_xy null -> measured. mount_inset_from_edge_mm left null: the two holes have different insets from the nearest edge, no single scalar fits. Mounting is still via the Stealthburner printed body (M3 into the SB fan housing), not a free screw-to-standoff pattern — standoff_height_mm: 5 kept as-is. Source: https://github.com/MotorDynamicsLab/Nitehawk-SB (Hardware/Nitehawk-SB_V1.5_3D Model.step, measured 2026-12-21).
- src: https://github.com/MotorDynamicsLab/Nitehawk-SB (Hardware/Nitehawk-SB_V1.5_3D Model.step)
- src: https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/Hardware/Nitehawk-SB_V1.5_3D%20Layout.pdf
- src: https://docs.ldomotors.com/en/Toolboard/nitehawk-sb

## Makerbase

### MKS CANable V2.0  ·  `mks_canable_v2`

- **Category:** usb_can_bridge · **Mounts on:** bay · **Confidence:** high · **Source file:** `makerbase.yaml`
- **PCB:** 45.0 × 16.2 mm, 1.6 mm thick
- **Mounting:** 4× M2 (Ø2.2), rectangular, pitch 34.7×12.6 mm
  - holes (x,y mm): [[9.0, 1.8], [43.7, 1.8], [9.0, 14.4], [43.7, 14.4]]
- **Clearance:** standoff 4 mm, top component — mm
- **Connectors:** USB on one short edge, CAN terminal/connector on the other.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Fully dimensioned drawing, all values annotated. Thickness not annotated. Mounting: USB-CAN adapter. Fully dimensioned drawing. Holes are M2 (Ø2.20), NOT M3. Left holes 9.0 mm in from left edge; right holes 1.3 mm in from right edge (43.7 mm from left); X pitch = 34.7 mm. Y span 12.6 mm, ~1.8 mm inset top/ bottom. CANable V1.0 and Pro-V1.0 are separate boards (not measured here). Source: https://github.com/makerbase-mks/CANable-MKS/blob/main/Hardware/MKS%20CANable%20V2.0/MKS%20CANable%20V2.0_001%20size.pdf
- src: https://github.com/makerbase-mks/CANable-MKS/blob/main/Hardware/MKS%20CANable%20V2.0/MKS%20CANable%20V2.0_001%20size.pdf

### MKS Monster8 V2.0  ·  `mks_monster8_v2`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `makerbase.yaml`
- **PCB:** 160.0 × 90.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 152.0×82.0 mm
  - holes (x,y mm): [[4.0, 4.0], [156.0, 4.0], [4.0, 86.0], [156.0, 86.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence medium — Tier-2/3 (outline firm, pitch inferred). Outline + hole XY high confidence. Hole Ø (3.2 mm) is INFERRED, not annotated -- confirm against a Gerber/STEP before relying on hole diameter. Thickness not annotated. Mounting: Outline and hole positions are high confidence. Hole DIAMETER is NOT numerically annotated in the SIZE.pdf (unlike Robin Nano/SKIPR); 3.2 mm / M3 inferred from pad geometry and board class -- see verify_notes. Source: https://github.com/makerbase-mks/MKS-Monster8/blob/main/hardware/MKS%20Monster8%20V2.0_003/MKS%20Monster8%20V2.0_003%20SIZE.pdf
- src: https://github.com/makerbase-mks/MKS-Monster8/blob/main/hardware/MKS%20Monster8%20V2.0_003/MKS%20Monster8%20V2.0_003%20SIZE.pdf

### MKS Robin Nano V3.x  ·  `mks_robin_nano_v3`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `makerbase.yaml`
- **PCB:** 110.0 × 84.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.4), rectangular, pitch 102.0×76.5 mm
  - holes (x,y mm): [[4.0, 3.75], [106.0, 3.75], [4.0, 80.25], [106.0, 80.25]]
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline + hole Ø annotated in SIZE.pdf. Thickness not annotated (1.6 mm assumed). Mounting: V3.0 and V3.1 share this outline. Hole Ø annotated 3.40 mm (M3 clearance). Source: https://github.com/makerbase-mks/MKS-Robin-Nano-V3.X/blob/main/hardware/MKS%20Robin%20Nano%20V3.1_001/MKS%20Robin%20Nano%20V3.1_001%20SIZE.pdf
- src: https://github.com/makerbase-mks/MKS-Robin-Nano-V3.X/blob/main/hardware/MKS%20Robin%20Nano%20V3.1_001/MKS%20Robin%20Nano%20V3.1_001%20SIZE.pdf

### MKS SKIPR V1.0  ·  `mks_skipr`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `makerbase.yaml`
- **PCB:** 160.0 × 100.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 152.0×92.0 mm
  - holes (x,y mm): [[4.0, 4.0], [156.0, 4.0], [4.0, 96.0], [156.0, 96.0]]
- **Clearance:** standoff 5 mm, top component — mm
- **Connectors:** SBC-style I/O cluster (USB / HDMI / Ethernet) along one long edge; verify connector-side clearance for cabling.
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline + hole Ø annotated in SIZE.pdf. Thickness not annotated. Mounting: Klipper SBC+MCU combo board. Hole Ø annotated Ø3.2 (M3). Source: https://github.com/makerbase-mks/MKS-SKIPR/blob/main/hardware/MKS%20SKIPR%20V1.0_002/MKS%20SKIPR%20V1.0_002%20SIZE.pdf
- src: https://github.com/makerbase-mks/MKS-SKIPR/blob/main/hardware/MKS%20SKIPR%20V1.0_002/MKS%20SKIPR%20V1.0_002%20SIZE.pdf

### MKS THR42 V1.0  ·  `mks_thr42`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `makerbase.yaml`
- **PCB:** 42.0 × 42.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 31.0×31.0 mm
  - holes (x,y mm): [[9.0, 8.94], [40.0, 8.94], [9.0, 39.94], [40.0, 39.94]]
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline, 31x31 pitch, hole Ø all annotated in SIZE.pdf. holes_xy positions derived from annotated insets; confirm against the repo STEP if exact XY matters. Thickness not annotated. Mounting: Square 31x31 mm = NEMA17 face bolt pattern; bolts directly onto a NEMA17 stepper. Hole Ø annotated 3.20 mm (M3). holes_xy derived from annotated 9.0 mm left inset + 8.94 mm bottom inset + 31 mm pitch -- a STEP file ships in the same repo folder for exact coordinates. (Sibling MKS THR36 is a round R=25 mm board with a different pattern.) Source: https://github.com/makerbase-mks/MKS-THR36-THR42-UTC/blob/main/hardware/MKS%20THR42%20V1.0_001/PCB%20%20MKS%20THR42%20V1.0_001%20SIZE.pdf
- src: https://github.com/makerbase-mks/MKS-THR36-THR42-UTC/blob/main/hardware/MKS%20THR42%20V1.0_001/PCB%20%20MKS%20THR42%20V1.0_001%20SIZE.pdf

## Mellow

### FLY-CDY (and Fly Gemini family)  ·  `mellow_fly_cdy`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** low · **Source file:** `mellow.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø—), rectangular, pitch —×— mm
- **Connectors:** STM32 mainboard, RRF/Klipper capable. FLY-CDY superseded by Fly-CDYv2/v3. The Fly Gemini family (V1/V1.1/V2/V3) is the related compact STM32 mainboard line.
- **Notes:** NO authoritative dimensions found. The Mellow FLY-CDY, Fly-CDYv2/v3, and Fly-Gemini-V1/V1.1/V2/V3 repos contain only firmware, bootloader and schematic PDFs (e.g. FLY_CDY SCH.pdf) - NO KiCad .kicad_pcb, NO STEP, and NO dimensional drawing. Official docs (mellow-3d.github.io) and TeamGloomy pages list electrical specs only, no PCB size or mounting-hole data. Dimensions left null deliberately (do NOT guess - wrong dims fail the print). To resolve: obtain a physical board to measure, or check GrabCAD 'FLY-CDY V2 board' user-uploaded STEP (unofficial, unverified).
- src: https://github.com/Mellow-3D/FLY-CDY
- src: https://github.com/Mellow-3D/Fly-CDYv3
- src: https://github.com/Mellow-3D/Fly-Gemini-V3
- src: https://teamgloomy.github.io/fly_cdy_general.html

### FLY-RRF-E3  ·  `mellow_fly_rrf_e3`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** medium · **Source file:** `mellow.yaml`
- **PCB:** 100.838 × 70.358 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø—), other, pitch —×— mm
- **Connectors:** STM32 RepRapFirmware-capable mainboard. 4x stepper driver sockets (X/Y/Z/E, TMC SilentStepStick), ST-LINK header, BL-Touch, PT100, EXP1 LCD, USB. RRF-E3 is superseded by Fly-E3-V2.
- **Notes:** Board outline 100.838 x 70.358 mm read from official Hardware/Sizes.svg dimensional drawing = high confidence on size. Mounting holes form an IRREGULAR (non-rectangular) pattern. Coordinates derived from drawing callouts (bottom-left origin): top-left hole 20.574mm from left / 3.556mm from top -> (20.574, 66.802); top-right hole 18.542mm from right (=82.296 from left) / 9.652mm from top -> (82.296, 60.706); a hole 34.290mm from left / 2.032mm from bottom -> (34.290, 2.032). A 4th (bottom-right) hole is visible but not explicitly dimensioned. Left-side chain dims 31.750/29.210mm reference the lower-left hole vertically. Overall medium confidence because holes are not on a clean grid and the SVG is a drawing, not a KiCad file. Verify hole positions against a physical board before final mount print. (raw hole coords from source: (20.574, 66.802), (82.296, 60.706), (34.290, 2.032), bottom-right hole not dimensioned)
- src: https://github.com/Mellow-3D/FLY-RRF-E3/blob/master/Hardware/Sizes.svg

### Fly Gemini V2/V3 (formerly Fly-CDY)  ·  `mellow_fly_gemini`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** low · **Source file:** `mellow.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 143.0×78.0 mm
- **Clearance:** standoff 6 mm, top component — mm
- **Connectors:** Dual-toolhead / SBC-style mainboard.
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). ALL dimensions UNVERIFIED (no drawing; STEP holes ambiguous). Do not cut to these without measuring a physical board. Mounting: NO official dimensioned drawing is published for any Gemini version. Values derived solely from parsing the Gemini V2 STEP and are UNVERIFIED. Outline roughly 143-150 x 78-82 mm; hole rectangle ~143 x 78 mm but the STEP also contains extra Ø3.2 holes that do not form a clean rectangle, so a trustworthy mounting rectangle could not be established. Source: https://github.com/Mellow-3D/Fly-Gemini-V2/blob/main/Hardware/gemini_v2.step
- src: https://github.com/Mellow-3D/Fly-Gemini-V2/blob/main/Hardware/gemini_v2.step
- src: https://mellow-3d.github.io/fly-gemini_v3_general.html

### Fly Super8  ·  `mellow_fly_super8`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** high · **Source file:** `mellow.yaml`
- **PCB:** 155.58 × 109.68 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 149.38×103.45 mm
  - holes (x,y mm): [[3.1, 3.0], [152.48, 3.0], [3.1, 106.45], [152.48, 106.45]]
- **Clearance:** standoff 6 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). Outline 155.58x109.68 and hole pitch 149.38x103.45 confirmed by drawing AND STEP (<0.1 mm). Thickness 1.6 mm nominal. Mounting: 8-driver mainboard. Hole rectangle 149.38 x 103.45 mm. NOTE: a low-res docs thumbnail can misread the Y pitch as "100.45" -- the correct value is 103.45 mm (confirmed by STEP). holes_xy derived from outline/pitch centring. Source: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-super8/fly-super8_dimensions.webp
- src: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-super8/fly-super8_dimensions.webp
- src: https://github.com/Mellow-3D/Fly-Super8/blob/main/Hardware/super8.step

### Fly-D5  ·  `mellow_fly_d5`

- **Category:** mainboard · **Mounts on:** bay · **Confidence:** low · **Source file:** `mellow.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø—), rectangular, pitch —×— mm
- **Connectors:** STM32 mainboard.
- **Notes:** NO authoritative dimensions. Repo (Fly-D5) contains only Fly-D5-Pinout.svg, Fly-D5-Schematic.pdf and README - no KiCad/STEP/dimensional drawing. Dimensions left null.
- src: https://github.com/Mellow-3D/Fly-D5

### Fly-RRF-36  ·  `mellow_fly_rrf_36`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** low · **Source file:** `mellow.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** —× M3 (Ø—), rectangular, pitch —×— mm
- **Connectors:** 36mm-class RepRapFirmware CAN toolboard, analogous to the FLY-SHT36 form factor.
- **Notes:** NO authoritative dimensions. Repo contains only Schematic_Fly_RRF-36.pdf and README - no KiCad, STEP, or dimensional drawing. Likely shares the ~36x36mm FLY-SHT36 footprint (already measured in earlier research) but NOT verified for this board, so left null. Cross-reference the already-documented FLY-SHT36 mount if the footprints are confirmed identical.
- src: https://github.com/Mellow-3D/Fly-RRF-36

### Fly-SB2040 V2  ·  `mellow_fly_sb2040_v2`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `mellow.yaml`
- **PCB:** 47.05 × 40.07 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.3), 2-hole, pitch —×— mm
  - holes (x,y mm): [[10.09, 16.37], [22.07, 29.14]]
- **Clearance:** standoff — mm, top component 6.01 mm
- **Connectors:** USB-C connector overhangs the left board edge, CAN/power terminal block overhangs the right edge. Mounts via 2x integrated M3 self-tapping THREADED bosses molded/machined into the board carrier (helical thread geometry present in the STEP, boss stands ~3.5mm proud of the board top face) -- the screw threads directly into the board's own boss, no nut or backing plate needed.
- **Notes:** Confidence high -- Tier-1 (vendor STEP). Measured directly from SB2040-V2_Mainbody.step with build123d/OCCT, 2026-09-05. PCB/carrier footprint 47.05 x 40.07 mm is the largest axis-aligned planar face pair (z=0 top / z=-0.62 bottom, a thin 0.62mm carrier layer in the STEP); pcb_thickness_mm is recorded as the repo-convention 1.6mm nominal (NOT the STEP's simplified 0.62mm carrier layer, which is a CAD simplification, not the real multi-layer FR4 stackup). Two mounting holes are integrated self-tapping M3 THREADED bosses: the STEP shows genuine helical thread facets (alternating minor/major diameter every ~0.25mm of Z, consistent with a 0.5mm-pitch M3 thread) running from z=0.43 to z=3.91 -- i.e. a threaded pillar rising ~3.5mm proud of the board top, not a plain clearance hole. Hole centers measured at local (10.09, 16.37) and (22.07, 29.14) mm from the board footprint's bottom-left corner (origin = footprint bbox min corner, both coordinates axis-aligned with the STEP global frame -- verified via the board's top/bottom planar faces, which are exactly axis-aligned with zero rotation). Pattern is a DIAGONAL 2-hole (dx=11.98, dy=12.77, true center distance 17.51mm) -- NOT collinear or rectangular, so mount_pitch_x/y_mm are left null (a single scalar pitch would misrepresent a non-axis-aligned pair); mount_holes_xy carries the true geometry and is sufficient to build from. mount_hole_dia_mm=3.3 is the STEP-measured major thread diameter (self-taps in; treat as nominal M3 clearance for a mating plate's through-hole). component_height_top_mm=6.01 is the STEP bounding-box max height above the board top face (MCU/connector envelope), not a vendor-quoted figure -- flagged here as measured-not-datasheet. standoff_height_mm left null: this board carries its OWN raised mounting bosses rather than requiring standoffs beneath it from the mount, so the field does not map cleanly onto this design (see connector_notes). Web vendor docs (mellow-3d.github.io/fly_sb2040_v2_general.html) confirm M3 screws but publish no dimensioned drawing, so the STEP is the sole source of the pattern/pitch. Source: https://github.com/Mellow-3D/Fly-SB2040/blob/main/V2/Hardware/SB2040-V2_Mainbody.step
- src: https://github.com/Mellow-3D/Fly-SB2040/blob/main/V2/Hardware/SB2040-V2_Mainbody.step
- src: https://mellow-3d.github.io/fly_sb2040_v2_general.html

### Fly-SHT36 (v1)  ·  `mellow_fly_sht36`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `mellow.yaml`
- **PCB:** 51.27 × 36.26 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 43.84×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Confidence high — Tier-1 (vendor CAD/drawing). Outline + 43.84 mm spacing confirmed by drawing AND STEP. Thickness 1.6 mm nominal. Mounting: ONLY 2 mounting holes, collinear, spaced 43.84 mm (confirmed by both the dimension drawing and STEP) -- collinear means no y-pitch exists, so null (not 0) is correct. Mounts via two "ear" tabs on a printed bracket. Does NOT use the NEMA17 31 mm pattern (that assumption is false for the SHT36 -- only the SHT42 uses 31x31). Exact hole XY relative to the PCB corner not extracted; use the 43.84 mm spacing. Source: https://mellow.klipper.cn/en/docs/ProductDoc/ToolBoard/fly-sht36/sht36/
- src: https://mellow.klipper.cn/en/docs/ProductDoc/ToolBoard/fly-sht36/sht36/
- src: https://github.com/Mellow-3D/Klipper-CAN-Toolboards/blob/main/FLY-SHT36/STEP%20File/36.step

### Fly-SHT36 v2.0  ·  `mellow_fly_sht36_v2`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `mellow.yaml`
- **PCB:** 51.27 × 45.67 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 43.84×— mm
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null (collinear 2-hole pattern, no y-pitch exists). Confidence high — Tier-1 (vendor CAD/drawing). Outline + spacing from drawing and STEP. Thickness 1.6 mm nominal. Mounting: Same 2-hole 43.84 mm pattern as v1; board is taller (45.67 mm vs 36.26 mm) because connectors extend the outline on the connector side. Source: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-sht36_v2/sht36v2_dimensions.webp
- src: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-sht36_v2/sht36v2_dimensions.webp
- src: https://github.com/Mellow-3D/Klipper-CAN-Toolboards/blob/main/Fly-SHT36v2.0/Cad_SHT36v2.0.step

### Fly-SHT42  ·  `mellow_fly_sht42`

- **Category:** toolhead_can · **Mounts on:** toolhead · **Confidence:** high · **Source file:** `mellow.yaml`
- **PCB:** 42.0 × 42.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 31.0×31.0 mm
- **Clearance:** standoff 5 mm, top component — mm
- **Notes:** Confidence high — Tier-1 (vendor CAD/drawing). 31x31 confirmed by drawing AND STEP. Thickness 1.6 mm nominal. Mounting: Square (chamfered corners). 31x31 mm = NEMA17 face bolt pattern -- bolts directly onto a NEMA17 stepper. Drawing labels 31.00 mm both directions; STEP confirms to 0.01 mm. Pattern centred -> ~5.5 mm inset each side. Source: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-sht36-42/sht_42_size.png
- src: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-sht36-42/sht_42_size.png
- src: https://github.com/Mellow-3D/Klipper-CAN-Toolboards/blob/main/FLY-SHT42/STEP%20File/42CAN.step

### Fly-UTOC (UTOC-1 / UTOC-3)  ·  `mellow_fly_utoc`

- **Category:** usb_can_bridge · **Mounts on:** bay · **Confidence:** low · **Source file:** `mellow.yaml`
- **PCB:** 85.45 × 19.23 mm, 1.6 mm thick
- **Mounting:** 4× M2 (Ø—), rectangular, pitch 79.33×— mm
- **Clearance:** standoff 4 mm, top component — mm
- **Connectors:** USB one end, CAN the other (DIN-clip-style mount common).
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). Outline + X pitch (79.33) are firm; hole Ø, screw size, and Y pitch are UNVERIFIED -- measure a physical board before cutting these. Mounting: USB-CAN bridge. X hole pitch 79.33 mm is dimensioned (high confidence). Y pitch is NOT dimensioned on the official drawing (~13-14 mm estimated, LOW confidence). Hole Ø / screw size not stated; community mounts use M2 self-tapping screws, implying ~Ø2.2 holes -- treat hole Ø and Y pitch as UNVERIFIED. No STEP exists in the Mellow repos to confirm. Source: https://mellow-3d.github.io/fly-utoc_general.html
- src: https://mellow-3d.github.io/fly-utoc_general.html
- src: https://github.com/Mellow-3D/mellow-3d.github.io/blob/gh-pages/images/fly-utoc/fly-utoc_dimensions.png
- src: https://wiki.kb-3d.com/home/mellow/voron/utoc-3

## Omron

### Omron G3NA-210B solid state relay (G3NA-205B to 225B body)  ·  `omron_g3na_210b`

- **Category:** ssr · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 58.0 × 43.0 mm, 27.0 mm thick
- **Mounting:** 2× M4 (Ø4.5), 2-hole, pitch 47.5×— mm
  - holes (x,y mm): [[5.25, 21.5], [52.75, 21.5]]
- **Connectors:** 4 screw terminals (M4 x 8): output 1 and 2 (load, 24-240 VAC), input 3 (+) and 4 (-), 5-24 VDC. Terminal pairs sit at each short end beside the mounting holes.
- **Notes:** Read 2026-09-29 from the official Omron G3NA series datasheet, page 9, "Dimensions: G3NA-205B-UTU, G3NA-210B-UTU, G3NA-220B-UTU, G3NA-225B-UTU" (printed text plus a rendered drawing). Printed: body 58 max. (long) x 43 max. (wide) x 27 max. tall (25 max. to the case top); relay holes 4.5 dia., 47.5 apart on the long axis; panel mounting-hole pattern "Two, 4.3-dia. or M4 holes" at 47.6 +/-0.2. The drawing places both holes on the long-axis centreline, symmetric about the body midline; one end is a round hole and the other an open slot of the same 4.5 width. Coordinates therefore assume the symmetric placement against the MAX envelope: x = (58 - 47.5)/2 = 5.25 and 52.75, y = 43/2 = 21.5. Confidence medium because the envelope is a maximum, not a nominal, so the hole-to-edge distance can differ by a fraction of a millimetre; the pitch is printed and is the load-bearing number. Holes are clearance: the screw passes through the relay into the mount, which supplies the thread. The Micron BOM names this part first among its SSR options; the Voron 2.4/Trident BOM names the older G3A-210B, for which no primary dimension source was found (2026-09-29).
- src: https://assets.omron.com/m/453bbd7a38a218b5/original/G3NA-Series-Solid-State-Relay-Datasheet.pdf

### Omron G3NB-220B-1 solid state relay (G3NB-205B to 225B body)  ·  `omron_g3nb_220b`

- **Category:** ssr · **Mounts on:** bay · **Confidence:** medium · **Source file:** `modules.yaml`
- **PCB:** 58.0 × 43.0 mm, 27.0 mm thick
- **Mounting:** 2× M4 (Ø4.5), 2-hole, pitch 47.5×— mm
  - holes (x,y mm): [[5.25, 21.5], [52.75, 21.5]]
- **Connectors:** 4 screw terminals (M4 x 8): output 1 and 2 (load, 24-240 VAC), input 3 (+) and 4 (-), 5-24 VDC. Terminal pairs sit at each short end beside the mounting holes.
- **Notes:** Read 2026-10-09 from Omron's G3NB-1 catalogue (CSM_G3NB-1_J164-E1_3_1, a mirror of the Omron PDF at the source URL; sha256 52a89009cc5b9851191afd3dc8f80fc552af81eb14fb37a0abc859c3dc43e8c9, page 6, "Dimensions: G3NB-205B-1, -210B-1, -220B-1, -225B-1"; the ia.omron.com original returned 403 to a scripted fetch). The part is the SSR in LDO's Micron kit BOM (docs.ldomotors.com/en/Micron/BOM: "Omron G3NB-220B-1 SSR"). Printed: body 58 max. (long) x 43 max. (wide) x 27 max. tall (25 max. to the case top); relay holes 4.5 dia., 47.5 apart; panel mounting-hole pattern "Two, 4.3-dia. or M4 holes" at 47.6 +/-0.2. Identical envelope and pitch to the G3NA-205B..225B body (omron_g3na_210b), so the coordinates follow that record's construction: both holes on the long-axis centreline, symmetric about the body midline, x = (58 - 47.5)/2 = 5.25 and 52.75, y = 43/2 = 21.5 against the MAX envelope. Confidence medium for the same reason as the G3NA: the envelope is a maximum, so the hole-to-edge distance can differ by a fraction of a millimetre; the printed pitch is load-bearing. Terminals are M4 x 8. Omron's DIN-track one-touch mounting plate is an accessory, not a property of the case. Not measured from a vendor solid (none probed for the G3NB; the G3NA record likewise reads the datasheet drawing).
- src: https://baoanjsc.com.vn/TaiLieu/Ro%20le%20ban%20dan%20Omron%20dong%20G3NB_tai%20lieu%2010042015110407.pdf

## Raspberry Pi

### Raspberry Pi 3 Model B+  ·  `raspberrypi_3b_plus`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** high · **Source file:** `raspberrypi.yaml`
- **PCB:** 85.0 × 56.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.9), rectangular, pitch 58.0×49.0 mm
  - holes (x,y mm): [[3.5, 3.5], [61.5, 3.5], [3.5, 52.5], [61.5, 52.5]]
- **Clearance:** standoff — mm, top component 16.0 mm
- **Connectors:** 85 x 56 mm board, 3.0mm corner radius. 40-pin GPIO header along the top edge (Z=8.5mm). Right edge stacks 2x USB-A (Z=16.0mm, the tallest features) above RJ45 Ethernet (Z=13.5mm). Bottom edge carries micro-USB power, full-size HDMI (Z=6.5mm) and the 3.5mm AV jack (Z=6). DSI and CSI FPC connectors (Z=5.5mm).
- **Notes:** Official Raspberry Pi mechanical drawing RP-008337 (Pi 3 Model B+), read 2026-09-29. The PDF has no text layer; dimension text was read from a 150 dpi render: board 85 x 56, corner radius 3.0, mount pitch 58 x 49 (58 also given as 2 x 29), inset 3.5 x 3.5 from the corner to the nearest hole centre, Z-heights 16.0 (USB-A), 13.5 (RJ45), 8.5 (GPIO), 6.5, 6, 5.5. Same footprint as raspberrypi_4b. mount_hole_dia_mm is not printed; measured from the drawing's vector circles (PyMuPDF get_drawings, least-squares fit): the page is rotated, and the hole-centre spacings are 182.28 pt and 153.96 pt, i.e. 3.1428 and 3.1420 pt/mm against 58 and 49 mm (isotropic within 0.03%). Inner circle 9.17 pt = 2.92 mm, recorded as 2.9 (not rounded to a remembered community value); outer ring 19.98 pt = 6.36 mm is the pad keepout. M2.5 is the standard Pi screw, consistent with the measured hole but not printed. pcb_thickness_mm 1.6 is the repo nominal default, not printed. The Pi 3 Model B (RP-008335) shares the 58 x 49 pattern; this record is the B+ the Voron 2.4/Trident BOMs name ("3B+ or better").
- src: https://pip-assets.raspberrypi.com/categories/532-raspberry-pi-3-model-b/documents/RP-008337-DS-2-raspberry-pi-3-b-plus-mechanical-drawing.pdf

### Raspberry Pi 4 Model B  ·  `raspberrypi_4b`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** high · **Source file:** `raspberrypi.yaml`
- **PCB:** 85.0 × 56.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.7), rectangular, pitch 58.0×49.0 mm
  - holes (x,y mm): [[3.5, 3.5], [61.5, 3.5], [3.5, 52.5], [61.5, 52.5]]
- **Clearance:** standoff — mm, top component 16.0 mm
- **Connectors:** 85 x 56 mm board, 3.0mm corner radius (all corners rounded, per drawing). 40-pin GPIO header along the top edge (Z=8.5mm). Right edge stacks 2x USB-A (Z=16.0mm, the tallest features on the board) above 1x RJ45 Ethernet (Z=13.5mm). Bottom edge carries USB-C power (Z=3.2mm) and 2x micro-HDMI (Z=3.0mm each) plus a 4-lane MIPI DSI/CSI FPC connector pair (Z=5.5-6.0mm) and a small Z=6.14mm component near the GPIO corner. Left side carries the WiFi/BT module and PMIC.
- **Notes:** Confidence high -- Tier-1 (official Raspberry Pi mechanical drawing RP-008343, a Cadence Allegro "Print to PDF" export with vector-drawn dimension text, no extractable text layer -- pdftotext returns empty; digits were read from a 600dpi raster render and independently cross-checked by measuring the drawing's own vector circle paths with PyMuPDF get_drawings(extended=True), 2026-09-05). PRINTED dimension text: board 85 x 56 mm, corner radius 3.0mm, mount pitch 58 x 49 mm (labelled directly, and also given as two 29mm half-spans confirming 58 = 2x29), inset 3.5 x 3.5 mm from the top-left corner to the nearest hole center -- this is the well-known standard Raspberry Pi 40-series footprint, confirmed authoritative here from the vendor's own current drawing (not from memory/community claims). mount_hole_dia_mm: NOT printed as a dimension callout anywhere on this drawing (only board/pitch/inset dims and per-component Z-height callouts are labelled) -- measured instead from the drawing's own vector geometry: the 4 mount-hole locations each render as two concentric circles (inner drilled hole + outer copper keepout ring). Calibrated the page's points-per-mm scale independently from the X-pitch (336.84pt / 58mm = 5.8076 pt/mm) and the Y-pitch (284.52pt / 49mm = 5.8071 pt/mm) -- the two agree to within 0.01%, confirming an isotropic, undistorted scale. Applying that scale to the inner circle diameter (15.48pt) gives 2.666mm, which rounds to the industry-standard 2.7mm quoted across the RPi ecosystem -- recorded as 2.7 with the raw calibrated measurement noted here for audit. mount_screw=M2.5 is not printed on this drawing either; it is the universally standard RPi mounting screw size, corroborated by the measured 2.7mm clearance diameter (a plausible M2.5 clearance fit), not itself printed on RP-008343. component_height_top_mm=16.0 is the printed Z=16.0 callout for the two USB-A ports (tallest labelled feature; no bottom-side height is printed on this drawing, so standoff_height_mm is left null). pcb_thickness_mm=1.6 is the repo-convention nominal default (not printed on this drawing -- it shows no Z axis / side-view thickness callout). Source: https://pip-assets.raspberrypi.com/categories/545-raspberry-pi-4-model-b/documents/RP-008343-DS-1-raspberry-pi-4-mechanical-drawing.pdf mount_hole_frame pcb_corner (2026-10-10): drawing RP-008343 dimensions the holes 3.5 mm in from the left edge and 3.5 mm in from the top and bottom edges of the 85 x 56 mm outline (58 x 49 pitch), so mount_holes_xy is in the PCB-corner frame and the board footprint can be drawn around them.
- src: https://pip-assets.raspberrypi.com/categories/545-raspberry-pi-4-model-b/documents/RP-008343-DS-1-raspberry-pi-4-mechanical-drawing.pdf

### Raspberry Pi 5  ·  `raspberrypi_5`

- **Category:** sbc · **Mounts on:** bay · **Confidence:** high · **Source file:** `raspberrypi.yaml`
- **PCB:** 85.0 × 56.0 mm, 1.6 mm thick
- **Mounting:** 4× M2.5 (Ø2.7), rectangular, pitch 58.0×49.0 mm
  - holes (x,y mm): [[3.5, 3.5], [61.5, 3.5], [3.5, 52.5], [61.5, 52.5]]
- **Connectors:** 85 x 56 mm board -- SAME 58x49mm/3.5mm-inset mount pattern as the Raspberry Pi 4B (vendor-confirmed on this drawing, not merely assumed backward compatibility). 40-pin GPIO header along the top edge; a small 6mm-tall component sits beside each of the two top mount holes (one is explicitly dimensioned "6", not identified by the drawing). A separate, smaller ~3mm-diameter feature (labelled "ø3") sits near the top-right mount hole -- distinct from the 4 main ø2.7 mount holes, single (not a symmetric 4-hole set), purpose not stated on the drawing (possibly a test point or alignment via; do NOT treat as a 5th mounting point). Right edge stacks 2x USB3 Type-A ports above 1x RJ45 Ethernet jack (no height/Z dimension given for this stack on this drawing -- see notes). Bottom edge carries a power button (0.45mm offset) and a connector row (USB-C power, micro-SD-adjacent connectors) at x-positions 11.2/25.8/39.2mm from the left mount-hole column. The drawing explicitly states "not all board components are shown."
- **Notes:** Confidence high -- Tier-1 (official Raspberry Pi mechanical drawing, datasheets.raspberrypi.com/rpi5/raspberry-pi-5-mechanical-drawing.pdf, a native Adobe Illustrator PDF export with a real extractable text layer -- read directly via pdftotext and cross-checked visually on a 600dpi render, 2026-09-05). PRINTED dimension text: board 85 x 56 mm; mount pitch 58 x 49 mm (also given as 2x29mm half-span); inset 3.5 x 3.5mm from the top-left corner -- IDENTICAL to the Raspberry Pi 4B pattern (raspberrypi_4b in this file), vendor-confirmed here directly rather than assumed from "backward compatible" marketing language. mount_hole_dia_mm=2.7 is EXPLICITLY PRINTED on this drawing as "ø2.7" with a leader line to the bottom-left mount hole -- stronger provenance than the Pi 4B record (which had to back this out from calibrated vector-circle geometry since RP-008343 never prints a diameter). mount_screw=M2.5 is still an inference (universal RPi ecosystem convention + the printed 2.7mm clearance diameter), not itself printed as "M2.5" on the page. component_height_top_mm and standoff_height_mm are left null: unlike the Pi 4B drawing (which gives a per-component Z=height for every major connector, including Z=16.0 for the USB-A stack), this Pi 5 drawing gives connector X/Y POSITIONS and only two small unrelated 6mm component heights near the GPIO header -- it does NOT dimension the height of the USB3/Ethernet stack (the tallest real feature) at all, and the drawing's own printed note says "Not all of the board components are shown. Please reference a physical board for representation of componentry" -- recording null here rather than reusing the Pi 4B USB-A figure (16.0mm), which would misattribute an un-measured value to this board. The side-view (bottom of drawing) dimensions a "3" mm feature near the board's right edge that looks like a specific small connector-tab protrusion, not a general underside standoff clearance -- ambiguous, so also left uncaptured (see connector_notes for the raw side-view dims: 0.45, 4.1, 3.2, 3.4, 4.4, 4.1 are GPIO-header/connector-row pin heights and spacings, not a board-wide standoff spec). pcb_thickness_mm=1.6 is the repo-convention nominal default (not printed on this drawing either). Source: https://datasheets.raspberrypi.com/rpi5/raspberry-pi-5-mechanical-drawing.pdf
- src: https://datasheets.raspberrypi.com/rpi5/raspberry-pi-5-mechanical-drawing.pdf

## Sabrent

### Sabrent HB-UMP3 4-port USB 3.0 hub with individual power switches  ·  `sabrent_hb_ump3`

- **Category:** usb_hub · **Mounts on:** bay · **Confidence:** medium · **Source file:** `sabrent.yaml`
- **PCB:** 87.4 × 37.6 mm, 15.7 mm thick
- **Mounting:** —× — (Ø—), none, pitch —×— mm
- **Clearance:** standoff — mm, top component 2.0 mm
- **Connectors:** Enclosed hub with no mounting holes; it has to be held by its case. Four USB-A ports in a 2 mm deep recess along one long face, four LED power switches on a raised strip along the top, one per port. The upstream USB cable is attached (10 in) and leaves one end through a strain relief; power is a 5 V 2.5 A external adapter whose jack is on the same short end as the cable (owner, 2026-10-01); its position along that end is not recorded.
- **Notes:** Envelope read 2026-09-30 from the Sabrent product page: "3.44 x 1.48 x 0.62 inches", converted 87.4 x 37.6 x 15.7 mm (case without the switch strip). Cross-checked against a hand-modelled CAD of a real unit (Partsmith owner, 2026-09-30): 87.65 x 37.6 x 15.68 mm case, so width and height agree and length differs by 0.25 mm; the manufacturer figure is kept as the tier-1 value and the conflict is noted, not averaged. Feature positions come from that CAD only (unit frame: origin at the bottom corner of the port face at the cable end, x along the length): case corners rounded R3 in plan; port recess x 3.83-83.83, z 6.2-13.0, 2.0 deep; switch strip x 3.83-83.83, 11.2 wide, 4.2 in from the face opposite the ports, 2.0 tall (component_height_top_mm); cable strain relief 6.8 long, 7.4 wide, z 6.0-12.68, its near edge 14.1 from the port face. So the outer 3.8 mm at each end are clear of ports and switches on every face. No mounting holes exist (mount_pattern none). Power jack on the cable end (owner, 2026-10-01); its offset along that end unverified - needs research.
- src: https://sabrent.com/products/hb-ump3

## Slice Engineering

### Slice Engineering PT1000/PT100 RTD amplifier (does not exist as a PCB)  ·  `slice_pt1000_amplifier`

- **Category:** thermocouple_amp · **Mounts on:** bay · **Confidence:** low · **Source file:** `modules.yaml`
- **PCB:** — × — mm, — mm thick
- **Mounting:** 0× — (Ø—), other, pitch —×— mm
- **Connectors:** N/A - probe only.
- **Notes:** Confidence low — Tier-3 (unverified — measure before cutting). No Slice-branded amplifier PCB exists. Entry retained as a cross-reference only. Mounting: Slice Engineering does NOT make an amplifier PCB. They sell only the RTD probe and direct users to a MAX31865 amplifier (typically Adafruit's). For a "Slice PT1000 amplifier" entry, map to the Adafruit MAX31865 geometry above. Source: https://www.sliceengineering.com/products/rtd-pt1000
- src: https://www.sliceengineering.com/products/rtd-pt1000

## Tircown

### ERCF EASY-BRD  ·  `ercf_easy_brd`

- **Category:** ercf · **Mounts on:** housed · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 90.8 × 35.56 mm, 1.6 mm thick
- **Mounting:** 3× M3 (Ø3.2), L-shaped, pitch —×— mm
  - holes (x,y mm): [[86.995, 3.81], [49.53, 3.81], [13.335, 30.48]]
- **Connectors:** Standalone ERCF breakout for Klipper: 2x TMC2209 stepper driver sockets, 1x servo (5V regulator), 3x endstop/sensor inputs, Seeeduino XIAO MCU socket. Outline is a rounded-corner rectangle ~90.8x35.56mm with small notch/step at corners. Three M3 holes: two along bottom edge (y~3.81), one upper-left (y~30.48) -> L/triangular pattern.
- **Notes:** Location housed (owner ruling 2026-12-19): the board seats in the ERCF's printed 'Rabbit Burrow' holder, which is designed around it, so no separate mount is made for it. Tier-1: measured from Edge.Cuts in Kicad/ercf-easy-brd.kicad_pcb (KiCad 5.1, v20171130). X 76.835..167.64, Y 107.95..143.51. Three MountingHole_3.2mm_M3 footprints: H1(163.83,139.7), H2(90.17,113.03), H3(126.365,139.7). Origin set to physical bottom-left = (minX=76.835, maxY=143.51), KiCad Y inverted. Outline has small asymmetric corner steps (76.835 vs 78.74 / 79.375; 167.64 vs 165.735 / 165.1) so usable rect is slightly under nominal. Shares the same 'Rabbit Burrow' mount footprint as the FYSETC ERB (also ~91x35mm), corroborating the outline. Mellow resells this exact Tircown design as the EasyERCFbrd / FLY-ERCF.
- src: https://raw.githubusercontent.com/Tircown/ERCF-easy-brd/main/Kicad/ercf-easy-brd.kicad_pcb
- src: https://github.com/Tircown/ERCF-easy-brd

## VoronDesign

### Stealthburner Neopixel LED (Mini Button PCB)  ·  `voron_stealthburner_neopixel_led`

- **Category:** accessory · **Mounts on:** toolhead · **Confidence:** low · **Source file:** `community.yaml`
- **PCB:** — × — mm, 1.6 mm thick
- **Mounting:** 0× none (Ø—), none, pitch —×— mm
- **Connectors:** The Stealthburner 'LED PCB' is NOT one shared board: it is 3x individual round Neopixel 'Mini Button' LED PCBs (RGB/RGBW) chained by wire (5V/GND/Signal). They press-fit into the printed [o]_stealthburner_LED_carrier.stl behind the LED diffuser — no screws, no mount holes.
- **Notes:** No KiCad in the official Voron-Stealthburner repo (only LED carrier/diffuser STLs + stealthburner_leds.cfg firmware). Mounting is the printed LED carrier, not a PCB hole pattern. Mini-button LED PCBs are commodity ~10mm round parts (FYSETC/Trianglelab); exact dims vary by vendor — left null. Re-checked 2026-12-21, re-listed github.com/VoronDesign/Voron-Stealthburner STLs/Stealthburner/ — still only the carrier/diffuser STLs, no KiCad/STEP for an LED PCB (there isn''t one; it''s 3 commodity round boards, as the notes already said). docs.vorondesign.com's neopixel guide could not be loaded this session (host not reachable from this environment) — not evidence of a change, the GitHub source above already settles it.
- src: https://github.com/VoronDesign/Voron-Stealthburner/tree/main/STLs/Stealthburner
- src: https://docs.vorondesign.com/community/howto/drachenkatze/neopixel_guide.html

## bartlammers

### ESP32 WLED Hub  ·  `bartlammers_esp32_wled_hub`

- **Category:** accessory · **Mounts on:** bay · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 70.0 × 60.0 mm, 1.6 mm thick
- **Mounting:** 4× M3 (Ø3.2), rectangular, pitch 60.0×50.0 mm
  - holes (x,y mm): [[5.0, 5.0], [65.0, 5.0], [5.0, 55.0], [65.0, 55.0]]
- **Clearance:** standoff 5.0 mm, top component 16.0 mm
- **Connectors:** 4-output WLED LED controller: an ESP32-DevKitC-32D plugs onto the hub, a 74LS125 level-shifts four data lines to 5 V, a 1000 uF bulk cap sits on the LED supply. Five 5.08 mm Phoenix MKDS horizontal screw terminals (record frame, see notes): OUT 1 (3-pos) at (14.8, 9.4) and OUT 2 (3-pos) at (35.1, 9.7) on the bottom edge (y=0); OUT 4 (3-pos) at (25.0, 50.6) and OUT 3 (3-pos) at (45.3, 50.6) on the top edge (y=60); supply input J1 (2-pos, rotated 90) at (61.5, 15.0) on the right edge (x=70). 1000 uF radial cap (D10 x H16) at (60.0, 44.7). The DevKitC lies along x, centred on y=30, with its antenna end at the left edge (x~0) and its micro-USB at x~55 pointing +x toward the J1/cap edge, about 15 mm inboard of x=70 - a USB cable plug needs that gap clear.
- **Notes:** Confidence high - Tier-1, parsed 2026-09-30 from the designer's KiCad source (ESP32_Wled_hub.kicad_pcb, commit 5b1c398). Design by GitHub user bartlammers; the upstream repo carries no license file, so only these measured facts are recorded here - none of its files (KiCad, gerbers, Wled_bracket.stl DIN bracket added 2025-01-17) are redistributed. Outline: Edge.Cuts 70.000 x 60.000 mm with R5 corners; board thickness 1.6 from the PCB stackup. Holes: four MountingHole_3.2mm_M3_Pad_Via footprints (plated, drill 3.2) at the R5 corner-arc centres, 5.000 inset on every side -> 60 x 50 rectangle. Origin = PCB outline min corner, x right / y up in the TOP view (KiCad y inverted). component_height_top_mm 16.0 is the C1 1000 uF radial cap body (footprint C_Radial_D10.0mm_H16.0mm); the DevKitC height depends on how the builder seats it (female headers raise it - the designer's 3D placement sets the DevKitC 12 mm above the hub, putting its top near 15 mm, still under the cap) - unverified, measure the built board. DevKitC orientation verified by routed copper: its 5 V pin 19 lands on a track only under the footprint's 90 deg rotation as (x,y)->(y,-x), placing the USB end inboard and the antenna end at the left edge. standoff_height_mm 5.0: physically validated 2026-10-01 by the Partsmith owner on printed plates (DIN and panel, heat-set inserts and self-tapping) with 5 mm standoffs clearing the through-hole solder tails; confirmed 2026-10-02, "5mm is the correct standoff height". The designer publishes no value.
- src: https://github.com/bartlammers/esp32_wled_hub/blob/5b1c3989cca5cc1a9700dee318959ba78ff16be8/ESP32_Wled_hub.kicad_pcb
- src: https://github.com/bartlammers/esp32_wled_hub/blob/5b1c3989cca5cc1a9700dee318959ba78ff16be8/jlcpcb/assembly/BOM-ESP32_Wled_hub.csv
- src: https://github.com/bartlammers/esp32_wled_hub

## mneuhaus

### Binky ERCF Encoder  ·  `ercf_binky`

- **Category:** sensor · **Mounts on:** housed · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 34.0 × 10.0 mm, — mm thick
- **Mounting:** 1× M2 (Ø2.25), other, pitch —×— mm
  - holes (x,y mm): [[17.05, 4.95]]
- **Connectors:** Small filament-motion encoder PCB for ERCF. Omron EE-SX398 photo-interrupter + Schmitt filter + LED, 1mm/pulse via slotted wheel. Sits on top of the printed EncoderCart (Encoder_Left/Right STLs), fastened by one M2x10 self-tapping screw into the plastic through its centre hole.
- **Notes:** Location housed: the encoder seats in the ERCF's printed encoder block, which squares it to the filament path it reads; its one M2 self-tapping screw goes into that block. Confidence high — Tier-1 (designer fab files). Measured 2026-10-28 from ERCF Binky - PCB v1.04.zip (EAGLE 9.7.0 CAM output, 2023-09-06): outline from profile.gbr, hole from drill_1_16.xln. The profile is a 34.0 x 10.0 mm rectangle; its exported corners sit within 0.05 mm of (-4, 0)-(30, 10) in board coordinates (inch-grid rounding: the job file reports the 34.0127 x 10.0508 bounding box of those points). Frame: pcb_corner, origin at the (-4, 0) corner, x along the 34.0 length, y along the 10.0 width, top view. Mounting: the readme (BOM section) fastens the PCB with one M2x10 self-tapping screw for plastic (replacing the old encoder's M3x8 SHCS), and the board's only drill over 1 mm is Ø2.25 at (17.05, 4.95), within 0.05 mm of the board centre. Corrections from the prior unmeasured record: outline null -> 34.0 x 10.0; mount_screw M3 -> M2; mount_hole_dia_mm null -> 2.25; mount_pattern none -> other (a single screw); hole count/XY null -> 1 / measured; the earlier "captive, not screw-mounted" claim was wrong per the readme. pcb_thickness_mm 1.6 (assumed) -> null: the EAGLE job file declares 1.67 (its default stackup), and no ordered thickness is published. The EncoderCart STEP models the cart, not this PCB.
- src: https://github.com/mneuhaus/EnragedRabbitProject/blob/main/usermods/Binky/Gerber/ERCF%20Binky%20-%20PCB%20v1.04.zip
- src: https://github.com/mneuhaus/EnragedRabbitProject/tree/main/usermods/Binky

## timmit99

### Klipper Expander (STM32)  ·  `timmit99_klipper_expander`

- **Category:** expander · **Mounts on:** bay · **Confidence:** high · **Source file:** `community.yaml`
- **PCB:** 100.0 × 24.0 mm, 1.6 mm thick
- **Mounting:** 2× M3 (Ø3.2), linear, pitch 92.0×— mm
  - holes (x,y mm): [[4.0, 4.0], [96.0, 4.0]]
- **Connectors:** STM32F042F6P6 MCU. 4x 3A MOSFET outputs (Phoenix/screw terminals), 2x thermistor inputs, NeoPixel out w/ level shifter, I2C header w/ pullups, SWD header, fuse holder. Two M3 holes on one line parallel to the long edges, one near each end, 4mm in from the ends and 4mm in from one long edge (20mm from the other).
- **Notes:** CORRECTED 2026-07-24: mount_pitch_y_mm changed from legacy placeholder 0.0 -> null. Both holes are on the same y (linear 2-hole pattern per mount_pattern), so a y-pitch does not exist -- 0 read as a real zero-mm dimension, null correctly marks it not-applicable. Tier-1: measured from Edge.Cuts in KiCad/STM32_Klipper_Expander.kicad_pcb (gr_line corners X=100..200, Y=76..100 -> 100x24mm). Two MountingHole_3.2mm_M3 footprints at (104,80) and (196,80); origin set to board bottom-left (100,76) with KiCad Y inverted -> holes at (4,4) and (96,4). README marks this repo OUTDATED and points to the Voron official hardware repo for the latest version; verify if a revised board exists there. Maintained KiCad now lives in VoronDesign/Voron-Hardware/Klipper_Expander (the original timmit99 repo is flagged outdated); geometry agrees (100x24, 92mm pitch). mount_hole_frame pcb_corner (2026-10-11): the Edge.Cuts rectangle (Y 76..100) puts the hole line at Y=80, 4.0 mm from the Y=76 edge and 20.0 mm from the Y=100 edge, and the holes 4.0 mm from the X=100 and X=200 ends, so mount_holes_xy (x = KiCad X - 100, y = KiCad Y - 76) is in the PCB-corner frame with the board in 0..100 x 0..24: it lies on the +y side of the hole line, the hole line being 4 mm from the y=0 edge. The hole line is off the board centre line (the earlier "long centerline" wording was wrong). Owner calipers on his own board, 2026-10-11: 24 mm short side, hole centre about 19.1 mm from the farther long edge (so about 4.9 mm from the nearer), which corroborates off-centre holes; the KiCad 4.0 / 20.0 stays the recorded value (tier-1 source, the caliper reading is 0.9 mm off on a hand measure).
- src: https://raw.githubusercontent.com/timmit99/Klipper-Expander/master/KiCad/STM32_Klipper_Expander.kicad_pcb
- src: https://github.com/timmit99/Klipper-Expander
- src: https://github.com/VoronDesign/Voron-Hardware/tree/master/Klipper_Expander
