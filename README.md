# CMOS Circuit Design and SPICE Simulation using SKY130

## Table of Contents

1. [Introduction](#1-introduction)
2. [Introduction to NMOS](#2-introduction-to-nmos)
   - [2.1 Cut-off region](#21-cut-off-region)
   - [2.2 Linear region](#22-linear-resistive-region)
   - [2.3 Saturation region](#23-saturation-region)
3. [SPICE Simulation](#3-spice-simulation)
4. [Conclusion](#4-conclusion)

---

## 1. Introduction

This repo records my study of the **NMOS transistor** and a **SPICE simulation** of I<sub>D</sub> vs V<sub>DS</sub>.

### What is circuit design?
Circuit design means connecting building blocks such as gates and flip-flops in a particular way to perform a function. Every one of these blocks is made of **CMOS transistors**, so the speed of a chip depends on how its transistors behave.

CMOS (Complementary Metal-Oxide-Semiconductor) technology is the
fundamental technology used in modern integrated-circuit design. It uses
two types of MOSFETs: NMOS (N-channel MOSFET) and PMOS (P-channel
MOSFET).

A MOSFET is a voltage-controlled semiconductor device. The voltage
applied to its gate terminal controls the current flowing between its
drain and source terminals. The gate voltage creates an electric field
that changes the charge concentration at the semiconductor surface and
controls the formation of a conducting channel.

Understanding MOSFET operation is essential for CMOS circuit design
because transistor characteristics directly influence:

-   Power consumption.
-   Propagation delay and switching speed.
-   Noise performance.
-   Circuit reliability.
-   Transistor sizing and area.
-   Static and dynamic behaviour of digital circuits.


## What is SPICE?
SPICE is a circuit simulation engine that uses predefined device models. It needs two inputs:

- **Model file:** constant parameters of the fabrication process, such as V<sub>T0</sub>, γ and mobility.
- **SPICE netlist:** a text description of the circuit connections, transistor sizes and applied voltages.

It produces current and voltage **waveforms**. Delay measured from these waveforms fills an accurate **delay table**.


## Objectives

1.  Understand the physical structure and working principle of an NMOS
    transistor.
2.  Study the cut-off, linear, and saturation operating regions.
3.  Understand threshold voltage and body effect.
4.  Derive the first-order drain-current equations for the linear and
    saturation regions.
5.  Understand pinch-off and channel-length modulation.
6.  Create a SPICE netlist and simulate an NMOS transistor using SKY130
    technology.
7.  Analyse the drain current versus drain-to-source voltage (`ID`
    versus `VDS`) characteristics.

------------------------------------------------------------------------

---

## 2. Introduction to NMOS

# 2. Introduction to NMOS

## 2.1 Structure and working principle

NMOS stands for N-channel Metal-Oxide-Semiconductor Field-Effect
Transistor.

![NMOS cross-section]()

An NMOS transistor has four terminals:



| Terminal | What it is | Why it is there |
|---|---|---|
| Gate (G) | Poly-silicon or metal electrode above the thin oxide | Controls the transistor: its voltage creates or removes the channel |
| Source (S) | n+ region, at the lower potential in an NMOS | Supplies the electrons that flow through the channel |
| Drain (D) | n+ region, at the higher potential | Collects the electrons; V<sub>DS</sub> between drain and source drives the current |
| Body (B) | Connection to the p-substrate | Fixes the substrate voltage, keeps the body-source and body-drain junctions off, and affects V<sub>T</sub> (body effect) |

### Physical structure

An enhancement-mode NMOS transistor generally consists of:


| Part | What it is | Why it is there |
|---|---|---|
| P-substrate | Lightly doped p-type silicon | Base in which the device is built |
| Isolation regions (two, SiO₂) | Thick oxide at both sides | Separate neighbouring transistors |
| n+ regions (two) | Heavily doped diffusion | Source and drain, which supply and collect electrons |
| Gate oxide | Very thin SiO₂ | Insulates the gate while letting its electric field act on silicon |
| Gate | Poly-silicon or metal | Controls the channel |

The gate is insulated from the semiconductor by the oxide layer.
Therefore, the gate and the semiconductor surface form a capacitor-like
structure. The gate voltage controls the electric field and the charge
concentration beneath the oxide.

---

### 2.1 Cut-off region

The cut-off region is the operating condition in which an NMOS
transistor is OFF because the gate-to-source voltage is below the
threshold voltage.

The condition is:

\[ V\_{GS} \< V\_{TH} \]

Where:

-   (V\_{GS}) = gate-to-source voltage.
-   (V\_{TH}) = threshold voltage.



![Threshold voltage]()

### Working principle

-   The applied gate voltage is insufficient to establish a strong
    inversion channel.
-   A depletion region may exist, but a continuous strong-inversion
    channel is not formed.
-   There is no significant channel current in the ideal first-order
    model.
-   A practical MOSFET can still have subthreshold current and leakage
    current.

For the ideal first-order model:

\[ `\boxed{I_D = 0}`{=tex} \]

**Important:** The transistor does not become perfectly non-conducting
below threshold in a real device. Subthreshold conduction and junction
leakage can produce a small current.


#### Threshold voltage

1. Start with Vgs is in, and Drain, Source and Body connected to ground.
2. Substrate-source and substrate-drain act as two p-n junctions.
3. Both junctions are OFF, so the Source to Drain resistance is very high and no current flows.
4. A positive Vgs on the gate repels holes from the surface, leaving a **depletion region** of fixed negative charge.
5. Increasing Vgs widens the depletion region.
6. At a high enough Vgs, the surface of the p-substrate turns n-type. This is **strong inversion**.
7. Electrons from the heavily doped n+ source gather under the gate and form a continuous **n-channel** from source to drain.

> **Threshold voltage (Vt)** is the Vgs at which strong inversion occurs.

Below Vt there is no continuous channel (cut-off). Above Vt the channel exists, and current flows from drain to source once Vds is applied. With Vds = 0, every point of the channel sees the same gate-to-channel voltage, Vgs.

![Threshold voltage]()
----

#### Body effect

The body effect is the change in Vt caused by a voltage between source and body (Vsb).

**Scenario 1: Vsb = 0**

The channel forms through normal strong inversion:
`Vt = Vt0`

![Body effect](images/03_body_effect.jpg)

```
$$V_t = V_{t0}$$
```
**Scenario 2: Vsb = +ve** (source at a higher potential than body)

- The source-body junction becomes more reverse biased.
- The depletion region widens, mainly near the source.
- More gate voltage is needed to reach strong inversion, so **Vgs --> Vgs + V1 increases**.
- The channel formation need V1 amount of voltage to form strong inversion:

`Vt = Vt0 + V1`, where V1 is the extra voltage due to body effect.

![Body effect](images/03_body_effect.jpg)

```
$$V_t = V_{t0} + \gamma\left(\sqrt{|-2\phi_f + V_{SB}|} - \sqrt{|-2\phi_f|}\right)$$
````
#### Comparison

| Point | V<sub>BS</sub> = 0 | V<sub>SB</sub> = +ve |
|---|---|---|
| Source-body depletion region | Normal | Wider |
| Gate voltage needed for inversion | Lower | Higher |
| Threshold voltage | V<sub>T0</sub> | Greater than V<sub>T0</sub> |

---

### 2.2 Linear (resistive) region

**Condition:** `Vgs > Vt` and `Vds ≤ Vgs − Vt`

A higher Vgs puts more charge in the channel, so it conducts better. The induced charge is proportional to the **overdrive voltage**: `Qi ∝ (Vgs − Vt)`.

**Example:** Vgs = 1 V, Vt = 0.45 V, Vds = 0.05 V (small).

- Vds creates a voltage gradient along the channel, so the channel voltage is not constant.
- V(x) is the voltage at point x, with V(0) = 0 at the source and V(L) = Vds at the drain.
- The gate-to-channel voltage at x is `Vgs − V(x)`.
- The effective channel length is slightly less than the drawn length because of fabrication.

![Resistive operation](images/04_resistive.jpg)

#### First-order analysis

$$Q_i(x) = -C_{ox}\left([V_{gs} - V(x)] - V_t\right), \qquad C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}$$

- Cox is the gate oxide capacitance per unit area.
- εox = 3.97 ε0 ≈ 3.5 × 10⁻¹¹ F/m (oxide permittivity).
- tox is the oxide thickness, taken from the technology file.

A MOSFET can carry two kinds of current:

- **Drift current:** due to a potential difference.
- **Diffusion current:** due to a difference in carrier concentration.

The first-order model considers drift current.

![Drift current](images/05_drift_current.jpg)

#### Drain current derivation

Current = carrier velocity × charge per unit area × channel width

$$I_d = -v_n(x)\,Q_i(x)\,W, \qquad v_n(x) = -\mu_n E = \mu_n \frac{dV}{dx}$$

Substituting:

$$I_d\,dx = \mu_n C_{ox} W\,(V_{gs} - V(x) - V_t)\,dV$$

Integrating x from 0 to L and V from 0 to Vds:

$$\int_0^L I_d\,dx = \mu_n C_{ox} W \int_0^{V_{ds}} (V_{gs} - V - V_t)\,dV$$

$$I_d = \mu_n C_{ox}\frac{W}{L}\left[(V_{gs}-V_t)V_{ds} - \frac{V_{ds}^2}{2}\right]$$

- **Process transconductance:** kn' = μn Cox
- **Gain factor:** kn = kn' (W/L)

When Vds is very small, Vds²/2 can be neglected:

$$I_d \approx k_n (V_{gs} - V_t)\,V_{ds}$$

Id is then linear in Vds, so the transistor behaves like a voltage-controlled resistor.


---

### 2.3 Saturation region

**Condition:** `Vds ≥ Vgs − Vt`

#### Pinch-off region

The gate-to-channel voltage at the drain end is `Vgs − Vds`.

| Condition | Channel at drain end |
|---|---|
| Vgs − Vds > Vt | Present |
| Vgs − Vds = Vt | Pinch-off begins |
| Vgs − Vds < Vt | Disappeared near the drain |

With Vgs = 1 V and Vt = 0.45 V, pinch-off begins at **Vds = 0.55 V**.

Current still flows after pinch-off, because the electric field sweeps electrons across the pinched-off gap into the drain. The voltage across the channel stays fixed at `Vgs − Vt`.

#### Drain current derivation

Put Vds = Vgs − Vt into the linear-region equation:

$$I_d = k_n\left[(V_{gs}-V_t)(V_{gs}-V_t) - \frac{(V_{gs}-V_t)^2}{2}\right]$$

$$I_d = \frac{k_n'}{2}\frac{W}{L}(V_{gs}-V_t)^2$$

This suggests that Id is constant, like an ideal current source.

![Saturation and pinch-off](images/07_saturation.jpg)

#### Channel length modulation

In a real device, increasing Vds widens the drain depletion region and shortens the effective channel. So Id still depends slightly on Vds:

$$I_d = \frac{k_n'}{2}\frac{W}{L}(V_{gs}-V_t)^2\,(1+\lambda V_{ds})$$

λ is the channel length modulation coefficient.

> In short-channel devices, **velocity saturation** also makes the current depart from this square law.

## 3. SPICE Simulation

SPICE is a simulation engine with predefined device models.

```
SPICE netlist  +  model file  →  SPICE software  →  waveforms  →  delay tables
```

- **Netlist:** how the components are connected, their values, and the analysis to run.
- **Model file:** constant technology parameters (Vt0, γ, μn, tox, λ and others).

![SPICE flow](images/08_clm_spice.jpg)

### SPICE netlist (SKY130, Day 1 lab)

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
R1 n1 in 55
Vdd vdd 0 1.8V
Vin in 0 1.8V

*Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc
.end
```

| Line | Explanation |
|---|---|
| `*` | Comment, ignored by SPICE |
| `.param temp=27` | Defines a parameter named temp with value 27 |
| `.lib ... tt` | Loads the SKY130 models at the typical-typical corner |
| `XM1 Vdd n1 0 0 ...` | NMOS; node order is **Drain, Gate, Source, Body**; W = 5 µm, L = 2 µm |
| `R1 n1 in 55` | 55 Ω resistor between nodes n1 and in |
| `Vdd vdd 0 1.8V` | Drain supply |
| `Vin in 0 1.8V` | Gate supply |
| `.op` | Calculates the DC operating point |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Sweeps Vds from 0 to 1.8 V in 0.1 V steps, for each Vgs from 0 to 1.8 V in 0.2 V steps |
| `.control ... .endc` | ngspice commands: run, list vectors, select the DC plot |

SKY130 devices are subcircuits, so the instance name starts with **X**. SPICE node names are not case-sensitive, so `Vdd` and `vdd` are the same node.

**Run it** from the `design` folder:

```bash
git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git
cd sky130CircuitDesignWorkshop/design
ngspice day1_nfet_idvds_L2_W5.spice
```

```
plot -vdd#branch
```

### Id vs Vds characteristics

![Id vs Vds](images/09_id_vds_plot.jpg)

Each curve is for one value of Vgs. A higher Vgs gives a higher curve.

| Region on the graph | Condition | Behaviour |
|---|---|---|
| Cut-off: curves lying on the x-axis | Vgs < Vt | Id ≈ 0 |
| Linear: steep rising part near the origin | Vds < Vgs − Vt | Id rises almost linearly with Vds, then bends as Vds²/2 grows |
| Pinch-off: knee of each curve | Vds = Vgs − Vt | Channel just closes at the drain |
| Saturation: flat part | Vds > Vgs − Vt | Id depends mainly on Vgs, only weakly on Vds |

The knee moves to the right as Vgs increases, because Vgs − Vt is larger.

## 4. Conclusion

- An NMOS is a four-terminal, voltage-controlled device.
- It turns on when Vgs reaches Vt, the point of strong inversion.
- A positive Vsb increases Vt (body effect).
- In the linear region, Id is controlled by both Vgs and Vds.
- In saturation, Id follows a square law in (Vgs − Vt), with a small dependence on Vds due to channel length modulation.
- SPICE combines a netlist with a model file to predict these characteristics, which form the basis of delay calculation.

## References

- [CMOS-Circuit-Design-SKY130](https://github.com/samhitausharma-droid/CMOS-Circuit-Design-SKY130) by Samhita U Sharma (structure reference)
- [sky130CircuitDesignWorkshop](https://github.com/kunalg123/sky130CircuitDesignWorkshop) (lab netlist)
