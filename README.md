# From silicon to a common-emitter amplifier

We built an NPN transistor in Silvaco Victory Device, measured its electrical characteristics and placed the same simulated transistor in a 5 V MixedMode amplifier. At 10 MHz, a **4 mV peak-to-peak input produced 293 mV peak-to-peak at the output**. The resulting gain of about −73 V/V closely matched the DC slope of −74 V/V.

[Team report (.docx)](./BJT_Report.docx) · [Simulation decks](./decks) · [Run the simulations](#run-the-simulations)

| 2 mV input amplitude | 50 mV input amplitude |
| --- | --- |
| ![Small-signal input and inverted output over two cycles](./figures/small.png) | ![Large-signal input and clipped output over two cycles](./figures/large.png) |
| The output follows the input with approximately 180° phase inversion. | The output swings from 0.07 V to 4.45 V and clips asymmetrically. |

## A. Building the NPN transistor

We started with a 4 µm × 3 µm silicon cross-section. The emitter and base contacts sit on the top surface, and the collector spans the bottom. We refined the mesh at the surface, both junctions and the emitter edge to resolve the narrow base.

![Net doping showing the top-left emitter, magenta base, orange collector and buried layer](./figures/npn.png)

| Region | Applied doping (cm⁻³) | Geometry |
| --- | ---: | --- |
| Collector | n, 1 × 10¹⁶ | Background throughout the silicon |
| Base | p, 1 × 10¹⁷ | Surface to 0.40 µm |
| Emitter | n⁺, 1 × 10¹⁹ | Top 0.20 µm for x = 0–1.50 µm |
| Buried collector layer | n⁺, 5 × 10¹⁸ | Depth of 2.50–3.00 µm |

The doping profiles add together. Along the vertical cut at x = 0.50 µm, the base has a net acceptor concentration of 9 × 10¹⁶ cm⁻³. Its physical width is 0.40 − 0.20 = **0.20 µm**.

At equilibrium, the bands bend at the two junctions while the Fermi level stays flat. We repeated the simulation without the buried layer. The band bending near 2.50 µm disappeared when we removed the n/n⁺ transition. The heavily doped layer helps reduce resistance near the collector contact.

## B. Measuring the transistor

We held the collector at 2 V and swept the base voltage from 0.05 to 0.95 V. Dividing the collector current by the base current at each step gave the current gain. We selected 0.65 V in the flat part of the gain curve and repeated the sweep in 2.5 mV steps to measure the local slope.

| Quantity | Simulated or extracted value |
| --- | ---: |
| Peak current gain β | ≈ 112 at 0.60 V |
| β at the selected bias | ≈ 110 |
| Collector current per unit width | 1.074 µA/µm |
| Measured transconductance per unit width | 39.5 µS/µm |
| Ideal transconductance per unit width, I<sub>C</sub>/V<sub>T</sub> | 41.5 µS/µm |
| Measured / ideal transconductance | ≈ 0.95 |

## C. Why collector current rises at fixed base current

| Output characteristics | Hole concentration across the base |
| --- | --- |
| ![Four collector current curves at fixed base currents](./figures/output.png) | ![Collector-side edge moving toward the emitter at 5 V](./figures/base.png) |
| The orange curve corresponds to 400 nA/µm. | Green represents 1 V and red represents 5 V. |

We swept the collector voltage at base currents of 100, 200, 300 and 400 nA/µm. Extrapolating the **100 nA/µm** curve using its slope between 2 and 3 V gave an Early voltage of approximately **7.1 V**.

To investigate the origin of that slope, we fixed the base current at **400 nA/µm** and compared the hole profiles. Increasing the reverse bias pushed the base–collector depletion region farther into the base. The emitter-side edge barely moved, while the neutral base narrowed by about 44 nm.

| Collector voltage | Base start | Base end | Neutral width | Collector current |
| --- | ---: | ---: | ---: | ---: |
| 1 V | 0.226 µm | 0.372 µm | 146 nm | ≈ 31.5 µA/µm |
| 5 V | 0.226 µm | 0.328 µm | 102 nm | ≈ 45.0 µA/µm |

We estimated the edges at half the net base doping, 4.5 × 10¹⁶ cm⁻³. The inverse-width estimate gives 146 / 102 ≈ **1.43**. Reading the orange curve in Figure 8 of the report gives 45.0 / 31.5 ≈ **1.43**. Both estimates suggest a 43% rise in collector current within the precision of the plots.

## D. Designing and testing the amplifier

![Common-emitter MixedMode circuit with the simulated NPN and collector load](./figures/circuit.png)

We used the measured current per unit width to size the transistor. The 931 µm width scales the simulated cross-section into the page.

- **Device width** = 1,000 µA / (1.074 µA/µm) ≈ 931 µm.
- **Collector resistance** = (5 V − 2.5 V) / 1 mA = 2.5 kΩ.
- **Simulated operating point** at a 0.65 V input was 2.40 V and 1.04 mA.

### How closely did the gain predictions match?

| Model or measurement | Voltage gain (V/V) |
| --- | ---: |
| Ideal transconductance and collector resistor alone | −96.5 |
| Including the transistor output resistance | −71.4 |
| Including output resistance and measured transconductance | −67.8 |
| DC slope around the simulated operating point | −74 |
| 10 MHz transient with 2 mV input amplitude | ≈ −73 |

The first three predictions use the 1 mA design current. The transistor’s 7.1 kΩ output resistance appears in parallel with the 2.5 kΩ collector resistor, reducing the effective load to about 1.85 kΩ. Recalculating the second prediction at the simulated 1.04 mA gives −73.6 V/V.

A rising input increases collector current and the voltage drop across the load, so the output falls. At 50 mV amplitude the transistor enters saturation on the low-output side. On the high-output side it approaches cutoff, with about 0.22 mA still flowing at 4.45 V.

## E. Comparing the BJT and MOSFET

We built a 1 µm channel NMOS with a 20 nm gate oxide. The gate sweep at a drain voltage of 0.1 V gave a threshold estimate of 0.88 V. We then used the common-source DC sweep to find the gate bias that matched the BJT operating point.

| At 5 V supply and 2.5 kΩ load | Common emitter | Common source |
| --- | ---: | ---: |
| Input bias | 0.650 V | 1.955 V |
| Output voltage | 2.40 V | 2.40 V |
| Bias current | 1.04 mA | 1.04 mA |
| Transconductance | 40.2 mS | 3.4 mS |
| DC voltage gain | −74 V/V | −8.0 V/V |

At the same current and load, the BJT provided **9.25 times the gain magnitude**. Its exponential current–voltage relationship gives higher transconductance at this bias. Its finite output resistance reduces the gain advantage below the roughly 12-fold transconductance ratio.

## Run the simulations

Use Silvaco DeckBuild with Victory Device, MixedMode and Victory Visual.

~~~bash
git clone https://github.com/hossaamwer/BJT-TCAD.git
cd BJT-TCAD/decks
~~~

Set the DeckBuild working directory to `decks`. Run the NPN structure first so the BJT decks can load `npn_eq.str`. The MOSFET pair can run independently.

| Part | Deck | Main outputs |
| --- | --- | --- |
| A | [NPN structure](./decks/partA_npn_structure.in) | `npn_eq.str` |
| A4 | [Buried-layer comparison](./decks/partA_no_buried.in) | `npn_no_buried.str` |
| B | [Gummel and fine sweeps](./decks/partB_gummel.in) | `gummel.log`, `gm_fine.log`, `beta.dat` |
| B | [Output characteristics](./decks/partC_output_characteristics.in) | `out1.log` through `out4.log` |
| C | [Neutral base profiles](./decks/partC_basewidth.in) | `bw_vce1.str`, `bw_vce5.str` |
| D | [DC transfer](./decks/partD_ce_amplifier.in) | `ce_dc.log` |
| D | [2 mV transient](./decks/partD_ce_2mV.in) | `ce_2mV.log` |
| D | [50 mV transient](./decks/partD_ce_50mV.in) | `ce_50mV.log` |
| E1 | [NMOS structure and gate sweep](./decks/bonus_nmos_structure.in) | `nmos_eq.str`, `nmos_idvg.log` |
| E2–E3 | [Common-source transfer](./decks/bonus_cs_amplifier.in) | `cs_dc.log` |

### Reproducing the comparisons

1. **Early effect** — Overlay the two base-width structures in Victory Visual. Cut from (0.50, 0) to (0.50, 3.00) µm and plot hole concentration on a logarithmic axis. Compare the widths with the current ratio from `out4.log`.
2. **Amplifier gain** — Plot node 2 against node 1 for the DC sweep. For each transient, plot both nodes against time and divide the output peak-to-peak voltage by the input peak-to-peak voltage. Both runs cover two periods at 10 MHz.
3. **Matched-current comparison** — The MOSFET design bias is 1.93 V. Read the slope near 1.955 V, where the output matches the BJT at 2.40 V.

## Team

Hossam Ahmed, Omar and Nicole · ELCT B402 Semiconductors · German International University, Berlin
