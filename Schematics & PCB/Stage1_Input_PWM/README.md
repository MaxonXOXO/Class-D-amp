# Class-D 10W BTL Amplifier — Stage 1 PCB (Rev 2.0, 2-Layer)

Complete redesigned, LTspice-verified, DRC-clean **2-layer KiCad 8 project** and fabrication package for Stage 1 (Audio Input, Fixed Active Baxandall Tone Control, Fixed Gain Stage, Volume/Biasing, Precision Buffered `VREF2V5`, Fixed ~65.7 kHz Rail-Safe Triangle Carrier, and Differential PWM Comparators).

## Key Engineering Fixes Over Rev 1.0

1. **Fixed Active Baxandall Tone Stage (`U1B`, `J2`, `J3`, `R5`–`R7`, `C2`–`C5`)**
   - Restored true summing node (`TONE_SUM` -> `U1B` Pin 6 `-`) separate from tone output (`AUDIO_TONE` -> `U1B` Pin 7).
   - Restored missing feedback resistor `R6 = 33 kΩ` (`AUDIO_TONE` -> `BASS_B`), removed leftover LTspice dummy resistors `RB1`/`RB2` (50 kΩ), properly connected `J2` wiper to `TONE_SUM`, and connected `C4`/`C5` (3.3 nF) from `AUDIO_PRE` and `AUDIO_TONE` to `TREBLE_A`/`TREBLE_B` with `R7 = 8.2 kΩ` from `TREBLE_WIPER` to `TONE_SUM`.
   - Tuned bass caps `C2`/`C3` from `47 nF` to **`15 nF`** so 100 Hz boost/cut achieves **±8.6 dB @ 100 Hz / ±10.9 dB @ 50 Hz** (original `47 nF` with `33 kΩ` only gave ±3.5 dB @ 100 Hz!).
2. **Fixed Gain Stage (`U2A`, `R8`–`R10`, `C6`–`C7`)**
   - Reduced gain from `10×` (`90 kΩ / 10 kΩ`, non-standard 90k resistor that hard-clipped at 1 Vrms or with tone boost) to **`3.20×` (+10.1 dB)** using standard 1% E12 resistors (`R9 = 22 kΩ`, `R10 = 10 kΩ`).
   - Changed `C7` (`47 µF`) from a small ceramic disc footprint to a proper 6.3 mm radial electrolytic footprint (specify **47 µF / 16 V bipolar/non-polar** electrolytic).
3. **Fixed Volume Potentiometer & Scaling (`J4`, `R11`, `C8`, `R12`, `R13`)**
   - Fixed `J4` from a miswired shunt rheostat (`VOL_WIPER` on both pins 1 & 2) to a true 3-terminal voltage divider (`Pin 1 = VOL_TOP`, `Pin 2 = VOL_WIPER`, `Pin 3 = GND`) for an external **10 kΩ log pot**.
   - Removed leftover LTspice dummy resistor (`R9 = 8 kΩ`) and sized `R11 = 4.7 kΩ`, `R12 = 10 kΩ`, `R13 = 100 kΩ` so `0.5 Vpk` hits `m = 0.408` (~10 W into 4 Ω BTL) while `1.0 Vrms` stays safely inside TLV3502's 0–5 V rails even at max volume.
4. **Fixed Carrier Oscillator Rail Overdrive (`U3B`, `U4A`, `R18`–`R21`, `C9`)**
   - Swapped `12 kΩ` / `15 kΩ` hysteresis resistors (`R19 = 15 kΩ` on `SQ`, `R20 = 12 kΩ` on `TRIANGLE`) and set `C9 = 470 pF C0G/NP0`.
   - Eliminated the **-0.625 V to +5.625 V** triangle overdrive that violated TLV3502 absolute max input ratings (-0.3 V to +5.3 V). Verified in LTspice: **+0.487 V to +4.509 V** at **65.68 kHz**.
5. **IC Consolidation, Unused Channel Termination & Correct Footprints**
   - Consolidated 5 half-used NE5532 DIP-8 packages (which had 5 floating op-amp halves) into **3 fully used `NE5532P` DIP-8** packages (`U1`–`U3`).
   - Used the 6th op-amp (`U2B`) as a **precision unity-gain buffer for `VREF2V5`** (with `C10 = 10 µF` + `C11 = 100 nF` filter on the divider).
   - Fixed `U4B` (unused TLV3502 channel) from `INB+=INB-=GND` (oscillation hazard) to `INB+=VLOGIC5`, `INB-=GND`.
   - Configured `U4` and `U5` (`TLV3502AIDR`) with standard **through-hole `DIP-8` (`Package_DIP:DIP-8_W7.62mm`, 2.54 mm pitch)** socket footprints with generous surrounding clearance for your **SOIC-8-to-DIP-8 adapter boards** (100% through-hole PCB assembly).
6. **Input Protection, Bulk Decoupling & 2-Layer Layout**
   - Replaced shorted `RING -> GND` on 3.5 mm jack `J1` with safe stereo-to-mono summing (`R1 = R2 = 4.7 kΩ`).
   - Added bulk rail electrolytics at `J5` (`C20` +12V, `C21` -12V with `+` tied to `GND`, `C22` +5V).
   - 2-layer `100 × 70 mm` board with **75.3% unified solid `B.Cu` GND plane**, GND via fence isolating analog and 65.7 kHz PWM zones, 4× M3 mounting holes, **0 DRC violations**, **0.307 mm minimum clearance**, **0 unrouted nets**.

## Files Included

- `Stage1_ClassD_Amp.kicad_pro` — KiCad 8/9 Project file (with Default & Power netclasses)
- `Stage1_ClassD_Amp.kicad_sch` — Self-contained KiCad 8/9 Schematic (embedded symbols, zero missing libraries)
- `Stage1_ClassD_Amp.kicad_pcb` — Fully routed 2-layer KiCad 8/9 PCB (press **`B`** in KiCad PCB Editor to re-render the `B.Cu` GND zone fill)
- `Stage1_ClassD_Amp_Rev2_Gerbers.zip` — Fabrication-ready RS-274X Gerbers + Excellon PTH/NPTH drills (JLCPCB / PCBWay)
- `BOM_Stage1_Rev2.csv` & `CPL_Stage1_Rev2.csv` — Bill of Materials & Pick-and-Place centroid file
- `Stage1_Rev2_Verified.cir` — LTspice verification netlist
- `previews/` — High-resolution Top, Bottom, and Composite X-Ray inspection renders
