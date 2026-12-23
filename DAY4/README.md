# Day 4 — CMOS Inverter Static Behaviour & Noise Margin Analysis (SKY130)

## Workshop Summary
| Attribute | Details |
| :--- | :--- |
| **Course** | CMOS Circuit Design and SPICE Simulations using Sky130 |
| **Module** | Day 04 – CMOS Noise Margin Robustness Evaluation |
| **PDK** | SkyWater SKY130 (`sky130_fd_pr`, `tt` corner) |
| **Simulator** | Ngspice |
| **Environment** | Ubuntu Linux (`~/sky130CircuitDesignWorkshop/design`) |

Day 4 evaluates the static robustness of a CMOS inverter against unwanted voltage disturbances (noise). It covers ideal versus practical Voltage Transfer Characteristics (VTC), voltage threshold definitions (`VIL`, `VIH`, `VOL`, `VOH`), Noise Margin High (`NMH`) and Noise Margin Low (`NML`), unity-gain points, the impact of PMOS-to-NMOS sizing ratios on switching threshold and noise margins, and a practical DC sweep simulation using the SKY130 PDK in Ngspice[cite: 15, 16, 17, 18, 19].

---

## Core Concepts & Learning Goals
- Contrast ideal (infinite slope) and practical (finite slope) CMOS inverter VTC curves[cite: 15].
- Define and interpret `VIL`, `VIH`, `VOL`, and `VOH` along with the undefined input region[cite: 15, 16].
- Calculate Noise Margin High (`NMH`) and Noise Margin Low (`NML`) using the unity-gain (`slope = -1`) points[cite: 16].
- Analyze how noise bumps behave within `NML`, `NMH`, and the undefined region[cite: 16].
- Compare theoretical PMOS-to-NMOS sizing ratios against `NMH`, `NML`, and switching threshold (`Vm`)[cite: 17].
- Run a DC sweep simulation of a SKY130 CMOS inverter in Ngspice to inspect its VTC curve[cite: 18, 19].

---

## 1. Theory — Static Behaviour & Voltage Thresholds

### Ideal vs. Practical Inverter Characteristics
- **Ideal case:** The transition from `Vdd` to `0` happens instantaneously at the switching threshold, producing an **infinite slope** (`(Vdd - 0) / 0 = ∞`)[cite: 15].
- **Practical case:** The transition occurs over a finite input voltage range, resulting in a **finite slope** in the VTC curve[cite: 15].

### Four Key Voltage Parameters
| Parameter | Full Name | Meaning |
| :--- | :--- | :--- |
| **`VIL`** | Input Low Voltage | Maximum input voltage still recognized as logic `0`[cite: 15] |
| **`VIH`** | Input High Voltage | Minimum input voltage still recognized as logic `1`[cite: 15] |
| **`VOL`** | Output Low Voltage | Maximum output voltage representing logic `0`[cite: 15] |
| **`VOH`** | Output High Voltage | Minimum output voltage representing logic `1`[cite: 15] |

**Logic-Level Interpretation:**
- Any **output** voltage between `VOH` and `Vdd` is treated as **logic `1`**, and between `0` and `VOL` as **logic `0`**[cite: 15].
- Any **input** voltage between `VIH` and `Vdd` is treated as **logic `1`**, and between `0` and `VIL` as **logic `0`**[cite: 15].
- The region between `VIL` and `VIH` is the **undefined region**, where logic interpretation is not reliable[cite: 16].

---

## 2. Theory — Noise Margins & Unity-Gain Points

Noise margin defines how much unwanted voltage disturbance (noise) a signal can tolerate while still being interpreted correctly[cite: 16]. On a practical VTC curve, `VIL` and `VIH` occur at the two **unity-gain points** where the slope is `-1` (`dVout / dVin = -1`)[cite: 16].

- **Noise Margin High (`NMH`):** `NMH = VOH - VIH` — Any voltage in this range is detected as **logic `1`**[cite: 16].
- **Noise Margin Low (`NML`):** `NML = VIL - VOL` — Any voltage in this range is detected as **logic `0`**[cite: 16].

### Noise Bump Summary
| Noise Bump Height / Region | Resulting Logic Interpretation |
| :--- | :--- |
| Between `VOL` and `VIL` (`NML` range) | Detected as **logic `0`**[cite: 16] |
| Between `VIL` and `VIH` (Undefined region) | Output logic is **undefined**[cite: 16] |
| Between `VIH` and `VOH` (`NMH` range) | Detected as **logic `1`**[cite: 16] |

---

## 3. Theory — Transistor Sizing vs. Noise Margin & `Vm`

From the handwritten theoretical sizing analysis:

| PMOS/NMOS Ratio (`Wp/Lp` vs `Wn/Ln`) | `NMH` (V) | `NML` (V) | `Vm` (V) |
| :---: | :---: | :---: | :---: |
| 1× (`Wn/Ln`) | 0.30 | 0.30 | 0.99 |
| 2× (`2Wn/Ln`) | 0.35 | 0.30 | 1.20 |
| 3× (`3Wn/Ln`) | 0.40 | 0.30 | 1.25 |
| 4× (`4Wn/Ln`) | 0.42 | 0.27 | 1.30 |
| 5× (`5Wn/Ln`) | 0.42 | 0.27 | 1.44 |[cite: 17]

**Observations:**
- At **1× sizing** (`Wp/Lp = Wn/Ln`), `NMH` and `NML` are equal (`0.30 V` each) with `Vm = 0.99 V` (common in balanced digital design)[cite: 17].
- Increasing the PMOS width strengthens the pull-up network, shifting `Vm` higher and generally increasing `NMH` while slightly lowering `NML` at higher ratios[cite: 17].

---

## 4. Practical Lab — SKY130 CMOS Inverter Noise Margin DC Analysis

### Circuit & Simulation Parameters
| Parameter | Value |
| :--- | :--- |
| **PMOS (`sky130_fd_pr__pfet_01v8`)** | `w = 1` µm, `l = 0.15` µm |
| **NMOS (`sky130_fd_pr__nfet_01v8`)** | `w = 0.36` µm, `l = 0.15` µm |
| **Supply Voltage (`Vdd`)** | 1.8 V |
| **Load Capacitance (`Cload`)** | 50 fF |
| **Process Corner / Temp** | `tt` / 27 °C |
| **DC Sweep** | `.dc Vin 0 1.8 0.01` |[cite: 18]

### Commands Used
```bash
cd ~/sky130CircuitDesignWorkshop/design
ls
vim day4_inv_noisemargin_wp1_wn036.spice
ngspice day4_inv_noisemargin_wp1_wn036.spice
```
Inside Ngspice:
```spice
plot out vs in
```

### DC Netlist (`day4_inv_noisemargin_wp1_wn036.spice`)

<img width="955" height="910" alt="day4_inv_noisemargin_wp1_wn036_netlist" src="https://github.com/user-attachments/assets/1f061dbc-f85f-477c-9eb5-82a3f80960d3" />


### VTC Simulation Output

<img width="955" height="910" alt="day4_inv_noisemargin_wp1_wn036_plot" src="https://github.com/user-attachments/assets/71ca159d-106f-4278-80ff-47175d180206" />

**Observations:**
- For low `in` (0 V to ~0.6 V), `out` stays at `1.8 V`[cite: 19].
- Between ~0.8 V and ~1.0 V, `out` drops sharply toward `0 V`, showing the finite transition slope of a practical SKY130 CMOS inverter[cite: 15, 19].
- For `in` above ~1.2 V, `out` settles near `0 V`[cite: 19].

---

## Key Takeaways
- Practical CMOS inverters exhibit a finite VTC slope, creating an undefined region between `VIL` and `VIH` where logic levels are not guaranteed[cite: 15, 16].
- `NMH = VOH - VIH` and `NML = VIL - VOL` quantify how well the inverter rejects noise bumps while preserving valid `1` and `0` logic levels[cite: 16].
- PMOS-to-NMOS sizing directly governs the trade-off between `NMH`, `NML`, and the switching threshold `Vm`[cite: 17].

---

**Tools & Technologies:** Ngspice | SkyWater SKY130 PDK | CMOS Inverter | DC Sweep Analysis | VTC | Noise Margin Analysis[cite: 18, 19]
