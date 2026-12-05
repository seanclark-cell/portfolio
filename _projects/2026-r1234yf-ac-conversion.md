---
layout: project
title: Automobile Air-Conditioning System
description: MAE 2210 project. R-134a baseline and conversion to R-1234yf
technologies:
  - Thermodynamics
  - Vapor-compression refrigeration
  - Property-table interpolation
featured: true   # change to true to always show this project on your home page
image: /assets/images/r1234yf-ac-cycle.png
imagealt: Block diagram of a vapor-compression refrigeration cycle. Compressor, condenser, expansion valve and evaporator are connected in a loop through states 1 to 4, with R-1234yf results listed underneath.
---

## Objective

An automobile air-conditioning system is redesigned to use R-1234yf instead of R-134a. The
redesigned system must provide the same evaporator cooling capacity at the same evaporator
temperature. Starting from a complete R-134a baseline, I used R-1234yf property tables to find
the operating conditions and performance of the replacement system. The goal was to see what
changes when the refrigerant changes, even though the cooling service stays the same.

## 1. System description and assumptions

The system is a conventional vapor-compression refrigeration cycle: compressor, condenser,
expansion valve and evaporator, in the sequence 1 → 2 → 3 → 4 → 1.

- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: h<sub>4</sub> = h<sub>3</sub>.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

## 2. Fixed design requirements

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity, Q̇<sub>e</sub> | 6.50 kW |
| Evaporator saturation temperature, T<sub>e</sub> | 5 °C |
| Condenser saturation temperature, T<sub>c</sub> | 50 °C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, η<sub>c</sub> | 0.75 |
| Expansion valve | Isenthalpic |

All R-1234yf properties come from the supplied R-1234yf tables: the saturated-temperature
table (ASHRAE data) and the superheated-vapor tables (Chemours Opteon YF). No R-134a values
are used in the R-1234yf calculations.

## Part A: R-1234yf operating pressures

From the R-1234yf saturated-temperature table:

- Evaporator, 5 °C: **P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = 3.731 bar absolute**
- Condenser, 50 °C: **P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = 13.023 bar absolute**

Both temperatures are table entries, so no interpolation is needed. As a check, interpolating
the saturation temperatures printed on the superheated tables gives the same pressures:

```
P_sat(5 °C)  = 3.7 + (3.8 − 3.7)(5 − 4.76)/(5.58 − 4.76)    = 3.729 bar
P_sat(50 °C) = 13 + (14 − 13)(50 − 49.93)/(53.06 − 49.93)   = 13.022 bar
```

Compressor pressure ratio (absolute pressures):

```
r_p = P2 / P1 = 13.023 / 3.731 = 3.49
```

The R-134a pressure ratio is 3.64, so R-1234yf needs a pressure ratio about 4.1% lower.

## Part B: The four thermodynamic states

**State 1: saturated vapor at 5 °C** (saturated-temperature table, g columns)

```
h1 = h_g(5 °C) = 366.52 kJ/kg
s1 = s_g(5 °C) = 1.5987 kJ/(kg·K)
v1 = v_g(5 °C) = 0.048235 m³/kg
```

**State 3: saturated liquid at 50 °C** (saturated-temperature table, f columns)

```
h3 = h_f(50 °C) = 269.85 kJ/kg
```

**State 4: expansion-valve outlet at 3.731 bar**

```
h4 = h3 = 269.85 kJ/kg
x4 = (h4 − h_f) / (h_g − h_f) at 5 °C
   = (269.85 − 206.51) / (366.52 − 206.51)
   = 63.34 / 160.01 = 0.396
```

**State 2s: isentropic compressor outlet, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K), P<sub>2s</sub> = 13.023 bar**

Check the phase first. At 50 °C the saturated-vapor entropy is s<sub>g</sub> = 1.6092 kJ/(kg·K).
Since s<sub>2s</sub> = 1.5987 < s<sub>g</sub>, **state 2s is inside the saturation dome**, not in
the superheated region. (The lowest entry in the 13 bar superheated table, 55 °C, has
s = 1.6170, which is also above s<sub>2s</sub>.) R-1234yf has a dome whose vapor side leans
over, so isentropic compression from saturated vapor ends slightly wet. State 2s is
therefore found from the quality at 50 °C:

```
x2s = (s2s − s_f) / (s_g − s_f) at 50 °C
    = (1.5987 − 1.2312) / (1.6092 − 1.2312)
    = 0.3675 / 0.3780 = 0.9722

h2s = h_f + x2s (h_g − h_f)
    = 269.85 + 0.9722 (391.98 − 269.85) = 388.59 kJ/kg
```

**State 2: actual compressor outlet**

```
η_c = (h2s − h1) / (h2 − h1)

h2 = h1 + (h2s − h1) / η_c
   = 366.52 + (388.59 − 366.52) / 0.75 = 395.94 kJ/kg
```

Since h<sub>2</sub> = 395.94 > h<sub>g</sub>(50 °C) = 391.98 kJ/kg, the actual discharge is
superheated vapor. Interpolating in the 13 bar superheated table between 55 °C
(h = 395.8 kJ/kg) and 60 °C (h = 402.2 kJ/kg) gives a discharge temperature of about 55.1 °C.

### R-1234yf state table

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) | x |
|---|---|---|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.731 | 5 | 366.52 | 1.5987 | 0.048235 | 1 |
| 2s | Isentropic compressor outlet (inside dome) | 13.023 | 50 | 388.59 | 1.5987 | – | 0.972 |
| 2 | Actual compressor outlet (superheated) | 13.023 | ≈ 55.1 | 395.94 | – | – | – |
| 3 | Saturated liquid, condenser outlet | 13.023 | 50 | 269.85 | 1.2312 | – | 0 |
| 4 | Expansion-valve outlet (two-phase) | 3.731 | 5 | 269.85 | – | – | 0.396 |

## Part C: R-1234yf system performance

```
Refrigeration effect      q_e  = h1 − h4 = 366.52 − 269.85        = 96.67 kJ/kg
Mass flow rate            ṁ    = Q̇e / q_e = 6.50 / 96.67           = 0.06724 kg/s
Compressor power          Ẇc   = ṁ (h2 − h1) = 0.06724 (395.94 − 366.52) = 1.98 kW
Cooling COP               COP_R = Q̇e / Ẇc = 6.50 / 1.978          = 3.29
Condenser heat rejection  Q̇c   = Q̇e + Ẇc = 6.50 + 1.98            = 8.48 kW
Inlet volume flow         V̇1   = ṁ v1 = (0.06724)(0.048235)       = 0.003243 m³/s
                                                                   = 11.68 m³/h
```

## Part D: Evaluation of the conversion

### Comparison table

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar absolute) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar absolute) | 13.189 | 13.023 | −1.3% |
| Compressor pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | – |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

(Discharge enthalpies are not compared as a percentage, because the two refrigerant tables
use different reference states.)

1. **Mass flow rate.** The required mass flow rises 33.6%, from 0.05031 to 0.06724 kg/s,
   because each kilogram of R-1234yf absorbs only 96.67 kJ in the evaporator compared with
   129.20 kJ for R-134a.
2. **Inlet volumetric flow rate.** The compressor inlet volume flow rises 14.6%, from 10.19
   to 11.68 m³/h. The rise is smaller than the mass-flow rise because R-1234yf vapor at 5 °C is
   denser (v<sub>1</sub> = 0.04824 vs. 0.05625 m³/kg).
3. **Compressor displacement.** With the same speed and volumetric efficiency,
   V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇<sub>1,yf</sub> / V̇<sub>1,134a</sub> = 11.68 / 10.19 = 1.146,
   so the compressor needs about 15% more displacement (or about 15% more speed) to keep the
   6.50 kW cooling capacity.
4. **Compressor power.** Power rises 10.5%, from 1.79 to 1.98 kW. The work per kilogram is
   lower (29.4 vs. 35.6 kJ/kg), but the 33.6% higher mass flow outweighs it.
5. **Cooling COP.** COP falls 9.5%, from 3.63 to 3.29, since the same cooling now takes more
   compressor power.
6. **Condenser heat rejection.** Q̇<sub>c</sub> rises 2.3%, from 8.29 to 8.48 kW, by exactly the
   added compressor power. The condenser has to reject slightly more heat at the same 50 °C.
7. **Operating pressures.** The evaporator pressure rises 0.105 bar (+2.9%) and the condenser
   pressure falls 0.166 bar (−1.3%), so the pressure ratio drops from 3.64 to 3.49 (−4.1%).
   The pressures are close to R-134a, which is why R-1234yf works in similar hardware.
8. **Why components must change.** Even with the same cooling capacity and evaporator
   temperature, R-1234yf has a much smaller refrigeration effect per kilogram. The system has
   to circulate about a third more refrigerant and the compressor has to move about 15% more
   vapor volume, so the compressor needs more displacement or speed, and its drive must supply
   about 10% more power. The expansion valve must pass 33.6% more mass flow across a slightly
   different pressure difference (9.29 bar instead of 9.56 bar), and the liquid entering the
   evaporator is wetter (x<sub>4</sub> = 0.396 vs. 0.329), so the valve has to be resized or
   re-set to keep zero superheat at the evaporator exit. The lower COP and higher condenser
   load also put more demand on the engine and the front-end condenser.

## Note

This is a simplified thermodynamic comparison. Actual automobile air-conditioning systems
include pressure losses, superheat, subcooling, compressor maps, variable compressor speed,
heat-exchanger approach temperatures and refrigerant-specific component design. The purpose
here was to isolate the thermodynamic effect of changing refrigerant under controlled
operating conditions.
