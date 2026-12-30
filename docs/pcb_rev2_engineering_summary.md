# Rev 2.0 3-PCB Engineering & Verification Summary

## 1. Board-Level DRC, LVS & DFM Verification

Every board in `Schematics & PCB/` was independently audited via disk-level Layout-vs-Schematic (LVS) pin extraction, exact segment-to-segment / segment-to-pad geometric clearance checks, and flood-fill `B.Cu` ground-plane continuity verification:

| Metric | Stage 1 (`Input & PWM`) | Stage 2 (`Power H-Bridge`) | Stage 3 (`PSU & Protection`) |
| :--- | :---: | :---: | :---: |
| **Dimensions** | `100.0 × 70.0 mm` | `100.0 × 80.0 mm` | `100.0 × 80.0 mm` |
| **Layers / Assembly** | 2-Layer / 100% THT | 2-Layer / 100% THT | 2-Layer / 100% THT |
| **Components (incl. 4× M3)** | `60` | `47` | `46` |
| **Nets / Routed Segments** | `36` nets / `453` segs | `23` nets / `308` segs | `23` nets / `219` segs |
| **Vias** | `40` (`0.70/0.35 mm`) | `22` (`0.90/0.45 mm`) | `11` (`0.90/0.45 mm`) |
| **Track Width Tiers** | `0.30 / 0.35 / 0.50 mm` | `0.40 / 0.75 / 1.00 / 2.00 mm` | `0.45 / 1.00 / 1.80 mm` |
| **Min Inter-Net Clearance** | **`0.307 mm`** (`0` violations) | **`0.350 mm`** (`0` violations) | **`0.414 mm`** (`0` violations) |
| **Unrouted Nets** | **`0`** | **`0`** | **`0`** |
| **LVS Match (Sch vs. PCB)** | **`152 / 152`** (`100%`) | **`106 / 106`** (`100%`) | **`98 / 98`** (`100%`) |
| **`B.Cu` GND Plane Continuity** | **PASS** (`1` plane, `75.3%`) | **PASS** (`1` plane, `82.2%`) | **PASS** (`1` plane, `82.5%`) |

## 2. Electrical & LTspice Simulation Verification

| Subsystem | Netlist | Key Measured Performance |
| :--- | :--- | :--- |
| **Baxandall Tone Stack (AC)** | `simulations/rev2_baxandall_ac.cir` | Flat `0.00 dB`; Bass `±8.56 dB @ 100 Hz` (`±10.86 dB @ 50 Hz`); Treble `±11.82 dB @ 10 kHz` |
| **Triangle Carrier Oscillator** | `simulations/rev2_osc_check.cir` | Linear `+0.488 V` to `+4.508 V` at `65.72 kHz` (`R19=15k`, `R20=12k`, `R18=10k`, `C9=470pF C0G`) |
| **Stage 1 Full Signal Chain** | `simulations/rev2_stage1_verified.cir` | `Av = 3.21×` gain; `AUDIO_BIASED` `1.685–3.325 V` (avg `2.505 V`, `m = 0.408`); rail-to-rail `0–5 V` PWM |
| **Full BTL Amplifier (`4 Ω`)** | `simulations/rev2_full_btl_system.cir` | **`11.13 W`** (`6.67 Vrms`, `9.44 Vpk`); **Partial THD `3.38%`**; **Total THD `5.56%`**; **Efficiency `90.7%`** |
| **Anti-Thump Relay Timer** | `simulations/rev2_stage3_antithump_relay.cir` | Turn-on delay **`3.39 s`**; Power-off release **`87 ms`**; Nominal coil current `29.6 mA` |

## 3. Exact Hardware Connector & Footprint Pinouts

* **Stage 1 `J1` (`3.5 mm` Stereo Jack):** `1=GND`, `2=IN_L` (`4.7k`), `5=IN_R` (`4.7k`)
* **Stage 1 `J2` (`Bass 100k Lin` JST-XH):** `1=BASS_A`, `2=TONE_SUM`, `3=BASS_B`
* **Stage 1 `J3` (`Treble 100k Lin` JST-XH):** `1=TREBLE_A`, `2=TREBLE_WIPER`, `3=TREBLE_B`
* **Stage 1 `J4` (`Volume 10k Log` JST-XH):** `1=VOL_TOP`, `2=VOL_WIPER`, `3=GND`
* **Stage 3 `J4` ↔ Stage 1 `J5` (`5-pin JST-XH`):** `1=+12V`, `2=-12V`, `3=VLOGIC5`, `4=GND`, `5=GND`
* **Stage 1 `J6` ↔ Stage 2 `J4` (`6-pin JST-XH`):** `1=PWM_A`, `2=GND`, `3=PWM_B`, `4=GND`, `5=+12V`, `6=GND`
* **Stage 2 Inductors (`L1`, `L2`):** `20.20 mm` pin pitch, `2.00 mm` drill, `25.0 mm` outline
* **Stage 2 Filter Caps (`C11`, `C12`):** `7.62 mm` pin pitch, `0.95 mm` drill
* **Stage 2/3 Screw Terminals:** `5.00 mm` pitch, `1.50 mm` drill
* **Stage 3 Bridge (`BR1`):** Round 4-leg `W04`/`W10` (`5.08 × 5.08 mm` square pins, `1=+, 2=~, 3=-, 4=~`)
* **Stage 3 Relay (`K1`):** 8-pin DPDT 12 V (`HK19F` / `G5V-2` / `RY12W-K`)
