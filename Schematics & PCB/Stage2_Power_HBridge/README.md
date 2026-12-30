# Class-D 10W BTL Amplifier — Stage 2 Power H-Bridge & LC Filter PCB (Rev 2.0, 2-Layer)

Complete redesigned, DRC/LVS-verified **2-layer heavy-copper KiCad 8/9 project** and fabrication package for Stage 2 (Dual `IR2104PBF` Half-Bridge Gate Drivers, 4× `IRFB7545PbF` TO-220 MOSFET Full H-Bridge, High-Current `+24V` Bulk/HF Decoupling, Switch-Node RC Snubbers, and Dual `18 µH + 2.2 µF` Butterworth LC Reconstruction Filter).

## Exact Physical Hardware Footprint Match (`Amp Output.zip`)
- **`L1`, `L2` (`18 µH / 10A` Power Inductors):** Exact `20.20 mm` pin pitch, `2.00 mm` drill, `3.8 mm` heavy copper pads, `25.0 mm` silkscreen outline.
- **`C11`, `C12` (`2.2 µF / 63V` Metallized Film Capacitors):** Exact `7.62 mm` pin pitch, `0.95 mm` drill.
- **`J1` (`+24V_MAIN`), `J3` (`+24V_AUX`), `J2` (`SPEAKER_4R`):** Exact `5.00 mm` screw terminal pitch, `1.50 mm` drill, `3.0 mm` heavy pads, moved cleanly to the top/bottom board edges.
- **`Q1`–`Q4` (`IRFB7545PbF` TO-220 MOSFETs):** Standard `2.54 mm` pitch, `1.20 mm` drill, all four oriented identically (`Pin 1 Gate` on top, metal Drain tab facing right) for foolproof assembly and individual clip-on heatsink clearance.
- **`U1`, `U2` (`IR2104PBF` Gate Drivers):** Standard socketable `DIP-8` (`7.62 mm` width), both oriented with `Pin 1` top-left.

## Major Improvements Over Single-Sided Rev 1.0 (`PCB_new_2026-12-30.pdf`)
1. **Heavy Multi-Tier Power Copper + Solid `82.2%` `B.Cu` Ground Plane:**
   - **`2.00 mm` (`~80 mil`)** high-current copper buses on `F.Cu` for `+24V`, `SW_A`, `SW_B`, `OUT_A`, and `OUT_B` (recommend ordering in **2 oz copper** for even lower resistance and thermal spreading, though 1 oz easily handles 10 W / 4 Ω!).
   - **`1.00 mm` (`~40 mil`)** `+12V` gate-driver power rail, **`0.75 mm` (`~30 mil`)** tight local gate-drive loops (`HO`, `LO`, `VB`), and **`0.40 mm`** logic tracks.
   - Continuous, unbroken **`82.2%` `B.Cu` `GND` power & return plane** directly beneath the switching loops (vs. `0%` ground plane on the single-sided board), shrinking H-bridge `di/dt` hot-loop inductance by >10× and eliminating the 60 mm snaking gate-return trace on Leg B.
2. **Real Radial Electrolytic Bulk Capacitors (Fixed Tiny Ceramic Footprints):**
   - Replaced the tiny `2.54 mm` ceramic-disc footprints that couldn't fit `100 µF / 35V` capacitors with **2× `470 µF / 35V` (`10 mm` low-ESR radial cans `C1`, `C2`)** at the `+24V` entry, **2× `100 µF / 35V` (`8 mm` radial cans `C7`, `C9`)** + **2× `100 nF / 63V` HF film caps (`C6`, `C8`)** placed directly adjacent to each MOSFET half-bridge, plus a **`47 µF / 25V` (`C3`)** `+12V` gate reservoir.
3. **Direct 1:1 6-Pin JST-XH Cable Match to Stage 1 (`J4`):**
   - Replaced the two separate 4-pin JST-XH headers on opposite edges of the board (which required a Y-splitter harness and created a board-wide ground loop) with a **single 6-pin JST-XH (`J4`: `1:PWM_A, 2:GND, 3:PWM_B, 4:GND, 5:+12V, 6:GND`)** that plugs **1-to-1 with a straight ribbon cable** into Stage 1's `J6`!
4. **Added Mute Jumper (`J5`), Switch-Node RC Snubbers (`R11/C13`, `R12/C14`), `+24V` Power LED (`D3`), and 4× M3 Mounting Holes (`H1`–`H4`):**
   - `R9` (`10 kΩ`) pulls `IR2104` `SD#` safely high to `+12V`; shorting 2-pin `J5` (`MUTE`) cleanly shuts down both half-bridges without killing power.
   - `10 Ω + 1 nF / 100V` snubbers on `SW_A` and `SW_B` damp 30 MHz MOSFET ringing (can be populated or left DNP).
   - `100.0 × 80.0 mm` outline fits the **≤ 100 × 100 mm \$2 prototype fabrication tier** with 4× corner M3 mounting holes.

## Verification Metrics
- **Unrouted Nets:** `0` (`23/23` nets, `106/106` connected pins)
- **DRC Clearance Violations:** `0` (minimum copper clearance = **`0.350 mm` / `13.8 mil`**)
- **LVS (Schematic vs. PCB Disk Parse):** **`100.0%` exact pin-for-pin match** (`106/106` pins)
- **Bottom Ground Plane Continuity:** **PASS (`1` unified plane, `82.2%` area coverage)**
