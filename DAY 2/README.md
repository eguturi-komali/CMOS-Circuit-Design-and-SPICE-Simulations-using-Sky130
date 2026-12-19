# Day 2 – Velocity Saturation & CMOS Voltage Transfer Characteristics

## Overview

Day 2 of **CMOS Circuit Design and SPICE Simulations using Sky130** bridges MOSFET device physics with hands-on Ngspice simulation on the **SkyWater SKY130 PDK**. It covers why short-channel transistors deviate from the ideal square-law model due to **velocity saturation**, verifies short-channel NMOS behavior through Id–Vds and Id–Vgs simulations (`W = 0.39 µm`, `L = 0.15 µm`), and introduces how complementary NMOS/PMOS operation produces the **CMOS inverter Voltage Transfer Characteristic (VTC)**.

---

## Folder Structure

```text
Day2/
├──DAY2_notes
├── README.md
└── screenshots/
    ├── nmos_idvds_L015_W039_netlist.png
    ├── nmos_015u_039u_idvds_plot.png
    ├── nmos_idvgs_L015_W039_netlist.png
    └── nmos_idvgs_L015_W039_plot.png
```

---

## 1. Key Concepts

### 1.1 Velocity Saturation in Short-Channel MOSFETs

At low lateral electric fields, electron drift velocity scales nearly linearly with the electric field (**vₙ = μₙ × E**). As channel length shrinks, the electric field across the channel becomes much stronger. Carrier scattering increases, and velocity levels off toward a maximum value called the **saturation velocity (vₛₐₜ)**:

> **vₙ = (μₙ × E) / (1 + E / E꜀)**

Where:
* **vₙ** = electron drift velocity
* **μₙ** = low-field electron mobility
* **E** = lateral electric field
* **E꜀ = vₛₐₜ / μₙ** = critical electric field

At high electric fields (**E ≫ E꜀**), **vₙ ≈ vₛₐₜ**, so drain current no longer increases quadratically with **(Vgs − Vt)**—it scales more linearly instead.

### 1.2 Long-Channel vs. Short-Channel Behavior

| Parameter | Long-Channel MOSFET | Short-Channel MOSFET |
| :--- | :--- | :--- |
| **Channel Length (L)** | Larger | Smaller |
| **Electric Field (E)** | Lower | Much higher |
| **Carrier Velocity** | Mobility-limited (vₙ ∝ E) | Saturates earlier (vₙ ≈ vₛₐₜ) |
| **Id Scaling in Saturation** | Quadratic: ∝ (Vgs − Vt)² | More linear due to velocity saturation |
| **Dominant Limit** | Pinch-off | Velocity saturation |

### 1.3 CMOS Inverter & VTC Basics

A CMOS inverter pairs a pull-up **PMOS** (source at VDD) with a pull-down **NMOS** (source at GND), sharing a common gate (Vin) and drain (Vout):

* **Vin LOW:** PMOS is ON, NMOS is OFF → Vout charges toward VDD.
* **Vin HIGH:** PMOS is OFF, NMOS is ON → Vout discharges toward 0 V.

Plotting the intersection points of the NMOS and PMOS I–V load curves as Vin sweeps from 0 V to VDD yields the **Voltage Transfer Characteristic (Vout vs. Vin)**.

---

## 2. Lab 1: Short-Channel NMOS Id vs. Vds Simulation

### Objective
Simulate the drain current (Id) versus drain-to-source voltage (Vds) family of curves for a short-channel SKY130 NMOS transistor (`sky130_fd_pr__nfet_01v8`) with `W = 0.39 µm` and `L = 0.15 µm`.

### Commands Executed

```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day2_nfet_idvds_L015_W039.spice
ngspice day2_nfet_idvds_L015_W039.spice
```

Inside the `ngspice` prompt:

```spice
plot -vdd#branch
quit
```

### Simulation Details
* **Device:** `sky130_fd_pr__nfet_01v8` (`w=0.39`, `l=0.15`)
* **Temperature:** `27 °C`
* **Corner:** `tt` (Typical-Typical)
* **Gate Series Resistor:** `R1 n1 in 55`
* **DC Sweep:** `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2`

### SPICE Netlist


<img width="955" height="910" alt="nmos_idvds_L015_W039_netlist" src="https://github.com/user-attachments/assets/d321ca0e-1d4b-4a49-a65b-86820eae9675" />


### Output Plot (Id vs. Vds)
<img width="955" height="910" alt="nmos_015u_039u_idvds_plot" src="https://github.com/user-attachments/assets/91b75759-233a-4166-8fd4-bbcb5f35e4bf" />


### Observations
* Sweeping Vin from 0 V to 1.8 V in 0.2 V steps produces the family of Id–Vds curves.
* At Vds = 1.8 V and Vgs = 1.8 V, the drain current reaches **~198 µA** (nearly 200 µA).
* Notice the **nearly uniform spacing** between the upper Vgs curves (for example, 1.2 V → 1.4 V → 1.6 V → 1.8 V increases by roughly 40 µA per step: ~79 µA → ~119 µA → ~159 µA → ~198 µA). This linear current spacing is a clear signature of **velocity saturation** in short-channel devices.

---

## 3. Lab 2: Short-Channel NMOS Id vs. Vgs Simulation

### Objective
Simulate the drain current (Id) versus gate-to-source voltage (Vgs) transfer curve for the same short-channel SKY130 NMOS device (`w=0.39`, `l=0.15`) to observe the turn-on region and current scaling.

### Commands Executed

```bash
cd ~/sky130CircuitDesignWorkshop/design
vim day2_nfet_idvgs_L015_W039.spice
ngspice day2_nfet_idvgs_L015_W039.spice
```

Inside the `ngspice` prompt:

```spice
plot -vdd#branch
quit
```

### Simulation Details
* **Device:** `sky130_fd_pr__nfet_01v8` (`w=0.39`, `l=0.15`)
* **Temperature:** `27 °C`
* **Corner:** `tt` (Typical-Typical)
* **Gate Series Resistor:** `R1 n1 in 55`
* **Supply & Sweep:** `Vdd = 1.8 V`, `.dc Vin 0 1.8 0.1`

### SPICE Netlist

<img width="955" height="910" alt="nmos_idvgs_L015_W039_netlist" src="https://github.com/user-attachments/assets/ac65059d-9594-404b-81f4-b0b6fbb403f4" />

### Output Plot (Id vs. Vgs)

<img width="955" height="910" alt="nmos_idvgs_L015_W039_plot" src="https://github.com/user-attachments/assets/2fa1dde1-b768-4624-a106-b5cb65543b95" />

### Observations
* Below ~0.6 V, the transistor is effectively OFF (subthreshold region), with drain current near 0 µA.
* Above threshold (Vgs ≈ 0.6 V to 0.7 V), the channel forms and drain current rises sharply.
* Beyond Vgs ≈ 1.0 V, the Id–Vgs curve becomes **almost a straight line**, reaching **~198 µA** at Vgs =
