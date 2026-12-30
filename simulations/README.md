# Simulations Legend & Index

This directory contains two sets of LTspice simulation files for the **10W Discrete BTL Class-D Audio Power Amplifier**:

1. **Final Rev 2.0 Verification Netlists (`rev2_*.cir`)** — Portable, ready-to-run LTspice netlists that validate every block of the **3-PCB Rev 2.0 hardware** using relative `..\ltspice_corrected_models\` library paths.
2. **Design Screening History (`stage4_*` – `stage41`, `final_ir2104_test.cir`, `run_*`)** — Parametric sweeps, logs, and PowerShell automation scripts documenting how the topology, carrier frequency, dead time, and LC filter were selected.

---

## 1. Rev 2.0 Hardware Verification Netlists

| File | Analysis Type | Circuit Under Test | Key Verified Result |
| :--- | :---: | :--- | :--- |
| [`rev2_stage1_verified.cir`](rev2_stage1_verified.cir) | `.tran` (2 ms) | Full **Stage 1 Rev 2.0** signal chain (`NE5532` buffer → Baxandall → `3.2×` gain → volume/bias → buffered `VREF2V5` → inverter → `65.7 kHz` oscillator → dual `TLV3502` PWM) | `AUDIO_BIASED`: `1.685–3.325 V` (avg `2.505 V`), `TRIANGLE`: `0.487–4.509 V` @ `65.68 kHz`, rail-to-rail `0–5 V` complementary `PWM_A`/`PWM_B` |
| [`rev2_baxandall_ac.cir`](rev2_baxandall_ac.cir) | `.ac` (20 Hz–20 kHz, stepped) | Active **Baxandall tone control** (`33 kΩ` / `15 nF` bass, `3.3 nF` / `8.2 kΩ` treble, `100 kΩ` linear pots) | Flat (`50%/50%`): `0.00 dB`; Bass boost/cut: `±8.56 dB @ 100 Hz` (`±10.86 dB @ 50 Hz`); Treble boost/cut: `±11.82 dB @ 10 kHz` |
| [`rev2_osc_check.cir`](rev2_osc_check.cir) | `.tran` (300 µs) | **Schmitt trigger + constant-current integrator** carrier generator (`R19=15 kΩ`, `R20=12 kΩ`, `R18=10 kΩ`, `C9=470 pF` C0G) | Linear triangle wave `+0.488 V` to `+4.508 V` at `65.72 kHz` (fully inside `TLV3502` `0–5 V` input limits) |
| [`rev2_full_btl_system.cir`](rev2_full_btl_system.cir) | `.tran` + `.four` | **Complete BTL Amplifier** (Stage 1 Rev 2.0 driving dual `IR2104` + 4× `IRFB7545PbF` H-bridge + `18 µH / 2.2 µF` LC filter + `4 Ω` load) | **`11.13 W`** (`6.67 Vrms`, `9.44 Vpk`), **Partial THD `3.38%`**, **Total THD `5.56%`**, **Efficiency `90.7%`** |
| [`rev2_stage3_antithump_relay.cir`](rev2_stage3_antithump_relay.cir) | `.tran` (7 s) | **Stage 3 Anti-Thump DPDT Relay Timer** (`22 kΩ`, `220 µF`, `5.1 V` Zener, `2N2222A`, `1N4148` fast discharge, `1N4007` flyback) | Turn-on delay: **`3.39 s`**; Power-off release: **`87 ms`**; Coil current: `29.6 mA` nominal |

### How to Run Any Rev 2.0 Netlist
1. Open **LTspice** (XVII or 26.x).
2. Open any `rev2_*.cir` file in this directory (all `.include` directives resolve automatically to `..\ltspice_corrected_models\`).
3. Click **Simulate → Run**, then press `Ctrl + L` to inspect the `.meas` and `.four` results in the SPICE Error Log.

---

## 2. Historical Screening Stage Legend (`stage4` – `stage41`)

These files record the engineering exploration that led to the frozen architecture (summarized in [`../docs/simulation_inference_report.md`](../docs/simulation_inference_report.md) and [`../docs/final_validation_inference_report.md`](../docs/final_validation_inference_report.md)):

| Stage Prefix | Subsystem / Topic Investigated | Outcome / Key Finding |
| :--- | :--- | :--- |
| `stage4_*` | Volume potentiometer, coupling capacitor & DC bias AC sweep | Verified low-frequency corner (`~1.6 Hz`) across pot rotation |
| `stage5_*` | Initial ideal PWM + half-bridge timing exploration | Confirmed complementary PWM drive and dead-time concept |
| `stage6_*` – `stage7_*` | External RC-diode dead-time network & gate-charge sensitivity | Evaluated `220/330/470 pF` timing caps for `IRFB7545` / `IRFB7546` |
| `stage8_*` | Conditioned audio into ideal `150 kHz` triangle carrier | Verified modulation window stayed inside `0.5–4.5 V` |
| `stage9_*` | RC relaxation oscillator candidate (`150 kHz`) | Rejected — exponential ramp caused nonlinear PWM duty mapping |
| `stage10_*` – `stage15_*` | Device-specific dead-time capacitor sweeps (`80%/90%` mod) | Screened `IRFB7545` vs `IRFB7546`; selected `IRFB7545PbF` |
| `stage16_*` – `stage20_*` | Output LC filter AC comparisons & linear integrator oscillator | Replaced RC ramp with linear Schmitt + integrator triangle |
| `stage21_*` – `stage30_*` | Full-chain `4 Ω` sweeps, volume limiting & THD baselines | Established required gain scaling and modulation depth |
| `stage38_*` – `stage40_*` | `IR2104` vs `IR2110` driver comparisons & filter ripple tests | Confirmed `IR2104` `520 ns` fixed dead-time volt-second loss |
| `stage41` (`classd_stage41.ps1`) | Automated parametric sweep across carrier frequency & filter | Chose `~65 kHz` carrier + `18 µH / 2.2 µF` LC filter |
| `final_ir2104_test.cir` | Standalone BTL `IR2104` validation (`75 kHz` vs `100 kHz`) | Verified robustness across `400–750 ns` dead-time spread |
| `run_75k_*`, `run_100k_*` | Tolerance corner logs (`400 ns`, `530 ns`, `750 ns` dead time) | Confirmed `<10%` THD across worst-case `IR2104` silicon |

### File Extension Legend
* `.cir` — Standalone SPICE netlist (runnable in LTspice)
* `.log` — SPICE simulation output log with `.meas` and `.four` metrics
* `.ps1` — PowerShell batch sweep / parsing script used to automate LTspice runs
* `.csv` / `.svg` — Extracted parametric sweep tables and plots
