# Day 5 — CMOS Power Supply Scaling, Process Variations & Device Variation Robustness

## Workshop Summary
| Attribute | Details |
| :--- | :--- |
| **Course** | CMOS Circuit Design and SPICE Simulations using Sky130 |
| **Module** | Day 05 – Power Supply & Device Variation Robustness Evaluation |
| **PDK** | SkyWater SKY130 (`sky130_fd_pr`, `tt` corner) |
| **Simulator** | Ngspice |
| **Environment** | Ubuntu Linux (`~/sky130CircuitDesignWorkshop/design`) |

Day 5 examines how supply voltage scaling, fabrication process imperfections (etching and oxide thickness variations), and transistor strength mismatches affect CMOS inverter Voltage Transfer Characteristics (VTC), switching threshold (`Vm`), noise margins, and switching energy. Both theoretical analysis and SKY130 Ngspice simulations are included.

---

## Core Concepts & Learning Goals
- Evaluate CMOS power supply scaling and its impact on switching energy and inverter gain.
- Understand fabrication-induced **etching variations** (ideal vs. actual mask dimensions `W` and `L`).
- Analyze **gate oxide thickness (`tox`) variations** and their effect on gate capacitance (`Cox`) and drain current (`Id`).
- Compare **Strong PMOS / Weak NMOS** versus **Weak PMOS / Strong NMOS** device variation corners.
- Simulate supply voltage variation (`1.8 V` down to `0.8 V`) and device sizing variation (`w=7`, `l=0.15` PMOS) in Ngspice using SKY130.

---

## 1. Theory & Lab — CMOS Power Supply Scaling

### Energy & Gain Trade-offs
Switching energy scales quadratically with supply voltage:

`Energy = (1/2) * C * VDD²`

From the handwritten theoretical reference (`2.5 V` scaled down to `0.5 V` / `1 V`):
- Reducing `VDD` substantially lowers dynamic switching energy (noted in the lab notes as approaching a ~90%–96% energy reduction depending on the voltage step).
- Lowering `VDD` sharpens the inverter transition gain (noted as roughly ~50%–56% gain improvement, e.g., gain reaching ~11.53 in the reference plot), though it introduces a speed/noise-margin trade-off.

### SKY130 Lab Setup (`day5_inv_supplyvariation_wp1_wn036.spice`)
| Parameter | Value |
| :--- | :--- |
| **PMOS (`sky130_fd_pr__pfet_01v8`)** | `w = 1` µm, `l = 0.15` µm |
| **NMOS (`sky130_fd_pr__nfet_01v8`)** | `w = 0.36` µm, `l = 0.15` µm |
| **Load Capacitance (`Cload`)** | 50 fF |
| **Process Corner / Temp** | `tt` / 27 °C |
| **Supply Sweep (`dowhile` loop)** | `Vdd` stepped from `1.8 V` down by `0.2 V` for 6 runs (`1.8, 1.6, 1.4, 1.2, 1.0, 0.8 V`) |
| **DC Input Sweep** | `.dc Vin 0 1.8 0.01` |

### Commands Used
```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day5_inv_supplyvariation_wp1_wn036.spice
ngspice day5_inv_supplyvariation_wp1_wn036.spice
```

### Supply Variation Netlist
<img width="955" height="910" alt="day5_inv_supplyvariation_wp1_wn036_netlist" src="https://github.com/user-attachments/assets/2dbfa97b-9bbd-4001-b4be-434688fee937" />


### Supply Variation DC Characteristics
<img width="955" height="910" alt="day5_inv_supplyvariation_wp1_wn036_plot" src="https://github.com/user-attachments/assets/7146a293-f924-492f-abe4-29384d10e806" />


**Observations:**
- Each curve (`dc1.out` through `dc6.out`) corresponds to a stepped `VDD` level: `1.8 V` (red), `1.6 V` (blue), `1.4 V` (yellow), `1.2 V` (green), `1.0 V` (pink), and `0.8 V` (brown).
- As `VDD` decreases, both the output high level and the switching threshold shift downward while the inverter still maintains valid inverting behavior.

---

## 2. Theory — Fabrication Variations: Etching Process

In a single CMOS inverter or a multi-stage **inverter chain**, polysilicon gate (`Poly gate`) and diffusion (`P diff` / `N diff`) dimensions define transistor strength. During semiconductor manufacturing, etching variations cause the **actual mask** edges to deviate from the **ideal mask**, altering effective channel width (`W`) and length (`L`).

The MOS drain current depends directly on the `W/L` ratio:

`Id = μ * Cox * (W / L) * [ (Vgs - Vt) * Vds - Vds² / 2 ]`

As a result, etching variations shift transistor drive current, switching thresholds, and VTC curves across a single inverter and throughout an inverter chain.

---

## 3. Theory — Fabrication Variations: Oxide Thickness (`tox`)

Gate oxide capacitance per unit area is inversely proportional to oxide thickness:

`Cox = εox / tox`

Substituting `Cox` into the drain current equation:

`Id = μ * (εox / tox) * (W / L) * [ (Vgs - Vt) * Vds - Vds² / 2 ]`

- **Ideal oxidation:** Uniform `tox` across the entire wafer.
- **Actual oxidation:** Non-uniform `tox` across the gate/channel due to fabrication tolerances.
- Variations in `tox` directly change `Cox`, altering `Id`, threshold behavior, and overall inverter-chain timing/VTC characteristics.

---

## 4. Theory & Lab — CMOS Device Variations

Manufacturing variations can make one transistor stronger than its complement. Two opposite skew conditions were studied theoretically:

| Condition | PMOS Strength | NMOS Strength | Effect on VTC & Noise Margins |
| :--- | :--- | :--- | :--- |
| **Strong PMOS – Weak NMOS** | Larger `Wp` (e.g., `1.875 µm`) | Smaller `Wn` (e.g., `0.375 µm`) | Stronger pull-up shifts `Vm` higher, altering `NMH` and `NML` |
| **Weak PMOS – Strong NMOS** | Smaller `Wp` (e.g., `0.375 µm`) | Larger `Wn` (e.g., `1.875 µm`) | Stronger pull-down shifts `Vm` lower in the opposite direction |

Even with significant shifts in `Vm`, `NMH`, and `NML`, the fundamental inverting logic operation (`0 → 1`, `1 → 0`) remains intact.

### SKY130 Lab Setup (`day5_inv_devicevariation_wp7_wn042.spice`)
| Parameter | Value |
| :--- | :--- |
| **PMOS (`sky130_fd_pr__pfet_01v8`)** | `w = 7` µm, `l = 0.15` µm |
| **NMOS (`sky130_fd_pr__nfet_01v8`)** | `w = 0.42` µm, `l = 0.15` µm |
| **Supply Voltage (`Vdd`)** | 1.8 V |
| **Load Capacitance (`Cload`)** | 50 fF |
| **Process Corner / Temp** | `tt` / 27 °C |
| **DC Sweep** | `.dc Vin 0 1.8 0.01` |

### Commands Used
```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day5_inv_devicevariation_wp7_wn042.spice
ngspice day5_inv_devicevariation_wp7_wn042.spice
```
Inside Ngspice:
```spice
plot out vs in
```

### Device Variation Netlist
<img width="955" height="910" alt="day5_inv_devicevariation_wp1_wn036_netlist" src="https://github.com/user-attachments/assets/39e51928-33b0-49ff-8fe2-59cd7e6dab5e" />


### Device Variation DC Characteristics
<img width="955" height="910" alt="day5_inv_devicevariation_wp1_wn036_plot" src="https://github.com/user-attachments/assets/38d62c08-0aab-4f14-a6c0-e246fd5ce581" />


**Observations:**
- With a heavily widened PMOS (`w = 7` µm) relative to the NMOS (`w = 0.42` µm), the stronger pull-up network shifts the inverter switching threshold rightward toward ~`1.0 V` (above the ideal `0.9 V` midpoint for `VDD = 1.8 V`).
- Output holds at `1.8 V` until roughly `0.85 V` and drops cleanly to `0 V` past ~`1.2 V`, confirming the gate remains logically intact despite the skewed sizing.

---

## Key Takeaways
- Scaling `VDD` downward significantly reduces switching energy (`(1/2)CVDD²`) while shifting the VTC switching threshold lower.
- Real-world etching (`W`/`L`) and oxide thickness (`tox`) variations directly impact drain current (`Id`) and inverter-chain performance.
- Skewed PMOS/NMOS strengths shift `Vm`, `NMH`, and `NML`, making robustness verification essential before tape-out.

---

**Tools & Technologies:** Ngspice | SkyWater SKY130 PDK | CMOS Inverter | SPICE Netlists | DC Sweep Analysis | Power Supply & Device Variation
