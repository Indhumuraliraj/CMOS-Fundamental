# CMOS Circuit Design and SPICE Simulation using SKY130 Technology
## NMOS Transistor: Structure, Operating Regions, First-Order Analysis and SPICE Characterisation

> **Project focus:** Understand the physical operation of an NMOS transistor, derive its long-channel drain-current equations, and verify its $I_D$-versus-$V_{DS}$ characteristics using ngspice and the SKY130 Process Design Kit (PDK).

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Introduction to NMOS](#2-introduction-to-nmos)
   - [2.1 NMOS structure and four terminals](#21-nmos-structure-and-four-terminals)
   - [2.2 Threshold voltage and cut-off region](#22-threshold-voltage-and-cut-off-region)
   - [2.3 Body effect: two body-bias cases](#23-body-effect-two-body-bias-cases)
   - [2.4 Linear (triode/resistive) region](#24-linear-trioderesistive-region)
   - [2.5 First-order analysis and drain-current derivation](#25-first-order-analysis-and-drain-current-derivation)
   - [2.6 Saturation region and pinch-off](#26-saturation-region-and-pinch-off)
   - [2.7 Saturation drain-current derivation](#27-saturation-drain-current-derivation)
   - [2.8 Summary of operating regions](#28-summary-of-operating-regions)
3. [SPICE Simulation using SKY130](#3-spice-simulation-using-sky130)
   - [3.1 Why SPICE simulation is required](#31-why-spice-simulation-is-required)
   - [3.2 Tools and model files](#32-tools-and-model-files)
   - [3.3 SPICE netlist and command explanation](#33-spice-netlist-and-command-explanation)
   - [3.4 Running the simulation](#34-running-the-simulation)
   - [3.5 Understanding the ID–VDS graph](#35-understanding-the-idvds-graph)
   - [3.6 Long-channel and short-channel behaviour](#36-long-channel-and-short-channel-behaviour)
   - [3.7 Important SPICE commands](#37-important-spice-commands)
4. [Conclusion](#4-conclusion)
5. [References](#5-references)

---

# 1. Introduction

CMOS stands for **Complementary Metal-Oxide-Semiconductor**. It is the fundamental technology used to implement digital integrated circuits such as inverters, NAND gates, NOR gates, processors, memories and many other semiconductor systems.

A CMOS logic gate is constructed by connecting **NMOS and PMOS transistors** in a particular arrangement. The transistor dimensions, especially the width-to-length ratio ($W/L$), affect the current-driving capability, switching behaviour, power consumption and propagation delay of the circuit.

Before fabricating an integrated circuit, its electrical behaviour must be studied. Fabrication is expensive, so designers use circuit simulation to predict the behaviour of transistors and circuits.

**SPICE** means *Simulation Program with Integrated Circuit Emphasis*. It is used to simulate circuit voltages, currents, operating points, transient waveforms and device characteristics.

SPICE-based transistor characterisation is important in the VLSI flow because:

- It helps verify transistor operation before fabrication.
- It helps measure current and voltage characteristics.
- It helps study the effect of transistor width and length.
- It helps evaluate propagation delay for different input slews and output loads.
- It supports the creation of standard-cell timing models and delay tables used by static timing analysis (STA).
- It helps study process, voltage and temperature (PVT) variations.

For example, a standard-cell delay table commonly stores delay and output-transition information for combinations of input transition (slew) and output load capacitance. SPICE simulations are one of the important sources used to characterise these cells.

### Basic CMOS inverter concept

```mermaid
flowchart TD
    A["Input voltage VIN"] --> B["PMOS transistor"]
    A --> C["NMOS transistor"]
    D["VDD"] --> B
    C --> E["VSS / GND"]
    B --> F["Output VOUT"]
    C --> F
    F --> G["Load capacitance CL"]
```

- When the input is LOW, the PMOS is ON and the NMOS is OFF. The output is pulled towards $V_{DD}$.
- When the input is HIGH, the NMOS is ON and the PMOS is OFF. The output is pulled towards ground.

This project first studies the NMOS transistor in detail, then uses SPICE to examine its drain-current characteristics.

---

# 2. Introduction to NMOS

NMOS stands for **N-Channel Metal-Oxide-Semiconductor Field-Effect Transistor**.

An NMOS is a voltage-controlled semiconductor device. The voltage applied between its gate and source controls the formation and strength of the conducting channel between the drain and source.

An NMOS is commonly fabricated using:

- A p-type silicon substrate.
- Two heavily doped n-type regions forming the source and drain.
- A thin gate-oxide layer separating the gate from the semiconductor.
- A polysilicon or metal gate electrode.
- Isolation regions, commonly formed using silicon dioxide-based isolation structures.

The gate is insulated from the channel by the oxide. Therefore, ideally, the gate draws negligible DC current, while the electric field produced by the gate voltage controls the channel charge.

## 2.1 NMOS structure and four terminals

An NMOS is a **four-terminal device**.

| Terminal | Symbol | Function |
|---|---|---|
| Gate | G | Controls the channel using an electric field |
| Drain | D | Terminal through which conventional drain current enters an NMOS under normal operation |
| Source | S | Terminal through which electrons enter the channel |
| Body/Bulk | B | P-type substrate terminal; influences threshold voltage |

### Simplified NMOS cross-section

```text
                    Gate (G)
              ┌─────────────────┐
              │  Poly / Metal   │
              └─────────────────┘
                 Gate oxide
              ═══════════════════
       n+ Source                 n+ Drain
       ┌───────┐               ┌───────┐
       │       │               │       │
  ┌────┴───────┴───────────────┴───────┴────┐
  │                                         │
  │             P-type substrate            │
  │                                         │
  └─────────────────────────────────────────┘
                       │
                    Body (B)

        Isolation structures separate devices.
```

**Structure explanation**

1. **P-type substrate:** The base semiconductor region. Holes are its majority carriers.
2. **N+ source and drain:** Heavily doped regions that provide low-resistance contacts for electrons.
3. **Gate oxide:** A thin insulating layer, typically silicon dioxide or a suitable gate dielectric.
4. **Gate electrode:** Poly-Si or metal placed above the oxide. Its voltage controls the surface electric field.
5. **Isolation region:** Separates neighbouring devices electrically.
6. **Body contact:** Provides an electrical connection to the substrate.

### NMOS symbol and terminal order

The four terminals are Gate, Drain, Source and Body. In a SPICE MOSFET instance, the node order is:

```text
Mname  Drain  Gate  Source  Bulk  ModelName  W=...  L=...
```

This is **D-G-S-B**, not the order in which the terminals happen to be drawn in a particular symbol.

For a conventional NMOS with the body connected to ground, the body is often tied to the source when the source is also at ground. The body connection must still be specified in the netlist.

## 2.2 Threshold voltage and cut-off region

### What is threshold voltage?

The **threshold voltage ($V_T$ or $V_{TH}$)** is the gate-to-source voltage at which a sufficiently strong inversion layer forms at the semiconductor surface beneath the gate oxide.

For an NMOS, a positive gate voltage repels holes away from the oxide interface and attracts electrons towards the surface.

The process can be understood in stages.

### Stage 1: Zero gate-to-source voltage

When:

$$
V_{GS}=0
$$

- No inversion channel is formed.
- The source-body and drain-body junctions are normally not forward biased.
- The source-to-drain path has a very high resistance.
- The NMOS is OFF in the ideal long-channel model.

### Stage 2: Positive gate voltage and depletion

When a positive $V_{GS}$ is applied:

- The positive gate charge repels holes away from the surface.
- The surface region becomes depleted of mobile majority carriers.
- Fixed ionised acceptor atoms remain in the depletion region.
- The depletion-region width increases as the gate voltage increases.

### Stage 3: Strong inversion

When $V_{GS}$ reaches the threshold voltage:

- Electrons accumulate at the surface beneath the gate.
- The surface changes from p-type behaviour to n-type inversion behaviour.
- An inversion layer can connect the n+ source and drain regions when the device is sufficiently biased.

This condition is called **strong inversion**.

The gate voltage at which strong inversion is conventionally defined is the threshold voltage.

### Cut-off region

For the ideal long-channel enhancement-mode NMOS:

$$
\boxed{V_{GS}<V_T}
$$

The transistor is in cut-off.

- A strong inversion channel is not formed.
- The ideal long-channel drain current is approximately zero.
- A real transistor can still have subthreshold leakage, junction leakage and other non-ideal currents.

At exactly $V_{GS}=V_T$, the device is at the threshold boundary; practical current does not suddenly jump from exactly zero to a large value.

### Cut-off condition summary

| Parameter | Condition |
|---|---|
| Gate-source voltage | $V_{GS}<V_T$ |
| Drain-source voltage | May be positive |
| Strong inversion channel | Absent |
| Ideal long-channel drain current | Approximately zero |
| Transistor state | OFF |

### Important distinction

Forming an inversion channel does not by itself guarantee drain current. A drain-to-source potential difference is also required to drive current.

If $V_{GS}>V_T$ but $V_{DS}=0$, a channel exists but the ideal DC drain current is zero because there is no longitudinal electric field.

## 2.3 Body effect: two body-bias cases

The body terminal influences the threshold voltage. This phenomenon is called the **body effect** or **substrate-bias effect**.

For clarity, this README uses:

$$
V_{SB}=V_S-V_B
$$

and:

$$
V_{BS}=V_B-V_S=-V_{SB}
$$

For a conventional NMOS body-effect discussion, the body is at a lower or equal potential than the source. Therefore, $V_{SB}\geq 0$.

### Case 1: $V_{SB}=0$ V

When source and body are at the same potential:

$$
V_{SB}=0
$$

- The source-body junction has no externally applied reverse bias.
- The threshold voltage is the zero-body-bias threshold voltage.
- The gate needs the normal threshold voltage to establish strong inversion.

$$
\boxed{V_T=V_{T0}}
$$

Here, $V_{T0}$ is the threshold voltage when source and body are at the same potential.

### Case 2: $V_{SB}>0$ V

When the source is at a higher potential than the body:

$$
V_{SB}>0
$$

- The source-body PN junction becomes more reverse biased.
- The depletion region becomes wider.
- More gate voltage is required to establish strong inversion.
- The threshold voltage increases.

Therefore:

$$
\boxed{V_T>V_{T0}}
$$

This is the body effect.

### Body-effect equation

For the conventional long-channel body-effect model:

$$
\boxed{
V_T=V_{T0}+
\gamma\left(
\sqrt{2\phi_F+V_{SB}}-\sqrt{2\phi_F}
\right)
}
$$

Where:

| Symbol | Meaning |
|---|---|
| $V_T$ | Threshold voltage at the applied body bias |
| $V_{T0}$ | Threshold voltage at $V_{SB}=0$ |
| $\gamma$ | Body-effect coefficient |
| $\phi_F$ | Fermi potential magnitude |
| $V_{SB}$ | Source-to-body voltage |

The body-effect coefficient is approximately:

$$
\gamma=\frac{\sqrt{2q\varepsilon_{Si}N_A}}{C_{ox}}
$$

where:

- $q$ = electronic charge magnitude.
- $\varepsilon_{Si}$ = permittivity of silicon.
- $N_A$ = acceptor doping concentration.
- $C_{ox}$ = gate-oxide capacitance per unit area.

The oxide capacitance per unit area is:

$$
\boxed{C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}}}
$$

where $\varepsilon_{ox}$ is oxide permittivity and $t_{ox}$ is oxide thickness.

### Body-effect comparison

| Feature | Case 1 | Case 2 |
|---|---|---|
| Source-to-body voltage | $V_{SB}=0$ | $V_{SB}>0$ |
| Source-body junction | No external reverse bias | More reverse biased |
| Depletion width | Reference value | Increases |
| Threshold voltage | $V_{T0}$ | Higher than $V_{T0}$ |
| Gate voltage needed for inversion | Lower | Higher |

**Voltage notation warning:** Some notes use $V_{BS}$, while the standard body-effect equation above uses $V_{SB}$. If $V_{BS}=V_B-V_S$ is defined, then a positive $V_{SB}$ corresponds to a negative $V_{BS}$. Always state the voltage reference before assigning a sign.

## 2.4 Linear (triode/resistive) region

When the gate-to-source voltage exceeds the threshold voltage, an inversion channel forms.

$$
V_{GS}>V_T
$$

If a small positive drain-to-source voltage is applied, electrons move from source towards drain. Conventional current $I_D$ is in the opposite direction, from drain towards source.

### Channel formation

- The gate voltage establishes the inversion channel.
- A small $V_{DS}$ produces a potential gradient along the channel.
- The channel potential is not constant from source to drain.
- The inversion charge gradually reduces towards the drain.
- The device behaves approximately like a voltage-controlled resistor for sufficiently small $V_{DS}$.

### Channel voltage at a position x

Let $V(x)$ be the local channel potential measured relative to the source.

At the source:

$$
V(0)=0
$$

At the drain:

$$
V(L)=V_{DS}
$$

The local effective gate-to-channel voltage is:

$$
V_{GC}(x)=V_{GS}-V(x)
$$

The local inversion charge per unit area is approximately:

$$
\boxed{
Q_i(x)=-C_{ox}[V_{GS}-V(x)-V_T]
}
$$

The negative sign indicates that the inversion charge consists of electrons.

As $V(x)$ increases from source to drain, the magnitude of the inversion charge decreases.

### Linear-region condition

$$
\boxed{0\leq V_{DS}<V_{GS}-V_T}
$$

The channel exists from source to drain.

## 2.5 First-order analysis and drain-current derivation

This section derives the long-channel NMOS drain-current equation using the gradual-channel approximation.

### Assumptions

The first-order derivation assumes:

1. A long-channel MOSFET.
2. Gradual variation of channel potential along the channel.
3. Constant carrier mobility $\mu_n$.
4. Constant oxide capacitance per unit area $C_{ox}$.
5. Strong inversion.
6. Drift current is the dominant channel-current mechanism.
7. Channel-length modulation and velocity saturation are initially ignored.

### Step 1: Inversion charge

At a position $x$ along the channel:

$$
Q_i(x)=-C_{ox}[V_{GS}-V(x)-V_T]
$$

### Step 2: Drift velocity

The electron drift velocity magnitude is:

$$
v_n(x)=\mu_n E(x)
$$

The magnitude of the longitudinal electric field is:

$$
E(x)=\frac{dV(x)}{dx}
$$

Therefore:

$$
v_n(x)=\mu_n\frac{dV(x)}{dx}
$$

### Step 3: Drain current

The drain current magnitude is the product of carrier velocity, inversion charge magnitude and channel width:

$$
I_D=W\mu_n C_{ox}
[V_{GS}-V(x)-V_T]\frac{dV(x)}{dx}
$$

Rearranging:

$$
I_D\,dx=
\mu_n C_{ox}W
[V_{GS}-V(x)-V_T]\,dV
$$

### Step 4: Integrate along the channel

Integrate from source to drain:

- $x=0$ to $x=L$
- $V=0$ to $V=V_{DS}$

$$
\int_0^L I_D\,dx
=
\mu_n C_{ox}W
\int_0^{V_{DS}}
(V_{GS}-V-V_T)\,dV
$$

Since $I_D$ is constant along the channel:

$$
I_D L=
\mu_n C_{ox}W
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^2}{2}
\right]
$$

Dividing by $L$:

$$
\boxed{
I_D=
\mu_n C_{ox}\frac{W}{L}
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^2}{2}
\right]
}
$$

This is the **long-channel triode or linear-region equation**.

### Step 5: Define the process transconductance parameter

Define:

$$
k_n'=\mu_n C_{ox}
$$

and:

$$
\beta_n=k_n'\frac{W}{L}
=\mu_n C_{ox}\frac{W}{L}
$$

Then:

$$
\boxed{
I_D=\beta_n
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^2}{2}
\right]
}
$$

Some references define:

$$
K_n=\frac{\beta_n}{2}
$$

With that convention, the same equation can be written as:

$$
I_D=2K_n
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^2}{2}
\right]
$$

Always check the definition of $K_n$ or $k_n$ before comparing equations.

### Small-$V_{DS}$ approximation

When:

$$
V_{DS}\ll V_{GS}-V_T
$$

the quadratic term becomes relatively small:

$$
\boxed{
I_D\approx
\mu_n C_{ox}\frac{W}{L}
(V_{GS}-V_T)V_{DS}
}
$$

This shows why the device behaves approximately as a resistor in the small-$V_{DS}$ part of the linear region.

### Example using the handwritten-note values

Given:

$$
V_T=0.45\,V
$$

$$
V_{GS}=1\,V
$$

$$
V_{DS}=0.05\,V
$$

The overdrive voltage is:

$$
V_{OV}=V_{GS}-V_T=1-0.45=0.55\,V
$$

Check the region:

$$
0.05<0.55
$$

Therefore, the NMOS operates in the linear region under the long-channel model.

The drain current is:

$$
I_D=\beta_n
\left[
(0.55)(0.05)-\frac{(0.05)^2}{2}
\right]
$$

$$
I_D=\beta_n(0.0275-0.00125)
$$

$$
\boxed{I_D=0.02625\beta_n}
$$

A numerical current cannot be calculated without a numerical value for $\beta_n$, which depends on mobility, oxide capacitance and device dimensions.

## 2.6 Saturation region and pinch-off

As $V_{DS}$ increases, the channel potential near the drain also increases.

The effective gate-to-channel voltage at the drain becomes:

$$
V_{GD}=V_{GS}-V_{DS}
$$

When:

$$
V_{GD}=V_T
$$

the inversion charge at the drain end approaches zero in the ideal long-channel model.

Therefore:

$$
V_{GS}-V_{DS}=V_T
$$

Rearranging:

$$
\boxed{V_{DS}=V_{GS}-V_T}
$$

This is the **onset of pinch-off** and the boundary between the linear and saturation regions.

### What is pinch-off?

Pinch-off is the condition in which the inversion channel becomes very thin and approaches zero charge at the drain end.

When $V_{DS}$ increases beyond the pinch-off voltage:

- The channel does not extend all the way to the drain in the same way as in the linear region.
- A depletion or pinch-off region develops near the drain.
- Electrons reaching the high-field region are swept into the drain.
- Drain current continues to flow.
- In the ideal long-channel model, the current becomes approximately independent of further increases in $V_{DS}$.

**Important:** Pinch-off does not mean that the drain current becomes zero. It marks the beginning of saturation operation.

### Saturation-region condition

$$
\boxed{V_{DS}\geq V_{GS}-V_T}
$$

The NMOS is in saturation when it is ON and the drain voltage is sufficiently high to reach pinch-off.

## 2.7 Saturation drain-current derivation

Start with the linear-region equation:

$$
I_D=\beta_n
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^2}{2}
\right]
$$

At the boundary of saturation:

$$
V_{DS}=V_{GS}-V_T
$$

Substitute this value:

$$
I_{D,sat}=\beta_n
\left[
(V_{GS}-V_T)^2
-\frac{(V_{GS}-V_T)^2}{2}
\right]
$$

Simplifying:

$$
I_{D,sat}=
\frac{\beta_n}{2}(V_{GS}-V_T)^2
$$

Since:

$$
\beta_n=\mu_n C_{ox}\frac{W}{L}
$$

the final ideal saturation equation is:

$$
\boxed{
I_{D,sat}=
\frac{1}{2}\mu_n C_{ox}\frac{W}{L}
(V_{GS}-V_T)^2
}
$$

This equation shows that, in the ideal long-channel model, saturation current is proportional to:

- The electron mobility $\mu_n$.
- Gate-oxide capacitance $C_{ox}$.
- Transistor width-to-length ratio $W/L$.
- The square of the gate overdrive voltage.

### Channel-length modulation

In a practical MOSFET, the drain depletion region expands as $V_{DS}$ increases. This reduces the effective channel length.

The effective channel length is approximately:

$$
L_{eff}=L-\Delta L
$$

The reduction in channel length causes a slight increase in drain current in saturation.

This is called **channel-length modulation (CLM)**.

A simple first-order correction is:

$$
\boxed{
I_D=
\frac{1}{2}\beta_n(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
$$

where $\lambda$ is the channel-length modulation parameter.

- If $\lambda=0$, the ideal saturation model is recovered.
- If $\lambda>0$, the saturation current increases slightly with $V_{DS}$.

The equation is a first-order approximation. The SKY130 compact model includes additional effects beyond this simple equation.

## 2.8 Summary of operating regions

Let:

$$
V_{OV}=V_{GS}-V_T
$$

For an enhancement-mode NMOS with positive $V_{DS}$:

| Operating region | Condition | Ideal long-channel drain current |
|---|---|---|
| Cut-off | $V_{GS}<V_T$ | Approximately $0$ |
| Linear / triode | $V_{GS}\geq V_T,\ 0\leq V_{DS}<V_{OV}$ | $\beta_n[V_{OV}V_{DS}-V_{DS}^2/2]$ |
| Saturation | $V_{GS}\geq V_T,\ V_{DS}\geq V_{OV}$ | $\frac{1}{2}\beta_n V_{OV}^2$ |

### Conceptual $I_D$-versus-$V_{DS}$ characteristic

```text
Drain current ID
      ^
      |                         _________  VGS3
      |                    ____/
      |               ____/       ______  VGS2
      |          ____/        ___/
      |     ____/         ___/       ____ VGS1
      |____/_____________/________________________> VDS
          Linear region     Saturation region

      VGS3 > VGS2 > VGS1 > VT
```

- Below threshold, the ideal device is in cut-off.
- In the linear region, drain current rises as $V_{DS}$ increases.
- At $V_{DS}=V_{GS}-V_T$, the device reaches the saturation boundary.
- In saturation, the ideal current is nearly constant.
- Practical current can increase slightly due to channel-length modulation and other short-channel effects.

---

# 3. SPICE Simulation using SKY130

## 3.1 Why SPICE simulation is required

The analytical equations help us understand ideal MOSFET behaviour. However, real semiconductor devices have non-ideal effects such as:

- Body effect.
- Channel-length modulation.
- Velocity saturation.
- Mobility degradation.
- Short-channel effects.
- Parasitic capacitances and resistances.
- Process and temperature dependence.

SPICE uses compact transistor models to calculate circuit behaviour while accounting for many of these effects.

For this project, the aim is to sweep the drain voltage for different gate voltages and observe the NMOS $I_D$-versus-$V_{DS}$ characteristics.

## 3.2 Tools and model files

| Tool / file | Purpose |
|---|---|
| SKY130 PDK | Open-source 130 nm process-design kit |
| ngspice | SPICE circuit simulator |
| `sky130.lib.spice` | Technology library selecting process corners |
| `sky130_fd_pr__nfet_01v8` | SKY130 1.8 V NMOS device model |
| SPICE netlist (`.spice` / `.cir`) | Describes circuit connections and simulation commands |

The SKY130 transistor model is not a hand-derived ideal equation. It is a foundry/PDK compact model containing technology-specific parameters.

A typical library selection is:

```spice
.lib "path/to/sky130.lib.spice" tt
```

The `tt` corner means **typical-typical**. Other available corners depend on the installed PDK release and library.

Do not assume that every width and length is valid for every model. Follow the model's supported geometry and design rules.

## 3.3 SPICE netlist and command explanation

The following is a basic example netlist for an NMOS DC-characterisation experiment. It uses a SKY130 device model and sweeps the drain voltage for multiple gate voltages.

> **Model-path note:** Replace the library path below with the actual path in your SKY130 PDK installation. The model name and library section must match the installed PDK version.

### Example: NMOS $I_D$-$V_{DS}$ netlist

```spice
* NMOS ID-VDS Characterisation using SKY130

* Temperature
.temp 27

* Include SKY130 model library
.lib "path/to/sky130.lib.spice" tt

* Drain voltage source
VDS drain 0 0

* Gate voltage source
VGS gate 0 1.0

* NMOS instance: Drain Gate Source Bulk Model
XM1 drain gate 0 0 sky130_fd_pr__nfet_01v8 W=5 L=2

* DC sweep: sweep drain voltage, then gate voltage
.control
    set noaskquit
    dc VDS 0 1.8 0.01 VGS 0.5 1.8 0.2
    plot -i(VDS)
.endc

.end
```

This is an illustrative netlist. Confirm the model's supported geometry and the exact library include path before running it.

### Line-by-line explanation

| Netlist command | Explanation |
|---|---|
| `* ...` | A line beginning with `*` is a comment. It is ignored by SPICE. |
| `.temp 27` | Sets the simulation temperature to 27 °C. |
| `.lib "..." tt` | Loads the SKY130 model library and selects the typical corner. |
| `VDS drain 0 0` | Defines the drain voltage source between the drain node and ground. |
| `VGS gate 0 1.0` | Defines the gate voltage source between the gate node and ground. |
| `XM1 ...` | Instantiates the NMOS subcircuit/model. |
| `W=5 L=2` | Sets transistor width and length. Check the PDK's model conventions and supported dimensions. |
| `.control` | Begins the ngspice control-command block. |
| `dc ...` | Performs a DC sweep. |
| `plot -i(VDS)` | Plots current with the sign reversed to show positive NMOS drain-current magnitude for this source orientation. |
| `.endc` | Ends the control block. |
| `.end` | Ends the SPICE netlist. |

### Important: MOSFET terminal order

For a MOSFET instance, the terminal order is:

```text
XM1 D G S B MODEL W=... L=...
```

In the example:

```spice
XM1 drain gate 0 0 sky130_fd_pr__nfet_01v8 W=5 L=2
```

- Drain = `drain`
- Gate = `gate`
- Source = `0`
- Bulk = `0`

The source and body are grounded. The drain voltage is swept and the gate voltage is stepped.

### Why is the current plotted with a negative sign?

SPICE defines current through an independent voltage source using a reference direction. The current through `VDS` may be negative when the NMOS draws current from the positive supply node.

Therefore:

```spice
plot -i(VDS)
```

is used in this particular circuit to display a positive drain-current magnitude.

The current sign depends on the source orientation and node connections. Always verify the reference direction before interpreting a plotted current.

## 3.4 Running the simulation

Install ngspice using the package manager if it is not already installed:

```bash
sudo apt update
sudo apt install ngspice
```

Save the netlist as:

```text
nmos_id_vds.spice
```

Run:

```bash
ngspice nmos_id_vds.spice
```

For an interactive ngspice session, the `.control` block runs the DC sweep and opens the plot.

For a batch run, use a netlist designed to write its data to a file, or use ngspice batch options and the appropriate `wrdata` command.

### What the simulation does

1. Loads the SKY130 NMOS model.
2. Sets the simulation temperature.
3. Connects the source and body to ground.
4. Applies a gate voltage.
5. Sweeps the drain voltage.
6. Repeats the drain sweep for different gate voltages.
7. Calculates the current through the drain supply.
8. Plots the drain-current magnitude against drain voltage.

### Example values from the project notes and reference experiments

| Experiment | Width $W$ | Length $L$ | $W/L$ |
|---|---:|---:|---:|
| Long-channel example | $5\,\mu m$ | $2\,\mu m$ | 2.5 |
| SKY130 geometry example | $0.375\,\mu m$ | $0.25\,\mu m$ | 1.5 |
| Larger geometry comparison | $1.8\,\mu m$ | $1.2\,\mu m$ | 1.5 |

The last two examples have the same nominal $W/L$, but their simulated currents need not be identical. Short-channel effects, geometry-dependent model parameters and other non-idealities can cause differences.

The values above are experiment references, not a claim that every geometry is supported by every SKY130 model release. Check the installed PDK before using them.

## 3.5 Understanding the ID–VDS graph

The graph plots:

- **X-axis:** Drain-to-source voltage, $V_{DS}$, in volts.
- **Y-axis:** Drain current, $I_D$, in amperes or microamperes.

The gate voltage $V_{GS}$ is held at one value during a drain-voltage sweep. The sweep is repeated for several gate voltages to obtain a family of curves.

### Region 1: Cut-off

Condition:

$$
V_{GS}<V_T
$$

- No strong inversion channel is formed.
- Drain current is very small in comparison with the ON-state current.
- A real SKY130 device may show leakage and subthreshold current.

### Region 2: Linear region

Condition:

$$
V_{GS}>V_T
$$

and:

$$
V_{DS}<V_{GS}-V_T
$$

- A continuous inversion channel exists.
- Drain current increases with drain voltage.
- For small $V_{DS}$, current is approximately proportional to $V_{DS}$.
- The device behaves approximately like a controlled resistor.

### Region 3: Saturation region

Condition:

$$
V_{DS}\geq V_{GS}-V_T
$$

- Pinch-off begins near the drain.
- Current continues to flow.
- The ideal long-channel model predicts a nearly constant current.
- A practical transistor shows a non-zero slope because of channel-length modulation and other effects.

### How gate voltage changes the curves

Increasing $V_{GS}$:

1. Increases the gate overdrive $V_{GS}-V_T$.
2. Increases the inversion charge.
3. Improves channel conductivity.
4. Increases drain current.
5. Raises the saturation-current level.

Therefore, the curve for a higher gate voltage lies above the curve for a lower gate voltage.

### Reading the region boundary

The approximate transition point for each gate-voltage curve is:

$$
\boxed{V_{DS,sat}=V_{GS}-V_T}
$$

For example, if:

$$
V_T=0.45\,V,\quad V_{GS}=1.0\,V
$$

then:

$$
V_{DS,sat}=1.0-0.45=0.55\,V
$$

- Below approximately 0.55 V: linear region.
- At approximately 0.55 V: saturation boundary.
- Above approximately 0.55 V: saturation region.

This boundary is based on the ideal long-channel model. The actual SKY130 compact-model curve may transition gradually and need not have a perfectly sharp corner.

## 3.6 Long-channel and short-channel behaviour

The project reference also compares long-channel and short-channel MOSFET behaviour.

### Long-channel device

For a long-channel device, the classical square-law model is a useful first-order approximation.

In saturation:

$$
I_D\propto(V_{GS}-V_T)^2
$$

The drain current therefore has an approximately quadratic dependence on gate overdrive.

### Short-channel device

In a short-channel device, the electric field can become very high.

At low electric fields:

$$
v_n=\mu_n E
$$

Carrier velocity increases approximately linearly with electric field.

At high electric fields, carrier velocity approaches a maximum value called **saturation velocity**.

This is known as **velocity saturation**.

Consequences include:

- Drain current no longer follows the ideal square-law relationship.
- The current may increase more nearly linearly with gate overdrive over a range of operation.
- The device can enter saturation earlier than predicted by the ideal long-channel model.
- The simple long-channel equations become less accurate.

### Geometry comparison from the reference experiment

The reference material compares:

- $W=5\,\mu m,\ L=2\,\mu m$
- $W=0.375\,\mu m,\ L=0.25\,\mu m$

It also includes a comparison using:

- $W=1.8\,\mu m,\ L=1.2\,\mu m$

The two latter examples have the same nominal $W/L=1.5$. However, identical $W/L$ does not guarantee identical current in a real compact model because absolute dimensions influence short-channel and geometry-dependent effects.

## 3.7 Important SPICE commands

| Command | Purpose |
|---|---|
| `.lib "file" tt` | Loads a model library and selects the typical corner |
| `.include "file"` | Includes another SPICE file |
| `.temp 27` | Sets temperature to 27 °C |
| `.op` | Calculates the DC operating point |
| `.dc VDS 0 1.8 0.01` | Sweeps the drain voltage |
| `.control` | Starts a control-command block |
| `run` | Runs the defined analysis |
| `plot ...` | Displays a waveform or DC curve |
| `display` | Lists available vectors |
| `setplot dc1` | Selects the DC plot data set |
| `.endc` | Ends the control block |
| `.end` | Ends the netlist |

### Example: Operating-point analysis

```spice
.op
```

This calculates the DC operating point of the circuit for the specified source values.

### Example: DC sweep

```spice
.dc VDS 0 1.8 0.01
```

This sweeps the voltage source `VDS` from 0 V to 1.8 V in steps of 0.01 V.

### Example: Nested DC sweep

```spice
.dc VDS 0 1.8 0.01 VGS 0.5 1.8 0.2
```

This performs a drain-voltage sweep for each gate-voltage step.

- Inner sweep: `VDS` from 0 V to 1.8 V.
- Outer sweep: `VGS` from 0.5 V to 1.8 V.
- Gate-voltage increment: 0.2 V.

### Example: Model-library selection

```spice
.lib "path/to/sky130.lib.spice" tt
```

The `tt` keyword selects the typical process corner in the model library. The exact available corner names should be checked in the installed library.

---

# 4. Conclusion

This project explains the operation of an NMOS transistor from its physical structure to its electrical characteristics using first-order mathematical analysis and SPICE simulation.

The NMOS is a four-terminal device consisting of gate, drain, source and body. A positive gate-to-source voltage repels holes from the p-type substrate surface and attracts electrons towards the gate oxide interface. When the gate voltage reaches the threshold voltage, a strong inversion layer is formed.

The threshold voltage is affected by the body-to-source bias. When $V_{SB}=0$, the threshold voltage is $V_{T0}$. When $V_{SB}$ becomes positive, the source-body junction is more reverse biased, the depletion region becomes wider and a higher gate voltage is required to form the inversion channel. This is called the body effect.

The NMOS has three principal operating regions in the long-channel model:

1. **Cut-off region:** When $V_{GS}<V_T$, a strong inversion channel is absent and the ideal drain current is approximately zero.
2. **Linear region:** When $V_{GS}>V_T$ and $V_{DS}<V_{GS}-V_T$, a continuous channel exists and the device behaves approximately as a voltage-controlled resistor.
3. **Saturation region:** When $V_{DS}\geq V_{GS}-V_T$, pinch-off begins near the drain and the current becomes primarily controlled by gate overdrive in the ideal long-channel model.

The first-order drain-current derivation shows that the linear-region current depends on $V_{GS}$, $V_{DS}$, $V_T$, mobility, oxide capacitance and the transistor $W/L$ ratio. The ideal saturation current is proportional to the square of the gate overdrive voltage.

Practical devices do not behave exactly like the ideal equations. Channel-length modulation causes a slight increase in current in saturation, while velocity saturation and other short-channel effects change the current behaviour in smaller devices.

Finally, ngspice and the SKY130 PDK allow the theoretical characteristics to be checked using a compact transistor model. By sweeping $V_{DS}$ for different $V_{GS}$ values, the cut-off, linear and saturation regions can be observed in the $I_D$-versus-$V_{DS}$ graph.

**Overall, the combination of device physics, mathematical derivation and SPICE simulation provides the foundation for understanding transistor behaviour and CMOS circuit design.**

---

# 5. References

1. [Original project repository – CMOS Circuit Design and SPICE Simulation using SKY130](https://github.com/samhitausharma-droid/CMOS-Circuit-Design-SKY130)
2. [SKY130 Open-Source PDK](https://github.com/google/skywater-pdk)
3. [ngspice documentation](https://ngspice.sourceforge.io/docs.html)
4. [SkyWater PDK documentation](https://skywater-pdk.readthedocs.io/)

---

## Notes on model and equation accuracy

- The analytical equations in this README are **first-order, long-channel equations**. They are not a replacement for the SKY130 compact model.
- The body-effect equation uses $V_{SB}=V_S-V_B$. If using $V_{BS}$, reverse the sign.
- The ideal cut-off model assumes zero subthreshold current; real devices have leakage.
- The ideal saturation equation ignores channel-length modulation. The $(1+\lambda V_{DS})$ expression is a simple correction.
- The example SPICE netlist must be adapted to the exact model path, model name, supported geometry and syntax in the installed SKY130 PDK.
- Simulation results such as threshold voltage and drain current should be reported from the actual ngspice output, not assumed from the ideal equations.
