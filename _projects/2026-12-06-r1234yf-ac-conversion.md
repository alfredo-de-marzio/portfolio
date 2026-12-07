---
layout: project
title: Automobile A/C Conversion from R-134a to R-1234yf
description: How switching a car A/C system from R-134a to R-1234yf changes flow rates, compressor size and efficiency at the same cooling load.
technologies:
  - Thermodynamics
  - Refrigeration cycles
  - Property tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/r1234yf-cycle-diagram.png
imagealt: Block diagram of the R-1234yf vapor-compression cycle. Refrigerant flows from the compressor to the condenser, expansion valve and evaporator through states 1 to 4. Heat leaves the condenser (8.48 kW), work enters the compressor (1.98 kW) and heat enters the evaporator (6.50 kW).
---

*MAE 2210 Thermodynamics, portfolio project*

## Overview

Many new cars use R-1234yf instead of R-134a in their air-conditioning systems. In this project I took an automobile A/C system with a known R-134a design and asked what has to change when it switches to R-1234yf while still delivering the same 6.5 kW of cooling at the same evaporator and condenser temperatures.

Using R-1234yf property tables, I found the pressure, enthalpy and phase at each point in the cycle, calculated the system's performance, and compared it with the R-134a baseline. The results show which components need to be redesigned and what the switch costs in efficiency.

## System and assumptions

The system is a standard vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4), and evaporator (4 → 1).

| Design requirement | Value |
|---|---|
| Evaporator cooling capacity, Q̇\_e | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor inlet | Saturated vapor (no superheat) |
| Condenser outlet | Saturated liquid (no subcooling) |
| Compressor isentropic efficiency, η\_c | 0.75 |
| Expansion valve | Isenthalpic (h\_4 = h\_3) |

Other assumptions: steady state, no pressure losses in the heat exchangers or lines, and negligible kinetic and potential energy changes.

Property data: R-1234yf saturated tables (ASHRAE data, course-supplied spreadsheet) and superheated-vapor tables (Chemours Opteon YF, course-supplied).

## Part A: Operating pressures

Both temperatures are exact entries in the saturated temperature table, so no interpolation was needed.

- Evaporator: P\_1 = P\_4 = P\_sat(5 °C) = 3.731 bar
- Condenser: P\_2 = P\_3 = P\_sat(50 °C) = 13.023 bar
- Pressure ratio: r\_p = 13.023 / 3.731 = 3.49 (R-134a: 3.64)

## Part B: Thermodynamic states

State 1, saturated vapor at 5 °C: h\_1 = h\_g = 366.52 kJ/kg, s\_1 = s\_g = 1.5987 kJ/(kg·K), v\_1 = v\_g = 0.048235 m³/kg

State 3, saturated liquid at 50 °C: h\_3 = h\_f = 269.85 kJ/kg

State 4, expansion-valve outlet: h\_4 = h\_3 = 269.85 kJ/kg. At 5 °C this is a two-phase mixture:

x\_4 = (h\_4 − h\_f) / (h\_g − h\_f) = (269.85 − 206.51) / (366.52 − 206.51) = 0.396

State 2s, ideal compressor outlet: s\_2s = s\_1 = 1.5987 kJ/(kg·K) at 13.023 bar.

Before looking up the superheated table, I compared s\_2s with the saturated-vapor entropy at the condenser pressure: s\_g(50 °C) = 1.6092 kJ/(kg·K). Because s\_2s < s\_g, state 2s lies inside the saturation dome, so it is a two-phase mixture rather than superheated vapor:

x\_2s = (s\_2s − s\_f) / (s\_g − s\_f) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.972

h\_2s = h\_f + x\_2s (h\_g − h\_f) = 269.85 + 0.972 × (391.98 − 269.85) = 388.59 kJ/kg

The T-s diagram below shows why: the saturated vapor line of R-1234yf leans to the right, so a vertical (isentropic) line from state 1 ends just inside the dome at the condenser temperature.

![T-s diagram of the R-1234yf cycle, showing the ideal compressor outlet 2s just inside the saturation dome and the actual outlet 2 in the superheated region]({{ "/assets/images/r1234yf-ts-diagram.png" | relative_url }})

State 2, actual compressor outlet:

h\_2 = h\_1 + (h\_2s − h\_1) / η\_c = 366.52 + (388.59 − 366.52) / 0.75 = 395.95 kJ/kg

Since h\_2 = 395.95 > h\_g(50 °C) = 391.98 kJ/kg, the actual outlet is superheated vapor.

### State table

| State | Phase | P (bar) | T (°C) | h (kJ/kg) | Other |
|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | s = 1.5987, v = 0.048235 |
| 2s | Two-phase (ideal outlet) | 13.023 | 50 | 388.59 | x = 0.972 |
| 2 | Superheated vapor | 13.023 | — | 395.95 | |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | |
| 4 | Two-phase mixture | 3.731 | 5 | 269.85 | x = 0.396 |

Units for the last column: s in kJ/(kg·K), v in m³/kg.

## Part C: System performance

| Quantity | Calculation | Result |
|---|---|---|
| Refrigeration effect | q\_e = h\_1 − h\_4 = 366.52 − 269.85 | 96.67 kJ/kg |
| Mass flow rate | ṁ = Q̇\_e / q\_e = 6.50 / 96.67 | 0.06724 kg/s |
| Compressor power | Ẇ\_c = ṁ (h\_2 − h\_1) = 0.06724 × (395.95 − 366.52) | 1.98 kW |
| Cooling COP | COP\_R = Q̇\_e / Ẇ\_c = 6.50 / 1.98 | 3.29 |
| Condenser heat rejection | Q̇\_c = Q̇\_e + Ẇ\_c = 6.50 + 1.98 | 8.48 kW |
| Compressor inlet volume flow | V̇\_1 = ṁ v\_1 = 0.06724 × 0.048235 = 0.003243 m³/s | 11.68 m³/h |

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

\*Each refrigerant's property table measures enthalpy from its own reference point, so the two discharge enthalpies cannot be compared directly. Only differences in enthalpy, such as q\_e or h\_2 − h\_1, can be compared between refrigerants.

Required compressor displacement. With the same rotational speed and volumetric efficiency, V̇\_1 = η\_v V\_d N gives

V\_d,yf / V\_d,134a = V̇\_1,yf / V̇\_1,134a = 11.68 / 10.19 = 1.146

so the compressor needs about 14.6 % more displacement.

## Discussion

Changing from R-134a to R-1234yf has no effect on the amount of heat that needs to be removed from the cabin. The main difference is the amount of refrigerant needed to remove that heat. R-1234yf absorbs 96.67 kJ of heat per kilogram compared to 129.20 kJ for R-134a, a difference of 25.2 %. Some of this difference occurs at the expansion valve, where 39.6 % of the R-1234yf flashes to a vapor compared to 32.9 % for R-134a. With less liquid refrigerant to absorb heat in the evaporator, the system must increase the mass flow rate of refrigerant by 33.6 % to provide the same 6.5 kW of cooling.

Meeting the same cooling load with a higher mass flow rate necessitates changes to several components of the system. Volumetric flow at the compressor inlet increases by 14.6 %, from 10.19 to 11.68 m³/h. With the same volumetric efficiency and compressor speed, the compressor displacement would have to increase by 14.6 % to achieve the increased flow. The compressor also draws 10.5 % more power (1.98 kW vs 1.79 kW), even though the pressure ratio is slightly lower (3.49 compared to 3.64 for R-134a), because it must compress 33.6 % more mass. The expansion valve would also have to be changed or re-sized to accommodate the increased mass flow of R-1234yf through the system, which is approximately 34 % greater than with R-134a.

Other parts of the system see less of an effect. The evaporator pressure increases 2.9 % and the condenser pressure decreases 1.3 %. Because the operating pressures are nearly unchanged, existing components of the system remain within their design limits. The condenser must reject 2.3 % more heat (8.48 kW vs 8.29 kW). Because of these relatively minor changes, R-1234yf is considered a near drop-in replacement. The main disadvantage is the loss in efficiency. The coefficient of performance drops 9.5 %, from 3.63 to 3.29, so the engine must supply more power to the compressor to achieve the same level of cooling as with R-134a.

Unexpected results were also obtained with this analysis. The ideal compressor outlet (state 2s) lies within the saturation dome of R-1234yf, because the saturated vapor line of R-1234yf on a T-s diagram slants to the right. In reality, the compressor outlet is superheated, so only vapor enters the condenser. In this analysis it was assumed that the temperatures of the evaporator and condenser were constant and that there were no pressure drops across either of the heat exchangers. Other aspects to consider in a more in-depth analysis would include the effects of compressor speed on performance and heat exchanger size.

## Appendix: Hand calculations

![Handwritten calculations, page 1: Part A pressures and states 1 and 3]({{ "/assets/images/r1234yf-notes-p1.jpg" | relative_url }})

![Handwritten calculations, page 2: states 4, 2s and 2]({{ "/assets/images/r1234yf-notes-p2.jpg" | relative_url }})

![Handwritten calculations, page 3: state table and Part C performance]({{ "/assets/images/r1234yf-notes-p3.jpg" | relative_url }})

![Handwritten calculations, page 4: Part D comparison table and displacement ratio]({{ "/assets/images/r1234yf-notes-p4.jpg" | relative_url }})
