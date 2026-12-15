# orion-a211-wine-ta-titration

Browser-based web app for logging **Thermo Scientific Orion Star A211** pH and temperature readings via serial/USB, scanning barcode sample IDs, plotting wine **Titratable Acidity (TA)** titration curves (~pH 8.25 endpoint), and exporting formatted Excel and PDF reports.

---

## Overview

**Titratable Acidity (TA)** measures the total concentration of titratable hydrogen ions ($\text{H}^+$) in wine by neutralizing organic acids—primarily **tartaric**, **malic**, and **citric** acids—with a standardized strong base, typically **sodium hydroxide ($\text{NaOH}$)**, to a defined endpoint of **pH 8.20** (often **pH 8.25** in practical winery protocols).

Unlike **pH**, which reflects the instantaneous concentration of free $\text{H}^+$ ions, TA captures the **acid buffering reserve** of the wine. In North American wine chemistry, TA is conventionally expressed in **grams per liter (g/L)** as **tartaric acid equivalents**.

---

## Step-by-Step Titration Workflow

Follow this procedure when performing a potentiometric (pH-meter-monitored) TA titration with a burette or bottletop dispenser:

1. **Degas and condition the sample** *(dissolved $\text{CO}_2$ forms carbonic acid and inflates TA)*  
   Take a representative wine sample (typically **5.0 mL** or **10.0 mL**, accurately pipetted). Gently swirl, stir under mild vacuum, or sparge lightly to remove excess dissolved $\text{CO}_2$ without stripping volatile acids. For dark red wines, a pH meter is strongly preferred over phenolphthalein because anthocyanins mask color changes.

2. **Calibrate the pH electrode and verify titrant normality** *(temperature compensation matters for accurate endpoints)*  
   Calibrate your benchtop pH meter (such as a Thermo Scientific Orion Star A211) using fresh **pH 4.01**, **7.00**, and **10.01** buffers with automatic or manual temperature compensation ($\text{°C}$). Confirm the exact normality ($N$) of your $\text{NaOH}$ titrant (commonly **0.100 N** or **0.0667 N**), and keep the $\text{NaOH}$ reservoir shielded from air so atmospheric $\text{CO}_2$ does not carbonate the base.

3. **Set up stirring and dilute if needed** *(keep the pH bulb fully immersed above the stir bar)*  
   Place the pipetted sample in a beaker on a magnetic stirrer, add boiled/degassed distilled or deionized water if needed so the electrode bulb is submerged, and insert a stir bar that creates a gentle vortex without hitting the glass bulb. Record starting volume ($0.00\text{ mL}$) and initial pH/temperature.

4. **Dispense NaOH incrementally to the endpoint** *(slow down above pH 7.0 to avoid overshooting pH 8.2)*  
   Dispense $\text{NaOH}$ from your burette or bottletop titrator while logging volume ($V_{\text{NaOH}}$ in mL) and pH. Add larger increments early (e.g., $0.5\text{–}1.0\text{ mL}$), then drop to fine increments ($0.05\text{–}0.10\text{ mL}$) as pH passes **7.0** so you reach **pH 8.20** (or **8.25**) cleanly and stably.

5. **Calculate TA as tartaric acid equivalents** *(convert neutralized base directly to g/L tartaric acid)*  
   Record the exact volume of $\text{NaOH}$ ($V$, in mL) required to reach the target endpoint pH, along with the titrant normality ($N$) and wine sample volume ($V_{\text{sample}}$, in mL).

---

## TA Calculation Formula

Because tartaric acid ($\text{C}_4\text{H}_6\text{O}_6$, molar mass $150.09\text{ g/mol}$) is diprotic, its equivalent weight is half its molar mass:

$$\text{Equivalent Weight of Tartaric Acid} = \frac{150.09\text{ g/mol}}{2} = 75.04\text{ g/eq}$$

Using standard normality math ($1\text{ mEq} = 0.07504\text{ g}$ tartaric acid), Titratable Acidity in **g/L** is:

$$\text{TA (g/L as tartaric acid)} = \frac{V_{\text{NaOH}} \times N_{\text{NaOH}} \times 75.04}{V_{\text{sample}}}$$

* **$V_{\text{NaOH}}$**: Volume of $\text{NaOH}$ titrant added to reach the endpoint (mL)
* **$N_{\text{NaOH}}$**: Normality of the $\text{NaOH}$ solution (mol/L or eq/L, e.g., `0.100`)
* **$75.04$**: Tartaric acid milliequivalent factor ($\text{mg/mEq}$, which equals $\text{g/L}$ when volume is in mL)
* **$V_{\text{sample}}$**: Volume of wine titrated (mL)

### Worked Example

Suppose you titrate **5.00 mL** of wine with **0.100 N $\text{NaOH}$** and reach **pH 8.20** after adding **4.50 mL** of $\text{NaOH}$:

$$\text{TA} = \frac{4.50 \times 0.100 \times 75.04}{5.00} = 6.75\text{ g/L}$$

---

## Key Practical Pitfalls & Best Practices

| Factor | Why It Matters | Practical Fix |
| :--- | :--- | :--- |
| **Dissolved $\text{CO}_2$** | Carbon dioxide forms carbonic acid, inflating TA readings—especially in young, fermenting, or sparkling wines. | Degas samples gently before titrating and maintain a consistent protocol across batches. |
| **$\text{NaOH}$ Carbonation** | Air exposure converts $\text{NaOH}$ into sodium carbonate, lowering effective normality over time. | Keep titrant bottles tightly capped or fitted with a $\text{CO}_2$ trap/desiccant guard, and standardize periodically. |
| **Endpoint Drift** | Near pH 8.2, pH rises rapidly with small additions and can drift slightly as slow equilibria settle. | Titrate dropwise near pH 7.5–8.2 and wait for a steady reading around your target endpoint (**pH 8.20–8.25**). |
