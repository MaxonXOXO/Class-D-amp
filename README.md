# Decentralized 10W Discrete BTL Class-D Audio Power Amplifier (Rev 2.0)

[![Design Status](https://img.shields.io/badge/Design%20Status-Verified%20%26%20Ready-success.svg)](#verified-performance-rev-20)
[![Hardware](https://img.shields.io/badge/Hardware-Modular%203--Board%202--Layer%20PCB-blue.svg)](#3-pcb-hardware-architecture)
[![Assembly](https://img.shields.io/badge/Assembly-100%25%20Through--Hole-brightgreen.svg)](#3-pcb-hardware-architecture)
[![Topology](https://img.shields.io/badge/Topology-BTL%20Full%20H--Bridge-blue.svg)](#signal-chain-architecture)
[![Output Power](https://img.shields.io/badge/Output%20Power-11.1W%20%40%204%CE%A9-orange.svg)](#verified-performance-rev-20)
[![Carrier](https://img.shields.io/badge/Carrier-65.7%20kHz%20Linear%20Triangle-purple.svg)](#key-specifications)
[![ECAD](https://img.shields.io/badge/ECAD-KiCad%208%2F9%20%7C%20LTspice-red.svg)](#repository-structure)

A fully discrete, decentralized **Bridge-Tied Load (BTL) Class-D audio power amplifier** built from first principles to study and expose every internal block of a monolithic Class-D amplifier IC.

Every stage lives on its own **100% through-hole, 2-layer KiCad 8/9 PCB** (`≤ 100 × 80 mm`), keeping millivolt analog audio, high-current 24 V MOSFET switching, and power supply / relay protection cleanly isolated while allowing easy probing, upgrading, and repair.

---

## Signal-Chain Architecture

```text
                [ 3.5 mm Stereo AUX Input (Safe 4.7k + 4.7k Mono Sum) ]
                                           |
                                           v
  +-------------------------------------------------------------------------------+
  |  STAGE 1: Input Conditioning, Tone & PWM Generator (100 x 70 mm, 2-Layer)     |
  |  * NE5532P Unity-Gain Input Buffer (U1A)                                      |
  |  * Active Baxandall Tone Stack (U1B: Bass ±8.6 dB @ 100 Hz, Treble ±11.8 dB)  |
  |  * Non-Inverting Gain Stage (U2A: Av = 3.2x / +10.1 dB, 22k/10k 1%)           |
  |  * 10k Log Volume Divider + AC Coupling + R13 (100k) Bias Stabilization       |
  |  * Precision Buffered +2.5 V Reference (U2B + 10uF + 100nF)                   |
  |  * Antiphasic Audio Inverter (U3A: V_B = 5.0 V - V_A)                         |
  |  * 65.7 kHz Linear Triangle Carrier (U4A TLV3502 Schmitt + U3B Integrator)    |
  |  * Dual Differential PWM Comparators (U5A/B TLV3502 on DIP-8 Adapters)        |
  +-------------------------------------------------------------------------------+
                     |  6-Pin JST-XH (PWM_A, GND, PWM_B, GND, +12V, GND)
                     v
  +-------------------------------------------------------------------------------+
  |  STAGE 2: Power H-Bridge & LC Filter (100 x 80 mm, 2-Layer Heavy Copper)      |
  |  * Dual IR2104PBF Half-Bridge Gate Drivers (~520 ns fixed dead-time + MUTE)   |
  |  * 4x IRFB7545PbF N-Channel MOSFETs (60 V, 5.9 mΩ, TO-220) + RC Snubbers      |
  |  * 2x 470 µF/35V Bulk + 2x 100 µF/35V + 2x 100 nF/63V Local Decoupling        |
  |  * Dual 18 µH / 10A Toroidal Inductors + 2.2 µF/63V Film Caps (fc ≈ 17.8 kHz) |
  +-------------------------------------------------------------------------------+
                     |  Heavy Twisted Pair (OUT_A, OUT_B)
                     v
  +-------------------------------------------------------------------------------+
  |  STAGE 3: Isolated PSU & Anti-Thump Protection (100 x 80 mm, 2-Layer)         |
  |  * 12-0-12 V AC -> F1 (2A) -> TH1 (NTC 5D-9) -> BR1 (W10M) -> 2x 2200 µF/25V  |
  |  * L7812CV (+12 V), L7912CV (-12 V), L7805CV (+5 V) -> 5-Pin JST-XH to Stg 1  |
  |  * 24 V/3-5A SMPS Pass-Through -> F2 (5A) w/ JP1 Bypass -> Stage 2 J1         |
  |  * ~3.4 s Anti-Thump DPDT 12 V Relay (Zener + 2N2222A + Fast 87 ms Release)   |
  +-------------------------------------------------------------------------------+
                                           |
                                           v
                                [ 4 Ω / 10 W Speaker ]
```

---

## 3-PCB Hardware Architecture

All three boards are **100% through-hole**, **2-layer FR-4**, include **4× M3 corner mounting holes**, fit within the **≤ 100 × 100 mm** standard prototype fabrication tier, and pass **100% LVS**, **0 DRC violations**, and **single-plane unified `B.Cu` ground continuity**.

| Board | Size | Copper / Ground Plane | Key Files |
| :--- | :---: | :--- | :--- |
| **Stage 1: Input & PWM** | `100 × 70 mm` | `F.Cu` routing, `75.3%` unified `B.Cu` GND plane, `40` vias | [`Stage1_Input_PWM/`](Schematics%20&%20PCB/Stage1_Input_PWM/) · [Gerbers](Schematics%20&%20PCB/Stage1_Input_PWM/Stage1_ClassD_Amp_Rev2_Gerbers.zip) · [BOM](Schematics%20&%20PCB/Stage1_Input_PWM/BOM_Stage1_Rev2.csv) |
| **Stage 2: Power H-Bridge & LC** | `100 × 80 mm` | `2.0 mm` power / `1.0 mm` `+12V` buses, `82.2%` unified `B.Cu` GND plane | [`Stage2_Power_HBridge/`](Schematics%20&%20PCB/Stage2_Power_HBridge/) · [Gerbers](Schematics%20&%20PCB/Stage2_Power_HBridge/Stage2_Power_Amp_Rev2_Gerbers.zip) · [BOM](Schematics%20&%20PCB/Stage2_Power_HBridge/BOM_Stage2_Rev2.csv) |
| **Stage 3: PSU & Protection** | `100 × 80 mm` | `1.8 mm` AC/speaker/24V buses, `82.5%` unified `B.Cu` star-GND plane | [`Stage3_PSU_Protection/`](Schematics%20&%20PCB/Stage3_PSU_Protection/) · [Gerbers](Schematics%20&%20PCB/Stage3_PSU_Protection/Stage3_PSU_Protection_Rev2_Gerbers.zip) · [BOM](Schematics%20&%20PCB/Stage3_PSU_Protection/BOM_Stage3_Rev2.csv) |

### PCB Layout Previews

| Stage 1 (Input & PWM) | Stage 2 (Power H-Bridge & LC) | Stage 3 (PSU & Anti-Thump) |
| :---: | :---: | :---: |
| ![Stage 1 Top](img/stage1_top.png) | ![Stage 2 Top](img/stage2_top.png) | ![Stage 3 Top](img/stage3_top.png) |
| ![Stage 1 Bottom](img/stage1_bottom.png) | ![Stage 2 Bottom](img/stage2_bottom.png) | ![Stage 3 Bottom](img/stage3_bottom.png) |

---

## Key Specifications

| Parameter | Value | Notes |
| :--- | :---: | :--- |
| **Output Topology** | Full H-Bridge (BTL) | Differential `OUT_A - OUT_B`, no speaker DC-blocking cap |
| **Power Supply (Stage 2)** | `+24 V DC` (3–5 A SMPS) | Galvanically isolated brick fed via fused Stage 3 `J2→J3` (`JP1` optional bypass) |
| **Control Rails (Stage 1/3)** | `±12 V DC` & `+5 V DC` | `12-0-12 V` center-tapped transformer → `W10M` bridge → `L7812`/`L7912`/`L7805` |
| **Load Impedance** | `4 Ω` | Standard bookshelf / automotive speaker |
| **Carrier Frequency** | `65.68 kHz` | Linear triangle (`+0.487 V` to `+4.509 V`), matched to `IR2104` `520 ns` dead time |
| **Tone Control** | Baxandall (`±10 dB`) | Bass `±8.6 dB @ 100 Hz` (`15 nF/33 kΩ`), Treble `±11.8 dB @ 10 kHz` (`3.3 nF/8.2 kΩ`) |
| **Preamp Gain** | `3.20×` (`+10.1 dB`) | `22 kΩ / 10 kΩ` 1% E12; clean headroom up to `1 Vrms` line input |
| **Anti-Thump Delay** | `3.39 s` ON / `87 ms` OFF | 12 V DPDT relay (`K1`) breaks both `OUT_A` and `OUT_B` |
| **Op-Amps / Comparators** | `3× NE5532P` / `2× TLV3502` | All 6 op-amp halves used; `TLV3502` on SOIC-8-to-DIP-8 adapter sockets |
| **Gate Drivers / MOSFETs** | `2× IR2104PBF` / `4× IRFB7545PbF` | `60 V`, `5.9 mΩ` `RDS(on)`, TO-220 with uniform orientation |
| **Output LC Filter** | `2× 18 µH + 2.2 µF` | 2nd-order Butterworth differential reconstruction filter (`f_c ≈ 17.8 kHz`) |

---

## Verified Performance (Rev 2.0)

Full-system transient & Fourier verification in LTspice 26.1.1 ([`simulations/rev2_full_btl_system.cir`](simulations/rev2_full_btl_system.cir)):

* **Test Input:** `0.5 Vpk` `1 kHz` sine wave (100% volume, flat tone) into `4 Ω` BTL load
* **BTL Output Power:** **`11.13 W`** (`6.67 Vrms`, `9.44 Vpk`)
* **Audio-Band Partial THD (`H2–H9`):** **`3.38%`**
* **Total THD (incl. Carrier Ripple):** **`5.56%`**
* **Power Stage Efficiency (`24 V` Bus):** **`90.7%`** (`11.13 W / 12.27 W`)
* **Stage 1 Carrier Window:** **`+0.487 V` to `+4.509 V`** at **`65.68 kHz`** (rail-safe inside `0–5 V` `TLV3502` inputs)
* **Stage 3 Relay Timing:** **`3.39 s`** turn-on delay, **`87 ms`** power-off release

*(Note: Individual board DRC/LVS verification metrics are documented in [`docs/pcb_rev2_engineering_summary.md`](docs/pcb_rev2_engineering_summary.md).)*

---

## Inter-Board Wiring Guide

| Signal / Power Path | Cable Type | Connection |
| :--- | :--- | :--- |
| **Stage 1 Control Power (`+12V, -12V, +5V, GND, GND`)** | Straight 5-pin JST-XH | Stage 3 `J4` → Stage 1 `J5` |
| **PWM & Gate Supply (`PWM_A, GND, PWM_B, GND, +12V, GND`)** | Straight 6-pin JST-XH | Stage 1 `J6` → Stage 2 `J4` |
| **Fused `+24 V` Power Bus (`+24V, GND`)** | Heavy 16–18 AWG pair | Stage 3 `J3` → Stage 2 `J1` |
| **Speaker Protection Loop (`OUT_A, OUT_B`)** | Heavy 16 AWG twisted pair | Stage 2 `J2` → Stage 3 `J5` → (`K1`) → Stage 3 `J6` (`4 Ω` speaker) |

> **Single AC Mains Cord:** Bring one AC mains cord into your chassis (through a main switch and mains fuse), then split off-board to the primary of the `12-0-12 V` transformer and the AC input of the isolated `24 V` SMPS brick. Keep mains AC completely off the PCBs.

---

## Repository Structure

* [`Schematics & PCB/`](Schematics%20&%20PCB/) — Complete KiCad 8/9 projects (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`), ready-to-order Gerber `.zip` archives, BOMs, CPLs, and layer previews for all 3 boards ([Hardware Guide](Schematics%20&%20PCB/README.md)).
* [`simulations/`](simulations/) — Portable Rev 2.0 LTspice verification netlists (`rev2_*.cir`) plus the full Stage 4–41 screening history ([Simulation Legend & Index](simulations/README.md)).
* [`ltspice_corrected_models/`](ltspice_corrected_models/) — SPICE macromodels & symbols (`NE5532.lib`, `tlv3501.lib`, `IR2104_LTspice_beh.lib`, `irfb7545pbf.spi`).
* [`docs/`](docs/) — Engineering summary ([`pcb_rev2_engineering_summary.md`](docs/pcb_rev2_engineering_summary.md)) and parametric validation reports.
* [`img/`](img/) — PCB render previews and waveform captures.

---

## License & Attribution

Designed and engineered by [MaxonXOXO](https://github.com/MaxonXOXO).  
Open-source under the [MIT License](LICENSE).
