# CMOS Inverter Characterization – Static Behaviour Analysis

> **README formatting note:** Display equations use GitHub-supported `$$ ... $$` math blocks, and inline symbols use `$ ... $`.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Switching Threshold Voltage](#2-switching-threshold-voltage)
3. [Derivation of Switching Threshold Voltage](#3-derivation-of-switching-threshold-voltage)
   - [Current Balance Equation](#31-current-balance-equation)
   - [General Current Equation](#32-general-current-equation)
   - [Step-by-Step Derivation](#33-step-by-step-derivation)
   - [Finding W/L from a Required Switching Threshold](#34-finding-wl-from-a-required-switching-threshold)
4. [Lab Work – CMOS Inverter Characterization](#4-lab-work--cmos-inverter-characterization)
   - [Circuit and Simulation Setup](#41-circuit-and-simulation-setup)
   - [PMOS Width Variation](#42-pmos-width-variation)
   - [Simulation Netlist](#43-simulation-netlist)
   - [Voltage Transfer Characteristics (VTC)](#44-voltage-transfer-characteristics-vtc)
   - [Transient Analysis](#45-transient-analysis)
   - [Characterization Results](#46-characterization-results)
   - [Key Observations](#47-key-observations)

## 1. Introduction

A CMOS inverter is a fundamental digital circuit consisting of a PMOS transistor and an NMOS transistor connected in a complementary configuration.

It performs logical inversion by producing an output opposite to the applied input.

This experiment focuses on understanding the static and dynamic behaviour of a CMOS inverter by varying the PMOS transistor width while analysing its effect on switching threshold voltage, Voltage Transfer Characteristics (VTC), rise time, and fall time.

### Objectives

- Understand the static behaviour of a CMOS inverter.
- Derive the switching threshold voltage ($V_M$).
- Study the effect of PMOS width variation on switching behaviour.
- Analyse the Voltage Transfer Characteristics (VTC).
- Evaluate transient response, rise time, and fall time.
- Compare the simulation results for different PMOS widths.

### CMOS Inverter Circuit

The inverter consists of:
- PMOS: Pull-up network.
- NMOS: Pull-down network.
- Input: Common gate connection.
- Output: Common drain connection.

**Circuit Diagram:**

![CMOS Inverter Circuit](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/inverter.png)

### Static Behaviour

Static behaviour describes the relationship between the input voltage ($V_{in}$) and output voltage ($V_{out}$) under steady-state conditions.

The two important parameters are:

1. Switching threshold voltage ($V_M$).
2. Noise margins ($NM_L$ and $NM_H$).

### Dynamic Behaviour

Dynamic behaviour describes the output response when the input changes with time.

The important parameters are:

- Rise time ($t_r$): Time taken by the output to transition from 10% to 90%.
- Fall time ($t_f$): Time taken by the output to transition from 90% to 10%.
- Propagation delay: Time difference between input and output transitions, measured at their 50% voltage levels.

---
# Static Behaviour
## 2. Switching Threshold Voltage ($V_M$)

The switching threshold voltage is the point at which the input voltage is equal to the output voltage.

![image](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/switching%20threshold.png)

$$
\boxed{V_{in}=V_{out}=V_M}
$$

At this operating point:

- Both PMOS and NMOS transistors are ON.
- Under the assumed saturation-region model, both transistors operate in saturation.
- PMOS pull-up current balances NMOS pull-down current.
- The inverter is at its switching point.

### Importance of Switching Threshold

- Determines the logic transition point.
- Influences the noise immunity of the inverter.
- Depends on PMOS and NMOS transistor dimensions.
- Changes with the relative drive strength of the transistors.

### Effect of PMOS Width Variation

The PMOS drive strength is proportional to its width-to-length ratio.

$$
k_p=k'_p\left(\frac{W_p}{L_p}\right)
$$

When PMOS width increases:

- PMOS drive strength increases.
- Pull-up current increases.
- Switching threshold generally shifts towards a higher input voltage.
- The VTC curve moves towards the right.

### Noise Margin Equations

$$
\boxed{NM_L=V_{IL}-V_{OL}}
$$

$$
\boxed{NM_H=V_{OH}-V_{IH}}
$$

Where:

- $V_{OL}$: Output LOW voltage.
- $V_{OH}$: Output HIGH voltage.
- $V_{IL}$: Maximum input LOW voltage.
- $V_{IH}$: Minimum input HIGH voltage.

---

## 3. Derivation of Switching Threshold Voltage

### 3.1 Current Balance Equation

At the switching threshold:

$$
V_{in}=V_{out}=V_M
$$

The current balance equation is:

$$
\boxed{I_{dsP}+I_{dsN}=0}
$$

**Sign convention:**

- PMOS quantities ($k_p,V_{tp},V_{dsatp}$) are negative.
- NMOS quantities ($k_n,V_{tn},V_{dsatn}$) are positive.

### 3.2 General Current Equation

$$
I_{ds}=k\left[(V_{gs}-V_t)V_{dsat}
-\frac{V_{dsat}^2}{2}\right]
$$

**PMOS Current:**

$$
V_{gsP}=V_M-V_{DD}
$$

$$
I_{dsP}=k_p\left[
(V_M-V_{DD}-V_{tp})V_{dsatp}
-\frac{V_{dsatp}^2}{2}
\right]
$$

**NMOS Current:**

$$
V_{gsN}=V_M
$$

$$
I_{dsN}=k_n\left[
(V_M-V_{tn})V_{dsatn}
-\frac{V_{dsatn}^2}{2}
\right]
$$

### 3.3 Step-by-Step Derivation

**Step 1: Substitute both currents into the current balance equation.**

$$
\begin{aligned}
&k_p\left[(V_M-V_{DD}-V_{tp})V_{dsatp}
-\frac{V_{dsatp}^2}{2}\right]\\
&+k_n\left[(V_M-V_{tn})V_{dsatn}
-\frac{V_{dsatn}^2}{2}\right]=0
\end{aligned}
$$

**Step 2: Expand every term.**

$$
\begin{aligned}
&k_pV_MV_{dsatp}
-k_pV_{DD}V_{dsatp}
-k_pV_{tp}V_{dsatp}
-\frac{k_pV_{dsatp}^2}{2}\\
&+k_nV_MV_{dsatn}
-k_nV_{tn}V_{dsatn}
-\frac{k_nV_{dsatn}^2}{2}=0
\end{aligned}
$$

**Step 3: Take common factors.**

$$
\begin{aligned}
&k_pV_MV_{dsatp}
-k_pV_{dsatp}
\left[V_{DD}+V_{tp}+\frac{V_{dsatp}}{2}\right]\\
&+k_nV_MV_{dsatn}
-k_nV_{dsatn}
\left[V_{tn}+\frac{V_{dsatn}}{2}\right]=0
\end{aligned}
$$

**Step 4: Rearrange the equation.**

$$
\begin{aligned}
V_M(&k_pV_{dsatp}+k_nV_{dsatn})\\
={}&k_pV_{dsatp}
\left[V_{DD}+V_{tp}+\frac{V_{dsatp}}{2}\right]\\
&+k_nV_{dsatn}
\left[V_{tn}+\frac{V_{dsatn}}{2}\right]
\end{aligned}
$$

**Step 5: Solve for switching threshold voltage.**

$$
\boxed{
V_M=
\frac{
k_pV_{dsatp}\left[V_{DD}+V_{tp}+\dfrac{V_{dsatp}}{2}\right]
+k_nV_{dsatn}\left[V_{tn}+\dfrac{V_{dsatn}}{2}\right]
}{
k_pV_{dsatp}+k_nV_{dsatn}
}
}
$$

**Step 6: Divide numerator and denominator by $k_nV_{dsatn}$.**

$$
V_M=
\frac{
\dfrac{k_pV_{dsatp}}{k_nV_{dsatn}}
\left[V_{DD}+V_{tp}+\dfrac{V_{dsatp}}{2}\right]
+\left[V_{tn}+\dfrac{V_{dsatn}}{2}\right]
}{
\dfrac{k_pV_{dsatp}}{k_nV_{dsatn}}+1
}
$$

**Step 7: Define the strength ratio.**

$$
\boxed{
R=\frac{k_pV_{dsatp}}{k_nV_{dsatn}}
}
$$

Since the PMOS parameters $k_p$ and $V_{dsatp}$ are both negative, $R$ is positive.

Therefore:

$$
\boxed{
V_M=
\frac{
R\left[V_{DD}+V_{tp}+\dfrac{V_{dsatp}}{2}\right]
+\left[V_{tn}+\dfrac{V_{dsatn}}{2}\right]
}{1+R}
}
$$

**Step 8: Approximation for large supply voltage.**

When $V_{DD}$ is large compared with the threshold and saturation voltage corrections:

$$
\boxed{V_M\approx\frac{RV_{DD}}{1+R}}
$$

**Step 9: Express the gain factors in terms of transistor dimensions.**

$$
k=k'\left(\frac WL\right)
$$

$$
\boxed{
R=
\frac{
(W_p/L_p)k'_pV_{dsatp}
}{
(W_n/L_n)k'_nV_{dsatn}
}
}
$$

Hence:

$$
\boxed{
V_M\approx
\frac{
\left[
\dfrac{(W_p/L_p)k'_pV_{dsatp}}
{(W_n/L_n)k'_nV_{dsatn}}
\right]V_{DD}
}{
1+
\dfrac{(W_p/L_p)k'_pV_{dsatp}}
{(W_n/L_n)k'_nV_{dsatn}}
}
}
$$

### 3.4 Finding W/L from a Required Switching Threshold

Starting from:

$$
I_{dsP}=-I_{dsN}
$$

The factored current equation is:

$$
\begin{aligned}
&k_nV_{dsatn}
\left[(V_M-V_{tn})-\frac{V_{dsatn}}{2}\right]\\
={}&-k_pV_{dsatp}
\left[(V_M-V_{DD}-V_{tp})-\frac{V_{dsatp}}{2}\right]
\end{aligned}
$$

Taking the negative sign inside the bracket:

$$
\begin{aligned}
&k_nV_{dsatn}
\left[(V_M-V_{tn})-\frac{V_{dsatn}}{2}\right]\\
={}&k_pV_{dsatp}
\left[(-V_M+V_{DD}+V_{tp})+\frac{V_{dsatp}}{2}\right]
\end{aligned}
$$

Separating the gain terms:

$$
\frac{k_nV_{dsatn}}{k_pV_{dsatp}}
=
\frac{
(-V_M+V_{DD}+V_{tp})+\dfrac{V_{dsatp}}{2}
}{
(V_M-V_{tn})-\dfrac{V_{dsatn}}{2}
}
$$

Taking the reciprocal:

$$
\frac{k_pV_{dsatp}}{k_nV_{dsatn}}
=
\frac{
(V_M-V_{tn})-\dfrac{V_{dsatn}}{2}
}{
(-V_M+V_{DD}+V_{tp})+\dfrac{V_{dsatp}}{2}
}
$$

Substituting the gain factors:

$$
\boxed{
\frac{W_p/L_p}{W_n/L_n}
=
\frac{
k'_nV_{dsatn}
\left[(V_M-V_{tn})-\dfrac{V_{dsatn}}{2}\right]
}{
k'_pV_{dsatp}
\left[(-V_M+V_{DD}+V_{tp})+\dfrac{V_{dsatp}}{2}\right]
}
}
$$

This equation is used to calculate the PMOS-to-NMOS aspect ratio for a required switching threshold.

---

## 4. Lab Work – CMOS Inverter Characterization

### 4.1 Circuit and Simulation Setup

DC and transient characterization of a static CMOS inverter implemented using the SkyWater 130nm (`sky130A`) Process Design Kit (PDK) and simulated in `ngspice`.

| Parameter | Specification |
|---|---|
| PDK | SkyWater `sky130A` |
| NMOS Model | `sky130_fd_pr__nfet_01v8` |
| PMOS Model | `sky130_fd_pr__pfet_01v8` |
| Simulator | `ngspice` |
| Supply Voltage ($V_{DD}$) | 1.8 V |
| Channel Length ($L_n=L_p$) | 0.15 µm |
| Load Capacitance ($C_{load}$) | 50 fF |
| Analysis | DC and Transient |

### 4.2 PMOS Width Variation

The PMOS width is varied across five simulation runs.

| Run | NMOS W/L (µm) | PMOS W/L (µm) |
|:---:|:---:|:---:|
| 1 | 0.84 / 0.15 | 0.84 / 0.15 |
| 2 | 0.36 / 0.15 | 0.72 / 0.15 |
| 3 | 0.36 / 0.15 | 1.08 / 0.15 |
| 4 | 0.36 / 0.15 | 1.44 / 0.15 |
| 5 | 0.36 / 0.15 | 1.80 / 0.15 |

**Note:** Run 1 uses different NMOS dimensions from Runs 2–5. Therefore, Run 1 is a separate sizing reference; Runs 2–5 provide the controlled PMOS-width comparison.

### 4.3 Simulation Netlist

**VTC simulation script:** [View `day3_inv_vtc.spice`](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/design/day3_inv_vtc.spice)



### 4.4 Voltage Transfer Characteristics (VTC)

VTC analysis is performed using a DC sweep of the input voltage from 0 V to 1.8 V.

The output voltage is recorded for every input voltage to obtain the inverter transfer curve.

**VTC Waveforms**

| Run | PMOS Width | VTC Image |
|:---:|:---:|---|
| 1 | 0.84 µm | ![VTC 1](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/vtc-1.png) |
| 2 | 0.72 µm | ![VTC 2](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/vtc-2.png) |
| 3 | 1.08 µm | ![VTC 3](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/vtc-3.png) |
| 4 | 1.44 µm | ![VTC 4](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/vtc-4.png) |
| 5 | 1.80 µm | ![VTC 5](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/vtc-5.png) |

### 4.5 Transient Analysis

Transient analysis is performed by applying a pulse input and observing the inverted output response.

The output rise time is measured from 10% to 90% of the output swing. The output fall time is measured from 90% to 10% of the output swing.

$$
t_r=t_{90\%}-t_{10\%}
$$

$$
t_f=t_{10\%,fall}-t_{90\%,fall}
$$

**Simulation Netlist**

**Transient simulation script:** [View `day3_inv_trans.spice`](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/design/day3_inv_trans.spice)

**Transient Waveforms**

| Run | Transient Waveform |
|:---:|---|
| 1 | ![Transient 1](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/trans-1.png) |
| 2 | ![Transient 2](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/trans-2.png) |
| 3 | ![Transient 3](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/trans-3.png) |
| 4 | ![Transient 4](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/trans-4.png) |
| 5 | ![Transient 5](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%203/images/trans-5.png) |

### 4.6 Characterization Results

The logic-level points $V_{IL}$ and $V_{IH}$ are extracted using the unity-gain knee convention. The switching threshold $V_M$ is measured separately at the point where $V_{in}=V_{out}$:

$$
\frac{dV_{out}}{dV_{in}}=-1
$$

| Run | NMOS W/L (µm) | PMOS W/L (µm) | Rise time $t_r$ (ns) | Fall time $t_f$ (ns) | $V_M$ (V) | $V_{OL}$ (V) | $V_{OH}$ (V) | $V_{IL}$ (V) | $V_{IH}$ (V) | $NM_L$ (V) | $NM_H$ (V) |
|:---:|:---:|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.84 / 0.15 | 0.84 / 0.15 | 0.335 | 0.142 | 0.84 | 0.05 | 1.75 | 0.69 | 1.07 | 0.64 | 0.68 |
| 2 | 0.36 / 0.15 | 0.72 / 0.15 | 0.268 | 0.282 | 0.86 | 0.06 | 1.74 | 0.73 | 1.04 | 0.67 | 0.70 |
| 3 | 0.36 / 0.15 | 1.08 / 0.15 | 0.263 | 0.288 | 0.90 | 0.07 | 1.73 | 0.78 | 1.00 | 0.71 | 0.73 |
| 4 | 0.36 / 0.15 | 1.44 / 0.15 | 0.203 | 0.286 | 0.89 | 0.08 | 1.72 | 0.79 | 0.94 | 0.71 | 0.78 |
| 5 | 0.36 / 0.15 | 1.80 / 0.15 | 0.161 | 0.136 | 0.90 | 0.08 | 1.72 | 0.78 | 0.94 | 0.70 | 0.78 |

### 4.7 Key Observations

**1. Switching Threshold Voltage**

As PMOS width increases from 0.72 µm to 1.80 µm, the switching threshold generally shifts towards a higher voltage.

The switching threshold reaches approximately 0.90 V in Runs 3 and 5.

**2. Rise Time**

Rise time decreases from 0.268 ns to 0.161 ns across Runs 2–5.

This indicates improved output charging capability with increased PMOS width.

**3. Fall Time**

Fall time depends mainly on NMOS drive strength and output capacitance. The observed values should be interpreted alongside parasitic capacitance and the simulation setup.

**4. Noise Margin**

The measured noise margins remain within:

$$
0.64V\leq NM_L\leq0.71V
$$

$$
0.68V\leq NM_H\leq0.78V
$$

The inverter maintains substantial noise margins across the tested configurations.

**5. Transistor Sizing**

PMOS sizing affects the balance between pull-up and pull-down networks. Appropriate sizing helps achieve the required switching threshold and timing performance.




### 5. Conclusion

The static and dynamic characteristics of a CMOS inverter were investigated using the SKY130A PDK and ngspice simulator.

The PMOS transistor width was varied across five simulation configurations to study its influence on switching threshold voltage, Voltage Transfer Characteristics, rise time, and fall time.

The results demonstrate the relationship between transistor sizing, pull-up strength, switching behaviour, and inverter timing performance.

----
