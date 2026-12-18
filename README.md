# Day 1: NMOS Fundamentals & SKY130 SPICE Simulation

**Course:** CMOS Circuit Design and SPICE Simulations using SKY130  
**Module:** Day 01 – NMOS Characteristics & Introduction to Ngspice  
**PDK:** SkyWater 130 nm (`sky130_fd_pr`)  
**Tool:** Ngspice  

---

## Overview

Day 1 introduces the physics of an NMOS transistor alongside hands-on circuit simulation using **Ngspice** and the open-source **SkyWater SKY130 PDK**. The lab moves from exploring foundry model files to writing a SPICE testbench and plotting the drain current (Id) versus drain-to-source voltage (Vds) curves for a long-channel `nfet_01v8` device (`W = 5`, `L = 2`).

---

## Core Concepts Covered

### 1. NMOS Structure & Operating Mechanism
An NMOS transistor is a four-terminal device—**Gate (G)**, **Drain (D)**, **Source (S)**, and **Body (B)**—built on a P-type substrate with heavily doped N+ source and drain regions. When a positive gate-to-source voltage (Vgs) exceeds the **threshold voltage (Vt)**, electrons accumulate under the gate oxide to form a conductive channel (**strong inversion**).

### 2. Body Effect
When the source-to-body voltage (Vsb) is non-zero (reverse body bias), the threshold voltage increases according to:

> Vt = Vt0 + γ [ √(2φf + Vsb) − √(2φf) ]

Where:
* **Vt0** – Threshold voltage at zero body bias
* **γ** – Body-effect coefficient
* **φf** – Fermi potential
* **Vsb** – Source-to-body voltage

### 3. Regions of Operation

| Region | Condition | Ideal Drain Current (Id) |
| :--- | :--- | :--- |
| **Cut-off** | Vgs < Vt | Id ≈ 0 (channel not formed) |
| **Linear / Triode** | Vgs > Vt and 0 ≤ Vds < Vgs − Vt | Id = kn [ (Vgs − Vt)Vds − (Vds² / 2) ] |
| **Saturation** | Vgs > Vt and Vds ≥ Vgs − Vt | Id = (kn / 2)(Vgs − Vt)² |

Here, **kn = μn · Cox · (W / L)**. At higher Vds values, the depletion region near the drain widens and reduces the effective channel length (**channel-length modulation**), causing a slight upward slope in the saturation region.

---

## Exploring the SKY130 PDK

First, clone the workshop repository and inspect the primitive cell models and library definitions:

```bash
cd
git clone [https://github.com/kunalg123/sky130CircuitDesignWorkshop.git](https://github.com/kunalg123/sky130CircuitDesignWorkshop.git)
cd sky130CircuitDesignWorkshop/design/
ls

cd sky130_fd_pr/cells/nfet_01v8/
ls
less sky130_fd_pr__nfet_01v8__tt.pm3.spice
less sky130_fd_pr__nfet_01v8__tt.corner.spice

cd ../../models/
ls
less sky130.lib.spice
less all.spice
```

The `all.spice` file sets the global scaling (`.option scale=1.0u`), includes `parameters/lod.spice`, and defines the `dlc_rotweak` parameters across SKY130 device models.

<img width="955" height="910" alt="all_spice_params" src="https://github.com/user-attachments/assets/bb553c03-89d8-4429-8a98-53d5a2b42282" />


---

## SPICE Testbench & Simulation

### Netlist Configuration (`day1_nfet_idvds_L2_W5.spice`)

Return to the `design/` directory and open the Day 1 testbench:

```bash
cd ../../
vim day1_nfet_idvds_L2_W5.spice
```

| Parameter | Value |
| :--- | :--- |
| **Device Model** | `sky130_fd_pr__nfet_01v8` |
| **Width (`W`)** | `5` |
| **Length (`L`)** | `2` |
| **Process Corner** | Typical-Typical (`tt`) |
| **Temperature** | `27 °C` |
| **Drain Sweep (`Vdd`)** | `0 V` to `1.8 V` (step `0.1 V`) |
| **Gate Sweep (`Vin`)** | `0 V` to `1.8 V` (step `0.2 V`) |

The nested DC sweep command used in the netlist is:
```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

<img width="955" height="910" alt="01_nfet_idvds_netlist" src="https://github.com/user-attachments/assets/8e7a076d-f3d4-42f7-91d7-41a18c6ec2ad" />


*(If a Vim swap file warning appears while opening the file, you can clear it using `kill 5474` followed by `rm .day1_nfet_idvds_L2_W5.spice.swp` before reopening.)*

<img width="955" height="910" alt="nfet_idvds_L2_W5_netlist" src="https://github.com/user-attachments/assets/874daa45-b6fb-4ff4-992c-7ef0580fe0c9" />

---

## Running Ngspice & Results

Execute the simulation and plot the drain current (Id = -vdd#branch):

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

Inside the Ngspice prompt:
```text
ngspice 17 -> plot -vdd#branch
```

### Id vs. Vds Output Plot

<img width="892" height="917" alt="Screenshot 2026-12-17 165556" src="https://github.com/user-attachments/assets/249cf13f-48ea-4e4d-b2cf-15cb2344c096" />

### Zoomed-In Curve Analysis

To inspect the low-current region more closely, a zoomed-in plot window was captured from the simulation output:

<img width="955" height="910" alt="Zoomed_analysys" src="https://github.com/user-attachments/assets/bd90ca84-814f-40e4-b53a-9a9461e03c4d" />


* The zoomed view highlights the linear-to-saturation transition and channel-length modulation slope in greater detail at lower drain current values.

### Key Observations
* **Linear Region:** At low Vds, the drain current rises steeply and nearly linearly with Vds.
* **Saturation Region:** Once Vds ≥ Vgs − Vt, the curves flatten out, with a slight positive slope due to channel-length
