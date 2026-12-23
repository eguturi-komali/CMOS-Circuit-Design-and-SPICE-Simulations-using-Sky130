# Day 3 — CMOS Inverter: Voltage Transfer Characteristics (VTC) & Switching Dynamics

## Workshop Summary
| Attribute | Details |
| :--- | :--- |
| **Course** | CMOS Circuit Design and SPICE Simulations using Sky130 |
| **Module** | Day 03 – CMOS Switching Characteristics and VTC |
| **PDK** | SkyWater SKY130 (`sky130_fd_pr`, `tt` corner) |
| **Simulator** | Ngspice |
| **Environment** | Ubuntu Linux (`~/sky130CircuitDesignWorkshop/design`) |

Day 3 bridges foundational CMOS inverter theory with hands-on transistor-level simulation using the SKY130 PDK. It covers SPICE deck preparation, complementary PMOS/NMOS operation, Voltage Transfer Characteristics (VTC), switching threshold derivation, the impact of transistor sizing ratios on rise/fall delays, and both DC and transient SPICE analyses.

---

## Core Concepts & Learning Goals
- Follow the 4-step SPICE deck preparation process: component connectivity, component values, node identification, and node naming (`in`, `out`, `vdd`, `0`).
- Understand complementary pull-up (PMOS) and pull-down (NMOS) behavior across all five operating regions.
- Derive the switching threshold voltage (`Vm`) and required PMOS-to-NMOS sizing ratio (`(Wp/Lp) / (Wn/Ln)`) using drain current balance.
- Analyze the trade-off between PMOS sizing, switching threshold, rise delay, and fall delay.
- Run **DC sweep simulations** in Ngspice to extract the VTC curve.
- Run **transient pulse simulations** in Ngspice to verify time-domain inversion and load charging/discharging.

---

## 1. Theory: CMOS Inverter Structure & SPICE Deck Preparation

A standard CMOS inverter pairs two complementary MOSFETs whose gates share the input and whose drains form the output:
- **PMOS (`M1`)**: Pull-up device connected between `vdd` and `out`.
- **NMOS (`M2`)**: Pull-down device connected between `out` and `0` (`Vss`).

### Four Steps to Prepare a SPICE Deck
1. **Component Connectivity** — Trace how `M1`, `M2`, `Cload`, `Vdd`, and `Vin` interconnect.
2. **Component Values** — Specify transistor dimensions (`W`, `L`), supply voltages, and load capacitance.
3. **Identify Nodes** — Locate all electrical nodes in the schematic (4 nodes total).
4. **Name Nodes** — Assign clear labels for the netlist:

| Node | Role in Circuit |
| :--- | :--- |
| `in` | Gate input driving both PMOS and NMOS |
| `out` | Shared drain output driving the capacitive load (`Cload`) |
| `vdd` | Positive power supply rail (connected to PMOS source/body) |
| `0` | Ground reference / `Vss` (connected to NMOS source/body) |

### Reference Theoretical SPICE Deck (2.5 V, TSMC 0.25 µm)
```spice
*** MODEL Description ***
.include "tsmc_025um_model.mod"

*** NETLIST ***
M1 out in vdd vdd pmos w=0.375u l=0.25u
M2 out in 0 0 nmos w=0.375u l=0.25u
Cload out 0 10f
Vdd vdd 0 2.5
Vin in 0 2.5

*** Simulation Commands ***
.op
.dc Vin 0 2.5 0.05
.end
```

---

## 2. Theory: Sizing, VTC, Operating Regions & Switching Threshold Derivation

### Theoretical Sizing Comparison (2.5 V, TSMC 0.25 µm)
Drive strength scales with a transistor's `W/L` ratio. Increasing the PMOS width strengthens the pull-up network to compensate for lower hole mobility relative to electron mobility:

| Configuration | Wn | Wp | Ln = Lp | Wn / Ln | Wp / Lp | Sizing Ratio | Approx. Vm |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Equal Sizing | 0.375 µm | 0.375 µm | 0.25 µm | 1.5 | 1.5 | 1.0× | ~0.98 V |
| Wider PMOS | 0.375 µm | 0.9375 µm | 0.25 µm | 1.5 | 3.75 | 2.5× | ~1.20 V |

### Five Operating Regions of a CMOS Inverter
As `Vin` sweeps from `0` to `VDD`, the inverter transitions through five distinct regions:

| Region | PMOS State | NMOS State |
| :---: | :--- | :--- |
| **1** | Linear | Cut-off (Off) |
| **2** | Linear | Saturation |
| **3** | Saturation | Saturation |
| **4** | Saturation | Linear |
| **5** | Cut-off (Off) | Linear |

At the **switching threshold (`Vm`)**, `Vin = Vout = Vm`, so both transistors operate in saturation (`Vgs = Vds`) and carry equal magnitude of current:

`Idsp = -Idsn  =>  Idsp + Idsn = 0`

### Switching Threshold Derivation
Starting from the velocity-saturation drain current equation and neglecting channel-length modulation (`1 + λ·Vds`):

`Id = μ·Cox·(W/L) · [ (Vgs - Vt)·Vdsat - Vdsat² / 2 ]`

Setting `kn = μn·Cox·(Wn/Ln)` and `kp = μp·Cox·(Wp/Lp)` at `Vin = Vout = Vm`:

`Idsn = kn · [ (Vm - Vtn)·Vdsatn - Vdsatn² / 2 ]`  
`Idsp = kp · [ (Vm - Vdd - Vtp)·Vdsatp - Vdsatp² / 2 ]`

Equating `Idsp + Idsn = 0` and solving for `Vm`:

`Vm = (k · Vdd) / (1 + k)`  
where:  
`k = (kp · Vdsatp) / (kn · Vdsatn) = [ (Wp/Lp) · kp' · Vdsatp ] / [ (Wn/Ln) · kn' · Vdsatn ]`

Rearranging to find the required PMOS-to-NMOS sizing ratio for a desired `Vm`:

`(Wp / Lp) / (Wn / Ln) = [ kn' · Vdsatn · ((Vm - Vt) - Vdsatn / 2) ] / [ kp' · Vdsatp · ((-Vm + Vdd + Vt) + Vdsatp / 2) ]`

### Sizing Ratio vs. Delay Trade-off
From the theoretical hand calculations:

| PMOS Sizing Ratio (`Wp/Lp` vs `Wn/Ln`) | Rise Delay | Fall Delay | Vm |
| :---: | :---: | :---: | :---: |
| 1× (`Wn/Ln`) | 148 ps | 71 ps | 0.99 V |
| 2× (`2Wn/Ln`) | 80 ps | 76 ps | 1.20 V |
| 3× (`3Wn/Ln`) | 57 ps | 80 ps | 1.25 V |
| 4× (`4Wn/Ln`) | 45 ps | 84 ps | 1.35 V |
| 5× (`5Wn/Ln`) | 37 ps | 88 ps | 1.40 V |

Widening the PMOS sharply cuts rise delay while slightly increasing fall delay. At approximately **2× sizing** (`Vm = 1.20 V`), the rise delay (`80 ps`) and fall delay (`76 ps`) are nearly equal—typical of a balanced clock inverter/buffer.

---

## 3. Lab 1 — SKY130 CMOS Inverter DC Analysis (VTC)

### Circuit Parameters
| Parameter | Value |
| :--- | :--- |
| **PMOS (`sky130_fd_pr__pfet_01v8`)** | `w = 0.84` µm, `l = 0.15` µm |
| **NMOS (`sky130_fd_pr__nfet_01v8`)** | `w = 0.36` µm, `l = 0.15` µm |
| **Sizing Ratio (`Wp / Wn`)** | `0.84 / 0.36 ≈ 2.33` |
| **Supply Voltage (`Vdd`)** | 1.8 V |
| **Load Capacitance (`Cload`)** | 50 fF |
| **Process Corner / Temp** | `tt` / 27 °C |
| **DC Sweep** | `.dc Vin 0 1.8 0.01` |

### Commands Used
```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day3_inv_vtc_Wp084_Wn036.spice
ngspice day3_inv_vtc_Wp084_Wn036.spice
```
Inside Ngspice:
```spice
plot out vs in
```

### DC Netlist (`day3_inv_vtc_Wp084_Wn036.spice`)
<img width="955" height="910" alt="day3_inv_vtc_Wp084_Wn036_netlist" src="https://github.com/user-attachments/assets/a2d76965-06d4-40f0-a715-5bc8a65943a6" />

### VTC Simulation Output
<img width="955" height="910" alt="day3_inv_vtc_Wp084_Wn036_plot" src="https://github.com/user-attachments/assets/732b21f0-5f5d-4350-b239-1fe39b8d8035" />

**Observations:**
- For low `in` (0 V to ~0.6 V), `out` holds firmly at `1.8 V`.
- As `in` rises past ~0.8 V, `out` transitions sharply downward toward `0 V`.
- The observed switching threshold is roughly **Vm ≈ 0.87 V**, closely matching the ideal midpoint `VDD/2 = 0.90 V` thanks to the ~2.33× PMOS-to-NMOS sizing ratio.

---

## 4. Lab 2 — SKY130 CMOS Inverter Transient Analysis

### Input Pulse & Simulation Setup
Using the same SKY130 inverter sizing and 50 fF load, the DC input is replaced with a periodic pulse source:
```spice
Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)
.tran 1n 10n
```

| Pulse Parameter | Value |
| :--- | :--- |
| Initial / Pulsed Voltage | 0 V / 1.8 V |
| Delay Time | 0 ns |
| Rise / Fall Time | 0.1 ns / 0.1 ns |
| Pulse Width | 2 ns |
| Period | 4 ns |
| Simulation Window | 10 ns |

### Commands Used
```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day3_inv_tran_Wp084_Wn036.spice
ngspice day3_inv_tran_Wp084_Wn036.spice
```
Inside Ngspice:
```spice
plot in out
```

### Transient Netlist (`day3_inv_tran_Wp084_Wn036.spice`)
<img width="955" height="910" alt="day3_inv_tran_Wp084_Wn036_netlist" src="https://github.com/user-attachments/assets/e7a542b2-c314-44e5-a0f1-ebb0f9aff867" />

### Transient Waveform Output
<img width="955" height="910" alt="day3_inv_tran_Wp084_Wn036_plot" src="https://github.com/user-attachments/assets/3fdf0578-b9f8-47b8-b48d-e90b217b04e2" />

**Observations:**
- The output waveform (`out`, red) cleanly inverts the input pulse (`in`, blue) across multiple cycles from 0 ns to 10 ns.
- Finite rise and fall slopes are visible on `out` as the PMOS charges and the NMOS discharges the `50 fF` load capacitor.

---

## Key Takeaways
- Properly sizing the PMOS wider than the NMOS (~2× in theory, ~2.33× in SKY130) centers the switching threshold near `VDD/2` and balances rise/fall delays.
- The VTC curve divides inverter operation into 5 regions, with both devices saturated at `Vm`.
- DC sweep analysis (`.dc`) verifies static switching behavior via the VTC curve, while transient analysis (`.tran`) confirms dynamic logic inversion and RC charging/discharging effects.
