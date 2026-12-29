> **This repository has been archived.** The latest version (in Korean) is at [separation-process-review/project-ipa-water-cyclohexane](https://github.com/JehyeonRyu/separation-process-review/tree/main/project-ipa-water-cyclohexane).

# IPA–Water–Cyclohexane Heterogeneous Azeotropic Distillation | Presenter's Study Notes

Separation Processes team project · Team 11 · Based on the final slide deck v4 (slides 1–12)

These notes are not a script to memorize. They are written so that the presenter understands the physical meaning of each slide and can answer the professor's questions directly. Spend the most time on **slide 3 (vapor–liquid equilibrium), slide 5 (ternary diagram), slide 6 (process design), and slide 7 (purity and recovery)**. Equations appear only where they help understanding (the slides themselves contain no equations).

> **Final basis**: decanter at 40°C, steady-state process with both recycles closed, B1 = 40 kmol/h, IPA purity 99.19 wt%, recovery 78.87%.
> Do not mix in the earlier 60°C open-loop process or the 44.1 kmol/h product case with the final results.

Related file: [Slide 6 script](script-page6.md)

## Contents

- [Slide 1 | Topic](#slide-1--topic-ipa-recovery-by-heterogeneous-azeotropic-distillation)
- [Slide 2 | Purpose and background](#slide-2--purpose-and-background-why-recover-ipa)
- [Slide 3 | The IPA–Water azeotrope](#slide-3--why-is-ipawater-hard-to-separate-by-ordinary-distillation)
- [Slide 4 | Ways past the azeotrope](#slide-4--ways-past-the-azeotrope-why-heterogeneous-azeotropic-distillation)
- [Slide 5 | Heterogeneous azeotrope and ternary diagram](#slide-5--principle-of-heterogeneous-azeotropic-distillation-and-the-ternary-diagram)
- [Slide 6 | DWSIM process design](#slide-6--dwsim-process-design-why-are-the-units-connected-this-way)
- [Slide 7 | Purity and recovery](#slide-7--process-performance-how-do-purity-and-recovery-differ)
- [Slide 8 | Validation](#slide-8--validation-why-can-we-trust-these-results)
- [Slide 9 | Limitations and improvements](#slide-9--limitations-and-directions-for-improvement)
- [Slide 10 | References](#slide-10--references-what-did-we-take-from-which-study)
- [Slide 11 | Q&A preparation](#slide-11--preparing-for-the-professors-questions)
- [Slide 12 | Conclusion](#slide-12--final-conclusion-and-closing)
- [Appendix A | Numbers to remember](#appendix-a--numbers-to-remember-before-the-presentation)
- [Appendix B | Wording to avoid](#appendix-b--wording-to-avoid-in-the-presentation)

---

## Slide 1 | Topic: IPA Recovery by Heterogeneous Azeotropic Distillation

### 1.1. What did we actually study?

This project goes beyond building a distillation column in DWSIM. We analyzed thermodynamically why IPA and water are fundamentally hard to separate, and calculated for ourselves how the phase equilibrium changes when a third component, cyclohexane, is added. We then built a continuous recovery process that uses that principle.

The study starts from this question.

> "IPA boils at a lower temperature than water, so why is it hard to reach the purity we want by repeatedly distilling IPA that contains water?"

### 1.2. Overall flow of the study

| Step | Question we asked | What we did |
|---|---|---|
| 1. Binary VLE | Why is ordinary distillation difficult? | Calculated the x-y and T-x-y diagrams for IPA–Water |
| 2. Ternary VLLE | What changes when cyclohexane is added? | Analyzed the new azeotrope, the two-liquid region, and the residue curves |
| 3. 40°C LLE | In what ratio does the condensate split? | Calculated the liquid–liquid equilibrium and lever rule in Python |
| 4. DWSIM | How is this principle applied to an actual process? | Built 2 distillation columns, 1 decanter, and 2 recycles |
| 5. Performance | How clean is the product, and how much was recovered? | Evaluated purity, recovery, material balance, and heat duty |

The thermodynamic analysis and the process simulation play different roles. The phase-equilibrium calculations explain the separation principle, while DWSIM calculates what the process delivers at the specified operating conditions. The 40°C Python LLE is a cross-check, calculated separately using the overall condensate composition from DWSIM as its input.

> **Transition line**: To get around the azeotrope between IPA and water, we studied heterogeneous azeotropic distillation using cyclohexane. We first calculated the phase equilibrium ourselves, then built a process with recycles on that basis and evaluated the purity and recovery of IPA.

---

## Slide 2 | Purpose and Background: Why Recover IPA?

### 2.1. Why IPA is used as a cleaning agent and solvent

The structure of IPA (isopropyl alcohol) is (CH₃)₂CHOH. A single molecule contains both a polar OH group, which likes water, and a hydrocarbon part, which likes organic matter.

- The OH group forms hydrogen bonds with water.
- The hydrocarbon part interacts with nonpolar organic matter.
- As a result, IPA mixes well with water, has an affinity for many organic compounds, and is volatile enough to be removed easily after cleaning.

This is why IPA is used in semiconductor and display cleaning and in many chemical processes. Once water gets mixed in during use, however, the composition no longer matches the high-purity feedstock, so the water and impurities must be removed before the IPA can be reused.

The purpose of recovering waste IPA is to reduce raw-material use and the waste burden. This study did not quantify actual cost savings or environmental impact.

### 2.2. Judging by pure-component boiling points alone, shouldn't it be easy?

| Substance | Normal boiling point at 1 atm (approx.) |
|---|---|
| IPA | 82.4°C |
| Water | 100°C |

At first it looks as if we could simply evaporate the IPA and leave the water behind. In a mixture, however, vapor–liquid equilibrium depends not only on the pure-component boiling points but also on the liquid composition and the intermolecular interactions.

When water and IPA mix, the vapor pressure deviates from ideal-solution behavior, which produces an **azeotropic mixture** that boils at an even lower temperature than pure IPA. That is why ordinary distillation alone cannot easily concentrate the current feed to the target purity.

### 2.3. Why did we set the target at 99 wt%?

99 wt% is a **performance target** set by the team, meaning at least 99 kg of IPA in every 100 kg of final product. It is not a certified specification for any particular industry.

For semiconductor cleaning chemicals, moisture, metals, particles, and organic impurities are controlled separately for each application, in addition to the purity of the main component. Reaching 99 wt% therefore does not allow us to claim that the product meets an actual semiconductor cleaning specification.

**Likely questions**

- **Q. Why 99%, rather than 99.9% or 99.999%?**
  This study does not aim to certify an ultra-high-purity product. Its purpose is to check whether heterogeneous azeotropic distillation can get past the azeotropic limit of ordinary distillation, so the team chose 99 wt% as its reference target.
- **Q. Does recovering IPA always save money?**
  It may reduce raw-material use, but distillation energy, equipment cost, and solvent losses also have to be considered. We did not directly compare the economics in this study.

> **Link to the next slide**: Even though IPA boils at a lower temperature than water, it is hard to concentrate it to high purity by ordinary distillation at our chosen feed conditions. The reason is the azeotrope shown in the next graph.

---

## Slide 3 | Why Is IPA–Water Hard to Separate by Ordinary Distillation?

### 3.1. The basic principle of distillation: liquid and vapor have different compositions

Distillation relies on the fact that when a mixture is heated, the liquid and vapor have different compositions. For example, in our NRTL calculation a liquid of 50 mol% IPA and 50 mol% water boils at about 80.35°C, and the equilibrium vapor composition is as follows.

| State | IPA | Water |
|---|---|---|
| Liquid before evaporation | 50.00 mol% | 50.00 mol% |
| Equilibrium vapor | 60.54 mol% | 39.46 mol% |

Collecting and condensing the vapor gives a liquid richer in IPA than the original. Repeating this is the basic idea of distillation, and the equilibrium stages of a column carry it out continuously by contacting rising vapor with descending liquid.

For IPA–Water, however, the difference between the liquid and vapor compositions shrinks as the azeotrope is approached, and the enrichment effect disappears.

### 3.2. What is NRTL and why do we need it?

Raoult's law for an ideal solution:

$$
y_i P = x_i P_i^{\mathrm{sat}}
$$

Here $x_i$ is the liquid mole fraction, $y_i$ is the vapor mole fraction, $P$ is the total pressure, and $P_i^{\mathrm{sat}}$ is the saturation vapor pressure of the pure component.

Real IPA–Water is not an ideal solution, so we include the activity coefficient $\gamma_i$, which accounts for liquid-phase nonideality. At low pressure, where the vapor can be approximated as an ideal gas, the modified Raoult's law applies.

$$
y_i P = x_i \gamma_i P_i^{\mathrm{sat}}
$$

The activity coefficient shows how much the activity of a component differs from that in an ideal solution at the same temperature and composition.

- $\gamma = 1$: same behavior as an ideal solution
- $\gamma > 1$: positive deviation
- $\gamma < 1$: negative deviation

NRTL (Non-Random Two-Liquid) is a liquid-phase thermodynamic model for calculating this activity coefficient. It uses the idea that the **local composition** around a given molecule can differ from the overall average composition. Although "Two-Liquid" is in the name, the model can also be used for VLE with a single liquid phase.

Thermodynamically, it uses the relationship between the partial molar excess Gibbs energy and the activity coefficient.

$$
\ln \gamma_i = \frac{\bar{G}_i^{E}}{RT} = \left[ \frac{\partial \left( n G^{E}/RT \right)}{\partial n_i} \right]_{T,\,P,\,n_{j \ne i}}
$$

The Antoine equation gives the saturation vapor pressure of a pure component. NRTL and Antoine have different roles.

| Model | What it calculates |
|---|---|
| NRTL | Activity coefficient γ in the mixture |
| Antoine | Saturation vapor pressure of the pure component |
| Equilibrium equations | Actual bubble-point temperature and vapor composition |

### 3.3. Why the azeotrope occurs: relative volatility becomes 1

Relative volatility is the ratio of the vapor–liquid distribution ratios (K-values) of two components. With the modified Raoult's law it becomes:

$$
K_i = \frac{y_i}{x_i} = \frac{\gamma_i P_i^{\mathrm{sat}}}{P},
\qquad
\alpha_{\mathrm{IPA,W}} = \frac{K_{\mathrm{IPA}}}{K_{\mathrm{W}}} = \frac{\gamma_{\mathrm{IPA}} P_{\mathrm{IPA}}^{\mathrm{sat}}}{\gamma_{\mathrm{W}} P_{\mathrm{W}}^{\mathrm{sat}}}
$$

If $\alpha = 1$ at some composition, the two components have equal distribution ratios. In a binary system the mole fractions sum to 1, so the liquid and vapor compositions become identical. This is the **azeotrope**.

In other words, separation fails at the azeotrope not because the two pure components have the same boiling point, but because the equilibrium vapor and liquid have the same composition there.

### 3.4. How to read the x-y graph on the left of the slide

- Horizontal axis x: mole fraction of IPA in the liquid
- Vertical axis y: mole fraction of IPA in the vapor in equilibrium with that liquid
- Blue curve: vapor–liquid equilibrium curve calculated with Wang NRTL
- Diagonal y = x: where liquid and vapor have the same composition
- Green experimental points: vapor–liquid equilibrium data from Li et al. (2008)

| Composition | Vapor–liquid relationship | Meaning for distillation |
|---|---|---|
| Left of the azeotrope | y > x | The vapor is richer in IPA, so IPA concentrates toward the top |
| At the azeotrope | y = x | No composition change through evaporation or condensation |
| Right of the azeotrope | y < x | The remaining liquid can become richer in IPA than the vapor |

The IPA mole fraction of our feed is **0.61032** and the azeotrope at atmospheric pressure is at about **0.69109**, so the feed lies to the left of the azeotrope. Even though ordinary binary distillation concentrates IPA toward the top, the azeotrope is the limit.

> **Caution**: This does not mean that mixtures above 69.1 mol% IPA cannot exist. It means that, starting below the azeotrope, ordinary binary distillation at the same pressure cannot easily get past it.

### 3.5. How to read the T-x-y graph on the right of the slide

The bubble point is the temperature at which the first bubble forms when a liquid is heated at constant pressure, and the dew point is the temperature at which the first droplet forms when a vapor is cooled. Vapor and liquid coexist in the region between the two curves. In our graph the two curves meet at a temperature minimum at an intermediate composition.

| Item | Calculated result |
|---|---|
| Binary azeotrope composition | x = y = 0.69109 |
| Binary azeotrope temperature | 79.93°C |
| Calculated boiling point of pure IPA | about 82.25°C |
| Calculated boiling point of pure water | about 99.99°C |

The azeotropic mixture boils at a lower temperature than both pure IPA and pure water, so it is called a **minimum-boiling azeotrope**.

### 3.6. How did we calculate the graphs ourselves?

We used the NRTL parameters and Antoine coefficients from Wang et al. (1998). Varying the liquid IPA mole fraction from 0 to 1, we used Python to find the bubble-point temperature at which the total equilibrium vapor pressure equals 1 atm, then calculated the equilibrium vapor composition at that temperature.

$$
\sum_i x_i \gamma_i(T, \mathbf{x}) P_i^{\mathrm{sat}}(T) = P = 1\ \mathrm{atm}
$$

Plotting the same results in x-y coordinates gives the left graph, and plotting them in x-T and y-T coordinates gives the right graph. We plotted the 11 experimental points from Li et al. (2008) separately and evaluated the error. The final calculation did not re-regress the Wang parameters against the Li data.

**Likely questions**

- **Q. Why does adding more stages not help at the azeotrope?**
  At the azeotrope the equilibrium vapor and liquid have the same composition, so a stage gives no enrichment. Adding stages cannot get past the binary azeotropic limit.
- **Q. Did you fit the NRTL parameters yourselves?**
  The final model uses Wang's literature parameters. The Li data were used only for comparison with the predictions of the final model.

> **Link to the next slide**: The IPA concentration in the feed is below the azeotrope, so repeating ordinary distillation at the same pressure cannot easily reach the target purity. We therefore need to change the equilibrium of the mixture itself or combine distillation with another separation principle.

---

## Slide 4 | Ways Past the Azeotrope: Why Heterogeneous Azeotropic Distillation?

### 4.1. Pressure-swing distillation

The composition and temperature of an azeotrope can change with pressure. For example, if the azeotropic composition were 70% at low pressure and 80% at high pressure, two columns at different pressures could each overcome the azeotropic limit of the other (these numbers are hypothetical and only illustrate the principle).

- Advantage: no third component is added.
- Considerations: the azeotropic composition must shift enough with pressure, and the equipment cost and energy of operating at two different pressures have to be weighed.

### 4.2. Extractive distillation

A solvent, usually high-boiling, is added to change the activity coefficients of the two components by different amounts. If $\alpha = 1$ at the original azeotrope, a suitable solvent moves $\alpha$ away from 1 and makes separation possible again. The key is not adding a high-boiling substance as such, but **changing the relative volatility**. An additional step to separate and reuse the solvent may also be needed.

### 4.3. Heterogeneous azeotropic distillation

An entrainer that forms a new low-boiling heterogeneous azeotrope, such as cyclohexane, is added. A mixture close to the azeotrope is sent overhead, condensed, and split into two liquid phases, and each phase is sent along a different path to bypass the limit of the original vapor–liquid equilibrium.

| Method | Key principle | Main considerations |
|---|---|---|
| Pressure-swing distillation | Azeotropic composition changes with pressure | Pressure sensitivity of the azeotropic composition |
| Extractive distillation | Relative volatility changes with a solvent | Solvent selectivity and recovery |
| Heterogeneous azeotropic distillation | New azeotrope + liquid–liquid separation | Formation of two liquid phases and entrainer recycle |

We chose heterogeneous azeotropic distillation because we could directly analyze the immiscibility of cyclohexane and the ternary phase equilibrium, and design a structure that recycles both the solvent and IPA by means of a decanter.

**Likely questions**

- **Q. Is this method more economical than pressure-swing or extractive distillation?**
  We did not compare the economics of the three processes, so we cannot say. This study focuses on the thermodynamic feasibility of heterogeneous azeotropic distillation and the performance of the recovery process with recycles.
- **Q. What is an entrainer?**
  A substance added to the mixture to change its equilibrium behavior and open a new separation path. Here we used cyclohexane.

> **Link to the next slide**: The method we chose forms a new azeotrope and also lets us split the condensate into two liquid phases. We confirmed the principle on a ternary diagram.

---

## Slide 5 | Principle of Heterogeneous Azeotropic Distillation and the Ternary Diagram

This is the core theory of the presentation. Memorizing only "the azeotropic temperature drops, so it separates" is not enough. The real point is to **create a new low-boiling azeotrope, condense it to form two different liquid phases, and send each phase along a different path**.

### 5.1. The real reason the azeotropic temperature drops: nonideal intermolecular interactions

Water is a polar molecule, and water molecules form hydrogen bonds with one another. Cyclohexane is a nonpolar hydrocarbon, so it does not fit well into the hydrogen-bond network of water.

Intuitively, we can say "they do not like to mix". More precisely, the interactions between unlike molecules are relatively unfavorable, so the free energy of mixing shows strong nonideality, which is reflected in the activity coefficients and in liquid–liquid separation.

A mixture boils when the sum of the equilibrium partial pressures of its components equals the external pressure.

$$
P = \sum_i x_i \gamma_i P_i^{\mathrm{sat}}(T)
$$

If positive nonideality ($\gamma_i > 1$) raises the total equilibrium vapor pressure at a given temperature, the mixture can reach the external pressure at a lower temperature. This equation is for a single liquid phase; when two liquid phases are present, each must be in equilibrium with the common vapor phase.

| Mixture | Azeotropic temperature |
|---|---|
| IPA–Water | 79.93°C |
| IPA–Water–Cyclohexane | **63.87°C** |

The difference is about 16°C. A large activity coefficient does not mean that every mixture forms an azeotrope, though. The actual equilibrium equations have to be solved to confirm that an azeotrope exists.

### 5.2. Why does cyclohexane carry water up to the top?

Composition of the new azeotropic vapor:

| Component | Mole fraction |
|---|---|
| IPA | 0.2561 |
| Cyclohexane | 0.5283 |
| Water | 0.2156 |

Pure water boils at about 100°C at 1 atm, but in this azeotropic mixture about 21.56 mol% of the vapor is water even at about 63.87°C. The low-boiling vapor mixture containing cyclohexane opens a new path for moving water toward the top, which we can describe as "carrying the water up".

Do not explain it as "the lowest-boiling substance always goes up first". The actual top and bottom compositions are determined by the vapor–liquid equilibrium on each stage, the reflux, the feed composition, the number of stages, the material balance, and the operating conditions.

In the final DWSIM model, the T-101 top temperature was about **64.12°C**, and the top vapor composition was also close to the theoretical azeotrope.

### 5.3. Heterogeneous versus homogeneous azeotropes

In a homogeneous azeotrope, a single liquid phase and the vapor have the same composition. In a heterogeneous azeotrope, two different liquid phases and one vapor phase are in equilibrium.

Neither liquid phase has the same composition as the vapor on its own. The **overall liquid composition**, obtained by combining the two liquid phases in the right molar ratio, matches the azeotropic vapor composition.

$$
y_i = \beta\, x_i^{A} + (1-\beta)\, x_i^{O}
$$

$\beta$ is the fraction of the total liquid moles that is in the aqueous phase (A).

| Azeotrope at 63.87°C | Vapor V | Aqueous phase A | Organic phase O |
|---|---|---|---|
| IPA | 25.61% | 40.18% | 17.21% |
| Cyclohexane | 52.83% | 2.76% | 81.69% |
| Water | 21.56% | 57.06% | 1.10% |

All values are on a mole basis. (Solving the IPA equation with this table gives $\beta \approx 0.366$, and this value also reproduces the cyclohexane and water compositions.)

Condensing the heterogeneous azeotropic vapor does not leave us with a single product; it can be split into two liquid phases of different composition. **We do not remove the azeotrope. We use a new azeotrope plus liquid–liquid separation as an additional means of separation.**

### 5.4. Why did we draw a ternary diagram?

The mole fractions of three components always sum to 1, so there are only two independent variables. A composition can therefore be shown as one point on a flat triangle.

- Top vertex: pure IPA
- Bottom-left vertex: pure water
- Bottom-right vertex: pure cyclohexane
- On an edge: only two components present
- Inside: all three components present

Example: (IPA, CyH, Water) = (0.30, 0.20, 0.50) is a point inside the triangle. We converted the compositions calculated in Python into plane coordinates and plotted them. The points were not placed by eye.

### 5.5. How to read the lines in Figure 3

| Element | Physical meaning | Use in this study |
|---|---|---|
| Blue binodal | Boundary of the equilibrium liquid compositions where two liquid phases coexist | Basis for liquid–liquid separation in the decanter |
| Blue tie-lines | Connect the compositions of two liquid phases in equilibrium | Composition of each liquid phase after separation |
| Pink residue curves | Direction in which the remaining liquid composition moves as vapor leaves in simple distillation | Understanding distillation behavior and reachable compositions |
| Purple distillation boundary | Boundary between regions with different residue-curve behavior | Understanding constraints on distillation paths |
| Plait point | Limiting point where the two liquid phases become identical | Tie-line length approaches 0 |

The parts most directly linked to the current DWSIM model are the **two-liquid region and the tie-lines**. The residue curves and distillation boundary help explain the overall distillation behavior; we did not use them directly to set the 8 stages or the feed stages.

> **Keep the temperatures apart**: The blue curve and tie-lines come from a 1 atm **isobaric VLLE** calculation, so the equilibrium temperature can differ from point to point. The orange AO–Inlet–OR line is a separate **40°C isothermal LLE** result. Do not describe the whole blue region as the 40°C isothermal LLE boundary.

### 5.6. Why cool to 40°C?

63.87°C is the theoretical temperature of the ternary heterogeneous azeotrope, and 40°C is the operating temperature of the decanter in the simulation.

Vapor leaves the top of T-101 at about 64.12°C. When it is condensed in E-101 and cooled to 40°C, the liquid equilibrium state can change even though the overall composition stays the same, because the NRTL activity coefficients and the compositions of the two equilibrium liquid phases depend on temperature.

40°C is a **reference operating condition**, not the result of an optimization. We confirmed that the mixture splits into two liquid phases at this temperature.

### 5.7. How were the orange points AO, Inlet, and OR determined?

Inlet is the overall composition of the condensate entering the decanter and comes from the DWSIM result for T-101. Using this composition, the temperature, and the Wang NRTL parameters, we solved the liquid–liquid equilibrium separately in Python.

At constant temperature and pressure, the stable state is the one with the lowest total Gibbs energy. When a liquid splits into two phases, each component must have the same chemical potential in both.

$$
\mu_i^{A} = \mu_i^{O}
$$

If both liquid phases use the same reference state, this becomes:

$$
x_i^{A} \gamma_i^{A} = x_i^{O} \gamma_i^{O}
\qquad (i = \mathrm{IPA},\ \mathrm{CyH},\ \mathrm{W})
$$

Even if the concentrations in the two liquid phases differ, equal chemical potentials mean an equilibrium with no net mass transfer is possible. In Python we calculated the two liquid compositions that satisfy this condition and the overall material balance at the same time.

| Component (mol%) | Inlet | AO (aqueous) | OR (organic) |
|---|---|---|---|
| IPA | 25.88 | 44.09 | 14.31 |
| Cyclohexane | 53.30 | 3.49 | 84.95 |
| Water | 20.82 | 52.42 | 0.74 |

AO is rich in water but still contains 44.09 mol% IPA. OR is rich in cyclohexane and contains only about 0.74 mol% water. The organic phase is therefore sent back to T-101 to reuse the solvent, and the aqueous phase is not discarded but sent to T-102 to recover more IPA. **This is why a second distillation column is needed.**

### 5.8. Lever rule: composition alone gives the amount of each liquid phase

The two ends of the tie-line are the compositions of the two liquid phases in equilibrium, and Inlet in the middle is the overall average composition before separation. Inlet is not a third liquid phase.

The overall composition is the mole-weighted average of the two liquid phases.

$$
F\, z_i = A\, x_i^{A} + O\, x_i^{O}, \qquad F = A + O
$$

Rearranging the IPA equation:

$$
\frac{A}{F} = \frac{z_{\mathrm{IPA}} - x_{\mathrm{IPA}}^{O}}{x_{\mathrm{IPA}}^{A} - x_{\mathrm{IPA}}^{O}}
= \frac{0.25882 - 0.14312}{0.44095 - 0.14312} \approx 0.3885
$$

On the ternary diagram this equals the distance from Inlet to the opposite end, OR, divided by the full tie-line length. Inlet lies closer to the organic side, so there is more organic phase.

| Split of the 40°C condensate | Mole fraction of total | Flow rate (kmol/h) |
|---|---|---|
| AO (aqueous) | 38.85% | 87.84 |
| OR (organic) | 61.15% | 138.27 |
| Total | 100% | 226.12 |

Python and DWSIM gave matching results with the same NRTL model and the same overall condensate composition and flow rate. This checks the **consistency** of the LLE implementation and the material balance; it does not replace external experimental validation.

**Likely questions**

- **Q. Why go to the trouble of drawing a ternary diagram?**
  To confirm the new azeotrope and the possibility of liquid–liquid separation, and to obtain the post-separation compositions and lever-rule split of the 40°C LLE quantitatively.
- **Q. If there is a new azeotrope, how does it overcome the original azeotropic limit?**
  We do not remove the new azeotrope. When condensed, it splits into two liquid phases of different composition, so we use the extra degree of freedom of sending each phase along a different path.
- **Q. Did you choose the AO and OR compositions at 40°C arbitrarily?**
  No. We took the overall condensate composition from DWSIM and calculated the equilibrium compositions at those conditions separately in Python with Wang NRTL.
- **Q. What is the difference between the blue and orange tie-lines?**
  Blue is the 1 atm isobaric VLLE result, where the temperature can vary. Orange is the 40°C isothermal LLE result.
- **Q. Can't the aqueous phase simply be discarded?**
  AO contains about 44.09 mol% IPA. Discarding it would lose a lot of IPA, so we added a recovery column.

> **Link to the next slide**: We confirmed that the mixture really does split into an aqueous and an organic phase at 40°C, and that a considerable amount of IPA remains in the aqueous phase. We therefore built a structure that recycles the organic phase to the first column and separates the aqueous phase again in a second column.

---

## Slide 6 | DWSIM Process Design: Why Are the Units Connected This Way?

We have now confirmed that liquid–liquid separation is possible and that the two liquid phases have different compositions. Next we design a process that uses this property to produce IPA continuously. When looking at the flowsheet, following **where each substance enters, why it leaves that way, and why it comes back** matters more than the unit names.

### 6.1. Overall process structure

```
Fresh feed FF + make-up CyH + recycle D2 ──▶ mixer M-101 ──▶ azeotropic column T-101
T-101 bottoms ──▶ IPA product B1
T-101 top V1 ──▶ condenser/cooler E-101 ──▶ 40°C decanter V-101 ──▶ aqueous AO / organic OR
Organic OR ──▶ recycled to T-101 (solvent reuse)
Aqueous AO ──▶ recovery column T-102 ──▶ bottoms B2 (water-rich, discharged)
                                     └─▶ distillate D2 ──▶ recycled to the mixer (further IPA recovery)
```

| Main stream | Flow rate (kmol/h) | Physical meaning |
|---|---|---|
| FF | 82.3848 | IPA–Water mixture entering from outside |
| CyH make-up | 0.2000 | Replaces solvent losses |
| D2 | 45.2598 | IPA-containing stream returned from the recovery column |
| Mixed feed | 127.8447 | FF + CyH make-up + D2 |
| OR | 138.2732 | Recycled organic phase from the decanter |
| V1 | 226.1178 | T-101 top vapor |
| B1 | 40.0000 | IPA product |
| AO | 87.8446 | Decanter aqueous phase, feed to T-102 |
| B2 | 42.5847 | Water-rich discharge |

For the process as a whole, only the fresh feed and make-up solvent enter from outside, and only B1 and B2 finally leave. The other recycle streams circulate inside the process. There is no separate gas discharge (0).

### 6.2. STEP 1 — Mixer M-101

| Item | Condition |
|---|---|
| Total molar flow | 82.3848 kmol/h |
| IPA mole fraction | 0.61032 |
| Water mole fraction | 0.38968 |
| Feed temperature | 60°C |
| Pressure | 1 atm |

The feed contains no cyclohexane. It carries about 50.28 kmol/h of IPA and about 32.10 kmol/h of water. The mixer receives the fresh feed, 0.20 kmol/h of make-up cyclohexane, and 45.26 kmol/h of D2 returning from the recovery column.

$$
F_{\mathrm{mix}} = 82.3848 + 0.2000 + 45.2598 \approx 127.84\ \mathrm{kmol/h}
$$

The mixer outlet flow is larger than the fresh feed because recovered material comes back. No new material has been created.

OR from the decanter does not go through the mixer; it enters T-101 separately. Do not confuse the two recycle paths.

### 6.3. STEP 2 — Azeotropic column T-101

The main job of the first column is to **obtain high-purity IPA as the bottoms product**.

About 127.84 kmol/h of mixed feed and about 138.27 kmol/h of cyclohexane-rich OR enter the column. Heat supplied by the reboiler at the bottom generates vapor that rises, and as rising vapor and descending liquid repeatedly make contact in the column, material moves according to the distribution ratios on each stage.

With cyclohexane present, the top vapor can approach the low-boiling ternary heterogeneous azeotrope. Water and cyclohexane therefore leave at the top together with some of the IPA, and an IPA-rich mixture remains at the bottom.

| Item | Top V1 | Bottoms B1 |
|---|---|---|
| Flow rate (kmol/h) | 226.12 | 40.00 |
| Temperature | about 64.12°C | about 81.68°C |
| IPA (mol%) | 25.88 | 99.14 |
| Cyclohexane (mol%) | 53.30 | 0.50 |
| Water (mol%) | 20.82 | 0.36 |

The theoretical ternary azeotropic temperature is 63.87°C, and the calculated top temperature of the column with a finite number of stages is 64.12°C. Both the composition and the temperature are close to the azeotrope but not identical to it.

**Water is the high-boiling component, so why does it go to the top?** Distillation behavior cannot be judged from pure-component boiling points alone. What matters is the activity coefficients, vapor–liquid equilibrium, azeotropes, and operating conditions of the ternary system. The separation strategy of this process is to obtain a vapor close to a low-boiling azeotrope that contains water.

### 6.4. STEP 3 — Condenser/cooler E-101

The top vapor cannot go straight into the decanter. It has to be condensed before it can split into two liquid phases. E-101 removes heat to condense the vapor and cool it to 40°C.

| Item | Cooler inlet | Cooler outlet |
|---|---|---|
| Temperature | about 64.12°C | 40°C |
| Total flow | 226.12 kmol/h | 226.12 kmol/h |
| Overall IPA mole fraction | 0.25882 | 0.25882 |
| Overall water mole fraction | 0.20816 | 0.20816 |

No material leaves in the cooler, so the overall composition and flow rate stay the same. The change in temperature changes the phase equilibrium, however, and at these conditions the liquid can split into two phases.

### 6.5. STEP 4 — Decanter V-101

The decanter separates the two different liquid phases. No reaction or further distillation takes place in it. This is where the 40°C LLE and lever rule described earlier actually apply.

| Item | AO (aqueous) | OR (organic) |
|---|---|---|
| Total flow (kmol/h) | 87.84 | 138.27 |
| IPA (mol%) | 44.09 | 14.31 |
| Water (mol%) | 52.42 | 0.74 |
| Cyclohexane (mol%) | 3.49 | 84.95 |
| Molar split | 38.85% | 61.15% |

Two liquid phases form because water and cyclohexane are immiscible. In real equipment the two layers are separated by their density difference and sufficient residence time. The split above is a **molar ratio**, not a layer height or volume ratio.

### 6.6. STEP 5 — First recycle, OR: reusing the solvent

OR contains 84.95 mol% cyclohexane and only about 0.74 mol% water. Returning this organic phase to T-101 lets us use the entrainer repeatedly.

OR does not have to be purified to pure cyclohexane before it is returned. In this case the entire organic phase is recycled, and the IPA and water remaining in OR are included in the T-101 material balance.

### 6.7. STEP 6 — Recovery column T-102: recovering the IPA left in the aqueous phase

The IPA concentration in AO is 44.09 mol%. Discarding it as wastewater would lose a lot of IPA. The IPA flow in AO is:

$$
\dot{n}_{\mathrm{IPA,AO}} = 87.8446 \times 0.440945 \approx 38.73\ \mathrm{kmol/h}
$$

We therefore added a second column that recovers IPA and solvent from the aqueous phase and discharges water.

| Item | Feed AO | Distillate D2 | Bottoms B2 |
|---|---|---|---|
| Total flow (kmol/h) | 87.84 | 45.26 | 42.58 |
| IPA (mol%) | 44.09 | 62.11 | 24.95 |
| Water (mol%) | 52.42 | 31.12 | 75.05 |
| Cyclohexane (mol%) | 3.49 | 6.77 | almost 0 |

In T-102, IPA concentrates toward the top and water toward the bottom. The separation is not complete, though, since about 25 mol% IPA remains in B2.

### 6.8. STEP 7 — Second recycle, D2: another chance to turn IPA into product

The IPA-rich D2 is returned to the mixer.

$$
\dot{n}_{\mathrm{IPA,D2}} = 45.2598 \times 0.6211 \approx 28.11\ \mathrm{kmol/h},
\qquad
\dot{n}_{\mathrm{IPA,B2}} = 42.5847 \times 0.24947 \approx 10.62\ \mathrm{kmol/h}
$$

Of the roughly 38.73 kmol/h of IPA in AO, about 28.11 kmol/h returns to the process in D2, and the remaining 10.62 kmol/h or so leaves in B2.

This 28.11 kmol/h is **not the final amount recovered**. It is IPA still circulating inside the process; the final recovery is calculated from the IPA that leaves the process in B1.

> **The main purpose of the OR recycle is to reuse cyclohexane, and the main purpose of the D2 recycle is to recover IPA from the aqueous phase.** Explaining the two paths separately makes the purpose of the process easy to follow.

### 6.9. Why the top vapor flow is larger than the fresh feed

The fresh feed is 82.38 kmol/h, but V1 is 226.12 kmol/h. This looks like a violation of mass conservation, but it is normal because of the recycles. Overall material balance on T-101:

$$
\underbrace{127.8447}_{\text{mixed feed}} + \underbrace{138.2732}_{\text{OR}} \approx 266.12
\;=\;
\underbrace{40.0000}_{\text{B1}} + \underbrace{226.1178}_{\text{V1}} \approx 266.12\ \mathrm{kmol/h}
$$

The recycled liquid is distilled as well, so the top flow can be larger than the fresh feed. Recycling lets us use the solvent and IPA repeatedly, but it can also increase the internal heating and cooling load, so economic optimization is needed too.

### 6.10. Why is only 0.20 kmol/h of cyclohexane made up?

External make-up and internal recycle are different concepts. Most of the cyclohexane circulates inside the process, and only a small part leaves as an impurity in the product. The cyclohexane lost in B1 is:

$$
\dot{n}_{\mathrm{CyH,B1}} = 40.00 \times 0.0050 \approx 0.20\ \mathrm{kmol/h}
$$

This is almost equal to the specified make-up of 0.20 kmol/h. At steady state, make-up and loss are balanced, so the solvent neither accumulates nor runs out. The initial solvent inventory needed for start-up and the start-up procedure were not evaluated in this steady-state calculation.

### 6.11. Why were the operating conditions set this way?

| Item | Reference value | Basis and cautions |
|---|---|---|
| Pressure | 1 atm | Phase-equilibrium calculation and reference operating condition |
| Thermodynamic model | Wang NRTL | Property parameters from the literature |
| Fresh feed | 82.3848 kmol/h | Existing feed design basis |
| Reference top vapor flow V1 | 226.11776 kmol/h | Idealized material balance following a literature method |
| T-101 | 8 stages | Reference number of stages adopted in the preliminary design |
| T-102 | 8 stages | Reference number of stages adopted in the preliminary design |
| Decanter temperature | 40°C | Reference operating temperature for liquid–liquid separation |
| Total B1 flow | 40 kmol/h | Product flow specified by the designer |
| T-102 reflux ratio | 2.0 | Reference operating condition |
| B2/AO | 48.477% | Separate preliminary material-balance solution matched to the reference V1 |
| CyH make-up | 0.20 kmol/h | Specified reference make-up flow |

- We specified the B1 flow rate directly, but **the IPA purity of 99.19 wt% is a calculated result, not a specified value**.
- The reference V1 comes from the earlier idealized material-balance construction. We set the recovery-column discharge ratio from a preliminary material-balance solution that satisfies it, and the final DWSIM model did not force V1 and the absolute B2 flow at the same time. The agreement of V1 with the earlier calculation therefore reflects the design basis; it is not an independent validation of a prediction.
- 8 stages, a reflux ratio of 2.0, and a 40°C decanter are a **reference operating point**; we do not claim they are optimal. The DWSIM stage count may include the reboiler and condenser, so keep it distinct from the actual number of trays as well.
- The reflux ratio is usually $R = L/D$, the liquid flow $L$ returned to the column from the overhead condensate divided by the distillate flow $D$. **The OR and D2 recycle flows that circulate through the whole process are not the same measure as the internal reflux ratio.**

**Likely questions**

- **Q. Why are two distillation columns needed?**
  T-101 produces the final IPA product. T-102 recovers more IPA from the decanter's aqueous phase and discharges water.
- **Q. Why is OR reused while AO is distilled again?**
  OR is rich in cyclohexane and can be reused as the entrainer. AO contains a lot of water and IPA and needs further separation.
- **Q. How do you know that 8 stages is optimal?**
  We did not determine an optimal number of stages. We adopted 8 as the reference for both columns and then analyzed the closed-loop steady-state performance.
- **Q. Why is the top vapor flow 226.12?**
  It reflects the reference flow obtained from the earlier idealized material-balance calculation. Do not describe it as a number copied from the literature or as a newly found optimum.

> **Link to the next slide**: We closed both recycles and carried out the steady-state calculation. Now we will evaluate two things separately: the quality of the IPA product that actually leaves the process, and how much of the IPA in the feed was recovered.

---

## Slide 7 | Process Performance: How Do Purity and Recovery Differ?

### 7.1. Purity: how clean is the product?

The final product B1 is 40 kmol/h with an IPA mole fraction of 0.9914288.

$$
\dot{n}_{\mathrm{IPA,B1}} = 40.00 \times 0.9914288 \approx 39.66\ \mathrm{kmol/h}
$$

The target purity is a **mass fraction (wt%)**, not a mole fraction. The components have different molar masses, so we convert.

$$
w_i = \frac{x_i M_i}{\sum_j x_j M_j}
\qquad
(M_{\mathrm{IPA}} \approx 60.10,\ M_{\mathrm{CyH}} \approx 84.16,\ M_{\mathrm{W}} \approx 18.02\ \mathrm{g/mol})
$$

| Component in B1 | Mole basis | Mass basis |
|---|---|---|
| IPA | 99.14% | **99.19%** |
| Cyclohexane | 0.50% | 0.70% |
| Water | 0.36% | 0.11% |

Cyclohexane has a larger molar mass than IPA, so its mass fraction is higher than its mole fraction; for water it is the other way around. The product purity of 99.19 wt% meets the team target of 99 wt%.

### 7.2. Recovery: how much of the IPA we put in did we get back?

Purity is the **fraction of the product that is IPA**, and recovery is the **fraction of the IPA fed that leaves as product**.

Example: if the feed contains 100 kg of IPA and 50 kg of it is obtained as completely pure product, the purity is 100% but the recovery is only 50%. Conversely, even with high recovery, the purity can be low if impurities are mixed in.

| Metric | Denominator | Meaning |
|---|---|---|
| Product purity | Total mass of the product | Product quality |
| IPA recovery | IPA in the external fresh feed | How well the feed is used |

When comparing the inlet and outlet of the same component, IPA, recovery is the same on a mole or mass basis because the molar mass cancels between numerator and denominator.

### 7.3. Calculating the overall recovery

$$
\dot{n}_{\mathrm{IPA,FF}} = 82.3848 \times 0.61032 \approx 50.28\ \mathrm{kmol/h}
$$

$$
\dot{n}_{\mathrm{IPA,B1}} = 40.00 \times 0.9914288 \approx 39.66\ \mathrm{kmol/h}
$$

$$
\text{Recovery} = \frac{39.66}{50.28} \times 100 \approx 78.87\%
$$

> **Final performance**: IPA product purity 99.19 wt% / overall IPA recovery 78.87%. High purity does not automatically mean high recovery.

Do not add the IPA returning in OR or D2 to the denominator. That would count the same material repeatedly.

### 7.4. Where is the IPA that was not recovered?

| External IPA balance | IPA flow (kmol/h) | Relative to fresh IPA |
|---|---|---|
| Fresh feed | 50.28 | 100% |
| B1, final product | 39.66 | 78.87% |
| B2, water-side discharge | about 10.62 | 21.13% |

B2 is not pure water but a water-rich mixture. Its IPA mole fraction is about 0.24947, so:

$$
\dot{n}_{\mathrm{IPA,B2}} = 42.5847 \times 0.24947 \approx 10.62\ \mathrm{kmol/h}
$$

This IPA leaves the process, which tells us that this is the loss point to improve.

### 7.5. An important limit: is improving the recovery column enough?

It is important that the total B1 flow is currently **specified** at 40 kmol/h. Even if B1 were completely pure IPA, the maximum recovery would be:

$$
R_{\max} = \frac{40.00}{50.28} \times 100 \approx 79.55\%
$$

Raising the reflux ratio of the recovery column alone therefore cannot give a recovery of 90–95%. To raise recovery substantially, the B1 flow must also increase, and the operating conditions of both columns must be changed together so that purity is maintained at the higher product flow.

**Likely questions**

- **Q. If the purity is 99%, why is the recovery only about 79%?**
  Purity and recovery are different metrics, and the specified product flow limits the recovery. Some IPA is lost in B2.
- **Q. With recycling, shouldn't the recovery be 100%?**
  Recycling is a structure that reduces losses; it does not guarantee that all the IPA is recovered. At the current separation performance and product flow, IPA remains in B2.
- **Q. How much did recovery increase compared with no recycle?**
  We did not simulate a no-recycle case at the same conditions, so we do not claim a quantitative increase. Explain the final closed-loop recovery of 78.87% separately from the amount of IPA recycled internally in D2.

---

## Slide 8 | Validation: Why Can We Trust These Results?

A converged DWSIM model does not mean that the results match reality. Even a wrong property model can give a numerical solution that satisfies the equations. We therefore need to distinguish between kinds of validation.

| Validation step | Compared with | What it confirmed |
|---|---|---|
| Binary VLE | Li experimental data | Predictive performance of the IPA–Water model |
| Ternary azeotropic temperature | Previously published literature | Consistency of the azeotropic temperature prediction |
| 40°C LLE | Python vs DWSIM | Consistency of implementation for the same property model |
| Whole process | Recycle and external component balances | Numerical consistency of the steady-state calculation |

### 8.1. First validation — binary vapor–liquid equilibrium against experiment

NRTL is the structure of a model for calculating activity coefficients, and the NRTL parameters are the coefficients that reflect the interactions between the actual components. Models with the same name give different phase-equilibrium results if the parameters differ.

We calculated the IPA–Water VLE with the parameters of Wang et al. (1998) and compared it with the 11 experimental points of Li et al. (2008). The final calculation was not re-regressed against the Li data.

RMSE (root mean square error) is the size of the error between calculated and experimental values.

$$
\mathrm{RMSE} = \sqrt{\frac{1}{N} \sum_{k=1}^{N} \left( \text{calculated}_k - \text{experimental}_k \right)^2 }
$$

Squaring the errors keeps positive and negative errors from canceling out.

| Quantity compared | RMSE |
|---|---|
| Bubble-point temperature | 0.165 K |
| Vapor IPA mole fraction | 0.01657 (about 1.66 mol%p) |

Do not say that the model was proven accurate at all conditions. Say that **the prediction of atmospheric-pressure IPA–Water VLE agreed fairly well**.

### 8.2. Second validation — ternary azeotropic temperature against the literature

Good agreement for binary VLE does not guarantee good predictions for the ternary system with cyclohexane, because new interactions between components are added.

| Azeotropic system | Literature value | Wang NRTL value | Absolute difference |
|---|---|---|---|
| IPA–Water | 80.18°C | 79.93°C | 0.25°C |
| IPA–Cyclohexane | 69.18°C | 69.43°C | 0.25°C |
| Water–Cyclohexane | about 69.5°C | 69.69°C | about 0.19°C |
| Ternary heterogeneous azeotrope | 64.09°C | 63.87°C | 0.22°C |

The azeotropic temperatures were close to the literature. Matching azeotropic temperatures, however, does not guarantee that the azeotropic composition or every liquid–liquid equilibrium composition is accurate.

### 8.3. Third validation — 40°C LLE calculated in both Python and DWSIM

Using the overall condensate composition from DWSIM, 40°C, 1 atm, and Wang NRTL, we calculated the liquid–liquid equilibrium separately in Python. We did not force the DWSIM AO and OR compositions as the answer.

At constant temperature and pressure, the stable equilibrium is the state with the lowest Gibbs energy. In Python we compared the dimensionless Gibbs energy of mixing of a single liquid phase with that of two separate liquid phases.

$$
\frac{\Delta G_{\mathrm{mix}}}{RT} = \sum_i x_i \ln\left( x_i \gamma_i \right)
\quad(\text{for two liquid phases, the mole-weighted sum of each phase's value})
$$

| State | Dimensionless Gibbs energy of mixing |
|---|---|
| Single liquid phase | about −0.1022 |
| Split into two liquid phases | about −0.2035 |

The two-liquid state is lower. This means that splitting into two liquid phases is thermodynamically favored, at least over a single liquid phase. We then solved for the equilibrium compositions that satisfy equality of chemical potentials and the overall composition balance, and obtained the flow rates with the lever rule.

| Item | Python | DWSIM |
|---|---|---|
| AO IPA | 0.440945 | 0.440945 |
| AO Cyclohexane | 0.034865 | 0.034865 |
| AO Water | 0.524190 | 0.524190 |
| OR IPA | 0.143122 | 0.143122 |
| OR Cyclohexane | 0.849486 | 0.849486 |
| OR Water | 0.007392 | 0.007392 |
| Aqueous-phase mole fraction of total | 38.849% | 38.849% |
| AO flow (kmol/h) | 87.8446 | 87.8446 |
| OR flow (kmol/h) | 138.2732 | 138.2732 |

In our earlier validation record, the largest absolute difference in composition was about $1.35 \times 10^{-10}$.

Python and DWSIM are different implementations, but they used the same Wang NRTL parameters and the same condensate conditions. The agreement shows only the **consistency of the implementation**; it is not an independent validation that the ternary LLE matches real experiments.

### 8.4. Fourth validation — convergence of the recycle calculation

In a once-through process, the output of one unit is simply used as the input of the next. In a process with recycles, the output of a downstream unit becomes the input of an upstream one, so iteration is needed.

Example: if we assume an initial OR flow of 140 kmol/h and the result is 135 kmol/h, the assumption and the result differ. We correct it and iterate until the flow rate, composition, and temperature match before and after the recycle.

The current process is **a model in which both recycles, REC-OR and REC-D2, are actually connected and the steady-state calculation has converged**. Convergence means that we found a steady-state solution that satisfies the equations. It does not prove stability against disturbances, uniqueness of the solution, or that the process can be started up.

### 8.5. Does the external material balance close?

If we treat the whole process as one large unit, the internal OR and D2 recycles cancel out and only the external streams remain.

$$
\underbrace{82.3848}_{\text{FF}} + \underbrace{0.2000}_{\text{CyH make-up}} = 82.5848
\;\approx\;
\underbrace{40.0000}_{\text{B1}} + \underbrace{42.5847}_{\text{B2}} = 82.5847\ \mathrm{kmol/h}
$$

The total inflow and outflow are almost equal. To be more rigorous, each component should also be checked.

| Component | Absolute balance residual (kmol/h) |
|---|---|
| IPA | 0.0001590 |
| Cyclohexane | 0.0000688 |
| Water | 0.0001708 |

The largest residual is about 0.00017 kmol/h. This confirms that no material appears or disappears and that the steady-state component balances are satisfied numerically.

**Likely questions**

- **Q. If it converged, is the process actually stable?**
  Steady-state convergence and dynamic stability are different things. Disturbances, control, start-up, and shutdown need a separate dynamic analysis.
- **Q. Is the agreement between Python and DWSIM an experimental validation?**
  No. It confirms consistent implementation of the same model. The ternary LLE has to be compared separately with experimental values.
- **Q. The RMSE is small, so can NRTL be trusted at all conditions?**
  No. We confirmed predictive performance within that experimental range. Other temperatures, compositions, and types of phase equilibrium need separate validation.

> **Link to the next slide**: We compared the model with experiments and literature, cross-checked the liquid–liquid equilibrium in Python and DWSIM, and confirmed the recycle material balance. Recovery, economics, and experimental validation of the liquid–liquid equilibrium remain to be improved.

---

## Slide 9 | Limitations and Directions for Improvement

Discussing limitations is not about listing shortcomings. It is where we explain physically why the results came out this way and which design variables should change to get a better process.

### 9.1. First limitation — the target purity was met, but recovery is low

Product purity is 99.19 wt% and recovery is 78.87%. The feed contains 50.28 kmol/h of IPA, and the total product flow is specified at 40 kmol/h.

Even if the product were 100 mol% IPA, the maximum recovery would be about **79.55%**, very close to the actual 78.87%. The low recovery should therefore not be put down only to too few stages or too little reflux in T-102. **The specified B1 flow itself sets the upper limit on the amount recovered.**

If we assume that the IPA mole purity of B1 stays near the current 99.14%, the minimum product flow needed for a target recovery is:

$$
B_1^{\mathrm{req}} = \frac{R_{\mathrm{target}} \times \dot{n}_{\mathrm{IPA,FF}}}{x_{\mathrm{IPA,B1}}}
= \frac{R_{\mathrm{target}} \times 50.28}{0.9914}
$$

| Target IPA recovery | Assumed product mole purity | Required product flow (kmol/h, approx.) |
|---|---|---|
| Current condition | 99.14% | 40.00 |
| 90% | 99.14% | 45.65 |
| 95% | 99.14% | 48.18 |
| 99% | 99.14% | 50.21 |

This table is a material-balance calculation to guide the design direction. We have not confirmed by simulation that these flow rates and purities can be achieved at the same time.

Direction for improvement: raise the B1 flow of T-101 while adjusting the T-102 reflux ratio, number of stages, discharge conditions, and the overall recycle together, and check how purity and heat duty change.

### 9.2. Second limitation — we did not find the optimal number of stages or reflux ratio

More stages give the vapor and liquid more chances to approach equilibrium, which can improve separation, but column height and equipment cost can increase.

The reflux ratio describes how much liquid is returned to the column instead of being taken off as distillate. A higher reflux ratio increases vapor–liquid contact and internal circulation, which can help separation, but the condenser and reboiler may have to remove or supply more heat. A true optimal design has to consider purity, recovery, energy use, and equipment cost together.

| Design variable to change | Results to check |
|---|---|
| Number of stages in T-101 and T-102 | Product purity, recovery, equipment cost |
| Reflux ratio | Separation performance, reboiler and condenser heat duty |
| Product flow B1 | Recovery and product purity |
| Decanter temperature | AO and OR compositions and split, cooling load |
| Solvent make-up and recycle conditions | Solvent loss, internal flow rates, energy use |

The current 8 + 8 stages, T-102 reflux ratio of 2.0, and 40°C decanter are reference operating conditions, not optimal values.

### 9.3. How should the energy consumption be interpreted?

A reboiler supplies heat at the bottom of a column to evaporate part of the liquid, and a condenser removes heat to turn the top vapor into liquid.

| Unit | Heat duty (kW) | Role |
|---|---|---|
| T-101 reboiler | 2,465.4 | Heating and vapor generation |
| T-102 reboiler | 1,675.2 | Heating and vapor generation |
| E-101 condenser/cooler | 2,493.9 | Condensation and cooling to 40°C |
| T-102 condenser | 1,573.9 | Condensation of the top vapor |
| **Total reboiler duty** | **4,140.6** | Heat supplied |
| **Total cooling duty** | **4,067.8** | Heat removed |

kW is a rate of energy transfer. A reboiler duty of 2,465.4 kW does not mean 2,465.4 kW of electricity use. In practice, steam and various other heat sources can be used.

Recycling lets us reuse the solvent and IPA, but higher internal flow rates can also mean more energy for repeated evaporation and condensation. More recycle does not always make a better process. Real economics have to include steam and cooling-water prices, equipment efficiency, heat-recovery potential, and capital cost.

### 9.4. Third limitation — no independent experimental validation of the ternary LLE

Python and DWSIM are different programs, but they use the same Wang NRTL parameters. If those parameters misrepresent the real nonideality, both programs can give the same wrong result. Agreement shows consistent implementation; it does not guarantee agreement with experiment.

In future work, the ternary LLE data of Choi et al. (2016) could be used. For example, to compare with the 303.15 K data, the LLE must also be calculated at 303.15 K in Python. The things to compare are the position of the binodal, the compositions of the aqueous and organic phases, the direction of the tie-lines, and the distribution of each component. Do not compare the 40°C calculation directly with experimental data at a different temperature.

### 9.5. Fourth limitation — product specifications and actual reusability

| Component in final B1 | Mass fraction | In ppmw |
|---|---|---|
| IPA | 99.19 wt% | 991,900 |
| Cyclohexane | 0.70 wt% | 7,000 |
| Water | 0.11 wt% | 1,100 |

We used cyclohexane to remove water, but **cyclohexane itself has become a new impurity in the product**. In a separation process that uses a third component, removing and recovering the added substance has to be considered along with the improvement in separation.

99.19 wt% means that the team target of 99 wt% was met, not that an actual IPA specification for semiconductor cleaning was met. For real use, the moisture, metal, organic, and particle specifications for each application and the need for further purification have to be reviewed.

**Likely questions**

- **Q. What should be improved first?**
  The B1 product flow sets the upper limit on recovery, and B2 is the main IPA loss point. The B1 flow and the recovery-column conditions should be changed together, while also checking purity and energy use.
- **Q. Is the energy use lower than that of ordinary distillation or other methods?**
  We did not compare them directly, so we cannot say. The achievement of this study is building a separation path that bypasses the azeotropic limit of ordinary distillation.
- **Q. Is 40°C the optimal decanter temperature?**
  No. We only confirmed that liquid–liquid separation is possible at 40°C. Finding the optimal temperature requires comparing phase equilibrium, recovery, and cooling cost at different temperatures.
- **Q. Could this process be installed in a real plant right away?**
  These results are a design case from a steady-state simulation. Actual installation would further require experimental validation, equipment sizing, pressure drop, control, start-up and shutdown, safety, product specifications, and an economic evaluation.

> **Conclusion for the presentation**: We met the target purity, but recovery was about 79%. The limited product flow and the IPA lost in the recovery column are the main factors, so the product flow and the operating conditions of both columns need to be optimized together.

---

## Slide 10 | References: What Did We Take from Which Study?

Understanding the **role of each reference** matters more than memorizing titles and authors. Distinguish what we took from the literature from what the team calculated.

### 10.1. Wang et al. (1998) — DOI: [10.1021/ie970855t](https://doi.org/10.1021/ie970855t)

The source of the key property parameters. We used its NRTL interaction parameters and Antoine coefficients to calculate activity coefficients and saturation vapor pressures.

| Pair | Bᵢⱼ (K) | Bⱼᵢ (K) | α |
|---|---|---|---|
| IPA–Water | 185.4 | 777.3 | 0.500 |
| IPA–Cyclohexane | 294.6 | 622.5 | 0.500 |
| Cyclohexane–Water | 1629.0 | 2328.0 | 0.242 |

These are the parameters of the final Python model, as recorded in the guide written to explain our research report. The coefficients differ by direction, so they must be applied with the component order and units that the model uses.

What the team calculated with the Wang parameters:

- IPA–Water x-y and T-x-y diagrams
- The ternary heterogeneous azeotrope
- The ternary VLLE diagram, residue curves, and distillation boundary
- 40°C LLE compositions and lever-rule split flow rates
- The DWSIM process results using the same coefficients

In other words, we did not reuse figures from the literature; we calculated the phase equilibrium and process results ourselves from literature property data.

### 10.2. De Guido et al. (2021) — DOI: [10.3390/en14175471](https://doi.org/10.3390/en14175471)

We referred to this paper for the phase-equilibrium analysis and the material-balance method for azeotropic distillation. We compared our ternary azeotropic temperature with its value of 64.09°C and also used its idealized material-balance construction.

In our earlier Figure 6 calculation, we assumed pure products and combined the equilibrium compositions with the material balance to obtain a reference top vapor flow of **226.11776 kmol/h**. The presentation leaves out the Figure 6 construction and uses this flow only as a design basis. It is the team's own calculated value following the literature method, not a number copied from the paper.

### 10.3. Li et al. (2008) — DOI: [10.1021/je7003808](https://doi.org/10.1021/je7003808)

Used for the experimental comparison of atmospheric-pressure IPA–Water vapor–liquid equilibrium. These are the green experimental points on slide 3. We did not refit the Wang parameters to the Li data, and we evaluated the error as RMSE (0.165 K for bubble-point temperature, 0.01657 for vapor IPA mole fraction).

### 10.4. Choi et al. (2016) — DOI: [10.1021/acs.jced.5b00542](https://doi.org/10.1021/acs.jced.5b00542)

Experimental data that could further validate the IPA–Water–Cyclohexane liquid–liquid equilibrium. In the final presentation we **do not claim that LLE validation against experiment was completed** with these data. In future work, calculated and experimental tie-lines could be compared at the same temperature.

### 10.5. DWSIM — [official website](https://dwsim.org)

A chemical process simulator. We used it to connect the distillation columns, mixer, cooler, decanter, and recycles and calculate the steady-state process results.

| Research tool | Role |
|---|---|
| Literature | Thermodynamic model parameters, experimental data, process analysis methods |
| Python | Phase equilibrium, azeotropes, ternary diagram, 40°C LLE, and split flow rates |
| DWSIM | Material and energy balances and performance of each unit and the full process with recycles |

> Note: How each reference was used and the detailed figures were compiled from our existing project records. The original papers were not fully re-reviewed while writing this document.

---

## Slide 11 | Preparing for the Professor's Questions

What matters is not memorizing every number but understanding the flow of **azeotrope principle → liquid–liquid separation → recycle → material balance → product performance**.

### 11.1. Thermodynamics and separation principles

**Q1. Why does adding cyclohexane make it possible to separate IPA and water?**
Adding cyclohexane changes the intermolecular interactions and activity coefficients of the ternary system, creating a new low-boiling heterogeneous azeotrope at 63.87°C. When a mixture close to this azeotrope is taken off the top and condensed, it splits into two different liquid phases. Sending each phase along a different path opens a separation route that binary distillation could not use.

**Q2. Another azeotrope has formed, so how do you get past the original azeotropic limit?**
We do not remove the azeotrope itself. A homogeneous azeotrope does not change composition through evaporation and condensation alone, but the new heterogeneous azeotrope splits into two liquid phases after condensing, so liquid–liquid separation provides an additional way to change the composition.

**Q3. What information did you get from the ternary diagram, and what did you actually calculate?**
We calculated the azeotropes, two-liquid region, tie-lines, residue curves, and distillation boundary. In particular, we calculated the aqueous and organic compositions at 40°C separately in Python and used the lever rule to obtain the split and flow rates.

**Q4. What is an activity coefficient, and why use NRTL?**
It is a correction that reflects how far a real liquid mixture departs from an ideal solution. NRTL calculates it by accounting for local composition and interactions. We combined it with Antoine saturation vapor pressures and the equilibrium equations to calculate vapor–liquid and liquid–liquid equilibrium.

**Q5. In ordinary distillation IPA goes to the top, so why is it obtained at the bottom here?**
Volatility is not determined by pure-component boiling points alone. The IPA–Water feed is below the binary azeotrope, so IPA concentrates in the vapor. At our conditions with cyclohexane, a vapor close to a low-boiling azeotrope containing water and solvent leaves at the top, and an IPA-rich mixture remains at the bottom.

### 11.2. Process and recycle

**Q6. Why not simply discard the water-rich AO?**
AO at 40°C contains 52.42 mol% water and 44.09 mol% IPA. Discarding it would lose a lot of IPA. Of the roughly 38.73 kmol/h of IPA in the aqueous phase, about 28.11 kmol/h is returned to the process in the T-102 distillate D2.

**Q7. How do the purposes of the OR and D2 recycles differ?**
OR is an organic phase with 84.95 mol% cyclohexane, and its main purpose is to reuse the entrainer. D2 is the recovery-column distillate with 62.11 mol% IPA, and its main purpose is to send IPA back so that T-101 can recover it.

**Q8. If the cyclohexane make-up is 0.20, why is OR 138.27 kmol/h?**
0.20 is the amount of solvent newly added from outside, and 138.27 is the total amount of organic mixture circulating internally. At steady state, only the solvent that leaves in the product has to be replaced. The solvent inventory needed for initial start-up has to be considered separately.

**Q9. Why is the top flow V1 larger than the fresh feed?**
Because the feed to T-101 also includes the material returned by the two recycles. About 127.84 of mixed feed + about 138.27 of OR goes in, and B1 40 + V1 226.12 comes out. The material balance is satisfied.

**Q10. Why 8 stages, 40°C, and a reflux ratio of 2.0?**
We gave priority to building the closed-loop process and checking its separation performance at reference conditions over optimal design. 8 stages, 40°C, and a T-102 reflux ratio of 2.0 are chosen reference conditions, and we do not claim they are optimal.

**Q11. How was V1 = 226.12 kmol/h determined?**
It is a reference flow obtained from an idealized material-balance construction that assumes pure products, following a literature method. We then built it into the preliminary balance and operating conditions for the final DWSIM process. The fact that the result matches the reference flow is not in itself an independent validation of a prediction.

### 11.3. Results and validation

**Q12. How do the purity of 99.19 wt% and the recovery of 78.87% differ?**
Purity is the fraction of the product that is IPA, and recovery is the fraction of the IPA in the fresh feed that ends up in the final product. About 39.66 kmol/h of the 50.28 kmol/h of IPA in the feed was obtained as product, so the recovery is about 78.87%.

**Q13. How much did recovery increase compared with no recycle?**
We did not simulate a no-recycle case at the same conditions, so we cannot claim any percentage increase. The final closed-loop recovery is 78.87%. The roughly 28.11 kmol/h of IPA that returns internally via T-102 is different from the amount recovered in the final product.

**Q14. If you want 95% recovery, can you just raise the reflux ratio?**
B1 is fixed at 40 kmol/h, so even completely pure IPA gives a maximum recovery of about 79.55%. The B1 flow has to be increased and the operating conditions of both columns adjusted together. Whether 95% is possible has to be confirmed by further simulation.

**Q15. Is the agreement between Python and DWSIM an experimental validation?**
No. Both used the same Wang NRTL and input conditions, so it confirms consistent implementation. Real validation of the liquid–liquid equilibrium requires comparison with experimental data at the same temperature.

**Q16. The recycle converged, so can you say the process is stable?**
It means the steady-state numerical solution converged; it does not prove operational stability. Whether the solution is reproduced from different initial guesses, and control and stability against disturbances, need separate analysis.

**Q17. What did your team do itself?**
We used literature parameters in Python to calculate the binary VLE, the ternary heterogeneous azeotrope, and the ternary VLLE diagram. We also calculated the 40°C liquid–liquid equilibrium and lever-rule split separately. In DWSIM we connected two distillation columns, a decanter, and two recycles and evaluated purity, recovery, material balance, and heat duty.

**Q18. Can 99.19 wt% IPA be used directly in an actual semiconductor process?**
It meets the team target of 99 wt%, but it has not been certified against a semiconductor cleaning specification. About 0.70 wt% cyclohexane and about 0.11 wt% water remain, so a review of the specification for each application and further purification may be needed.

---

## Slide 12 | Final Conclusion and Closing

### 12.1. The whole study in four sentences

1. IPA and water form a minimum-boiling azeotrope at 79.93°C, so high-purity IPA is hard to obtain by ordinary binary distillation at the current feed conditions.
2. Adding cyclohexane makes a new low-boiling heterogeneous azeotrope at 63.87°C available, and its condensate can be split into two different liquid phases.
3. We calculated the phase split in the decanter with the 40°C LLE and lever rule, and built a steady-state recovery process in DWSIM with two distillation columns and two recycles.
4. We obtained a final IPA purity of 99.19 wt% and a recovery of 78.87%, and confirmed that recovery needs to be improved because of the IPA lost in B2 and the product-flow constraint.

### 12.2. Closing remarks

> Our study started from the fact that ordinary distillation is limited by the azeotrope between IPA and water.
> To address this, we calculated the phase equilibrium of the ternary system with added cyclohexane ourselves and identified a new low-boiling heterogeneous azeotrope and its liquid–liquid separation behavior.
> We also analyzed the separation in the decanter through 40°C liquid–liquid equilibrium and material-balance calculations, and built a recovery process in DWSIM with two distillation columns and two recycles.
> In the end, we obtained an IPA product purity of 99.19 wt% and a recovery of 78.87%. We met the target purity, but we also found that some IPA is lost in the water-side product, so the product flow and operating conditions need to be optimized together in future work.
> This concludes our presentation. Thank you.

---

## Appendix A | Numbers to Remember Before the Presentation

| Item | Value | Why it matters |
|---|---|---|
| Binary azeotropic temperature | 79.93°C | Limit of ordinary binary distillation |
| IPA composition at the binary azeotrope | 0.69109 | Where the vapor and liquid compositions become equal |
| Ternary azeotropic temperature | 63.87°C | Low-boiling heterogeneous azeotrope |
| DWSIM T-101 top temperature | about 64.12°C | Close to the theoretical azeotrope |
| Decanter temperature | 40°C | LLE condition in the actual simulation |
| IPA composition of AO | 44.09 mol% | Why a recovery column is needed |
| Cyclohexane composition of OR | 84.95 mol% | Basis for the solvent recycle |
| AO / OR split | 38.85% / 61.15% | Lever-rule result |
| Fresh feed FF | 82.38 kmol/h | Basis of the overall material balance |
| Solvent make-up | 0.20 kmol/h | Replaces solvent lost to the outside |
| V1 top vapor | 226.12 kmol/h | Reference flow from the idealized balance |
| AO / OR | 87.84 / 138.27 kmol/h | The two decanter outlets |
| D2 recycle | 45.26 kmol/h | Path for further IPA recovery |
| B1 / B2 | 40.00 / 42.58 kmol/h | Final external discharge flows |
| Product purity | 99.19 wt% | Target met |
| IPA recovery | 78.87% | Overall process performance |
| IPA lost in B2 | about 10.62 kmol/h | Target for improvement |
| Upper limit on recovery (B1 fixed) | about 79.55% | Constraint from the design conditions |
| Largest component-balance residual | about 0.00017 kmol/h | Numerical consistency of the material balance |

## Appendix B | Wording to Avoid in the Presentation

| Inaccurate or exaggerated wording | Say this instead |
|---|---|
| Water and cyclohexane repel each other, so the boiling point always drops | Relatively unfavorable intermolecular interactions cause nonideality, and the equilibrium calculation confirmed a low-boiling azeotrope |
| Only the lowest-boiling substance goes to the top | Depending on the vapor–liquid equilibrium on each stage and the operating conditions, we obtain a top vapor close to a low-boiling azeotrope |
| We removed the azeotrope | We bypassed the limit of the original binary distillation with a new heterogeneous azeotrope and liquid–liquid separation |
| We discard the aqueous phase from the decanter | The aqueous phase also contains a lot of IPA, so we recover more of it in T-102 |
| All of Figure 3 is a 40°C phase diagram | A separate 40°C LLE result is overlaid on the isobaric VLLE diagram |
| Python and DWSIM agree, so experimental validation is complete | We confirmed consistent implementation of the same property model |
| 8 stages and 40°C are optimal | We adopted them as reference operating conditions |
| We applied all the flow rates from Figure 6 as they were | We took V1 from the earlier idealized calculation as the basis and recalculated the other flow rates and compositions |
| Recycling raised the recovery by some percentage | We calculated the final closed-loop recovery and did not compare the increase against a no-recycle case |
| It converged, so the real process is stable | The steady-state numerical solution and material balance converged |
| We succeeded in producing semiconductor-grade IPA | We met the team's product purity target of 99 wt% |
| (T-101) OR acts as the reflux ratio | No separate reflux ratio is specified for T-101; the amount of organic phase returned to the top is set by the 40°C liquid–liquid equilibrium calculation |

---

**Study order**: slide 3, azeotrope → slide 5, heterogeneous azeotrope and tie-lines → slide 6, material flow and recycle → slide 7, purity and recovery → slides 8–9, validation and limitations. Once you understand the principles in this order, try answering the likely questions on slide 11 yourself.
