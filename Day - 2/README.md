# CMOS Circuit Design - Short-Channel Effects and CMOS Voltage Transfer Characteristics

## Contents

1. [Introduction](#1-introduction)
2. [Short-Channel MOSFETs](#2-short-channel-mosfets)
3. [Velocity Saturation](#3-velocity-saturation)
4. [Drain Current Derivation](#4-drain-current-derivation)
5. [Lab 1: Long-Channel vs Short-Channel NMOS](#5-lab-1-long-channel-vs-short-channel-nmos)
6. [CMOS Voltage Transfer Characteristic (VTC)](#6-cmos-voltage-transfer-characteristic-vtc)
7. [Lab 2: Long-Channel vs Short-Channel CMOS Inverter](#7-lab-2-long-channel-vs-short-channel-cmos-inverter)
8. [Conclusion](#8-conclusion)

---

# 1. Introduction

This repo studies the electrical characteristics of MOSFETs and CMOS inverters using the SKY130 Process Design Kit (PDK) and ngspice simulation.

The main objective is to understand how reducing the MOSFET channel length affects drain current, carrier velocity, saturation behaviour and the voltage transfer characteristics of a CMOS inverter.

The repo is divided into two major parts.

### Part 1 – NMOS Characteristics

- Understand the differences between long-channel and short-channel MOSFETs.
- Study velocity saturation and other short-channel effects.
- Derive the drain-current equations for long-channel and short-channel devices.
- Compare the \(I_D\)-\(V_{DS}\) and \(I_D\)-\(V_{GS}\) characteristics.

### Part 2 – CMOS Inverter Characteristics

- Understand the operation of a CMOS inverter.
- Derive the relationship between NMOS and PMOS terminal voltages and currents.
- Construct the CMOS voltage transfer characteristic.
- Compare the VTC of long-channel and short-channel CMOS inverters.
- Analyse switching threshold, voltage gain and noise margins.

## 1.1 Tools and Technology

| Parameter | Description |
|---|---|
| Simulation tool | ngspice |
| Technology | SKY130 |
| NMOS model | `sky130_fd_pr__nfet_01v8` |
| PMOS model | `sky130_fd_pr__pfet_01v8` |
| Supply voltage | 1.8 V |
| Temperature | 27 °C |
| Analysis | DC simulation |

The simulation netlists use SKY130 transistor models to analyse device characteristics and compare long-channel and short-channel behaviour.

---

# 2. Short-Channel MOSFETs

## 2.1 What is a Short-Channel MOSFET?

A MOSFET consists of four terminals:

- Gate (G)
- Drain (D)
- Source (S)
- Body (B)

The channel length \(L\) is the distance between the source and drain regions underneath the gate.

When the channel length becomes sufficiently small, the electric field along the channel becomes strong, even at relatively low drain voltages.

This changes the relationship between drain voltage, carrier velocity and drain current.

A MOSFET whose channel length is sufficiently small for short-channel effects to become significant is called a **short-channel MOSFET**.

There is no universal channel-length boundary for all technologies. Whether a device behaves as a short-channel MOSFET depends on its geometry, supply voltage and fabrication process.

## 2.2 Long-Channel vs Short-Channel MOSFET

| Parameter | Long-Channel MOSFET | Short-Channel MOSFET |
|---|---|---|
| Channel length | Relatively large | Relatively small |
| Electric field | Lower | Higher |
| Carrier velocity | Approximately proportional to electric field at moderate fields | Can reach velocity saturation |
| Drain current | Approximately follows square-law behaviour in saturation | Can approach linear dependence on gate overdrive |
| Saturation voltage | Approximately \(V_{GS}-V_T\) | Can be lower due to velocity saturation |
| Short-channel effects | Less significant | More significant |

## 2.3 Important Short-Channel Effects

### 1. Velocity Saturation

At high electric fields, carrier velocity approaches a maximum value called saturation velocity.

As a result, drain current no longer follows the ideal long-channel square-law relationship.

### 2. Drain-Induced Barrier Lowering (DIBL)

When drain voltage increases, the drain electric field can reduce the potential barrier near the source.

This makes it easier for carriers to enter the channel and effectively reduces the threshold voltage.

### 3. Threshold Voltage Roll-Off

As channel length decreases, the source and drain depletion regions occupy a larger fraction of the channel.

This can reduce the threshold voltage required to form an inversion channel.

### 4. Mobility Degradation

A strong vertical electric field pushes carriers closer to the semiconductor-oxide interface.

Increased surface scattering reduces effective carrier mobility.

### 5. Channel-Length Modulation

When a MOSFET enters saturation, the pinch-off region expands as drain voltage increases.

The effective channel length decreases slightly, causing drain current to increase instead of remaining perfectly constant.

---

# 3. Velocity Saturation

## 3.1 What is Velocity Saturation?

![Velocity Saturation](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/voltage%20saturation.png)

Velocity saturation is a short-channel effect in which the velocity of charge carriers approaches a maximum value even when the electric field continues to increase.

For an NMOS transistor, electrons move through the channel from source to drain.

At low electric fields, carrier drift velocity is approximately proportional to the electric field.

At high electric fields, carrier scattering becomes more significant. Consequently, carrier velocity approaches a limiting value called the **saturation velocity**.

### Low Electric Field

The carrier velocity is approximately:

$$
v = \mu_n E
$$

### High Electric Field

The carrier velocity approaches saturation:

$$
v \rightarrow v_{sat}
$$

Where:

- \(v\) = Electron drift velocity
- \(\mu_n\) = Electron mobility
- \(E\) = Electric field
- \(v_{sat}\) = Saturation velocity

A commonly used approximate value for silicon saturation velocity is:

$$
v_{sat} \approx 10^5 \text{ m/s}
$$

The actual value depends on semiconductor material, temperature and process conditions.

## 3.2 Critical Electric Field

The critical electric field is the field at which carrier velocity begins to deviate significantly from its low-field linear relationship.

For the simplified model used in this derivation:

$$
\boxed{E_c = \frac{2v_{sat}}{\mu_n}}
$$

This relation is used to match the low-field velocity at \(E=E_c\) to the approximate saturation velocity.

## 3.3 Carrier Velocity Model

A simplified velocity interpolation model is:

$$
v = \frac{\mu_n E}{1+E/E_c}
$$

For high-field analysis, the velocity can be approximated by:

$$
v \approx v_{sat}
$$

At the critical field:

$$
v(E_c) = \frac{\mu_n E_c}{1+E_c/E_c}
$$

$$
v(E_c) = \frac{\mu_n E_c}{2}
$$

Using the matching condition:

$$
v(E_c)=v_{sat}
$$

Therefore:

$$
v_{sat}=\frac{\mu_n E_c}{2}
$$

Rearranging:

$$
\boxed{E_c=\frac{2v_{sat}}{\mu_n}}
$$

**Note:** This is a simplified engineering model used for analytical derivation. The rational velocity expression is an interpolation model; it is not an exact high-field transport law for a real MOSFET. The SKY130 compact models use more detailed transport equations.

## 3.4 Why Does Channel Length Matter?

The average electric field along the channel can be approximated as:

$$
E \approx \frac{V_{DS}}{L}
$$

The drain voltage required to reach the critical electric field is therefore:

$$
\boxed{V_{DS,critical}=E_cL}
$$

Consider an illustrative critical electric field:

$$
E_c=1.5\text{ V}/\mu\text{m}
$$

| Channel length | Critical drain voltage |
|---|---:|
| 2 µm | 3 V |
| 0.15 µm | 0.225 V |

For a long-channel device, a larger drain voltage is required to reach the critical field.

For a short-channel device, the critical field can be reached at a much lower drain voltage.

Therefore, velocity saturation becomes important much earlier in short-channel devices.

## 3.5 Operating Regions

For the simplified models used in this project:

### Long-Channel MOSFET

1. Cut-off region
2. Linear region
3. Saturation region

### Short-Channel MOSFET with Velocity Saturation

1. Cut-off region
2. Linear region
3. Velocity-saturation region
4. High-field saturation region

The exact transition between regions depends on the transistor model and operating conditions.

---

# 4. Drain Current Derivation

## 4.1 MOSFET Channel Charge

Consider an NMOS transistor with:

- Gate-to-source voltage: \(V_{GS}\)
- Drain-to-source voltage: \(V_{DS}\)
- Threshold voltage: \(V_{TN}\)
- Channel length: \(L\)
- Channel width: \(W\)
- Oxide capacitance per unit area: \(C_{ox}\)

The gate overdrive voltage is:

$$
\boxed{V_{GT}=V_{GS}-V_{TN}}
$$

For an inversion channel, the charge per unit area at a position \(x\) is approximated by:

$$
Q_i(x)=-C_{ox}[V_{GT}-V(x)]
$$

The negative sign represents the negative charge of electrons.

For drain-current magnitude, we use:

$$
|Q_i(x)|=C_{ox}[V_{GT}-V(x)]
$$

The channel potential varies from source to drain:

$$
V(0)=0
$$

$$
V(L)=V_{DS}
$$

The drain-current magnitude is:

$$
I_D=W|Q_i(x)|v(x)
$$

Therefore:

$$
\boxed{
I_D=WC_{ox}[V_{GT}-V(x)]v(x)
}
$$

This is the starting point for the drain-current derivations.

## 4.2 Long-Channel MOSFET – Linear Region

For a long-channel MOSFET operating at a sufficiently low electric field:

$$
v(x)=\mu_n E(x)
$$

The electric field along the channel is:

$$
E(x)=\frac{dV(x)}{dx}
$$

Substituting into the drain-current equation:

$$
I_D=WC_{ox}[V_{GT}-V(x)]
\mu_n\frac{dV}{dx}
$$

Rearranging:

$$
I_Ddx = \mu_n C_{ox}W[V_{GT}-V]dV
$$

Integrating from source to drain:

$$
I_D\int_0^L dx =
\mu_n C_{ox}W
\int_0^{V_{DS}}(V_{GT}-V)dV
$$

Evaluating the integrals:

$$
I_DL=
\mu_n C_{ox}W
\left[
V_{GT}V_{DS}
-\frac{V_{DS}^2}{2}
\right]
$$

Therefore:

$$
\boxed{
I_D=
\mu_n C_{ox}\frac{W}{L}
\left[
(V_{GS}-V_{TN})V_{DS}
-\frac{V_{DS}^2}{2}
\right]
}
$$

Define the transconductance parameter:

$$
\boxed{
k_n=\mu_n C_{ox}\frac{W}{L}
}
$$

Hence:

$$
\boxed{
I_D=k_n
\left[
V_{GT}V_{DS}
-\frac{V_{DS}^2}{2}
\right]
}
$$

This is the long-channel linear-region drain-current equation, assuming \(V_{GS}>V_{TN}\) and \(V_{DS}<V_{GT}\).

## 4.3 Long-Channel MOSFET – Saturation Region

The long-channel MOSFET enters saturation when the channel is pinched off near the drain.

The ideal saturation condition is:

$$
V_{DS} = V_{GT}
$$

Substituting this condition into the linear-region equation:

$$
I_{Dsat} =
k_n
\left[
V_{GT}^2-\frac{V_{GT}^2}{2}
\right]
$$

Therefore:

$$
\boxed{
I_{Dsat}=\frac{k_n}{2}V_{GT}^2
}
$$

Or:

$$
\boxed{
I_{Dsat} =
\frac{1}{2}\mu_n C_{ox}\frac{W}{L}
(V_{GS}-V_{TN})^2
}
$$

This shows that the ideal long-channel saturation current follows a square-law relationship with gate overdrive voltage.

### Including Channel-Length Modulation

In a real MOSFET, drain current can increase slightly after saturation.

A simple correction is:

$$
\boxed{
I_D=
\frac{k_n}{2}V_{GT}^2(1+\lambda V_{DS})
}
$$

Where \(\lambda\) is the channel-length modulation parameter.

## 4.4 Short-Channel MOSFET – Drain Current Before Velocity Saturation

For the simplified short-channel model, use the velocity relationship:

$$
v(x)=
\frac{\mu_n E(x)}
{1+E(x)/E_c}
$$

The drain-current equation becomes:

$$
I_D=
WC_{ox}(V_{GT}-V)
\frac{\mu_n E}{1+E/E_c}
$$

Since:

$$
E=\frac{dV}{dx}
$$

Substituting:

$$
I_D=
WC_{ox}(V_{GT}-V)
\frac{\mu_n(dV/dx)}
{1+(1/E_c)(dV/dx)}
$$

Multiplying both sides by the denominator:

$$
I_D\left[1+\frac{1}{E_c}\frac{dV}{dx}\right] =
\mu_n WC_{ox}(V_{GT}-V)\frac{dV}{dx}
$$

Multiplying by \(dx\):

$$
I_Ddx+\frac{I_D}{E_c}dV =
\mu_n WC_{ox}(V_{GT}-V)dV
$$

Integrating over the channel:

$$
I_D\int_0^L dx+
\frac{I_D}{E_c}\int_0^{V_{DS}}dV =
\mu_n WC_{ox}
\int_0^{V_{DS}}(V_{GT}-V)dV
$$

Evaluating:

$$
I_DL+\frac{I_DV_{DS}}{E_c} =
\mu_n WC_{ox}
\left[
V_{GT}V_{DS}-\frac{V_{DS}^2}{2}
\right]
$$

Taking \(I_D\) common:

$$
I_D\left(L+\frac{V_{DS}}{E_c}\right) =
\mu_n WC_{ox}
\left[
V_{GT}V_{DS}-\frac{V_{DS}^2}{2}
\right]
$$

Therefore:

$$
\boxed{
I_D =
\frac{
\mu_n WC_{ox}
\left[
V_{GT}V_{DS}-V_{DS}^2/2
\right]
}{
L+V_{DS}/E_c
}
}
$$

Dividing the numerator and denominator by \(L\):

$$
\boxed{
I_D=
\frac{
k_n\left[
V_{GT}V_{DS}-V_{DS}^2/2
\right]
}{
1+V_{DS}/(E_cL)
}
}
$$

This expression describes the simplified current behaviour before the drain-end carrier velocity reaches its saturation condition.

## 4.5 Derivation of Velocity-Saturation Voltage

When the carrier velocity at the drain end reaches the saturation velocity:

$$
v(L)=v_{sat}
$$

The drain-end inversion charge magnitude is:

$$
|Q_i(L)|=C_{ox}(V_{GT}-V_{DSAT})
$$

The drain current at the onset of velocity saturation is:

$$
I_D=WC_{ox}(V_{GT}-V_{DSAT})v_{sat}
$$

Using the matching relation:

$$
v_{sat}=\frac{\mu_n E_c}{2}
$$

We obtain:

$$
I_D=
\frac{\mu_n WC_{ox}E_c}{2}
(V_{GT}-V_{DSAT})
$$

At the transition, this current must equal the pre-velocity-saturation current evaluated at \(V_{DS}=V_{DSAT}\):

$$
\frac{
\mu_n WC_{ox}
\left[
V_{GT}V_{DSAT}-V_{DSAT}^2/2
\right]
}{
L+V_{DSAT}/E_c
}=
\frac{\mu_n WC_{ox}E_c}{2}
(V_{GT}-V_{DSAT})
$$

Cancel the common factor \(\mu_n WC_{ox}\):

$$
\frac{
V_{GT}V_{DSAT}-V_{DSAT}^2/2
}{
L+V_{DSAT}/E_c
}=
\frac{E_c}{2}(V_{GT}-V_{DSAT})
$$

Multiplying both sides by the denominator and simplifying:

$$
2V_{GT}V_{DSAT}-V_{DSAT}^2=
(V_{GT}-V_{DSAT})(E_cL+V_{DSAT})
$$

Expanding the right-hand side:

$$
\begin{aligned}
2V_{GT}V_{DSAT}-V_{DSAT}^2={}&V_{GT}E_cL
-V_{DSAT}E_cL\\
&+V_{GT}V_{DSAT}
-V_{DSAT}^2
\end{aligned}
$$

Cancelling common terms:

$$
V_{GT}V_{DSAT}=
E_cLV_{GT}-E_cLV_{DSAT}
$$

Taking \(V_{DSAT}\) common:

$$
V_{DSAT}(V_{GT}+E_cL)=E_cLV_{GT}
$$

Therefore:

$$
\boxed{
V_{DSAT}=
\frac{E_cLV_{GT}}{E_cL+V_{GT}}
}
$$

This equation shows that the velocity-saturation voltage depends on channel length, critical electric field and gate overdrive voltage.

## 4.6 Short-Channel Saturation Current

At velocity saturation:

$$
I_{Dsat}=WC_{ox}(V_{GT}-V_{DSAT})v_{sat}
$$

Substituting:

$$
V_{DSAT}=
\frac{E_cLV_{GT}}{E_cL+V_{GT}}
$$

Then:

$$
V_{GT}-V_{DSAT} =
V_{GT}-
\frac{E_cLV_{GT}}{E_cL+V_{GT}}
$$

Taking the common denominator:

$$
V_{GT}-V_{DSAT}=
\frac{V_{GT}^2}{E_cL+V_{GT}}
$$

Therefore:

$$
\boxed{
I_{Dsat}=
WC_{ox}v_{sat}
\frac{V_{GT}^2}{E_cL+V_{GT}}
}
$$

### Long-Channel Limit

If:

$$
E_cL\gg V_{GT}
$$

Then:

$$
I_{Dsat}\approx
WC_{ox}v_{sat}
\frac{V_{GT}^2}{E_cL}
$$

Using:

$$
v_{sat}=\frac{\mu_n E_c}{2}
$$

We obtain:

$$
\boxed{
I_{Dsat}\approx
\frac{1}{2}\mu_n C_{ox}\frac{W}{L}V_{GT}^2
}
$$

This is the long-channel square-law result.

### Short-Channel Limit

If:

$$
E_cL\ll V_{GT}
$$

Then:

$$
\boxed{
I_{Dsat}\approx WC_{ox}v_{sat}V_{GT}
}
$$

The drain current is now approximately proportional to gate overdrive voltage instead of its square.

**Important observation:** The transition from square-law behaviour towards a nearly linear relationship is a key indication of velocity-saturation effects.

**Model limitation:** These equations are based on a simplified analytical model. The SKY130 compact transistor models include additional physical effects, so simulated results will not match these equations perfectly.

---

# 5. Lab 1: Long-Channel vs Short-Channel NMOS

## 5.1 Simulation Objective

The objective of this experiment is to compare the drain-current characteristics of long-channel and short-channel NMOS transistors.

The following characteristics are studied:

1. Drain current versus drain-to-source voltage (\(I_D\)-\(V_{DS}\)).
2. Drain current versus gate-to-source voltage (\(I_D\)-\(V_{GS}\)).

The comparison helps identify the effect of channel length on drain current and saturation behaviour.

### Simulation Setup

| Parameter | Value |
|---|---|
| NMOS model | `sky130_fd_pr__nfet_01v8` |
| Process corner | TT |
| Temperature | 27 °C |
| Long-channel length | 2 µm |
| Short-channel length | 0.15 µm |
| Long-channel width | 5 µm |
| Short-channel width | 0.39 µm |

The width-to-length ratios are:

$$
(W/L)_{long}=\frac{5}{2}=2.5
$$

$$
(W/L)_{short}=\frac{0.39}{0.15}=2.6
$$

The W/L ratios are approximately equal so that the effect of channel length can be studied while keeping the device dimensions comparable.

## 5.2 \(I_D\) vs \(V_{DS}\) Characteristics

**Long-Channel and Short-Channel NMOS netlist**

| ![Long-channel NMOS VDS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long%20-netlist%20vds.png) | ![Short-channel NMOS VDS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vds-netlist.png) |
|:--:|:--:|

**Long-Channel and Short-Channel NMOS \(I_D\)-\(V_{DS}\) Plot**

| ![Long-channel NMOS VDS plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long-vds.png) | ![Short-channel NMOS VDS plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vds.png) |
|:--:|:--:|

### Observation

The \(I_D\)-\(V_{DS}\) graph shows how drain current changes with drain-to-source voltage for different gate-to-source voltages.

For both devices:

- At low \(V_{DS}\), the MOSFET operates in the linear region.
- As \(V_{DS}\) increases, the drain current increases.
- At higher \(V_{DS}\), the device approaches saturation.

For the short-channel device, velocity saturation can occur at a lower drain voltage.

The short-channel device therefore reaches its high-field operating region earlier than the long-channel device.

## 5.3 \(I_D\) vs \(V_{GS}\) Characteristics

For this experiment:

$$
V_{DS}=1.8\text{ V}
$$

**Long-Channel and Short-Channel NMOS netlist**

| ![Long-channel NMOS VGS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long-vgs-netlist.png) | ![Short-channel NMOS VGS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vgs-netlist.png) |
|:--:|:--:|

**Long-Channel and Short-Channel NMOS \(I_D\)-\(V_{GS}\) Plot**

| ![Long-channel NMOS VGS plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long-vgs.png) | ![Short-channel NMOS VGS plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vgs.png) |
|:--:|:--:|

### Simulation Results

| \(V_{GS}\) | Long-Channel \(I_D\) | Short-Channel \(I_D\) |
|---|---:|---:|
| 0.9 V | 38.3 µA | 23.8 µA |
| 1.2 V | 120.1 µA | 78.7 µA |
| 1.5 V | 237.2 µA | 138.4 µA |
| 1.8 V | 380.7 µA | 197.8 µA |
| Extracted \(V_T\) | ≈ 0.55 V | ≈ 0.61 V |

### Analysis

#### Long-Channel Device

The drain current increases more rapidly as \(V_{GS}\) increases.

The successive current increments are approximately:

- 81.8 µA
- 117.1 µA
- 143.5 µA

The increasing current increments are consistent with the square-law trend of a long-channel MOSFET in saturation.

#### Short-Channel Device

The successive current increments are approximately:

- 54.9 µA
- 59.7 µA
- 59.1 µA

These increments are relatively constant.

This indicates that the drain current is approaching a linear relationship with gate overdrive voltage, which is consistent with velocity-saturation behaviour.

At \(V_{GS}=1.8\text{ V}\):

$$
I_{D,long}=380.7\ \mu\text{A}
$$

$$
I_{D,short}=197.8\ \mu\text{A}
$$

The short-channel device produces a lower drain current in this simulation.

The extracted threshold voltages also differ. This can be influenced by short-channel effects and the threshold-extraction method.

## 5.4 Overall Comparison

| Parameter | Long Channel | Short Channel |
|---|---|---|
| Channel length | 2 µm | 0.15 µm |
| W/L ratio | 2.5 | 2.6 |
| Drain-current trend | Approximately square law | Approaches linear behaviour |
| Velocity saturation | Less significant | More significant |
| Saturation behaviour | Occurs at higher \(V_{DS}\) in the simplified comparison | Can occur at lower \(V_{DS}\) |
| Current at \(V_{GS}=1.8\text{ V}\) | 380.7 µA | 197.8 µA |

The simulations demonstrate that reducing channel length changes the drain-current characteristics. In particular, the short-channel device shows a more nearly linear \(I_D\)-\(V_{GS}\) relationship due to velocity-saturation effects.

---

# 6. CMOS Voltage Transfer Characteristic (VTC)

## 6.1 What is a CMOS Inverter?

A CMOS inverter consists of two MOSFETs:

- PMOS transistor connected between \(V_{DD}\) and the output.
- NMOS transistor connected between the output and ground.

Both transistor gates are connected to the input.

The output is taken from the common drain connection.

The inverter produces the opposite logic level of its input.

### CMOS Inverter Operation

#### Case 1: Input LOW

When:

$$
V_{in}=0
$$

- NMOS is OFF.
- PMOS is ON.
- The output is pulled towards \(V_{DD}\).

Therefore:

$$
V_{out}\approx V_{DD}
$$

#### Case 2: Input HIGH

When:

$$
V_{in}=V_{DD}
$$

- NMOS is ON.
- PMOS is OFF.
- The output is pulled towards ground.

Therefore:

$$
V_{out}\approx 0
$$

#### Circuit Design

![CMOS Inverter Circuit](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/cmos-vtc.png)

## 6.2 What is Voltage Transfer Characteristic?

The Voltage Transfer Characteristic (VTC) is a graph that shows how the output voltage changes with respect to the input voltage.

$$
\boxed{V_{out}=f(V_{in})}
$$

The VTC helps us understand:

- Switching threshold.
- Logic HIGH and LOW output levels.
- Noise margins.
- Voltage gain.
- Switching behaviour.

### Step 0 – Define the Terminal Voltages

![Step 0 - Define the Terminal Voltages](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%20%200.png)

Consider a CMOS inverter with:

- NMOS source connected to ground (\(V_{SS}=0\)).
- PMOS source connected to the supply voltage (\(V_{DD}\)).
- Both gates connected to the input voltage (\(V_{in}\)).
- Both drains connected to the output voltage (\(V_{out}\)).

**NMOS terminal voltages:**

$$
V_{GSN}=V_{in}-V_{SS}=V_{in}
$$

$$
V_{DSN}=V_{out}-V_{SS}=V_{out}
$$

**PMOS terminal voltages:**

$$
V_{GSP}=V_{in}-V_{DD}
$$

$$
V_{DSP}=V_{out}-V_{DD}
$$

### Step 1 – Convert the PMOS Gate Voltage

![Step 1 - Convert the PMOS Gate Voltage](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%201.png)

The PMOS gate-to-source voltage is negative with respect to its source. To express it using the common input-voltage reference, rewrite it as:

$$
V_{SGP}=V_{DD}-V_{in}
$$

This conversion maps the PMOS gate-voltage reference to the common input voltage (\(V_{in}\)). It helps identify the PMOS output-characteristic curve corresponding to each input voltage.

### Step 2 – Convert the PMOS Drain Voltage

![Step 2 - Convert the PMOS Drain Voltage](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%202.png)

The PMOS drain-to-source voltage is also negative. Convert it into the source-to-drain voltage:

$$
V_{SDP}=V_{DD}-V_{out}
$$

This transformation expresses the PMOS drain-voltage reference in terms of the common output voltage (\(V_{out}\)).

### Step 3 – Obtain the NMOS Characteristics

![Step 3 - Obtain the NMOS Characteristics](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%203.png)

The NMOS source is connected to ground. Therefore, its gate and drain voltages are already expressed using the common input and output references:

$$
V_{GSN}=V_{in}
$$

$$
V_{DSN}=V_{out}
$$

Hence, the NMOS output characteristics can be used directly without any voltage-reference conversion.

### Step 4 – Combine the NMOS and PMOS Characteristics

![Step 4 - Combine the NMOS and PMOS Characteristics](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%204.png)

After converting the PMOS voltage references, both transistor characteristics can be compared using the same input and output voltage references.

For each fixed input voltage, the current flowing through the NMOS and PMOS must be equal in magnitude under DC conditions:

$$
I_{DN}=|I_{DP}|
$$

The intersection of the NMOS and PMOS output-characteristic curves gives the operating output voltage for that particular input voltage.

### Step 5 – Form the CMOS VTC

![Step 5 - Form the CMOS VTC](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/step%20-%205.png)

Repeat the intersection process for different input voltages and record the corresponding output voltage.

Plot the recorded values using:

- **X-axis:** Input voltage (\(V_{in}\))
- **Y-axis:** Output voltage (\(V_{out}\))

The resulting curve represents the CMOS inverter Voltage Transfer Characteristic (VTC).

### Typical Operating Conditions

| Input condition | NMOS | PMOS | Output |
|---|---|---|---|
| \(V_{in}=0\) | OFF | ON | Approximately \(V_{DD}\) |
| Input is low | OFF or weakly ON | ON | HIGH |
| Input near switching region | ON | ON | Rapidly changing |
| Input is high | ON | OFF or weakly ON | LOW |
| \(V_{in}=V_{DD}\) | ON | OFF | Approximately 0 V |

The exact operating region of each transistor depends on the input voltage, output voltage and device parameters.

### VTC Operating Regions

**Region 1 – Input LOW**

The PMOS is ON and the NMOS is OFF. The output remains close to \(V_{DD}\).

**Region 2 – Beginning of Transition**

The NMOS begins conducting while the PMOS remains ON. The output starts decreasing.

**Region 3 – Transition Region**

Both transistors conduct. A small change in input voltage can produce a large change in output voltage.

**Region 4 – End of Transition**

The NMOS becomes stronger and the PMOS becomes weaker. The output approaches ground.

**Region 5 – Input HIGH**

The NMOS is ON and the PMOS is OFF. The output remains close to ground.

## 6.9 Switching Threshold (\(V_M\))

The switching threshold is the input voltage at which the input and output voltages are equal.

$$
\boxed{V_{in}=V_{out}=V_M}
$$

At this operating point, both transistors are generally in saturation for a conventional CMOS inverter.

The DC current magnitudes are equal:

$$
I_{DSN}=|I_{DSP}|
$$

### Long-Channel Switching Threshold

For ideal long-channel devices, neglecting channel-length modulation, the NMOS saturation current is:

$$
I_{DSN}=
\frac{1}{2}k_n(V_M-V_{TN})^2
$$

For the PMOS:

$$
|I_{DSP}|=
\frac{1}{2}k_p
(V_{DD}-V_M-|V_{TP}|)^2
$$

Equating the currents:

$$
k_n(V_M-V_{TN})^2=
k_p(V_{DD}-V_M-|V_{TP}|)^2
$$

Taking square roots:

$$
\sqrt{k_n}(V_M-V_{TN})=
\sqrt{k_p}(V_{DD}-V_M-|V_{TP}|)
$$

Define:

$$
r=\sqrt{\frac{k_p}{k_n}}
$$

Then:

$$
V_M-V_{TN}=
r(V_{DD}-V_M-|V_{TP}|)
$$

Rearranging:

$$
V_M+rV_M=
V_{TN}+r(V_{DD}-|V_{TP}|)
$$

Therefore:

$$
\boxed{
V_M=
\frac{
V_{TN}+r(V_{DD}-|V_{TP}|)
}{
1+r
}
}
$$

This equation shows that the switching threshold depends on the relative strengths of the NMOS and PMOS transistors.

### Short-Channel Switching Threshold

For short-channel devices, the long-channel square-law equation is not generally suitable when velocity saturation is significant.

Using the simplified velocity-saturation current model:

$$
I_{Dsat}=
WC_{ox}v_{sat}
\frac{V_{GT}^2}{V_{GT}+E_cL}
$$

For the NMOS at the switching point:

$$
I_N=
W_nC_{ox,n}v_{sat,n}
\frac{(V_M-V_{TN})^2}{
(V_M-V_{TN})+E_{cn}L_n
}
$$

Define the positive PMOS gate overdrive:

$$
V_{OVP}=V_{DD}-V_M-|V_{TP}|
$$

Then:

$$
I_P=
W_pC_{ox,p}v_{sat,p}
\frac{V_{OVP}^2}{
V_{OVP}+E_{cp}L_p
}
$$

The switching threshold is obtained by solving:

$$
\boxed{I_N(V_M)=I_P(V_M)}
$$

This equation can be solved numerically using the device parameters or obtained directly from the simulated DC operating point.

The actual SKY130 compact models include additional physical effects, so the simulated switching threshold is the more complete result for this technology.

---

# 7. Lab 2: Long-Channel vs Short-Channel CMOS Inverter

## 7.1 Simulation Objective

The objective of this experiment is to compare the voltage transfer characteristics of long-channel and short-channel CMOS inverters.

### Simulation Setup

| Parameter | Long-Channel Inverter | Short-Channel Inverter |
|---|---:|---:|
| NMOS width | 5 µm | 0.84 µm |
| NMOS length | 2 µm | 0.15 µm |
| PMOS width | 5 µm | 0.84 µm |
| PMOS length | 2 µm | 0.15 µm |
| Supply voltage | 1.8 V | 1.8 V |
| Load capacitance | 50 fF | 50 fF |

The width-to-length ratios are:

For the long-channel inverter:

$$
(W/L)_N=\frac{5}{2}=2.5
$$

For the short-channel inverter:

$$
(W/L)_N=\frac{0.84}{0.15}=5.6
$$

The ratios are close between the two configurations, allowing a comparison of channel-length effects while keeping transistor sizing approximately proportional.

**Long-Channel and Short-Channel CMOS netlist**

| ![Long-channel CMOS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long-vtc-netlist.png) | ![Short-channel CMOS netlist](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vtc-netlist.png) |
|:--:|:--:|

**Long-Channel and Short-Channel CMOS \(V_{in}\)-\(V_{out}\) Plot**

| ![Long-channel CMOS VTC plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/long-vtc.png) | ![Short-channel CMOS VTC plot](https://github.com/Indhumuraliraj/CMOS-Fundamental/blob/main/Day%20-%202/images/short-vtc.png) |
|:--:|:--:|

## Observation: Long-Channel vs Short-Channel CMOS VTC

### Comparison Table

| Parameter | Long-Channel CMOS | Short-Channel CMOS |
|---|---:|---:|
| Channel length (\(L\)) | 2 µm | 0.15 µm |
| Switching Threshold (\(V_M\)) | 0.62 V | 0.84 V |
| Switching Behaviour | Sharp transition | Gradual transition |

### Key Observations

1. **Switching Threshold:** The long-channel CMOS inverter has a lower switching threshold of **0.62 V**, whereas the short-channel inverter has a higher switching threshold of **0.84 V**.

2. **Switching Behaviour:** The long-channel inverter exhibits a sharp transition from logic HIGH to logic LOW, whereas the short-channel inverter exhibits a more gradual transition.

The long-channel CMOS inverter switches more sharply and has a narrower transition region. In comparison, the short-channel inverter has a higher switching threshold and a wider transition region.

---

# 8. Conclusion

This project studied the behaviour of long-channel and short-channel MOSFETs and their effect on CMOS inverter characteristics using the SKY130 PDK and ngspice.

The NMOS simulations showed that long-channel devices approximately follow square-law drain-current behaviour in saturation. Short-channel devices showed a more nearly linear relationship between drain current and gate overdrive voltage because of velocity-saturation effects.

The drain-current derivation demonstrated how the carrier velocity model changes the saturation voltage and saturation current of a short-channel MOSFET.

The CMOS VTC derivation showed how NMOS and PMOS characteristics can be transformed onto a common voltage and current reference. By finding the intersections of the two sets of characteristics for different input voltages, the voltage transfer characteristic of the inverter can be obtained.

Finally, the inverter simulations showed that reducing channel length changes the switching threshold, voltage gain, transition region and noise margins.

**Overall, the experiments demonstrate that channel length has an important influence on MOSFET current characteristics and CMOS inverter performance. Understanding these effects is essential when analysing and designing CMOS circuits using modern semiconductor technologies.**

---
