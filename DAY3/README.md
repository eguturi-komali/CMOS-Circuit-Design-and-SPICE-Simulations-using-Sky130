# Day 3 — CMOS Inverter: Voltage Transfer Characteristics (VTC) & Switching Dynamics

## Workshop Summary
| Attribute | Details |
| :--- | :--- |
| **Course** | CMOS Circuit Design and SPICE Simulations using Sky130 |
| **Module** | Day 03 – CMOS Switching Characteristics and VTC |
| **PDK** | SkyWater SKY130 (`sky130_fd_pr`, `tt` corner) |
| **Simulator** | Ngspice |
| **Environment** | Ubuntu Linux (`~/sky130CircuitDesignWorkshop/design`) |

Day 3 bridges foundational CMOS inverter theory with hands-on transistor-level simulation using the SKY130 PDK. It covers complementary PMOS/NMOS operation, Voltage Transfer Characteristics (VTC), switching threshold derivation, the impact of transistor sizing ratios on rise/fall delays, and both DC and transient SPICE analyses.

---

## Core Concepts & Learning Goals
* Construct and interpret a CMOS inverter SPICE netlist with proper node naming (`in`, `out`, `vdd`, `0`).
* Understand complementary pull-up (PMOS) and pull-down (NMOS) behavior across all five operating regions.
* Relate PMOS-to-NMOS sizing ratios (Wp / Wn) to drive strength, switching threshold (Vm), and propagation delays.
* Run **DC sweep simulations** in Ngspice to extract the VTC curve.
* Run **transient pulse simulations** in Ngspice to verify time-domain inversion and load charging/discharging.

---

## 1. CMOS Inverter Structure & Node Setup
A standard CMOS inverter pairs two complementary MOSFETs whose gates share the input and whose drains form the output:

| Node | Role in Circuit |
| :--- | :--- |
| `in` | Gate input driving both PMOS and NMOS |
| `out` | Shared drain output driving the capacitive load (Cload) |
| `vdd` | Positive power supply rail (connected to PMOS source/body) |
| `0` | Ground reference (connected to NMOS source/body) |

---

## 2. Theory: Sizing, VTC & Operating Regions

### Theoretical Sizing Comparison (2.5 V, TSMC 0.25 µm reference)
Drive strength scales with a transistor's W/L ratio. Increasing the PMOS width strengthens the pull-up network to compensate for lower hole mobility relative to electron mobility:

| Configuration | Wn | Wp | Ln = Lp | (Wp/Lp) / (Wn/Ln) | Approx. Vm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Equal Sizing | 0.375 µm | 0.375 µm | 0.25 µm | 1.0× | ~0.98 V |
| Wider PMOS | 0.375 µm | 0.9375 µm | 0.25 µm | 2.5× | ~1.20 V |

### Five Operating Regions of a CMOS Inverter
As Vin sweeps from `0` to VDD, the inverter transitions through five distinct regions:

| Region | PMOS State | NMOS State |
| :---: | :--- | :--- |
| **1** | Linear | Cut-off |
| **2** | Linear | Saturation |
| **3** | Saturation | Saturation |
| **4** | Saturation | Linear |
| **5** | Cut-off | Linear |

At the **switching threshold (Vm)**, Vin = Vout = Vm, and both transistors carry equal current (Idsp + Idsn = 0).

### Sizing Ratio vs. Delay Trade-off
From the theoretical hand calculations (neglecting channel-length modulation):

| PMOS Sizing Ratio | Rise Delay | Fall Delay | Vm |
| :---: | :---: | :---: | :---: |
| 1× | 148 ps | 71 ps | 0.99 V |
| 2× | 80 ps | 76 ps | 1.20 V |
| 3× | 57 ps | 80 ps | 1.25 V |
| 4× | 45 ps | 84 ps | 1.35 V |
| 5× | 37 ps | 88 ps | 1.40 V |

Widening the PMOS sharply cuts rise delay while slightly increasing fall delay; around a **2× ratio**, rise and fall delays are well balanced.

---

## 3. Lab 1 — SKY130 CMOS Inverter DC Analysis (VTC)

### Circuit Parameters
| Parameter | Value |
| :--- | :--- |
| **PMOS (`sky130_fd_pr__pfet_01v8`)** | `w = 0.84` µm, `l = 0.15` µm |
| **NMOS (`sky130_fd_pr__nfet_01v8`)** | `w = 0.36` µm, `l = 0.15` µm |
| **Sizing Ratio (Wp / Wn)** | `0.84 / 0.36 ≈ 2.33` |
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
* For low `in` (0 V to ~0.6 V), `out` holds firmly at `1.8 V`.
* As `in` rises past ~0.8 V, `out` transitions sharply downward toward `0 V`.
* The observed switching threshold is roughly **Vm ≈ 0.87 V**, closely matching the ideal midpoint VDD/2 = 0.90 V thanks to the ~2.33× PMOS-to-NMOS sizing ratio.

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
![Transient Netlist](day3_inv_tran_Wp084_Wn036_netlist.png)<img width="955" height="910" alt="day3_inv_tran_Wp084_Wn036_netlist" src="https://github.com/user-attachments/assets/e7a542b2-c314-44e5-a0f1-ebb0f9aff867" />


### Transient Waveform Output
<img width="955" height="910" alt="day3_inv_tran_Wp084_Wn036_plot" src="https://github.com/user-attachments/assets/3fdf0578-b9f8-47b8-b48d-e90b217b04e2" />



**Observations:**
* The output waveform (`out`, red) cleanly inverts the input pulse (`in`, blue) across multiple cycles from 0 ns to 10 ns.
* Finite rise and fall slopes are visible on `out` as the PMOS charges and the NMOS discharges the `50 fF` load capacitor.

---

## Key Takeaways
* Properly sizing the PMOS wider than the NMOS (~2.33× in SKY130) centers the switching threshold near VDD/2 and balances rise/fall transitions.
* DC sweep analysis (`.dc`) verifies static noise/switching behavior via the VTC curve.
* Transient analysis (`.tran`) confirms dynamic logic inversion and reveals RC charging/discharging effects introduced by the load capacitance.
