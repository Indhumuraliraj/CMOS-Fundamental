# CMOS Inverter Robustness - Power supply scaling , Sources of variation and device variation
---

## Contents
1. [Introduction](#1-introduction)
2. [Power supply scaling](#2-power-supply-scaling)
3. [Sources of variation](#3-sources-of-variation-etching-and-oxidation)
4. [Device variation](#4-device-variation)
5. [Conclusion](#5-conclusion)
6. [Key formulas](#6-key-formulas)


---

## 1. Introduction

### Objective
A CMOS inverter is **robust** if it still behaves as an inverter when conditions are not ideal. A circuit that works only at its nominal supply voltage and with perfectly fabricated transistors is not useful in practice. This Day 5 lab tests the SKY130 CMOS inverter against three kinds of non-ideal behavior:

1. **Supply voltage:** what happens to gain, energy and delay when V_DD is lowered from 1.8 V to 0.6 V.
2. **Fabrication variation:** how etching (W and L) and oxidation (t_ox) change the transistor.
3. **Transistor strength:** how a strong or weak PMOS or NMOS moves the switching threshold V_M and the noise margins.

### Why it matters
Real chips are never built exactly as drawn. Dimensions drift, oxide thickness is uneven, and supply voltages are scaled down with every technology node. Robustness analysis shows whether the logic still works (a **static** ) and how fast it works (a **dynamic** ).

### Tools and setup
- **Simulator:** ngspice
- **PDK:** SkyWater SKY130A (`sky130_fd_pr` models, 1.8 V devices, `tt` corner)
- **Base circuit:** PMOS W/L = 1/0.15 µm, NMOS W/L = 0.36/0.15 µm, C_load = 50 fF


---

## 2. Power supply scaling

### Theory
Supply power scaling lowers V_DD while the transistor sizes stay the same. As technology nodes shrink, supply voltages are lowered too. 

 voltage goes from 1.8 V to 0.6 V. Three quantities are tracked:

- Voltage gain: `|Av| = |ΔVout / ΔVin|` in the transition region
- Energy stored in the load: `E = ½ · C_load · V_DD²`
- Delay: `t_p = (t_pHL + t_pLH) / 2`


### Practical implementation
#### Lowering the Supply voltage
sweeps Vin while V_DD steps from 1.8 V to 0.6 V in 0.2 V steps.

spice file: [`inv_supply_variation.spice`](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/designs/day5_inv_supplyvariation_vtc.spice)


**Result:**

![VTC at different supply voltages](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_supply%20voltage.png)

*Curve legend: dc1 = 1.8 V, dc2 = 1.6 V, dc3 = 1.4 V, dc4 = 1.2 V, dc5 = 1.0 V, dc6 = 0.8 V, dc7 = 0.6 V. The blue diagonal is Vin = Vout, so each curve crosses it at its V_M. Gain is calculated from two points selected on each curve in ngspice.*

| V_DD (V) | Switching threshold V_M (V) |  Gain | Energy, 50 fF (fJ) |
|---|---|---|---|
| 1.8 | 0.88 | 6.99 | 81 |
| 1.6 | 0.79 | 8.34 | 64 |
| 1.4 | 0.70 | 8.55 | 49 |
| 1.2 | 0.61 | 9.40 | 36 |
| 1.0 | 0.53 | 9.36 | 25 |
| 0.8 | 0.46 | 9.41 | 16 |
| 0.6 | 0.38 | 9.70 | 9 |


**Observations**
- The inverter still has a full-swing, sharp VTC at every supply value.
- In the lower voltage supply 
     1. The voltage gain is calculated from the slope of the inverter transition region, `|Av| = |ΔVout/ΔVin|`. Comparing the gains (9.70 at 0.6 V and 6.99 at 1.8 V), the 0.6 V case gives **about 39% higher gain**.
     2. The energy figures follow directly from `E ∝ V_DD²`. The lab case gives (0.6/1.8)² = 11%, which is **89% less**.

### Advantages in lower voltage supply: gain and energy

| Advantage | This lab (1.8 V → 0.6 V) |
|---|---|
| Energy | 89% less (81 fJ → 9 fJ) - low energy |
| Gain  | About 39% higher (6.99 → 9.70) - high gain |



### Disadvantage in lower voltage supply: delay and poor performance

The load capacitor must be fully charged and discharged within each half period, and the time this takes depends on the supply voltage.

#### Case A: V_DD = 1.8 V, input period 4 ns, simulated for 10 ns.

| ![1.8 V netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%201.8_spice.png) | ![1.8 V waveform](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%201.8_waveform.png) |
|:---:|:---:|

**Observation:** the output reaches both 0 V and 1.8 V within each half period. Delay is about 0.29 ns.

#### Case B: V_DD = 0.6 V, input period 40 ns, simulated for 100 ns.


| ![0.6 V short period netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%200.6-1_spice.png) | ![0.6 V short period waveform](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%200.6-1_waveform.png) |
|:---:|:---:|

**Observation:** the circuit fails to switch. In the first half period the output drops only from 600 mV to about 535 mV, then recovers to about 565 mV. The capacitor has no time to charge or discharge fully, so the level drifts downward cycle after cycle.

**Reason:** the half period is only 20 ns, but the delay at 0.6 V is about 90 ns. The input changes faster than the gate can respond, so the output never completes a transition.

#### Case C: V_DD = 0.6 V, input period 1000 ns, simulated for 2500 ns.


| ![0.6 V long period netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%200.6-2_spice.png) | ![0.6 V long period waveform](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_trans%200.6-2_waveform.png) |
|:---:|:---:|

**Observation:** full swing returns once the input is slowed. The logic is correct, but the circuit is far slower.

#### Delay comparison

| Parameter | 1.8 V | 0.6 V | Slowdown |
|---|---|---|---|
| t_pHL (50% to 50%) | 0.29 ns | ~105 ns | ~360× |
| t_pLH (50% to 50%) | 0.29 ns | ~74 ns | ~255× |
| Average delay t_p | 0.29 ns | ~90 ns | ~310× |
| Fall time (90% to 10%) | ~0.5 ns | ~220 ns | ~430× |
| Rise time (10% to 90%) | ~0.6 ns | ~165 ns | ~285× |

**Observation:** Lower supply voltage reduces the available charging and discharging current, increasing delay and resulting in slower switching. This leads to poorer circuit performance.

### Conclusion of this section:
As technology nodes shrink, the supply voltage is reduced to minimise power and energy consumption. Lower supply voltage reduces energy significantly and can improve voltage gain under certain operating conditions. However, it also reduces the available charging and discharging current, increasing delay and slowing circuit performance. Therefore, low-voltage operation offers lower energy consumption but comes at the cost of increased delay, which is a key trade-off compared with higher-voltage operation.

---

## 3. Sources of variation: etching and oxidation

A circuit is designed with exact dimensions, but fabrication never reproduces them exactly. Two main sources are etching and oxidation. Both change the drain current, and so the delay. 

**Drain Current**
`I_D = µ · (ε_ox / t_ox) · (W / L) · [(V_GS − V_t)·V_DS − V_DS² / 2]`

The terms that fabrication can disturb are **W**, **L** and **t_ox**.

### 3.1 Etching

![Ideal and actual mask](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/etching.png)

Etching removes material to form the poly gate and diffusion shapes, so it **defines the structure** of the transistor.

- The poly width sets the channel length L, which is what a technology node name (such as 20 nm or 60 nm) traditionally referred to.
- The diffusion width sets the channel width W.
- The ideal mask has straight edges, but the actual etched shape  is irregular.
- Since I_D is proportional to W/L, any error in W or L has a direct impact on drain current and dealy.

### 3.2 Oxidation

![Ideal and actual oxidation](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/oxidation.png)

Oxidation grows the insulating layer between the gate and the channel. 
The left drawing shows the **ideal** process: a gate oxide of uniform thickness t_ox under the poly gate. 
The right drawing shows the **actual** process: the oxide surface is uneven, so t_ox varies along the channel.

- C_ox = ε_ox / t_ox, so I_D is inversely proportional to t_ox.
- A thicker region gives less current; a thinner region gives more current.
- A very thin oxide also increases gate leakage.

### Conclusion of this section:
Etching and oxidation are two main sources of fabrication variation. Etching changes the channel width (W) and length (L), while oxidation changes the gate oxide thickness (t_ox). Both affect the drain current, which in turn changes the delay and can shift the switching threshold. The inverter still performs its logic function when these variations stay within process limits.

---

## 4. Device variation

### Explanation
Variation makes one transistor stronger or weaker than intended. A **strong** transistor is wide: it has a large area and low resistance. A **weak** one is narrow and has high resistance.

- A strong PMOS charges the load capacitor faster and holds logic 1 better (higher NM_H).
- A strong NMOS discharges it faster and holds logic 0 better (higher NM_L).

The switching threshold V_M is where the PMOS and NMOS currents are equal. If the PMOS gets stronger, it needs a higher input before the NMOS can win, so V_M moves up. If the NMOS gets stronger, V_M moves down.

To test robustness, take the extremes:

| Case | W_p (µm) | W_n (µm) | Expected effect |
|---|---|---|---|
| Strong PMOS, weak NMOS | 1.0 | 0.36 | VTC shifts right (V_M higher) |
| Weak PMOS, strong NMOS | 0.36 | 0.1 | VTC shifts left (V_M lower) |

### Practical implementation

spice file: [`inv_device_variation.spice`](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/designs/day5_inv_devicevariation.spice) 


**Result:** the plots below are from the lab's five-step sweep. The curves dc1 to dc5 run from right to left.

![Device variation VTC](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_device%20variation.png)

### Annotated view: what the three labels mean

![Annotated variation](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%205/images/day5_device%20variation1.png)

| Annotation | Definition | What it tells you |
|---|---|---|
| **Variation in NM_H** | NM_H = V_OH − V_IH | How much the logic-1 noise margin changes between the extreme curves |
| **Shift in V_M** | V_M is where Vin = Vout | How far the switching point moves left or right |
| **Variation in NM_L** | NM_L = V_IL − V_OL | How much the logic-0 noise margin changes between the extreme curves |

| Curve (left to right) | V_M (V) | V_IL (V) | V_IH (V) | NM_L (V) | NM_H (V) |
|---|---|---|---|---|---|
| dc5 | 0.79 | 0.67 | 0.86 | 0.61 | 0.89 |
| dc4 | 0.81 | 0.69 | 0.91 | 0.63 | 0.84 |
| dc3 | 0.84 | 0.70 | 0.95 | 0.63 | 0.80 |
| dc2 | 0.86 | 0.72 | 0.98 | 0.64 | 0.77 |
| dc1 | 0.88 | 0.75 | 1.00 | 0.67 | 0.74 |



### Observations

| Quantity | Range | Total change |
|---|---|---|
| V_M | 0.79 to 0.88 V | ~90 mV (5% of V_DD) |
| NM_L | 0.61 to 0.67 V | ~60 mV |
| NM_H | 0.74 to 0.89 V | ~150 mV |

- All curves keep the inverter shape and swing between about 0 V and 1.8 V.
- Curves further right have higher NM_L and lower NM_H, which is consistent with a stronger PMOS relative to the NMOS.
- NM_H changes more than NM_L, but both margins stay large.

### Conclusion of this section:
V_M and the noise margins change only by an acceptable amount, so the static CMOS inverter is robust to device variation.


---

## 5. Conclusion

This lab evaluated the SKY130 CMOS inverter under three kinds of non-ideal conditions, and the results lead to one main finding: **the inverter is statically robust**

- **Supply scaling:** lowering V_DD from 1.8 V to 0.6 V kept a full-swing, sharp VTC at every step, raised the gain from 6.99 to 9.70 (about 39% higher), and cut the energy per transition by 89% (81 fJ to 9 fJ). The cost was speed. The average delay grew from about 0.29 ns to about 90 ns, roughly 300 times slower, because the gate drive fell close to the threshold voltage. At 0.6 V with a 40 ns input period the output failed to switch at all, and full swing returned only with a 1000 ns period.
- **Fabrication variation:** etching changes W and L, and oxidation changes t_ox. Both alter the drain current, so they spread the delay and shift V_M and V_t, but they do not break the logic function.
- **Device variation:** across the five extreme cases V_M moved by only about 90 mV (5% of V_DD). NM_L stayed between 0.61 and 0.67 V and NM_H between 0.74 and 0.89 V, so both margins remained large.

**Design lessons**
1. Check both a DC sweep (shape, V_M, noise margins) and a transient run (delay, rise and fall times). 
2. Choose the lowest V_DD that still meets the timing target, not the lowest V_DD that still switches.
3. Size the PMOS and NMOS so that V_M stays near V_DD/2. This keeps both noise margins balanced when variation pushes the strengths apart.


---

## 6. Key formulas

| Quantity | Formula |
|---|---|
| Energy | `E = ½ · C_load · V_DD²` |
| Voltage gain | `Av = ΔVout / ΔVin` |
| Noise margins | `NM_L = V_IL − V_OL`, `NM_H = V_OH − V_IH` |
| Drain current| `I_D = µ · (ε_ox / t_ox) · (W / L) · [(V_GS − V_t)·V_DS − V_DS² / 2]` |
| Oxide capacitance | `C_ox = ε_ox / t_ox` |
| Propagation delay | `t_p = (t_pHL + t_pLH) / 2` |
---
