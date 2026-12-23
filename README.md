# CMOS Fundamentals: Day 1

**NMOS structure, threshold voltage, body effect, linear and saturation regions**

## Contents

- [Introduction](#introduction)
1. [Circuit design and SPICE](#1-circuit-design-and-spice)
2. [NMOS structure](#2-nmos-structure)
3. [Threshold voltage](#3-threshold-voltage)
4. [Cut-off region](#4-cut-off-region)
5. [Body effect](#5-body-effect)
6. [Resistive operation](#6-resistive-operation)
7. [Linear region (drain current derivation)](#7-linear-region-drain-current-derivation)
8. [Pinch-off effect](#8-pinch-off-effect)
9. [Saturation region](#9-saturation-region)
10. [Channel length modulation](#10-channel-length-modulation)
11. [SPICE setup (Day 2 preview)](#11-spice-setup-day-2-preview)
12. [Formula sheet](#12-formula-sheet)
- [Conclusion](#conclusion)

---

## Introduction

Digital circuits such as gates and flip-flops are built from MOS transistors, so their speed depends on how each transistor conducts current. These notes study the **NMOS transistor**: its structure, how a channel forms, and how the drain current behaves in the **cut-off, linear (resistive) and saturation** regions. They also introduce **SPICE**, which uses these device models to simulate circuits.

```mermaid
flowchart LR
    A["Cut-off<br/>V_GS < V_T"] --> B["Linear / resistive<br/>V_DS < V_GS - V_T"]
    B --> C["Pinch-off<br/>V_DS = V_GS - V_T"]
    C --> D["Saturation<br/>V_DS > V_GS - V_T"]
```

---

## 1. Circuit design and SPICE

Circuit design means connecting logic blocks (AND, OR, flip-flops) in a particular way. These blocks are built from CMOS transistors.

### CMOS inverter

```text
              VDD
               |
           ||--+
     +----o||        PMOS
     |     ||--+
     |         |
Vin -+         +--------+---- Vout
     |         |        |
     |     ||--+       === CL
     +-----||        NMOS
           ||--+        |
               |       GND
              VSS
```

### From circuit to delay table

```mermaid
flowchart LR
    A["CMOS circuit"] --> B["SPICE simulation"]
    B --> C["Output waveform"]
    C --> D["Delay"]
    D --> E["Delay table"]
```

- SPICE simulation gives the waveforms from which circuit delay is measured.
- Changing the **W/L ratio** of the transistors changes the delay.

> **Note:** A Vout versus Vin curve (voltage transfer characteristic) shows switching behaviour. Delay is measured from a **transient** simulation, Vout versus time.

---

## 2. NMOS structure

**NMOS** = N-channel Metal Oxide Semiconductor. It has **four terminals**: Gate (G), Drain (D), Source (S) and Body (B).

### Symbol

```text
                 Drain
                   |
              ||---+
   Gate ------||<------- Body
              ||---+
                   |
                 Source
```

### Cross-section

```text
              S                G                D
              |          +-----+-----+          |
              |          | Poly-Si / |          |
              |          |Metal gate |          |
   +------+   |          +-----------+          |   +------+
   |      |   |          |Gate oxide |          |   |      |
   | SiO2 +---+----------+-----------+----------+---+ SiO2 |
   |      |     n+       |           |     n+       |      |
   +------+--------------+           +--------------+------+
   |                                                       |
   |                     P-substrate                       |
   |                                                       |
   +---------------------------+---------------------------+
                               |
                               B
```

| Part | Role |
|---|---|
| P-substrate | Base of the device (body) |
| Two SiO₂ isolation regions | Separate neighbouring devices |
| n+ diffusion regions | Heavily doped source and drain |
| Gate oxide | Insulates the gate from the channel |
| Poly-Si / metal gate | Control electrode |

---

## 3. Threshold voltage

### Initial condition: V_GS = 0

- Drain, source and body are all connected to ground.
- Body–source (B–S) and body–drain (B–D) form **p-n junctions** (n+ and p behave like diodes).
- Both junctions are **OFF**, so the source–drain resistance is very high.
- **No conduction** takes place.

### Applying a positive V_GS

```text
        S (GND)            G (+)            D (GND)
          |            + + + + + +             |
          |           ===============          |   <- gate
          |           ---------------          |   <- oxide
      [   n+   ]       -  -  -  -  -       [   n+   ]
       \        ·.....................·            /
        \_______   depletion region     ___________/

                        P-substrate
                             |
                          B (GND)
```

1. The positive gate **repels holes** (positive carriers) away from the surface.
2. Negative charge is left under the gate, forming a **depletion region**.
3. Increasing V_GS **widens** the depletion region.
4. At a high enough V_GS, **strong inversion** occurs: the surface of the p-substrate turns n-type.
5. Electrons from the heavily doped n+ source gather under the gate.
6. A **continuous n-channel** forms between source and drain.

```text
          n+        channel (electrons)        n+
       [______]●●●●●●●●●●●●●●●●●●●●●●●●●●●●●[______]
                       P-substrate
```

> **Threshold voltage (V_T)** is the value of V_GS at which strong inversion occurs.

```mermaid
flowchart TD
    A["V_GS = 0: no channel"] --> B["Small positive V_GS: holes repelled"]
    B --> C["Depletion region forms and widens"]
    C --> D["V_GS = V_T: strong inversion"]
    D --> E["n-channel connects source and drain"]
```

---

## 4. Cut-off region

**Condition:**

```math
V_{GS} < V_T \quad\Rightarrow\quad I_D \approx 0
```

- No continuous n-channel exists between source and drain.
- The B–S and B–D p-n junctions are OFF, so the source–drain resistance is very high.
- A positive V_GS below V_T only creates a depletion region.
- The transistor behaves as an **open switch**.

### Turning the transistor ON

Once V_GS exceeds V_T, a small V_DS drives current through the channel. Electrons move from source to drain, so **conventional current flows from drain to source**.

With V_DS = 0, the gate-to-channel voltage is **V_GS at every point** along the channel.

---

## 5. Body effect

Here a potential is applied to the body, making the source positive with respect to the body (V_SB > 0).

```text
                               G (+V_GS)
              S                    |                 D
              |             ===============          |
        +-----+---------[  n+  ]           [  n+  ]--+
        |                 \_______       _______/
      (+)              wider depletion region
     V_SB                      P-substrate
      (-)                           |
        |                           B
        +---------------------------+
```

- The source–body **depletion region gets wider**.
- Holes are pulled towards the more negative body terminal, away from the source junction.
- A **larger V_GS** is now needed to form the channel, so **V_T increases**.

| Condition | Threshold voltage |
|---|---|
| V_SB = 0 | V_T = V_T0 (at strong inversion) |
| V_SB > 0 | V_T = V_T0 + extra term due to body effect |

### SPICE model equation

```math
\boxed{V_T = V_{T0} + \gamma\left(\sqrt{\left|-2\phi_F + V_{SB}\right|} - \sqrt{\left|-2\phi_F\right|}\right)}
```

| Symbol | Meaning |
|---|---|
| V_T0 | Threshold voltage at V_SB = 0 (a process constant) |
| γ | Body effect coefficient |
| φ_F | Fermi potential |
| V_SB | Source-to-body voltage |

V_T is **not constant**: it changes with V_SB.

---

## 6. Resistive operation

**Condition:** V_GS > V_T with a small V_DS.

A higher V_GS puts more charge carriers in the channel, giving a larger conducting area between source and drain.

```math
Q_i \propto (V_{GS} - V_T)
```

**Example values:** V_GS = 1 V, V_DS = 0.05 V, V_T = 0.45 V.

```text
              S (GND)           G (+V_GS)          D (+V_DS)
                 |          ===============           |
              [  n+  ]●●●●●●●●●●●●●●●●●●●●●●●●●●●●●[  n+  ]
                      |<----------- L ----------->|
                      x = 0        V(x)         x = L
                      V = 0                     V = V_DS
                             P-substrate
                                  |
                                 GND
```

- **W** is the channel width and **L** is the channel length.
- The **effective channel length** is less than the drawn length because of the fabrication process.
- **V(x)** is the channel voltage at a point x. It rises from 0 at the source to V_DS at the drain, so there is a **voltage gradient** and the voltage is not constant.

### Charge at position x

```math
\text{Effective gate-to-channel voltage} = V_{GS} - V(x)
```

```math
Q_i(x) = -C_{ox}\left(\left[V_{GS} - V(x)\right] - V_T\right)
```

This comes from Q = CV. The negative sign shows that the carriers are electrons.

### Gate oxide capacitance (per unit area)

```math
C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}
```

```math
\varepsilon_{ox} = 3.97\,\varepsilon_0 \approx 3.5 \times 10^{-11}\ \text{F/m}
```

- ε_ox is the oxide permittivity (3.97 is the relative permittivity of SiO₂).
- t_ox is the oxide thickness, taken from the technology file.
- C_ox is a constant for a given process.

---

## 7. Linear region (drain current derivation)

### Two types of current

| Current | Cause |
|---|---|
| **Drift** | Potential difference |
| **Diffusion** | Difference in carrier concentration |

This first-order analysis uses **drift current**.

### Step 1: Current = velocity × charge × width

```math
I_D = -v_n(x)\, Q_i(x)\, W
```

### Step 2: Carrier velocity = mobility × electric field

```math
v_n(x) = -\mu_n E(x) = \mu_n \frac{dV}{dx}
```

### Step 3: Substitute

```math
I_D = \mu_n C_{ox} W \left[V_{GS} - V(x) - V_T\right] \frac{dV}{dx}
```

### Step 4: Separate variables and integrate

Limits: x goes from 0 to L, and V goes from 0 to V_DS.

```math
\int_0^L I_D\,dx = \mu_n C_{ox} W \int_0^{V_{DS}} \left(V_{GS} - V - V_T\right) dV
```

I_D is the same at every x, and V_GS and V_T are constants. V varies, so it stays inside the integral.

```math
I_D L = \mu_n C_{ox} W \left[(V_{GS} - V_T)V - \frac{V^2}{2}\right]_0^{V_{DS}}
```

### Step 5: Result (linear / triode region)

```math
\boxed{I_D = \mu_n C_{ox}\frac{W}{L}\left[(V_{GS} - V_T)V_{DS} - \frac{V_{DS}^2}{2}\right]}
```

Valid for V_DS < V_GS − V_T.

### Parameters

```math
k_n' = \mu_n C_{ox} \quad \text{(process transconductance)}
```

```math
k_n = k_n'\frac{W}{L} \quad \text{(gain factor)}
```

### Small V_DS approximation

When V_DS is very small, V_DS²/2 can be neglected:

```math
\boxed{I_D \approx k_n (V_{GS} - V_T)\, V_{DS}}
```

I_D is then a **linear function of V_DS**, and the transistor behaves like a resistor.

---

## 8. Pinch-off effect

At the drain end, the gate-to-channel voltage is **V_GS − V_DS**. As V_DS increases, this falls.

| Case | Drain-end condition | What happens |
|---|---|---|
| 1 | V_GS − V_DS > V_T | Channel exists all the way; charge carries current |
| 2 | V_GS − V_DS = V_T | Pinch-off begins at the drain |
| 3 | V_GS − V_DS < V_T | No channel near the drain |

**Example:** with V_GS = 1 V and V_T = 0.45 V, pinch-off begins at **V_DS = 0.55 V**.

The source side of the channel stays the same, while the drain side disappears.

```text
  Linear                  Onset of pinch-off        Saturation

  S      G      D         S      G      D           S      G      D
  n+ ███████████ n+       n+ ████▇▆▅▃▂▁  n+         n+ ████▇▅▃▁     n+
                                                              ^
                                                        pinch-off point
```

**Pinch-off condition:**

```math
V_{GS} - V_{DS} \le V_T
```

Current **still flows**, but it no longer increases linearly. The voltage across the conducting channel is fixed at V_GS − V_T, so extra V_DS has (to first order) no effect.

---

## 9. Saturation region

**Condition:**

```math
V_{GS} > V_T \quad\text{and}\quad V_{DS} \ge V_{GS} - V_T
```

The channel is pinched off near the drain, and I_D is controlled mainly by V_GS.

### Saturation current

Start from the linear equation:

```math
I_D = k_n\left[(V_{GS} - V_T)V_{DS} - \frac{V_{DS}^2}{2}\right]
```

Substitute V_DS = V_GS − V_T:

```math
I_D = k_n\left[(V_{GS} - V_T)^2 - \frac{(V_{GS} - V_T)^2}{2}\right]
```

```math
I_D = k_n (V_{GS} - V_T)^2\left(1 - \frac{1}{2}\right)
```

```math
\boxed{I_D = \frac{k_n'}{2}\frac{W}{L}(V_{GS} - V_T)^2}
```

### Output characteristic (I_D versus V_DS)

```text
  I_D
   |   linear :        saturation
   |          :  ______________________  higher V_GS
   |          : /
   |         /:
   |        / :______________________    lower V_GS
   |       /  /
   |      / /
   |     //
   |____/________________________________ V_DS
   |_____________________________________ V_GS < V_T (cut-off)
```

---

## 10. Channel length modulation

The equation above says the saturation current is constant. **In a real device it is not.**

```mermaid
flowchart LR
    A["V_DS increases"] --> B["Drain depletion region widens"]
    B --> C["Effective channel length decreases"]
    C --> D["I_D increases slightly"]
```

So I_D still depends a little on V_DS:

```math
\boxed{I_D = \frac{k_n'}{2}\frac{W}{L}(V_{GS} - V_T)^2\,(1 + \lambda V_{DS})}
```

λ is the channel length modulation coefficient.

> **Velocity saturation:** the square law predicts that I_D is inversely proportional to L. This holds reasonably for long channels, but breaks down for short channels, where carrier velocity saturates.

---

## 11. SPICE setup (Day 2 preview)

- SPICE is simulation software: an engine that uses predefined device models.
- Inputs (currents and voltages) produce **waveforms**.
- The waveforms are used to build **accurate delay tables**.

```mermaid
flowchart LR
    M["Model file (constant SPICE model parameters)"] --> S["SPICE software"]
    N["SPICE netlist"] --> S
    S --> W["Waveform"]
    W --> D["Delay table"]
```

**Next:** writing a SPICE netlist, starting from the NMOS symbol.

---

## 12. Formula sheet

| Region | Condition | Drain current |
|---|---|---|
| Cut-off | V_GS < V_T | ≈ 0 |
| Linear | V_GS > V_T, V_DS < V_GS − V_T | k_n [(V_GS − V_T)V_DS − V_DS²/2] |
| Saturation | V_GS > V_T, V_DS ≥ V_GS − V_T | (k_n/2)(V_GS − V_T)²(1 + λV_DS) |

### Key takeaways

- V_T is the gate voltage needed for strong inversion.
- A positive V_SB raises V_T.
- Small V_DS: the MOSFET acts like a voltage-controlled resistor.
- Large V_DS: the channel pinches off and the current nearly saturates.
- W/L is the designer's main control over current and delay.

---

## Conclusion

An NMOS transistor stays OFF until V_GS reaches the threshold voltage V_T, when strong inversion creates an n-channel. With a small V_DS it behaves like a voltage-controlled resistor. As V_DS reaches V_GS − V_T, the channel pinches off and the device enters saturation, where the current depends mainly on (V_GS − V_T)², with a slight rise due to channel length modulation. Body bias shifts V_T, and the W/L ratio sets the current strength and therefore the delay. These models are the basis for SPICE simulation, the next topic.
