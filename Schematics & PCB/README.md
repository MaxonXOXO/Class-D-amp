# Schematics & PCB Design Layouts (Rev 2.0 — 3-Board Architecture)

Production-ready **KiCad 8/9 projects**, **RS-274X Gerber archives**, **BOMs**, **CPL centroid files**, and layer previews for the decentralized **10W Discrete BTL Class-D Audio Power Amplifier**.

All three boards are **100% through-hole**, **2-layer FR-4**, include **4× M3 corner mounting holes**, fit within the **≤ 100 × 100 mm** standard prototype fabrication tier, and pass **0 DRC violations**, **0 unrouted nets**, and **100% LVS exact pin match**.

---

## Board Index

| Subsystem Board | Dimensions | Folder | Gerber Archive | Key Features |
| :--- | :---: | :--- | :--- | :--- |
| **Stage 1: Input & PWM** | `100 × 70 mm` | [`Stage1_Input_PWM/`](Stage1_Input_PWM/) | [`Stage1_ClassD_Amp_Rev2_Gerbers.zip`](Stage1_Input_PWM/Stage1_ClassD_Amp_Rev2_Gerbers.zip) | Safe stereo-sum 3.5 mm jack, 3× `NE5532P` DIP-8, active Baxandall tone (`15 nF/33 kΩ`), `Av=3.2×` gain, 10k log vol divider, buffered `VREF2V5`, `65.68 kHz` rail-safe triangle carrier, 2× `TLV3502` on DIP-8 adapter sockets, `75.3%` solid `B.Cu` GND plane |
| **Stage 2: Power H-Bridge & LC** | `100 × 80 mm` | [`Stage2_Power_HBridge/`](Stage2_Power_HBridge/) | [`Stage2_Power_Amp_Rev2_Gerbers.zip`](Stage2_Power_HBridge/Stage2_Power_Amp_Rev2_Gerbers.zip) | Dual `IR2104PBF` drivers, 4× `IRFB7545PbF` TO-220 MOSFETs (uniform orientation), `2.0 mm` power/switch copper, `1.0 mm` `+12V` rail, 2× `470 µF/35V` + 2× `100 µF/35V` + HF decoupling, `10 Ω/1 nF` RC snubbers, dual `18 µH + 2.2 µF` LC filter, `MUTE` header, `82.2%` solid `B.Cu` GND plane |
| **Stage 3: PSU & Protection** | `100 × 80 mm` | [`Stage3_PSU_Protection/`](Stage3_PSU_Protection/) | [`Stage3_PSU_Protection_Rev2_Gerbers.zip`](Stage3_PSU_Protection/Stage3_PSU_Protection_Rev2_Gerbers.zip) | `12-0-12 V` AC input, `F1` (`2A` fuse), `TH1` (`NTC 5D-9` inrush), `BR1` (`W10M` round 4-leg bridge), 2× `2200 µF/25V` bulk, `L7812CV`/`L7912CV`/`L7805CV`, fused `+24 V` SMPS pass-through (`F2` w/ `JP1` bypass jumper), `3.39 s` anti-thump DPDT 12 V relay (`K1`), `82.5%` star-GND plane |

---

## Opening in KiCad 8/9

Each board folder contains a fully **self-contained** `.kicad_pro`, `.kicad_sch` (embedded symbols), and `.kicad_pcb`. When opening any `.kicad_pcb` in KiCad PCB Editor, press **`B`** once to refresh the filled `B.Cu` ground zone polygon visually.

---

## Recommended Fabrication Specifications

| Parameter | Stage 1 | Stage 2 | Stage 3 |
| :--- | :---: | :---: | :---: |
| **Layers** | 2 Layers | 2 Layers | 2 Layers |
| **Dimensions** | `100 × 70 mm` | `100 × 80 mm` | `100 × 80 mm` |
| **Material / Thickness** | FR-4, `1.6 mm` | FR-4, `1.6 mm` | FR-4, `1.6 mm` |
| **Copper Weight** | `1 oz` | `1 oz` (or `2 oz` recommended) | `1 oz` (or `2 oz` recommended) |
| **Min Clearance / Track** | `0.307 mm` / `0.30 mm` | `0.350 mm` / `0.40–2.00 mm` | `0.414 mm` / `0.45–1.80 mm` |
| **Min Via / Drill** | `0.35 mm` drill | `0.45 mm` drill | `0.45 mm` drill |
| **Surface Finish** | HASL / ENIG | HASL / ENIG | HASL / ENIG |

---

## Assembly & Safety Notes

1. **Stage 1 (`TLV3502` adapters):** `U4` and `U5` use standard `DIP-8` (`7.62 mm` row spacing) footprints designed for SOIC-8-to-DIP-8 adapter modules.
2. **Stage 2 (`MOSFET heatsinks`):** All four `IRFB7545PbF` TO-220 tabs are electrically live (`+24 V` on `Q1`/`Q3`, `SW_A`/`SW_B` on `Q2`/`Q4`). Use individual clip-on heatsinks or insulating mica/silicone pads + shoulder washers.
3. **Stage 3 (`L7912CV` pinout & tab):** `U2` (`L7912CV`) uses the standard negative regulator pinout (`1=GND, 2=IN, 3=OUT`) with its metal tab at **`-15.5 V`**. Do **not** bolt `U2` to the same uninsulated heatsink as `U1` (`L7812CV`) or `U3` (`L7805CV`).
4. **Stage 3 (`F2` / `JP1`):** Install a `5 A` fuse in `F2` with `JP1` open, **or** omit `F2` and short `JP1` with a jumper shunt/wire if relying on the 24 V SMPS brick's internal overcurrent protection.
5. **Electrolytic polarity on negative rails:** Stage 1 `C21` (`-12 V` bulk) and Stage 3 `C2` (`-15.5 V` bulk) / `C8` (`-12 V` reg out) have their **`+` lead connected to `GND`**.
