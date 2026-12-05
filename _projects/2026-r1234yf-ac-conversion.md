---
layout: project
title: Automobile Air-Conditioning System
description: MAE 2210 project. R-134a baseline and conversion to R-1234yf
technologies:
  - Thermodynamics
  - Vapor-compression refrigeration
  - Property tables
featured: true   # change to true to always show this project on your home page
image: /assets/images/r1234yf-ac-cycle.png
imagealt: Block diagram of a vapor-compression refrigeration cycle. Compressor, condenser, expansion valve and evaporator are connected in a loop through states 1 to 4, with R-1234yf results listed underneath.
---

## Objective

An automobile air-conditioning system is redesigned to use R-1234yf instead of R-134a. The new
system has to give the same cooling capacity at the same evaporator temperature. Using the
R-134a baseline and the R-1234yf property tables, I found the operating conditions and
performance of the new system and compared the two.

## Assumptions

- Steady-state operation.
- No pressure losses in the evaporator, condenser or lines.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- The expansion valve is isenthalpic: h<sub>4</sub> = h<sub>3</sub>.
- Compressor isentropic efficiency is 0.75.
- Kinetic and potential energy changes are negligible.

## Design requirements

| Parameter | Value |
|---|---|
| Cooling capacity, Q̇<sub>e</sub> | 6.50 kW |
| Evaporator temperature, T<sub>e</sub> | 5 °C |
| Condenser temperature, T<sub>c</sub> | 50 °C |
| Compressor efficiency, η<sub>c</sub> | 0.75 |

## Part A: Pressures

From the R-1234yf saturated-temperature table:

- P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = **3.73 bar**
- P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = **13.02 bar**

Pressure ratio: r<sub>p</sub> = P<sub>2</sub> / P<sub>1</sub> = 13.02 / 3.73 = **3.49**

This is lower than the R-134a pressure ratio of 3.64.

## Part B: States

**State 1** (saturated vapor at 5 °C):
h<sub>1</sub> = 366.52 kJ/kg, s<sub>1</sub> = 1.5987 kJ/(kg·K), v<sub>1</sub> = 0.048235 m³/kg

**State 3** (saturated liquid at 50 °C):
h<sub>3</sub> = 269.85 kJ/kg

**State 4** (after the expansion valve):
h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg

x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>) / (h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51) / (366.52 − 206.51) = **0.396**

**State 2s** (isentropic compressor outlet, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 at 13.02 bar):

At 50 °C, s<sub>g</sub> = 1.6092. Since s<sub>2s</sub> is less than s<sub>g</sub>, state 2s is
**inside the saturation dome**, so I used the quality:

x<sub>2s</sub> = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.972

h<sub>2s</sub> = 269.85 + 0.972(391.98 − 269.85) = **388.59 kJ/kg**

**State 2** (actual compressor outlet):

h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = **395.94 kJ/kg**

| State | Description | P (bar) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.73 | 5 | 366.52 | 1.5987 | 0.048235 |
| 2s | Isentropic outlet (x = 0.972) | 13.02 | 50 | 388.59 | 1.5987 | |
| 2 | Actual outlet | 13.02 | | 395.94 | | |
| 3 | Saturated liquid | 13.02 | 50 | 269.85 | | |
| 4 | Two-phase mixture (x = 0.396) | 3.73 | 5 | 269.85 | | |

## Part C: Performance

- Refrigeration effect: q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 = **96.67 kJ/kg**
- Mass flow rate: ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 / 96.67 = **0.06724 kg/s**
- Compressor power: Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>) = 0.06724(395.94 − 366.52) = **1.98 kW**
- COP: COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.98 = **3.29**
- Condenser heat rejection: Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.98 = **8.48 kW**
- Inlet volume flow: V̇<sub>1</sub> = ṁv<sub>1</sub> = (0.06724)(0.048235) = 0.003243 m³/s = **11.68 m³/h**

## Part D: Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.73 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.02 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| COP | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

1. **Mass flow** goes up 33.6%, because R-1234yf absorbs less heat per kilogram.
2. **Inlet volume flow** goes up 14.6%.
3. **Compressor displacement** has to be 11.68 / 10.19 = 1.15 times larger, about 15% more.
4. **Compressor power** goes up 10.5%, from 1.79 to 1.98 kW.
5. **COP** goes down 9.5%, from 3.63 to 3.29.
6. **Condenser heat rejection** goes up 2.3%, from 8.29 to 8.48 kW.
7. **Pressures:** the evaporator pressure goes up 0.10 bar and the condenser pressure goes down
   0.17 bar, so the pressure ratio drops from 3.64 to 3.49.
8. **Why parts need to change:** R-1234yf carries less heat per kilogram, so the system has to
   move more refrigerant to get the same cooling. The compressor needs about 15% more
   displacement and more power, and the expansion valve has to pass about 34% more mass flow,
   so both need to be resized even though the cooling capacity and evaporator temperature stay
   the same.
