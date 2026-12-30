# Class-D 10W BTL Amplifier — Stage 3 Power Supply & Anti-Thump Protection PCB (Rev 2.0, 2-Layer)

Complete 2-layer heavy-copper KiCad 8/9 project and fabrication package for **Stage 3**, completing the modular 3-PCB Class-D amplifier architecture (`Stage 1` + `Stage 2` + `Stage 3`).

## System Architecture & Single-Mains-Cord Isolation
- **Single Mains Cord (Off-Board Mains Wiring):** One AC mains cord enters the chassis → main switch + mains fuse → splits in parallel to:
  1. Primary of your **`12-0-12 V` center-tapped transformer** (galvanically isolated) → connects to **`J1` (`AC_12-0-12V`)** on Stage 3.
  2. AC input of your ready-made **`24 V / 3A–5A` SMPS adapter** (galvanically isolated) → DC output connects to **`J2` (`24V_SMPS_IN`)** on Stage 3.
- Because both supplies are galvanically isolated, their DC grounds join safely at Stage 3's **unified `82.1%` `B.Cu` star-ground plane** with zero mains shock hazard and zero short circuits.

## Circuit Blocks Included
1. **Bipolar Linear Power Supply (`±12 V` & `+5 V` for Stage 1):**
   - `J1` (`12V - 0(CT) - 12V`) → `F1` (`2A` 5×20 mm fuse) → `TH1` (`NTC 5D-9` / `10D-9` inrush limiter) → **`BR1` (`W04`/`W10` round 4-leg bridge rectifier, `5.08 × 5.08 mm` square pins: `1=+, 2=~, 3=-, 4=~`)** → 2× `2200 µF / 25V` bulk caps (`C1`, `C2`, with `C2`'s `+` pin tied to `GND`!).
   - **`U1` (`L7812CV` `+12 V`)**: `1=IN, 2=GND, 3=OUT` + `D5` protection diode + `C5`/`C6`.
   - **`U2` (`L7912CV` `-12 V`)**: **Verified `79xx` pinout `1=GND, 2=IN, 3=OUT`** (metal tab = `-15.5 V IN`—do NOT bolt uninsulated to `U1`/`U3`!) + `D6` protection diode + `C7`/`C8` (`+` to `GND`).
   - **`U3` (`L7805CV` `+5 V / VLOGIC5`)**: Fed from regulated `+12 V` so it runs cool + `D7` protection diode + `C9`/`C10`.
   - **`J4` (`5-pin JST-XH`)**: Direct 1:1 straight-cable match to Stage 1 `J5` (`+12V, -12V, VLOGIC5, GND, GND`).
   - Rail health LEDs: `D9` (`+12V`), `D10` (`-12V`).
2. **Fused `+24 V` SMPS Pass-Through (`J2` → `F2` `5A` Fuse / `JP1` Bypass Jumper → `J3` to Stage 2 `J1`):**
   - Heavy `1.80 mm` copper path with `5×20 mm` `5A` fuse protection (`F2`) AND a parallel 2-pin bypass jumper (`JP1`, `F2_BYPASS`): fit a `5A` fuse in `F2` with `JP1` open, or omit `F2` and short `JP1`!
3. **LTspice-Verified `~3.4 s` Anti-Thump DPDT Speaker Protection (`K1`, `J5` → `J6`):**
   - `R1` (`22 kΩ`), `C11` (`220 µF / 16V`), `DZ1` (`5.1 V` Zener for crisp chatter-free snap-on), `Q1` (`2N2222A` NPN), `D8` (`1N4007` flyback), `D12` (`1N4148` fast power-off discharge), and `D11` (`SPK ON` LED).
   - **Verified in LTspice (`Stage3_AntiThump_Relay_Verified.cir`):** `3.39 s` turn-on delay, `87 ms` power-off release.
   - Standard 8-pin **12V DPDT relay (`K1`, `HK19F` / `G5V-2` / `RY12W-K`)** breaks **both** `AMP_A` and `AMP_B` (`J5` from Stage 2 `J2` → `J6` to 4 Ω speaker).

## Verification Summary
- **Board:** `100.0 × 80.0 mm`, 2-layer FR-4, 46 components (100% through-hole), 4× M3 mounting holes.
- **DRC & LVS:** **0 unrouted nets**, **0 DRC violations** (`0.414 mm` minimum copper clearance), **100.0% LVS match** (`98 / 98` pins), **1 unified `B.Cu` star-ground plane** (`82.5%` coverage).
