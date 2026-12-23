# CMOS Inverter Characterization and Noise Margin Analysis (`sky130A` @ \(V_{DD}=1.8\text{ V}\))

DC and transient characterization of a static CMOS inverter implemented using the SkyWater 130 nm (`sky130A`) Process Design Kit (PDK) and simulated using `ngspice`.

This experiment studies the Voltage Transfer Characteristic (VTC), ideal and practical inverter behaviour, real-time noise disturbances, noise margins, transient response, and the effect of PMOS sizing on CMOS inverter performance.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Circuit and Simulation Setup](#2-circuit-and-simulation-setup)
3. [Three Cases of CMOS Inverter Behaviour](#3-three-cases-of-cmos-inverter-behaviour)
4. [Noise Margin Voltage Parameters](#4-noise-margin-voltage-parameters)
5. [Practical VTC and Logic Regions](#5-practical-vtc-and-logic-regions)
6. [Noise Margin Equations](#6-noise-margin-equations)
7. [Simulation Cases and Transistor Sizing](#7-simulation-cases-and-transistor-sizing)
8. [Noise Margin and Characterization Summary](#8-noise-margin-and-characterization-summary)
9. [Lab Work – Five Simulation Plots and Observations](#9-lab-work--five-simulation-plots-and-observations)
10. [Comparison and Key Observations](#10-comparison-and-key-observations)
11. [Conclusion](#11-conclusion)
12. [Repository Structure](#12-repository-structure)
13. [How to Run](#13-how-to-run)

---

## 1. Introduction

A CMOS inverter is a fundamental digital logic circuit consisting of one PMOS transistor and one NMOS transistor. It performs logical inversion by producing an output opposite to the applied input.

- When the input is LOW, the PMOS transistor turns ON and the NMOS transistor turns OFF, producing a HIGH output.
- When the input is HIGH, the NMOS transistor turns ON and the PMOS transistor turns OFF, producing a LOW output.

The performance of a CMOS inverter depends on transistor sizing, supply voltage, load capacitance, and transistor characteristics.

In a real circuit, unwanted electrical disturbances can affect signal voltage levels. Noise margin describes how much of this disturbance can be tolerated without causing an incorrect logic interpretation.

### Objectives

- Understand ideal, practical, and real-time CMOS inverter behaviour.
- Analyse the Voltage Transfer Characteristic (VTC).
- Identify the switching threshold voltage.
- Understand the voltage parameters \(V_{IL}\), \(V_{IH}\), \(V_{OL}\), and \(V_{OH}\).
- Calculate Noise Margin Low (NML) and Noise Margin High (NMH).
- Compare rise time and fall time for different transistor sizes.
- Study how PMOS sizing affects switching behaviour and noise immunity.

---

## 2. Circuit and Simulation Setup

### 2.1 Technology and Simulation Parameters

| Parameter | Specification |
|---|---|
| PDK | SkyWater `sky130A` |
| NMOS model | `sky130_fd_pr__nfet_01v8` |
| PMOS model | `sky130_fd_pr__pfet_01v8` |
| Simulator | `ngspice` |
| Supply voltage (\(V_{DD}\)) | 1.8 V |
| NMOS channel length (\(L_n\)) | 0.15 µm |
| PMOS channel length (\(L_p\)) | 0.15 µm |
| Load capacitance (\(C_{load}\)) | 50 fF |

### 2.2 Circuit Operation

The PMOS transistor forms the pull-up network between \(V_{DD}\) and the output. The NMOS transistor forms the pull-down network between the output and ground. Their gates are connected to the common input.

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| LOW (0) | ON | OFF | HIGH (1) |
| HIGH (1) | OFF | ON | LOW (0) |

The inverter is evaluated using DC analysis to obtain its VTC and transient analysis to observe output charging and discharging behaviour.

---

## 3. Three Cases of CMOS Inverter Behaviour

### 3.1 Case 1 – Ideal CMOS Inverter

An ideal CMOS inverter has perfect switching characteristics.

- When the input is LOW (0), the output is HIGH (1).
- When the input is HIGH (1), the output is LOW (0).
- The output changes instantaneously at the switching threshold.
- The VTC has a perfectly vertical transition at the switching point.

The voltage gain is:

\[
A_v=\frac{dV_{out}}{dV_{in}}
\]

At the ideal switching point:

\[
\left|\frac{dV_{out}}{dV_{in}}\right|\rightarrow\infty
\]

This represents an idealised infinite gain and instantaneous switching. It is a theoretical model; a physical transistor circuit does not achieve an infinitely sharp transition.

**Ideal VTC description:** The output remains at \(V_{DD}\) for a LOW input and at 0 V for a HIGH input, with a vertical transition at the switching threshold.

### 3.2 Case 2 – Practical CMOS Inverter

In a practical CMOS inverter, the output does not change instantaneously.

Transistor characteristics and non-ideal circuit effects produce a finite transition region in the VTC.

- The output remains close to \(V_{DD}\) when the input is LOW.
- As the input voltage increases, the output voltage starts decreasing.
- During the transition, both PMOS and NMOS transistors may conduct simultaneously.
- The output eventually reaches a LOW voltage when the input becomes HIGH.

The practical VTC therefore has a finite slope rather than an ideal vertical transition.

The voltage gain is finite. Around the switching region, a small change in input voltage can produce a comparatively large change in output voltage. This makes the inverter sensitive to input disturbances near its switching threshold \(V_M\).

Parasitic resistance and capacitance also affect transient charging and discharging. In a DC VTC sweep, capacitance does not by itself determine the static curve; the DC curve is primarily determined by transistor characteristics, operating conditions, and loading.

### 3.3 Case 3 – Real-Time CMOS Inverter

In an actual CMOS circuit, the inverter operates under real electrical conditions and is exposed to unwanted disturbances.

Common sources of noise and non-ideal behaviour include:

- **Crosstalk:** unwanted coupling between neighbouring signal lines.
- **Switching glitches:** short unwanted voltage pulses caused by circuit switching.
- **Supply voltage fluctuations:** variations in supply and ground levels.
- **Parasitic capacitance:** unwanted capacitance in transistors and interconnections.
- **Parasitic resistance:** unwanted resistance in interconnects and circuit paths.
- **External noise:** disturbances introduced by the surrounding electrical environment.
- **Load capacitance:** capacitance connected to the output that affects charging and discharging time.

These effects can change signal levels and influence the switching behaviour of the circuit.

If a disturbance remains within the available noise margin, the receiving gate can still recognise the intended logic level. If the disturbance crosses a guaranteed logic boundary, the receiving gate may interpret the signal incorrectly.

Therefore, adequate noise margins are essential for reliable operation in real digital systems.

---

## 4. Noise Margin Voltage Parameters

Four voltage parameters are used to determine the noise margins of a CMOS inverter.

### 4.1 \(V_{IL}\) – Input Low Voltage

\(V_{IL}\) is the maximum input voltage guaranteed to be recognised as logic LOW.

\[
0\leq V_{in}\leq V_{IL}
\]

Any input voltage within this range is interpreted as logic 0.

### 4.2 \(V_{OH}\) – Output High Voltage

\(V_{OH}\) is the minimum output voltage guaranteed to represent logic HIGH.

\[
V_{OH}\leq V_{out}\leq V_{DD}
\]

Any output voltage within this range represents logic 1.

### 4.3 \(V_{IH}\) – Input High Voltage

\(V_{IH}\) is the minimum input voltage guaranteed to be recognised as logic HIGH.

\[
V_{IH}\leq V_{in}\leq V_{DD}
\]

Any input voltage within this range is interpreted as logic 1.

### 4.4 \(V_{OL}\) – Output Low Voltage

\(V_{OL}\) is the maximum output voltage guaranteed to represent logic LOW.

\[
0\leq V_{out}\leq V_{OL}
\]

Any output voltage within this range represents logic 0.

### 4.5 Voltage Parameter Summary

| Parameter | Definition |
|---|---|
| \(V_{IL}\) | Maximum valid input LOW voltage |
| \(V_{IH}\) | Minimum valid input HIGH voltage |
| \(V_{OL}\) | Maximum valid output LOW voltage |
| \(V_{OH}\) | Minimum valid output HIGH voltage |

For compatible logic levels between cascaded stages, the required noise margins should be non-negative:

\[
V_{OL}\leq V_{IL}
\]

\[
V_{IH}\leq V_{OH}
\]

For a typical inverter with separated valid logic regions, the ordering is:

\[
V_{OL}<V_{IL}<V_{IH}<V_{OH}
\]

---

## 5. Practical VTC and Logic Regions

Considering transistor characteristics and practical non-idealities, the VTC of a CMOS inverter is not perfectly vertical. The output transition occurs over a finite range of input voltages.

### 5.1 Valid Logic LOW Region

For an input voltage in the range:

\[
0\leq V_{in}\leq V_{IL}
\]

the input is recognised as a valid logic LOW. The inverter output is expected to be a valid logic HIGH:

\[
V_{OH}\leq V_{out}\leq V_{DD}
\]

### 5.2 Undefined or Transition Region

For:

\[
V_{IL}<V_{in}<V_{IH}
\]

the input lies in the undefined region.

In this region:

- The input is not guaranteed to be interpreted as logic 0 or logic 1.
- Both PMOS and NMOS transistors may conduct simultaneously.
- The output changes rapidly as the input voltage changes.
- The inverter is more sensitive to input noise.

This region should be avoided for reliable digital logic operation.

### 5.3 Valid Logic HIGH Region

For:

\[
V_{IH}\leq V_{in}\leq V_{DD}
\]

the input is recognised as a valid logic HIGH. The inverter output is expected to be a valid logic LOW:

\[
0\leq V_{out}\leq V_{OL}
\]

### 5.4 VTC Slope and Logic Thresholds

The slope of the Voltage Transfer Characteristic is:

\[
A_v=\frac{dV_{out}}{dV_{in}}
\]

The slope is negative because the output voltage decreases as the input voltage increases.

The two unity-gain points are used to identify \(V_{IL}\) and \(V_{IH}\):

\[
\left.\frac{dV_{out}}{dV_{in}}\right|_{V_{in}=V_{IL}}=-1
\]

\[
\left.\frac{dV_{out}}{dV_{in}}\right|_{V_{in}=V_{IH}}=-1
\]

These points define the boundaries of the transition region. The slope is not necessarily \(-1\) throughout the entire transition region.

### 5.5 Switching Threshold (\(V_M\))

The switching threshold \(V_M\) is the point on the VTC where input and output voltages are equal:

\[
V_{in}=V_{out}=V_M
\]

A switching threshold close to \(V_{DD}/2\) indicates a centrally positioned switching point for a 1.8 V supply:

\[
\frac{V_{DD}}{2}=0.9\text{ V}
\]

---

## 6. Noise Margin Equations

Noise margins quantify the voltage tolerance available for LOW and HIGH logic levels.

### 6.1 Noise Margin Low (NML)

Noise Margin Low is the voltage difference between the maximum valid input LOW voltage and the maximum output LOW voltage.

\[
\boxed{NM_L=V_{IL}-V_{OL}}
\]

A higher NML means that a LOW-level signal can tolerate a larger positive voltage disturbance before reaching the input transition region.

### 6.2 Noise Margin High (NMH)

Noise Margin High is the voltage difference between the minimum output HIGH voltage and the minimum valid input HIGH voltage.

\[
\boxed{NM_H=V_{OH}-V_{IH}}
\]

A higher NMH means that a HIGH-level signal can tolerate a larger negative voltage disturbance before reaching the input transition region.

### 6.3 Noise Margin Summary

| Parameter | Equation | Meaning |
|---|---|---|
| Noise Margin Low | \(NM_L=V_{IL}-V_{OL}\) | LOW-level noise tolerance |
| Noise Margin High | \(NM_H=V_{OH}-V_{IH}\) | HIGH-level noise tolerance |

A larger noise margin generally improves noise immunity. Noise within the available margin can be tolerated without violating the guaranteed logic level. A disturbance that crosses the guaranteed logic boundary may cause an incorrect logic interpretation.

---

## 7. Simulation Cases and Transistor Sizing

Five transistor-sizing configurations are simulated to study the effect of PMOS width on inverter performance.

The NMOS width is maintained at 0.36 µm for Runs 2–5, while the PMOS width is increased from 0.72 µm to 1.80 µm. Run 1 uses equal NMOS and PMOS widths of 0.84 µm.

| Run | NMOS width \(W_n\) | PMOS width \(W_p\) | \(L_n=L_p\) |
|---:|---:|---:|---:|
| 1 | 0.84 µm | 0.84 µm | 0.15 µm |
| 2 | 0.36 µm | 0.72 µm | 0.15 µm |
| 3 | 0.36 µm | 1.08 µm | 0.15 µm |
| 4 | 0.36 µm | 1.44 µm | 0.15 µm |
| 5 | 0.36 µm | 1.80 µm | 0.15 µm |

### Case 1 – Equal Transistor Widths

- NMOS width: 0.84 µm
- PMOS width: 0.84 µm
- Channel length: 0.15 µm

This is the reference configuration with equal NMOS and PMOS widths.

### Case 2 – PMOS Width of 0.72 µm

- NMOS width: 0.36 µm
- PMOS width: 0.72 µm
- Channel length: 0.15 µm

The PMOS is made wider than the NMOS to compensate for the lower hole mobility of the PMOS device.

### Case 3 – PMOS Width of 1.08 µm

- NMOS width: 0.36 µm
- PMOS width: 1.08 µm
- Channel length: 0.15 µm

The increased PMOS width provides greater pull-up drive strength and changes the inverter switching characteristics.

### Case 4 – PMOS Width of 1.44 µm

- NMOS width: 0.36 µm
- PMOS width: 1.44 µm
- Channel length: 0.15 µm

This case investigates the effect of further increasing PMOS width on switching threshold and noise margins.

### Case 5 – PMOS Width of 1.80 µm

- NMOS width: 0.36 µm
- PMOS width: 1.80 µm
- Channel length: 0.15 µm

This case evaluates whether further increasing PMOS width provides a meaningful improvement in noise margin and transient performance.

---

## 8. Noise Margin and Characterization Summary

The following table summarises the supplied DC and transient simulation measurements for all five configurations.

### 8.1 Characterization Results

| Run | \(W_n/L_n\) (µm) | \(W_p/L_p\) (µm) | \(t_r\) (ns) | \(t_f\) (ns) | \(V_M\) (V) | \(V_{OL}\) (V) | \(V_{OH}\) (V) | \(V_{IL}\) (V) | \(V_{IH}\) (V) | \(NM_L\) (V) | \(NM_H\) (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **1** | 0.84/0.15 | 0.84/0.15 | 0.335 | 0.142 | 0.84 | 0.05 | 1.75 | 0.69 | 1.07 | 0.64 | 0.68 |
| **2** | 0.36/0.15 | 0.72/0.15 | 0.268 | 0.282 | 0.86 | 0.06 | 1.74 | 0.73 | 1.04 | 0.67 | 0.70 |
| **3** | 0.36/0.15 | 1.08/0.15 | 0.263 | 0.288 | 0.90 | 0.07 | 1.73 | 0.78 | 1.00 | 0.71 | 0.73 |
| **4** | 0.36/0.15 | 1.44/0.15 | 0.203 | 0.286 | 0.89 | 0.08 | 1.72 | 0.79 | 0.94 | 0.71 | 0.78 |
| **5** | 0.36/0.15 | 1.80/0.15 | 0.161 | 0.136 | 0.90 | 0.08 | 1.72 | 0.78 | 0.94 | 0.70 | 0.78 |

### 8.2 Noise Margin Calculation – Run 1

For Run 1:

\[
NM_L=V_{IL}-V_{OL}
\]

\[
NM_L=0.69-0.05
\]

\[
\boxed{NM_L=0.64\text{ V}}
\]

Similarly:

\[
NM_H=V_{OH}-V_{IH}
\]

\[
NM_H=1.75-1.07
\]

\[
\boxed{NM_H=0.68\text{ V}}
\]

The same equations are applied to all five simulation cases.

### 8.3 Noise Margin Comparison

| Run | NML (V) | NMH (V) | Observation |
|:---:|---:|---:|---|
| 1 | 0.64 | 0.68 | Lowest NML among the five cases. |
| 2 | 0.67 | 0.70 | Both noise margins improve compared with Run 1. |
| 3 | 0.71 | 0.73 | Higher and relatively balanced noise margins. |
| 4 | 0.71 | 0.78 | Highest NMH, with NML tied for the highest value. |
| 5 | 0.70 | 0.78 | NMH remains high, while NML decreases slightly. |

The measured noise margins range from 0.64 V to 0.78 V. Relative to the 1.8 V supply, this corresponds to approximately 35.6% to 43.3% of \(V_{DD}\).

---

## 9. Lab Work – Five Simulation Plots and Observations

Five VTC plots are used to compare the inverter response for different transistor-sizing configurations.

- **X-axis:** Input voltage (\(V_{in}\)).
- **Y-axis:** Output voltage (\(V_{out}\)).
- The VTC shows how the output voltage changes as the input voltage is swept.

> The image paths below assume that the five plot files are stored in the repository's `plots/` directory with the exact filenames shown.

### Run 1 – Equal NMOS and PMOS Widths

![CMOS inverter VTC Run 1](plots/vtc-1.png)

**Observation:**

The inverter output remains close to 1.8 V for a LOW input and decreases as the input voltage increases. The switching threshold is 0.84 V. The measured noise margins are NML = 0.64 V and NMH = 0.68 V.

### Run 2 – PMOS Width of 0.72 µm

![CMOS inverter VTC Run 2](plots/vtc-2.png)

**Observation:**

Increasing the PMOS width to 0.72 µm, while keeping the NMOS width at 0.36 µm, changes the switching threshold to 0.86 V. Both noise margins improve compared with Run 1, reaching 0.67 V and 0.70 V.

### Run 3 – PMOS Width of 1.08 µm

![CMOS inverter VTC Run 3](plots/vtc-3.png)

**Observation:**

The switching threshold increases to 0.90 V. NML and NMH increase to 0.71 V and 0.73 V, respectively, indicating improved and relatively balanced noise tolerance.

### Run 4 – PMOS Width of 1.44 µm

![CMOS inverter VTC Run 4](plots/vtc-4.png)

**Observation:**

The switching threshold is 0.89 V. NMH reaches 0.78 V, the highest value among the five cases. NML is 0.71 V, which is tied with Run 3 for the highest NML.

### Run 5 – PMOS Width of 1.80 µm

![CMOS inverter VTC Run 5](plots/vtc-5.png)

**Observation:**

The switching threshold remains close to 0.90 V. NMH remains at 0.78 V, while NML decreases slightly to 0.70 V. Further increasing PMOS width does not improve both noise margins.

---

## 10. Comparison and Key Observations

### 10.1 Effect of PMOS Width

Increasing PMOS width changes the relative pull-up and pull-down strengths of the inverter.

- Run 1 uses equal NMOS and PMOS widths.
- Runs 2–5 use a fixed NMOS width of 0.36 µm and progressively increase PMOS width.
- The switching threshold moves from 0.84 V in Run 1 to approximately 0.90 V in Runs 3 and 5.
- The noise margins generally improve as PMOS width increases, although NML does not increase continuously.

### 10.2 Noise Immunity

The measured noise margins are between 0.64 V and 0.78 V.

- Run 4 and Run 5 achieve the highest NMH of 0.78 V.
- Run 3 and Run 4 achieve the highest NML of 0.71 V.
- Run 4 provides NML = 0.71 V and NMH = 0.78 V.

Considering the balance between the two measured noise margins, Run 4 provides the strongest overall result among these five configurations.

### 10.3 Transient Response

Rise time and fall time indicate how quickly the output changes between logic levels.

- **Rise time (\(t_r\)):** output transition from LOW to HIGH.
- **Fall time (\(t_f\)):** output transition from HIGH to LOW.

The supplied measurements show that Run 5 has the shortest rise time (0.161 ns) and fall time (0.136 ns).

Transient performance should be considered separately from noise margin. The configuration with the shortest transition times is not necessarily the configuration with the best noise margins.

### 10.4 Overall Comparison

| Parameter | Best measured run | Value |
|---|---|---:|
| Highest NML | Runs 3 and 4 | 0.71 V |
| Highest NMH | Runs 4 and 5 | 0.78 V |
| Shortest rise time | Run 5 | 0.161 ns |
| Shortest fall time | Run 5 | 0.136 ns |
| Switching threshold equal to 0.90 V | Runs 3 and 5 | 0.90 V |
| Best balance of NML and NMH | Run 4 | 0.71 V / 0.78 V |

### 10.5 Design Insight

Increasing PMOS width does not guarantee continuous improvement in every performance parameter.

Run 4 and Run 5 have the same NMH of 0.78 V. Their NML values are also close, at 0.71 V and 0.70 V.

This indicates that increasing PMOS width from 1.44 µm to 1.80 µm provides very little additional noise-margin benefit under the tested conditions.

A wider PMOS can also increase device area and input/parasitic capacitance. This can affect dynamic power and the loading seen by the previous stage.

Therefore, transistor sizing should be selected by considering noise margin, switching speed, power, and area together.

---

## 11. Conclusion

Noise margin is an important measure of the robustness and reliability of CMOS digital circuits. It determines how much unwanted electrical noise a logic signal can tolerate without causing an incorrect logic interpretation.

An ideal CMOS inverter has an instantaneous switching transition with theoretically infinite gain at the switching point. A practical CMOS inverter has a finite transition region due to transistor characteristics and circuit non-idealities. In real-time operation, disturbances such as crosstalk, glitches, supply variations, parasitic effects, and load capacitance can influence signal levels and switching behaviour.

The parameters \(V_{IL}\), \(V_{IH}\), \(V_{OL}\), and \(V_{OH}\) define the valid input and output logic ranges. Noise Margin Low (NML) and Noise Margin High (NMH) quantify the available voltage tolerance for LOW and HIGH logic levels.

The `sky130A` simulation results show that changing PMOS width affects the switching threshold, noise margins, and transient response. Run 4 provides the best balance between the two measured noise margins, with NML = 0.71 V and NMH = 0.78 V. Run 5 provides the shortest measured rise and fall times, but does not improve the noise margins compared with Run 4.

The experiment demonstrates that increasing transistor width beyond an appropriate point may provide limited additional noise-margin improvement while increasing area and parasitic capacitance. Optimum transistor sizing is therefore important for achieving a reliable CMOS inverter with a good balance of noise immunity, speed, power, and area.

---

## 12. Repository Structure

```text
.
├── netlists/
│   └── cmos_inverter_vtc_tran.spice
├── plots/
│   ├── vtc-1.png
│   ├── vtc-2.png
│   ├── vtc-3.png
│   ├── vtc-4.png
│   └── vtc-5.png
└── README.md
```

---

## 13. How to Run

### Requirements

- `ngspice`
- SkyWater `sky130A` PDK
- CMOS inverter SPICE netlist

### Execution

1. Install `ngspice` and configure the `sky130A` model library path.
2. Confirm that the NMOS and PMOS model names in the netlist match the installed PDK.
3. Run the simulation:

```bash
ngspice netlists/cmos_inverter_vtc_tran.spice
```

4. Execute the DC sweep and transient analysis defined in the netlist.
5. Save the five VTC plots in the `plots/` directory.
6. Compare the extracted voltage parameters and transient measurements with the tables in this README.

---

**Technology:** SkyWater SKY130  
**Simulation:** ngspice  
**Supply Voltage:** 1.8 V
