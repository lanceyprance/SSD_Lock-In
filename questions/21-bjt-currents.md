# Topic 21: End-of-topic test

Try each question first.
Then click to check.

Each answer says which notes section (§) it comes from.

kT/e = 0.026 V. nᵢ² ≈ 2.1 × 10²⁰ cm⁻⁶. e = 1.6 × 10⁻¹⁹ C. ε_Si = 11.

---

## Part A: Tutorial and past-final questions

### Q2 (Tutorial Ch4 Q2)

The collector current of a BJT in forward active mode can be found from the carrier concentration profiles. In which region is the collector current calculated?

<details><summary>Answer</summary>

**The base.** I_C is the minority carrier diffusion current across the base, set by the gradient of the minority carrier concentration there.

From: §1

</details>

---

### Q3 (Tutorial Ch4 Q3)

For an npn BJT with a narrow base, derive the relationship between the current gain β and the emitter efficiency γ. Neglect the reverse leakage across the BC junction. Explain each step.

<details><summary>Answer</summary>

**Definitions:** β = I_C/I_B and γ = I_En/(I_En + I_Ep) = 1/(1 + I_Ep/I_En).

I_En = electron current injected from the emitter into the base. I_Ep = hole current injected from the base into the emitter.

**Short base:** no recombination in the base, and I_CB0 is ignored. So the collector current is all of the injected electron current, **I_C = I_En**, and the base current is just the hole injection into the emitter, **I_B = I_Ep**.

**Substitute:**

$$\gamma = \frac{1}{1 + I_B/I_C} = \frac{1}{1 + 1/\beta}$$

From: §2, Equation 36

</details>

---

### Q4 (Tutorial Ch4 Q4)

Find the ratio of emitter doping to base doping for the npn BJT in Q3 to give γ = 0.996. The electron diffusion constant is twice the hole diffusion constant, and the electron and hole diffusion lengths are equal.

<details><summary>Answer</summary>

From the diode currents on the formula sheet, the exponentials cancel:

$$\gamma = \frac{1}{1 + \dfrac{D_pL_np_n}{D_nL_pn_p}}, \qquad p_n = \frac{n_i^2}{N_D},\; n_p = \frac{n_i^2}{N_A} \;\Rightarrow\; \gamma = \frac{1}{1 + \dfrac{D_pL_nN_A}{D_nL_pN_D}}$$

With D_n = 2D_p and L_n = L_p:

$$\gamma = \frac{1}{1 + N_A/(2N_D)} \;\Rightarrow\; \frac{N_D}{N_A} = \frac{\gamma}{2(1 - \gamma)} = \frac{0.996}{0.008} = \mathbf{124.5}$$

N_D (emitter) and N_A (base) here. A heavier emitter = γ closer to 1.

From: §2, Equation 36

</details>

---

### Q5 (Tutorial Ch4 Q5)

An n⁺pn BJT: the emitter and collector widths equal their diffusion lengths, and the base is shorter than the diffusion lengths. Draw the minority carrier distribution in the emitter, base and collector in (a) forward active mode and (b) cut-off. Make the excess values sit correctly relative to the equilibrium values.

<details><summary>Answer</summary>

**Bulk values:** n_B0 = nᵢ²/N_AB (base), p_E0 = nᵢ²/N_DE (emitter), p_C0 = nᵢ²/N_DC (collector). N_DE > N_DC ≈ N_AB, so **p_E0 < n_B0 ≈ p_C0**. Majority concentrations don't change; minority ones change by injection across the junctions.

**(a) Active mode** (EB forward, V_EB > 0; BC reverse, V_BC < 0). All layers short → straight lines.

![Official answer, active](../img/21/ans-ch4-q5-active.png)

n′_B = n_B0 e^(eV_EB/kT) (raised), n″_B = n_B0 e^(−e|V_BC|/kT) (≈ 0). Contacts sit at the bulk values.

**(b) Cut-off** (both junctions reverse):

![Official answer, cut-off](../img/21/ans-ch4-q5-cutoff.png)

All the junction-edge values drop **below** the bulk values. The gradient in the base is tiny → only a small off-leakage current.

From: §1, drawing checklist

</details>

---

### Q6 (Tutorial Ch4 Q6)

For the BJT in Q5, derive the expressions for the emitter, base and collector currents, and the emitter efficiency γ.

<details><summary>Answer</summary>

I_E = I_B + I_C. Use the active-mode profile:

![Profile](../img/21/ans-ch4-q6-profile.png)

**I_C** is set by the electron gradient in the base (negative gradient):

$$I_C = eD_n\frac{n'_p - n''_p}{-W_B} \approx -\frac{eD_n n'_p}{W_B} = -\frac{eD_n n_{p0}}{W_B}e^{eV_{EB}/kT} \quad (n''_p \ll n'_p)$$

**I_B** is the loss of carriers out of the base through the emitter junction, i.e. holes into the emitter, calculated in the emitter:

$$I_B = -eD_p\frac{p'_n - p_{n0}}{x_E} \approx -\frac{eD_p p_{n0}}{x_E}e^{eV_{EB}/kT}$$

**γ** = the part of I_E that reaches the collector:

$$\gamma = \frac{I_n}{I_n + I_p} = \frac{D_n n_{p0}/W_B}{D_n n_{p0}/W_B + D_p p_{n0}/x_E} = \frac{1}{1 + \dfrac{D_pN_{AB}W_B}{D_nN_{DE}x_E}}$$

And β = I_n/I_p = D_n N_DE x_E ÷ (D_p N_AB W_B). For a big β: **N_DE up, W_B down**. Lowering N_AB also helps but raises the base resistance; x_E is set by the technology. γ → 1 means the loss of carriers out of the base is minimised.

From: §1, Equations 35 and 36

</details>

---

### Q7 (Tutorial Ch4 Q7)

Calculate the excess minority carrier charge per unit area in the base of an npn BJT at 300 K, with negligible depletion into the base. Base width 1 µm, base doping 10¹⁶ cm⁻³, V_BE = 0.6 V, V_BC = −1 V.

<details><summary>Answer</summary>

The excess electrons in the base form a **triangle**: Δn′_p at the EB edge falling to ≈ 0 at the BC edge, over W_B. Its area is ½ × height × width:

$$Q_n = -e\,\frac{n_{p0}\left(e^{eV_{BE}/kT} - 1\right)}{2}\,W_B = -1.6\times10^{-19} \times \frac{(1.45\times10^{10})^2}{2\times10^{16}}\left(e^{0.6/0.026} - 1\right) \times 10^{-4}$$

**Q_n ≈ −1.77 × 10⁻⁹ C/cm²**

(The small deficit at the reverse-biased BC edge makes a negligible difference.)

From: §1, Topic 12

</details>

---

### Q8 (Tutorial Ch4 Q8)

A p⁺np Si BJT has a uniform area of 2 × 10⁻⁴ cm² and a base width of 1 µm. Emitter doping 10¹⁸ cm⁻³, base doping 10¹⁶ cm⁻³. µ_p = 400 cm²/Vs, T = 300 K. Calculate I_C at V_EB = 0.6 V.

<details><summary>Answer</summary>

I_C = I_p: holes conduct in a p⁺np. The hole gradient across the base:

$$I_C = eD_p\frac{p'_n}{W_B}A, \qquad D_p = \frac{kT}{e}\mu_p = 0.026 \times 400 = 10.4\ \text{cm}^2/\text{s}$$

p_n0 = (1.45 × 10¹⁰)² ÷ 10¹⁶ = 2.1 × 10⁴ cm⁻³, and p′_n = p_n0 e^(0.6/0.026) = 2.2 × 10¹⁴ cm⁻³.

I_C = 1.6 × 10⁻¹⁹ × 10.4 × 2.2 × 10¹⁴ ÷ 10⁻⁴ × 2 × 10⁻⁴ = **0.74 mA**

(The emitter doping isn't needed for I_C: see 2014 Q1g.)

From: §1, Equation 35, Topic 4 (Einstein relation)

</details>

---

### F2016-2a (Final 2016 Q2a)

What is the meaning of "diffusion length of the minority carriers"? Use at most 30 words. [4]

<details><summary>Answer</summary>

The **average distance a minority carrier diffuses before it recombines with a majority carrier.**

From: §4

</details>

---

### F2016-2b (Final 2016 Q2b)

For the 2016 BJT (emitter 5 × 10¹⁸, base 5 × 10¹⁶, collector 10¹⁶ cm⁻³), calculate the minority carrier concentration at the contacts and at the edges of the depletion regions for a forward bias of 0.26 V across the EB junction and a reverse bias of 1 V across the BC junction. Ideal contacts. [6]

![2016 Q2](../img/21/p2016-q2-fig.png)

<details><summary>Answer</summary>

c = c₀ exp(V/V_T), c₀ = nᵢ²/N (learn this).

- **Emitter:** p_n0E = (1.45 × 10¹⁰)² ÷ 5 × 10¹⁸ = **42 cm⁻³**; p′_n = 42 × e^(0.26/0.026) ≈ **9 × 10⁵ cm⁻³**
- **Base:** n_p0 = **4205 cm⁻³**; n′_p = 4205 × e¹⁰ ≈ **9 × 10⁷ cm⁻³**; n″_p = 4205 × e^(−1/0.026) ≈ **8 × 10⁻¹⁴ cm⁻³**
- **Collector:** p_n0C = **2.1 × 10⁴ cm⁻³**; p″_n = 2.1 × 10⁴ × e^(−1/0.026) ≈ **4 × 10⁻¹³ cm⁻³**

From: §4, ⭐ boundary table

</details>

---

### F2016-2c (Final 2016 Q2c)

Plot the minority carrier concentration along x in each layer of the BJT. Take the depletion region at the BC junction into account. Label the axes. [6]

<details><summary>Answer</summary>

![Official answer](../img/21/ans-2016-q2c.png)

- Dashed lines: depletion region edges (both BC depletion widths shown: w_p in the base, w_n in the collector).
- Dotted lines: the equilibrium minority values.
- Straight lines between the boundary values.

Marks: [3] correct differences in concentration, [2] to the depletion edges, [1] linear.

From: §4, drawing checklist

</details>

---

### F2016-2d (Final 2016 Q2d)

Calculate the emitter, base and collector currents for the bias in (b), taking the BC depletion region into account. [9]

<details><summary>Answer</summary>

Neglect the BC leakage (forward active). I_E = the EB diode current; I_C = its electron part (in the base). Work in cm.

V_bi(BC) = 0.026 ln(5 × 10¹⁶ × 10¹⁶ ÷ (1.45 × 10¹⁰)²) = **0.74 V** [1]

w_p = √(2 × 8.85 × 10⁻¹⁴ × 11 × 1.74 × 10¹⁶ ÷ (1.6 × 10⁻¹⁹ × 6 × 10¹⁶ × 5 × 10¹⁶)) = **8.4 × 10⁻⁶ cm** [2]

I_E = eA_E D_E Δp_nE/X_E + eA_B D_B Δn_pB/(X_B − w_p) [4]

= 1.6 × 10⁻¹⁹ × (40 × 10⁻⁴)² × 4 × 9 × 10⁵ ÷ 0.4 × 10⁻⁴ + 1.6 × 10⁻¹⁹ × (50 × 10⁻⁴)² × 20 × 9 × 10⁷ ÷ (0.8 − 0.084) × 10⁻⁴

**I_E = 2.3 × 10⁻¹³ + 10⁻¹⁰ A**, **I_C = 10⁻¹⁰ A**, **I_B = 2.3 × 10⁻¹³ A** [2]

(Each layer has its own area. The examiners say it only matters for the currents.)

From: §4, Equation 35

</details>

---

### F2017-2a (Final 2017 Q2a)

For the pnp BJT biased in region II of Fig. 2.1, sketch the minority carrier concentration in the emitter, base and collector. Show the depletion widths, define all parameters and give symbols for the junction voltages. [6]

![2017 Q2](../img/22/p2017-q2-fig.png)

<details><summary>Answer</summary>

Region II = forward active: EB forward (V_EB > 0), BC reverse (V_CB < 0).

![Official answer](../img/21/ans-2017-q2a.png)

- Emitter: n_p0 at the contact up to n′_p at the EB edge.
- Base: p′_n at the EB edge down to p″_n ≈ 0 at the BC edge.
- Collector: n″_p ≈ 0 at the BC edge up to n_Cp0 at the contact.
- X_E, W_B, X_C = junction-to-contact widths **minus** the depletion regions.

The main error: not defining all the parameters.

From: §1, drawing checklist

</details>

---

### F2017-2bc (Final 2017 Q2b and c)

(b) Give I_E, I_C and I_B for the BJT in region II in terms of material parameters and the junction voltages from (a). Make appropriate assumptions. [6]

(c) Calculate I_E and I_B for I_C = 1 mA (region II), ignoring base width modulation. [3]

<details><summary>Answer</summary>

**(b)** I_E = A eD_n^E(n′_p − n_p0)/X_E + A eD_p^B(p′_n − p″_n)/W_B

Since n′_p ≫ n_p0 and p′_n ≫ p″_n:

$$I_E \approx A\frac{eD_n^E n_{p0}}{X_E}e^{V_{EB}/V_T} + A\frac{eD_p^B p_{n0}}{W_B}e^{V_{EB}/V_T}$$

Neglecting the leakage from the collector into the base:

$$I_C \approx A\frac{eD_p^B p_{n0}}{W_B}e^{V_{EB}/V_T} \qquad I_B \approx A\frac{eD_n^E n_{p0}}{X_E}e^{V_{EB}/V_T}$$

n_p0 = minority in the emitter, p_n0 = minority in the base. Common mistakes: leaving V undefined, and writing (e^(V/V_T) − 1) for the reverse junction term.

**(c)** β from the graph (region II): 0.03 A ÷ 30 µA = **1000**.

I_B = 1 mA ÷ 1000 = **1 µA**. I_E = I_C + I_B = **1.001 mA**.

From: §5, Equation 35

</details>

---

### F2015-3b (Final 2015 Q3b)

Sketch the **excess** minority carrier concentration against distance in each region of an n⁺pn BJT in forward active mode. Show the minority carrier type in each region and give the expression for the excess concentration at each junction. Include the depletion regions. [10]

<details><summary>Answer</summary>

![Official answer](../img/21/ans-2015-q3b.png)

- **Excess** → zero at the ohmic contacts. (2)
- EB junction: emitter side Δp′_n = p′_n − p_n0, base side Δn′_p = n′_p − n_p0. (2)
- BC junction: collector side Δp″_n = p″_n − p_n0, base side Δn″_p = n″_p − n_p0. (2)
- ′ = forward value, ″ = reverse value, each from c = c₀ e^(eV/kT).
- All lines straight. **Δp′_n < Δn′_p** (heavy emitter). Δp″_n and Δn″_p are **negative** (reverse bias). Start at the depletion edges.

Classic mistake: drawing the concentration, not the excess.

From: §1, drawing checklist

</details>

---

### F2015-3c (Final 2015 Q3c)

The BJT has emitter width L_E, base width W_B and collector width L_C.

(i) Derive simplified expressions for I_E, I_B and I_C in terms of the excess concentrations and material parameters. Do **not** neglect the leakage from the collector into the base. [6]
(ii) Show that β increases when the leakage is taken into account, compared with when it's neglected. [4]

<details><summary>Answer</summary>

**(i)**

J_E = −eD_nΔn′_p/W_B − eD_pΔp′_n/L_E

J_C = −eD_nΔn′_p/W_B − eD_p|Δp″_n|/L_C

J_B = J_E − J_C = −eD_pΔp′_n/L_E + eD_p|Δp″_n|/L_C

(Δn″_p is ignored: tiny next to Δn′_p.)

**(ii)**

Without leakage: β = (D_nΔn′_p/W_B) ÷ (D_pΔp′_n/L_E)

With leakage: β = (D_nΔn′_p/W_B + D_p|Δp″_n|/L_C) ÷ (D_pΔp′_n/L_E − D_p|Δp″_n|/L_C) = (I_C + I_L) ÷ (I_B − I_L)

The numerator grows and the denominator shrinks: **β increases**.

Weakness (examiners): going back to the formula-sheet diode equations instead of the gradients you just drew.

From: §3

</details>

---

### F2014-1g (Final 2014 Q1g)

Two npn BJTs are identical except for the emitter doping: N_E1 > N_E2. Under the same bias, is I_C1 >, < or = I_C2? Verify your answer. [6]

<details><summary>Answer</summary>

**I_C1 = I_C2.**

The EB current density:

$$J = \frac{eD_n n_i^2}{N_A W_B}\left(e^{eV/kT} - 1\right) + \frac{eD_p n_i^2}{N_D X_n}\left(e^{eV/kT} - 1\right)$$

In an npn, I_C is the **electron** diffusion current in the **base** (first term). It depends on the base doping and width, not the emitter's. Only the second term (I_B) changes, so β changes, not I_C.

Arguments based on β "all led to the wrong conclusion".

From: §2 trap

</details>

---

### F2018-1cix (Final 2018 Q1c ix)

Yes or no: the current gain of an n⁺pn BJT is larger than that of an npn BJT. [1]

<details><summary>Answer</summary>

**Yes.** β ∝ emitter doping ÷ base doping. A heavier emitter injects relatively fewer holes back from the base, so I_B is smaller.

From: Equation 36

</details>

---

## Part B: Exam-style questions

---

### M1: True or false

1. At an ohmic contact the excess minority carrier concentration is zero.
2. In forward active mode, the minority concentration in the base is high at the BC edge and low at the EB edge.
3. Doubling the base width roughly halves I_C.
4. The base current of an npn is mainly holes injected into the emitter.
5. γ = I_C/I_E is slightly larger than 1.

<details><summary>Answer</summary>

1. **True.** (⭐)
2. **False.** High at the forward EB edge, ≈ 0 at the reverse BC edge. (§1)
3. **True.** I_C ∝ 1/W_B. (Equation 35)
4. **True.** (§1)
5. **False.** Slightly **less** than 1 (I_E = I_B + I_C). (§2)

</details>

---

### M2: Multiple choice

Which change increases β the most without changing I_C?

- A. Halve the base width
- B. Double the emitter doping
- C. Double the base doping
- D. Increase V_EB

<details><summary>Answer</summary>

**B.** Emitter doping only reduces I_B (2014 Q1g). Halving W_B also raises β, but it changes I_C too. Base doping lowers β. V_EB scales I_C and I_B together.

From: Equation 36

</details>

---

### M3: Calculate

A short p⁺np BJT: emitter N_A = 10¹⁹ cm⁻³, X_E = 0.5 µm, D_n = 5 cm²/s. Base N_D = 10¹⁷ cm⁻³, W_B = 0.5 µm, D_p = 10 cm²/s. Area 10⁻⁵ cm². V_EB = 0.6 V.

Find I_C, I_B and β.

<details><summary>Answer</summary>

e^(0.6/0.026) = e^23.08 = 1.05 × 10¹⁰.

p_n0 = 2.1 × 10²⁰ ÷ 10¹⁷ = 2100 cm⁻³. n_p0 = 2.1 × 10²⁰ ÷ 10¹⁹ = 21 cm⁻³.

I_C = 1.6 × 10⁻¹⁹ × 10⁻⁵ × 10 × 2100 × 1.05 × 10¹⁰ ÷ 0.5 × 10⁻⁴ = **7.1 × 10⁻⁶ A**

I_B = 1.6 × 10⁻¹⁹ × 10⁻⁵ × 5 × 21 × 1.05 × 10¹⁰ ÷ 0.5 × 10⁻⁴ = **3.5 × 10⁻⁸ A**

β = (10 × 10¹⁹ × 0.5) ÷ (5 × 10¹⁷ × 0.5) = **200**

From: Equations 35, 36

</details>

---

### M4: Sketch

Sketch the minority carrier concentration (not excess) through an npn BJT in **saturation**.

<details><summary>Answer</summary>

- Emitter (holes): c₀ at the contact rising to a big value at the EB edge.
- Base (electrons): big at **both** edges (both junctions forward). A straight line between them, sloping down towards the BC side if V_BE > V_BC.
- Collector (holes): big at the BC edge, falling to c₀ at the contact.

The gradient across the base is smaller than in forward active mode for the same V_BE, so I_C/I_B drops: saturation.

From: §1, Topic 20 §3

</details>

---

### M5: Explain

Why do we use the **undepleted** layer widths, and not the diffusion lengths, in the BJT current expressions?

<details><summary>Answer</summary>

The layers are **shorter** than the diffusion length, so there's no recombination and the minority profile is a **straight line** from depletion edge to contact (or to the other depletion edge). The gradient is Δc ÷ the distance it actually falls over, which is the neutral (undepleted) width.

The diffusion length only appears for **long** layers, where the profile is an exponential decay (Topic 12).

From: ⭐, §4
</details>
