---
layout: project
title: "Automobile Air-Conditioning System: R-134a to R-1234yf Conversion"
description: "Thermodynamic redesign and performance comparison of an automotive vapor-compression refrigeration cycle transitioning from R-134a to R-1234yf."
technologies:
  - Vapor-Compression Cycles
  - Refrigerant Property Tables
image: /assets/images/automobile-ac-cycle.svg
imagealt: Vapor-compression cycle diagram showing the compressor, condenser, expansion valve, and evaporator.
---

## Project Overview

This project evaluates the thermodynamic redesign of a conventional automobile air-conditioning system transitioning from **R-134a** to the low-GWP refrigerant **R-1234yf**. Using a steady-state vapor-compression refrigeration cycle ($1 \to 2 \to 3 \to 4 \to 1$), the analysis holds the cooling capacity and saturation temperatures constant to isolate how the change in refrigerant properties impacts operating pressures, mass and volumetric flow rates, compressor power, coefficient of performance (COP), and hardware sizing.

---

## System Constraints & Assumptions

To isolate the thermodynamic effects of switching refrigerants, the following parameters and operating assumptions remain fixed for both R-134a and R-1234yf:

* **Evaporator Cooling Capacity ($\dot{Q}_e$):** $6.50\text{ kW}$
* **Evaporator Saturation Temperature ($T_e$):** $5^\circ\text{C}$ (sets low-side pressure $P_1 = P_4$)
* **Condenser Saturation Temperature ($T_c$):** $50^\circ\text{C}$ (sets high-side pressure $P_2 = P_3$)
* **Compressor Inlet Condition (State 1):** Saturated vapor ($0\text{ K}$ suction superheat)
* **Condenser Outlet Condition (State 3):** Saturated liquid ($0\text{ K}$ liquid subcooling)
* **Expansion Valve Process ($3 \to 4$):** Isenthalpic expansion ($h_4 = h_3$)
* **Compressor Isentropic Efficiency ($\eta_c$):** $75\%$ ($0.75$)
* **System Losses:** Steady-state operation with negligible pressure drops across heat exchangers/lines and negligible kinetic and potential energy changes

---

## R-134a Baseline Values (Reference Benchmark)

Before evaluating R-1234yf, the baseline performance of the original R-134a system under the same constraints establishes the benchmark for comparison:

| Quantity | R-134a Baseline |
| :--- | :--- |
| **Evaporator Pressure ($P_1, P_4$)** | $3.626\text{ bar abs}$ |
| **Condenser Pressure ($P_2, P_3$)** | $13.189\text{ bar abs}$ |
| **Compressor Pressure Ratio ($r_p$)** | $3.64$ |
| **Refrigeration Effect ($q_e$)** | $129.20\text{ kJ/kg}$ |
| **Refrigerant Mass Flow Rate ($\dot{m}$)** | $0.05031\text{ kg/s}$ |
| **Compressor Discharge Enthalpy ($h_2$)** | $286.22\text{ kJ/kg}$ |
| **Compressor Power ($\dot{W}_c$)** | $1.79\text{ kW}$ |
| **Cooling COP ($COP_R$)** | $3.63$ |
| **Condenser Heat Rejection ($\dot{Q}_c$)** | $8.29\text{ kW}$ |
| **Compressor Inlet Volume Flow ($\dot{V}_1$)** | $0.002830\text{ m}^3/\text{s}$ ($10.19\text{ m}^3/\text{h}$) |

---

## Part A: R-1234yf Operating Pressures

Using the R-1234yf Saturated-Temperature Table at the fixed saturation temperatures:

1. **Evaporator Pressure ($P_1$ and $P_4$) at $T_e = 5^\circ\text{C}$:**
   $$P_1 = P_4 = P_{\text{sat}}(5^\circ\text{C}) = 3.73075\text{ bar abs} \quad (3.73\text{ bar})$$

2. **Condenser Pressure ($P_2$ and $P_3$) at $T_c = 50^\circ\text{C}$:**
   $$P_2 = P_3 = P_{\text{sat}}(50^\circ\text{C}) = 13.02300\text{ bar abs} \quad (13.02\text{ bar})$$

3. **Compressor Pressure Ratio ($r_p$):**
   $$r_p = \frac{P_2}{P_1} = \frac{13.02300\text{ bar}}{3.73075\text{ bar}} = 3.4907 \approx 3.49$$

**Comparison with R-134a:** R-1234yf operates at a $+2.89\%$ higher evaporator pressure ($3.731\text{ bar}$ vs. $3.626\text{ bar}$) and a $-1.26\%$ lower condenser pressure ($13.023\text{ bar}$ vs. $13.189\text{ bar}$), resulting in a **$4.03\%$ lower pressure ratio** ($3.49$ vs. $3.64$).

---

## Part B: R-1234yf Thermodynamic States

All properties are obtained from the R-1234yf Saturated-Temperature Table:

1. **State 1 (Compressor Inlet — Saturated Vapor at $5^\circ\text{C}$):**
   * $P_1 = 3.73075\text{ bar}$
   * $h_1 = h_g(5^\circ\text{C}) = 366.52\text{ kJ/kg}$
   * $s_1 = s_g(5^\circ\text{C}) = 1.5987\text{ kJ/(kg}\cdot\text{K)}$
   * $v_1 = v_g(5^\circ\text{C}) = 0.048235\text{ m}^3/\text{kg}$

2. **State 3 (Condenser Outlet — Saturated Liquid at $50^\circ\text{C}$):**
   * $P_3 = 13.02300\text{ bar}$
   * $h_3 = h_f(50^\circ\text{C}) = 269.85\text{ kJ/kg}$

3. **State 4 (Expansion-Valve Outlet — Two-Phase Mixture at $5^\circ\text{C}$):**
   * Isenthalpic expansion: $h_4 = h_3 = 269.85\text{ kJ/kg}$
   * Quality at $5^\circ\text{C}$ ($h_f = 206.51\text{ kJ/kg}$, $h_g = 366.52\text{ kJ/kg}$):
     $$x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = \frac{63.34}{160.01} = 0.3959 \quad (39.6\%)$$

4. **State 2s (Isentropic Compressor Outlet at $P_2 = 13.023\text{ bar}$, $s_{2s} = s_1 = 1.5987\text{ kJ/(kg}\cdot\text{K)}$):**
   * **Dome Check:** At $50^\circ\text{C}$ ($13.023\text{ bar}$), $s_g = 1.6092\text{ kJ/(kg}\cdot\text{K)}$. Because $s_{2s} = 1.5987 < s_g$, State 2s lies **inside the two-phase saturation dome**.
   * Quality $x_{2s}$ using $s_f(50^\circ\text{C}) = 1.2312\text{ kJ/(kg}\cdot\text{K)}$:
     $$x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.9722$$
   * Isentropic enthalpy using $h_g(50^\circ\text{C}) = 391.98\text{ kJ/kg}$:
     $$h_{2s} = h_f + x_{2s}(h_g - h_f) = 269.85 + 0.972222(391.98 - 269.85) = 388.59\text{ kJ/kg}$$

5. **State 2 (Actual Compressor Outlet at $\eta_c = 0.75$):**
   $$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.5875 - 366.52}{0.75} = 395.94\text{ kJ/kg}$$

   *(Since $h_2 = 395.94\text{ kJ/kg} > h_g(50^\circ\text{C}) = 391.98\text{ kJ/kg}$, compressor irreversibility pushes the actual exit state into the superheated vapor region at $\approx 53.1^\circ\text{C}$.)*

---

## Part C: R-1234yf System Performance

1. **Refrigeration Effect ($q_e$):**
   $$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67\text{ kJ/kg}$$

2. **Required Refrigerant Mass Flow Rate ($\dot{m}$):**
   $$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\text{ kW}}{96.67\text{ kJ/kg}} = 0.06724\text{ kg/s}$$

3. **Compressor Power ($\dot{W}_c$):**
   $$\dot{W}_c = \dot{m}(h_2 - h_1) = (0.067239\text{ kg/s})(395.943 - 366.52\text{ kJ/kg}) = 1.98\text{ kW}$$

4. **Cooling Coefficient of Performance ($COP_R$):**
   $$COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50\text{ kW}}{1.9784\text{ kW}} = 3.29$$

5. **Condenser Heat-Rejection Rate ($\dot{Q}_c$):**
   $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50\text{ kW} + 1.9784\text{ kW} = 8.48\text{ kW}$$

6. **Compressor Inlet Volumetric Flow Rate ($\dot{V}_1$):**
   $$\dot{V}_1 = \dot{m}v_1 = (0.067239\text{ kg/s})(0.048235\text{ m}^3/\text{kg}) = 0.003243\text{ m}^3/\text{s} = 11.68\text{ m}^3/\text{h}$$

---

## Part D: Conversion Evaluation

1. **Mass Flow Rate Change:** Increases by **$+33.65\%$** (from $0.05031\text{ kg/s}$ to $0.06724\text{ kg/s}$) to offset R-1234yf's lower refrigeration effect per unit mass ($96.67\text{ kJ/kg}$ vs. $129.20\text{ kJ/kg}$).
2. **Compressor Inlet Volumetric Flow Rate Change:** Increases by **$+14.61\%$** (from $10.19\text{ m}^3/\text{h}$ to $11.68\text{ m}^3/\text{h}$); the $+33.65\%$ rise in mass flow outweighs R-1234yf's lower suction specific volume ($0.048235\text{ m}^3/\text{kg}$ vs. $0.05625\text{ m}^3/\text{kg}$).
3. **Required Compressor Displacement Change:** At constant speed and volumetric efficiency, the required displacement ratio is $\frac{V_{d,\text{yf}}}{V_{d,134\text{a}}} = \frac{\dot{V}_{1,\text{yf}}}{\dot{V}_{1,134\text{a}}} = 1.146$, requiring a **$+14.6\%$ larger compressor displacement**.
4. **Compressor Power Change:** Increases by **$+0.19\text{ kW}$ ($+10.60\%$)**, from $1.79\text{ kW}$ to $1.98\text{ kW}$.
5. **Cooling COP Change:** Decreases by **$-0.34$ ($-9.59\%$)**, from $3.63$ to $3.29$, due to higher shaft power for the same cooling output.
6. **Condenser Heat-Rejection Change:** Increases by **$+0.19\text{ kW}$ ($+2.29\%$)**, from $8.29\text{ kW}$ to $8.48\text{ kW}$.
7. **Operating Pressure Changes:** Evaporator pressure increases by **$+0.105\text{ bar}$ ($+2.89\%$)** and condenser pressure decreases by **$-0.166\text{ bar}$ ($-1.26\%$)**.
8. **Hardware Redesign Justification:** Even at identical saturation temperatures and cooling duty, R-1234yf absorbs $25.2\%$ less heat per kilogram than R-134a. An unmodified R-134a compressor at fixed speed cannot pump the $+14.6\%$ higher vapor volume required, starving the evaporator unless compressor displacement (or drive speed) is increased. Similarly, the expansion valve must be resized and recalibrated to pass a $+33.65\%$ higher mass flow rate across a slightly smaller pressure differential ($\Delta P = 9.29\text{ bar}$ vs. $9.56\text{ bar}$) with a higher exit flash-gas quality ($0.396$ vs. $0.329$).

---

## Required Submission Summary

### 1. R-1234yf Pressure Summary

* **Evaporator Saturation Pressure ($5^\circ\text{C}$):** $3.73075\text{ bar abs}$ ($3.73\text{ bar}$)
* **Condenser Saturation Pressure ($50^\circ\text{C}$):** $13.02300\text{ bar abs}$ ($13.02\text{ bar}$)
* **Compressor Pressure Ratio ($r_p$):** $3.49$ (vs. $3.64$ for R-134a)

### 2. R-1234yf Thermodynamic State Table

| State | Description / Phase | $P$ (bar abs) | $T$ ($^\circ\text{C}$) | $h$ ($\text{kJ/kg}$) | Additional Properties |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Saturated vapor (compressor inlet) | $3.73$ | $5$ | $366.52$ | $s_1 = 1.5987\text{ kJ/(kg}\cdot\text{K)}$, $v_1 = 0.048235\text{ m}^3/\text{kg}$ |
| **2s** | Isentropic outlet (two-phase dome) | $13.02$ | $50$ | $388.59$ | $s_{2s} = 1.5987\text{ kJ/(kg}\cdot\text{K)}$, $x_{2s} = 0.972$ |
| **2** | Actual compressor outlet (superheated) | $13.02$ | $\sim 53.1$ | $395.94$ | — |
| **3** | Saturated liquid (condenser outlet) | $13.02$ | $50$ | $269.85$ | — |
| **4** | Expansion-valve outlet (two-phase) | $3.73$ | $5$ | $269.85$ | $x_4 = 0.396$ |

### 3 & 4. Performance Summary & Baseline Comparison Table

| Quantity | R-134a Baseline | R-1234yf Redesign | Change |
| :--- | :--- | :--- | :--- |
| **Evaporator pressure (bar abs)** | $3.626$ | $3.73$ ($3.731$) | $+0.105\text{ bar}$ ($+2.89\%$) |
| **Condenser pressure (bar abs)** | $13.189$ | $13.02$ ($13.023$) | $-0.166\text{ bar}$ ($-1.26\%$) |
| **Compressor pressure ratio** | $3.64$ | $3.49$ | $-0.15$ ($-4.03\%$) |
| **Refrigeration effect ($\text{kJ/kg}$)** | $129.20$ | $96.67$ | $-32.53\text{ kJ/kg}$ ($-25.18\%$) |
| **Refrigerant mass flow rate ($\text{kg/s}$)** | $0.05031$ | $0.06724$ | $+0.01693\text{ kg/s}$ ($+33.65\%$) |
| **Compressor discharge enthalpy ($\text{kJ/kg}$)** | $286.22$ | $395.94$ | $+109.72\text{ kJ/kg}$ |
| **Compressor power ($\text{kW}$)** | $1.79$ | $1.98$ | $+0.19\text{ kW}$ ($+10.60\%$) |
| **Cooling COP** | $3.63$ | $3.29$ | $-0.34$ ($-9.59\%$) |
| **Condenser heat rejection ($\text{kW}$)** | $8.29$ | $8.48$ | $+0.19\text{ kW}$ ($+2.29\%$) |
| **Compressor inlet volume flow ($\text{m}^3/\text{h}$)** | $10.19$ | $11.68$ | $+1.49\text{ m}^3/\text{h}$ ($+14.61\%$) |

### 5. Engineering Discussion

Converting an automotive air-conditioning system from R-134a to R-1234yf at fixed evaporator ($5^\circ\text{C}$) and condenser ($50^\circ\text{C}$) temperatures and constant cooling capacity ($6.50\text{ kW}$) lowers the compressor pressure ratio by $4.03\%$, yet imposes higher flow and power demands. Because R-1234yf has a $25.18\%$ smaller refrigeration effect per unit mass, the system must circulate $33.65\%$ more refrigerant by mass and $14.61\%$ more vapor by volume at the compressor suction port. Consequently, a drop-in refrigerant swap without hardware modifications would underperform: the compressor displacement (or speed) must be increased by $\sim 14.6\%$ to handle the larger volumetric flow, the drive system must supply $10.60\%$ more shaft power (reducing cooling COP from $3.63$ to $3.29$), the condenser must reject $2.29\%$ more heat, and the expansion valve must be resized to accommodate the higher mass flow rate and flash-gas fraction.