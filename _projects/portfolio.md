---
layout: project
title: Automobile A/C Conversion
description: R-134a to R-1234yf Analysis
technologies:
  - Thermodynamics
  - Vapor-Compression Cycle
  - Property Interpolation
featured: true
image: /assets/images/Snowflake.jpg
imagealt: Snowflake caused by a very cold AC
---

# MAE 2210: Automobile Air-Conditioning System--R-134a Baseline and Conversion to R-1234yf

## Design Requirements and Assumptions

Both the baseline **R-134a** system and the replacement **R-1234yf** system operate as steady-state vapor-compression refrigeration cycles (1 → 2 → 3 → 4 → 1) under the following fixed specifications:

| Parameter | Specified Value |
|---|---|
| Evaporator cooling capacity (Q̇<sub>e</sub>) | 6.50 kW |
| Evaporator saturation temperature (T<sub>e</sub>) | 5 °C |
| Condenser saturation temperature (T<sub>c</sub>) | 50 °C |
| Compressor inlet superheat | 0 K (saturated vapor at State 1) |
| Condenser outlet subcooling | 0 K (saturated liquid at State 3) |
| Compressor isentropic efficiency (η<sub>c</sub>) | 0.75 |
| Expansion valve | Isenthalpic (h<sub>4</sub> = h<sub>3</sub>) |
| Pressure losses and changes in kinetic/potential energy | Negligible |

---

## 1. R-1234yf Operating Pressures (Part A)

From the **R-1234yf Saturated Temperature Table** (ASHRAE SI data):

1. **Evaporator pressure at T<sub>e</sub> = 5.00 °C:**
   > P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = **3.73 bar abs**

2. **Condenser pressure at T<sub>c</sub> = 50.00 °C:**
   > P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = **13.02 bar abs**

3. **Compressor pressure ratio:**
   > r<sub>p</sub> = P<sub>2</sub> / P<sub>1</sub> = 13.02 bar / 3.73 bar = **3.49**

**Comparison with R-134a:** The R-1234yf pressure ratio (r<sub>p</sub> = 3.49) is **lower** than the R-134a baseline pressure ratio (r<sub>p</sub> = 3.64) by 0.15 (a **−4.1% change**), because R-1234yf has a slightly higher evaporator pressure (+0.104 bar) and a slightly lower condenser pressure (−0.169 bar).

---

## 2. R-1234yf Thermodynamic States (Part B)

### State-by-State Determination

1. **State 1 — Saturated vapor at T<sub>1</sub> = 5 °C (P<sub>1</sub> = 3.73 bar):**  
   From the R-1234yf Temperature Table at 5.00 °C:
   - h<sub>1</sub> = h<sub>g</sub>(5 °C) = **366.52 kJ/kg**
   - s<sub>1</sub> = s<sub>g</sub>(5 °C) = **1.5987 kJ/(kg·K)**
   - v<sub>1</sub> = v<sub>g</sub>(5 °C) = **0.0482 m<sup>3</sup>/kg**

2. **State 3 — Saturated liquid at T<sub>3</sub> = 50 °C (P<sub>3</sub> = 13.02 bar):**  
   From the R-1234yf Temperature Table at 50.00 °C:
   - h<sub>3</sub> = h<sub>f</sub>(50 °C) = **269.85 kJ/kg**

3. **State 4 — Expansion-valve outlet at P<sub>4</sub> = 3.73 bar (T<sub>4</sub> = 5 °C):**  
   Applying the isenthalpic expansion relation:
   > h<sub>4</sub> = h<sub>3</sub> = **269.85 kJ/kg**

   Using h<sub>f</sub>(5 °C) = 206.51 kJ/kg and h<sub>fg</sub>(5 °C) = 160.01 kJ/kg:
   > x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>) / h<sub>fg</sub> = (269.85 − 206.51) / 160.01 = 63.34 / 160.01 = **0.396**

4. **State 2s — Isentropic compressor outlet at P<sub>2s</sub> = 13.02 bar, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K):**  
   **Phase check:** At T<sub>c</sub> = 50 °C (P<sub>sat</sub> = 13.02 bar), the saturated-vapor entropy is s<sub>g</sub>(50 °C) = 1.6092 kJ/(kg·K) (and in the superheated-vapor table at 13 bar, 50 °C, the minimum superheated entropy is 1.6090 kJ/(kg·K)). Because:
   > s<sub>f</sub>(50 °C) = 1.2312 < s<sub>2s</sub> = 1.5987 < s<sub>g</sub>(50 °C) = 1.6092 kJ/(kg·K)

   **State 2s lies inside the two-phase saturation dome** (not in the superheated region). Therefore, T<sub>2s</sub> = 50.00 °C, and its quality is:
   > x<sub>2s</sub> = (s<sub>2s</sub> − s<sub>f</sub>) / s<sub>fg</sub> = (1.5987 − 1.2312) / 0.3780 = 0.3675 / 0.3780 = **0.9722**

   Using h<sub>f</sub>(50 °C) = 269.85 kJ/kg and h<sub>fg</sub>(50 °C) = 122.13 kJ/kg:
   > h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub> · h<sub>fg</sub> = 269.85 + (0.97222)(122.13) = **388.59 kJ/kg**

5. **State 2 — Actual compressor outlet at P<sub>2</sub> = 13.02 bar:**  
   Solving η<sub>c</sub> = (h<sub>2s</sub> − h<sub>1</sub>) / (h<sub>2</sub> − h<sub>1</sub>) for h<sub>2</sub>:
   > h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.5875 − 366.52) / 0.75 = 366.52 + 29.423 = **395.94 kJ/kg**

   **Phase check and temperature interpolation:** Since h<sub>2</sub> = 395.94 kJ/kg > h<sub>g</sub>(50 °C) = 391.98 kJ/kg, State 2 is slightly **superheated vapor**. Interpolating in the R-1234yf superheated-vapor table at h = 395.94 kJ/kg:
   - At P = 13 bar, between T = 50 °C (h = 392.00 kJ/kg) and T = 55 °C (h = 398.30 kJ/kg):
     > T<sub>13 bar</sub> = 50 + 5 × (395.943 − 392.00) / (398.30 − 392.00) = 53.13 °C
   - At P = 14 bar, between T = 55 °C (h = 395.80 kJ/kg) and T = 60 °C (h = 402.20 kJ/kg):
     > T<sub>14 bar</sub> = 55 + 5 × (395.943 − 395.80) / (402.20 − 395.80) = 55.11 °C
   - Interpolating across pressure to P<sub>2</sub> = 13.02 bar:
     > T<sub>2</sub> = 53.13 + [(13.02 − 13.00) / (14.00 − 13.00)] × (55.11 − 53.13) = 53.17 °C ≈ **53.2 °C**

### R-1234yf Complete State Table

| State | Phase / Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m<sup>3</sup>/kg) | Quality (x) |
|---|---|---|---|---|---|---|---|
| **1** | Saturated vapor, compressor inlet | 3.73 | 5.00 | 366.52 | 1.5987 | 0.0482 | 1.000 |
| **2s** | Two-phase mixture, isentropic outlet | 13.02 | 50.00 | 388.59 | 1.5987 | — | 0.972 |
| **2** | Superheated vapor, actual outlet | 13.02 | 53.2 | 395.94 | — | — | — |
| **3** | Saturated liquid, condenser outlet | 13.02 | 50.00 | 269.85 | 1.2312 | 0.001010 | 0.000 |
| **4** | Two-phase mixture, expansion-valve outlet | 3.73 | 5.00 | 269.85 | — | — | 0.396 |

---

## 3. R-1234yf System Performance Calculations (Part C)

1. **Refrigeration effect:**
   > q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 = **96.67 kJ/kg**

2. **Required refrigerant mass flow rate (for Q̇<sub>e</sub> = 6.50 kW):**
   > ṁ<sub>yf</sub> = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 kW / 96.67 kJ/kg = **0.06724 kg/s**

3. **Compressor power:**
   > Ẇ<sub>c</sub> = ṁ<sub>yf</sub> · (h<sub>2</sub> − h<sub>1</sub>) = (0.067239 kg/s)(395.943 − 366.52 kJ/kg) = **1.98 kW**

4. **Cooling coefficient of performance (COP<sub>R</sub>):**
   > COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 kW / 1.9784 kW = **3.29**

5. **Condenser heat-rejection rate:**
   > Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 kW + 1.98 kW = **8.48 kW**

6. **Compressor inlet volumetric flow rate:**
   > V̇<sub>1</sub> = ṁ<sub>yf</sub> · v<sub>1</sub> = (0.067239 kg/s)(0.0482 m<sup>3</sup>/kg) = **0.003241 m<sup>3</sup>/s** = **11.67 m<sup>3</sup>/h**

---

## 4. R-134a vs. R-1234yf Comparison Table (Part D)

| Quantity | R-134a Baseline | R-1234yf Replacement | Absolute Change | Percent Change |
|---|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +0.104 bar | +2.87% |
| Condenser pressure (bar abs) | 13.189 | 13.02 | −0.169 bar | −1.28% |
| Compressor pressure ratio (r<sub>p</sub>) | 3.64 | 3.49 | −0.15 | −4.10% |
| Refrigeration effect (q<sub>e</sub>, kJ/kg) | 129.20 | 96.67 | −32.53 kJ/kg | −25.18% |
| Refrigerant mass flow rate (ṁ, kg/s) | 0.05031 | 0.06724 | +0.01693 kg/s | +33.65% |
| Compressor discharge enthalpy (h<sub>2</sub>, kJ/kg) | 286.22 | 395.94 | — *(different ref. state)* | — |
| Compressor power (Ẇ<sub>c</sub>, kW) | 1.79 | 1.98 | +0.19 kW | +10.5% |
| Cooling COP (COP<sub>R</sub>) | 3.63 | 3.29 | −0.34 | −9.5% |
| Condenser heat rejection (Q̇<sub>c</sub>, kW) | 8.29 | 8.48 | +0.19 kW | +2.3% |
| Compressor inlet volume flow (V̇<sub>1</sub>, m<sup>3</sup>/h) | 10.19 | 11.67 | +1.48 m<sup>3</sup>/h | +14.5% |

---

## 5. Engineering Evaluation of the Conversion (Part D)

1. **Mass flow rate change:** Increases by **+33.65%** (0.05031 → 0.06724 kg/s) because R-1234yf has a 25.18% lower refrigerating effect per unit mass (96.67 vs. 129.20 kJ/kg).
2. **Compressor inlet volumetric flow rate change:** Increases by **+14.5%** (10.19 → 11.67 m<sup>3</sup>/h, or 0.002830 → 0.003241 m<sup>3</sup>/s).
3. **Required compressor displacement change:** Assuming constant rotational speed N and volumetric efficiency η<sub>v</sub> (V̇<sub>1</sub> = η<sub>v</sub> · V<sub>d</sub> · N):
   > V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇<sub>1,yf</sub> / V̇<sub>1,134a</sub> = 11.667 / 10.188 = **1.145**

   The compressor displacement must increase by **14.5%** to maintain 6.50 kW of cooling at the same speed.
4. **Compressor power change:** Increases by **+10.5%** (+0.19 kW, from 1.79 kW to 1.98 kW).
5. **Cooling COP change:** Decreases by **−9.5%** (−0.34, from 3.63 to 3.29) because the same cooling load requires 10.5% more compressor work.
6. **Condenser heat-rejection change:** Increases by **+2.3%** (+0.19 kW, from 8.29 kW to 8.48 kW) due to the higher compressor work input added to the unchanged 6.50 kW evaporator load.
7. **Operating pressure changes:**
   - **Evaporator pressure (P<sub>e</sub>):** Increases by +0.104 bar (+2.87%, from 3.626 to 3.73 bar).
   - **Condenser pressure (P<sub>c</sub>):** Decreases by −0.169 bar (−1.28%, from 13.189 to 13.02 bar).
8. **Why component changes are needed despite identical cooling capacity and evaporator temperature:**
   - **Compressor:** Although R-1234yf has a slightly higher suction vapor density (v<sub>1</sub> = 0.0482 vs. 0.05625 m<sup>3</sup>/kg) and a 4.1% lower pressure ratio, its much smaller refrigerating effect (−25.2%) forces a 33.7% increase in mass flow rate. That mass-flow increase outweighs the density gain, requiring a **14.5% larger volumetric flow rate** (thus larger displacement or higher speed) and **10.5% more shaft power**. In addition, because isentropic compression from saturated vapor at 5 °C enters the two-phase dome (x<sub>2s</sub> = 0.972), the system typically benefits from added suction superheat (e.g., via an internal heat exchanger) to guard against liquid droplets in the compressor.
   - **Expansion valve:** The valve must pass **33.7% more mass flow** across a slightly smaller pressure differential (ΔP = 9.29 bar vs. 9.563 bar, −2.9%), while flashing to a higher exit vapor quality (x<sub>4</sub> = 0.396 vs. 0.329). Its orifice size and superheat control calibration (which depend on the fluid's P–T saturation curve and liquid density) must be resized and recalibrated for R-1234yf.