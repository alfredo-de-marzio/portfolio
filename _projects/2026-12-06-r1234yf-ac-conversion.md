---
layout: project
title: Automobile A/C Conversion from R-134a to R-1234yf
description: Thermodynamic analysis of what changes when a car air-conditioning system switches refrigerants while delivering the same cooling.
technologies:
  - Thermodynamics
  - Refrigeration cycles
  - Property tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/r1234yf-ts-diagram.png
imagealt: T-s diagram of the R-1234yf refrigeration cycle, showing the saturation dome, the four cycle states, and the ideal compressor outlet falling just inside the dome.
---

*MAE 2210 Thermodynamics, portfolio project*

## Overview

Automakers have replaced the refrigerant R-134a with R-1234yf in car air-conditioning systems. This project asks a simple question: if the new system has to deliver exactly the same cooling, what has to change?

Starting from a given R-134a baseline, I analyzed the same vapor-compression cycle using R-1234yf property tables, then compared pressures, flow rates, compressor power, and efficiency between the two refrigerants.

## System and assumptions

The system is a standard vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4), and evaporator (4 → 1).

| Design requirement | Value |
|---|---|
| Evaporator cooling capacity, Q̇ₑ | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor inlet | Saturated vapor (no superheat) |
| Condenser outlet | Saturated liquid (no subcooling) |
| Compressor isentropic efficiency, η_c | 0.75 |
| Expansion valve | Isenthalpic (h₄ = h₃) |

Other assumptions: steady state, no pressure losses in the heat exchangers or lines, and negligible kinetic and potential energy changes.

Property data: R-1234yf saturated tables (ASHRAE data, course-supplied spreadsheet) and superheated-vapor tables (Chemours Opteon YF, course-supplied).

## Part A: Operating pressures

Both temperatures are exact entries in the saturated temperature table, so no interpolation was needed.

- Evaporator: P₁ = P₄ = P_sat(5 °C) = 3.731 bar
- Condenser: P₂ = P₃ = P_sat(50 °C) = 13.023 bar
- Pressure ratio: r_p = 13.023 / 3.731 = 3.49 (R-134a: 3.64)

## Part B: Thermodynamic states

State 1, saturated vapor at 5 °C: h₁ = h_g = 366.52 kJ/kg, s₁ = s_g = 1.5987 kJ/(kg·K), v₁ = v_g = 0.048235 m³/kg

State 3, saturated liquid at 50 °C: h₃ = h_f = 269.85 kJ/kg

State 4, expansion-valve outlet: h₄ = h₃ = 269.85 kJ/kg. At 5 °C this is a two-phase mixture:

x₄ = (h₄ − h_f) / (h_g − h_f) = (269.85 − 206.51) / (366.52 − 206.51) = 0.396

State 2s, ideal compressor outlet: s₂ₛ = s₁ = 1.5987 kJ/(kg·K) at 13.023 bar.

Before looking up the superheated table, I compared s₂ₛ with the saturated-vapor entropy at the condenser pressure: s_g(50 °C) = 1.6092 kJ/(kg·K). Because s₂ₛ < s_g, state 2s lies inside the saturation dome, so it is a two-phase mixture rather than superheated vapor:

x₂ₛ = (s₂ₛ − s_f) / (s_g − s_f) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.972

h₂ₛ = h_f + x₂ₛ (h_g − h_f) = 269.85 + 0.972 × (391.98 − 269.85) = 388.59 kJ/kg

State 2, actual compressor outlet:

h₂ = h₁ + (h₂ₛ − h₁) / η_c = 366.52 + (388.59 − 366.52) / 0.75 = 395.95 kJ/kg

Since h₂ = 395.95 > h_g(50 °C) = 391.98 kJ/kg, the actual outlet is superheated vapor. Interpolating in the 13 bar superheated table (h = 392.0 kJ/kg at 50 °C, 398.3 kJ/kg at 55 °C):

T₂ ≈ 50 + 5 × (395.95 − 392.0) / (398.3 − 392.0) ≈ 53 °C

### State table

| State | Description | P (bar) | T (°C) | h (kJ/kg) | Other |
|---|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.731 | 5 | 366.52 | s = 1.5987 kJ/(kg·K), v = 0.048235 m³/kg |
| 2s | Isentropic outlet, two-phase | 13.023 | 50 | 388.59 | x = 0.972 |
| 2 | Actual outlet, superheated vapor | 13.023 | ≈ 53 | 395.95 | |
| 3 | Saturated liquid, condenser outlet | 13.023 | 50 | 269.85 | |
| 4 | Two-phase mixture, valve outlet | 3.731 | 5 | 269.85 | x = 0.396 |

## Part C: System performance

| Quantity | Calculation | Result |
|---|---|---|
| Refrigeration effect | qₑ = h₁ − h₄ = 366.52 − 269.85 | 96.67 kJ/kg |
| Mass flow rate | ṁ = Q̇ₑ / qₑ = 6.50 / 96.67 | 0.06724 kg/s |
| Compressor power | Ẇ_c = ṁ (h₂ − h₁) = 0.06724 × (395.95 − 366.52) | 1.98 kW |
| Cooling COP | COP_R = Q̇ₑ / Ẇ_c = 6.50 / 1.98 | 3.29 |
| Condenser heat rejection | Q̇_c = Q̇ₑ + Ẇ_c = 6.50 + 1.98 | 8.48 kW |
| Compressor inlet volume flow | V̇₁ = ṁ v₁ = 0.06724 × 0.048235 = 0.003243 m³/s | 11.68 m³/h |

## Part D: Comparison with R-134a

Percent change = (R-1234yf − R-134a) / R-134a × 100

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9 % |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3 % |
| Pressure ratio | 3.64 | 3.49 | −4.1 % |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2 % |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.6 % |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.95 | N/A\* |
| Compressor power (kW) | 1.79 | 1.98 | +10.5 % |
| Cooling COP | 3.63 | 3.29 | −9.5 % |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3 % |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6 % |

\*The two property tables measure enthalpy from different reference states, so only enthalpy differences (such as qₑ or h₂ − h₁) can be compared between refrigerants.

Required compressor displacement. With the same rotational speed and volumetric efficiency, V̇₁ = η_v V_d N gives

V_d,yf / V_d,134a = V̇₁,yf / V̇₁,134a = 11.68 / 10.19 = 1.146

so the compressor needs about 14.6 % more displacement.

## Discussion

Changing from R-134a to R-1234yf has no effect on the amount of heat that needs to be removed from the cabin. The main difference is the amount of refrigerant needed to remove that heat. R-1234yf absorbs 96.67 kJ of heat per kilogram compared to 129.20 kJ for R-134a, a difference of 25.2 %. Some of this difference occurs at the expansion valve, where 39.6 % of the R-1234yf flashes to a vapor compared to 32.9 % for R-134a. With less liquid refrigerant to absorb heat in the evaporator, the system must increase the mass flow rate of refrigerant by 33.6 % to provide the same 6.5 kW of cooling.

Meeting the same cooling load with a higher mass flow rate necessitates changes to several components of the system. Volumetric flow at the compressor inlet increases by 14.6 %, from 10.19 to 11.68 m³/h. With the same volumetric efficiency and compressor speed, the compressor displacement would have to increase by 14.6 % to achieve the increased flow. The compressor also draws 10.5 % more power (1.98 kW vs 1.79 kW), even though the pressure ratio is slightly lower (3.49 compared to 3.64 for R-134a), because it must compress 33.6 % more mass. The expansion valve would also have to be changed or re-sized to accommodate the increased mass flow of R-1234yf through the system, which is approximately 34 % greater than with R-134a.

Other parts of the system see less of an effect. The evaporator pressure increases 2.9 % and the condenser pressure decreases 1.3 %. Because the operating pressures are nearly unchanged, existing components of the system remain within their design limits. The condenser must reject 2.3 % more heat (8.48 kW vs 8.29 kW). Because of these relatively minor changes, R-1234yf is considered a near drop-in replacement. The main disadvantage is the loss in efficiency. The coefficient of performance drops 9.5 %, from 3.63 to 3.29, so the engine must supply more power to the compressor to achieve the same level of cooling as with R-134a.

Unexpected results were also obtained with this analysis. The ideal compressor outlet (state 2s) lies within the saturation dome of R-1234yf, because the saturated vapor line of R-1234yf on a T-s diagram slants to the right. In reality, the compressor outlet is superheated at about 53 °C, so only vapor enters the condenser. In this analysis it was assumed that the temperatures of the evaporator and condenser were constant and that there were no pressure drops across either of the heat exchangers. Other aspects to consider in a more in-depth analysis would include the effects of compressor speed on performance and heat exchanger size.

## Appendix: Hand calculations

![Handwritten calculations, page 1: Part A pressures and states 1 and 3]({{ "/assets/images/r1234yf-notes-p1.jpg" | relative_url }})

![Handwritten calculations, page 2: states 4, 2s and 2]({{ "/assets/images/r1234yf-notes-p2.jpg" | relative_url }})

![Handwritten calculations, page 3: state table and Part C performance]({{ "/assets/images/r1234yf-notes-p3.jpg" | relative_url }})

![Handwritten calculations, page 4: Part D comparison table and displacement ratio]({{ "/assets/images/r1234yf-notes-p4.jpg" | relative_url }})
