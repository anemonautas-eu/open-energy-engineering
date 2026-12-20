# 01 · Electrical systems · Sistemas eléctricos

Spanish–English terminology for [Module 1](../modules/01-electrical-systems/README.md). Entries follow the module plan. Symbols and units refer to the quantities used in this module.

## AC circuits and complex numbers

| Español | English | Symbol or usage |
| --- | --- | --- |
| corriente alterna (CA) | alternating current (AC) | |
| tensión | voltage | V |
| corriente, intensidad de corriente | current | A |
| valor eficaz | root mean square (RMS) value | Applies to voltage and current |
| régimen permanente sinusoidal | sinusoidal steady state | |
| fasor | phasor | Complex representation of a sinusoid at a fixed frequency |
| referencia angular | angular reference | Sets the zero angle |
| desfase | phase difference | Degrees (°) or radians (rad) |
| conjugado complejo | complex conjugate | An asterisk denotes conjugation |
| forma rectangular | rectangular form | Real and imaginary parts |
| forma polar | polar form | Magnitude and angle |
| impedancia | impedance | Z (Ω) |
| resistencia | resistance | R (Ω) |
| reactancia | reactance | X (Ω) |

## Three-phase systems and power

[Workshop feeder](../modules/01-electrical-systems/exercises/01-three-phase.md) · [Solar power at a warehouse](../modules/01-electrical-systems/exercises/02-pv.md)

| Español | English | Symbol or usage |
| --- | --- | --- |
| sistema trifásico equilibrado | balanced three-phase system | |
| conexión en estrella | star (wye) connection | Y |
| conexión en triángulo | delta connection | Δ |
| neutro | neutral | N |
| tensión entre fases, tensión de línea | line-to-line voltage | Between two line conductors |
| tensión entre fase y neutro | line-to-neutral voltage | Between a line conductor and neutral |
| tensión de fase | phase voltage | Across one phase of a load or winding |
| corriente de línea | line current | In a line conductor |
| corriente de fase | phase current | Through one phase of a load or winding |
| impedancia equivalente por fase | equivalent per-phase impedance | Ω |
| potencia activa | active power | P (kW) |
| potencia reactiva | reactive power | Q (kvar) |
| potencia aparente | apparent power | Magnitude of complex power (kVA) |
| factor de potencia | power factor | Dimensionless |
| en retraso | lagging | Current lags voltage |
| en adelanto | leading | Current leads voltage |
| energía eléctrica | electrical energy | kWh |
| contador | meter | |
| valor medio del intervalo | interval average | |
| demanda | demand | kW in the meter readings |
| generación fotovoltaica (FV) | photovoltaic (PV) generation | PV output in kW or energy generated in kWh |
| autoconsumo fotovoltaico | on-site PV use, PV self-consumption | |
| limitación de la generación | curtailment | |
| importación de la red | grid import | From the grid to the site |
| exportación a la red | grid export | From the site to the grid |
| balance energético | energy balance | kWh |

## Transmission, transformers and losses

| Español | English | Symbol or usage |
| --- | --- | --- |
| red de transporte | transmission grid | |
| línea de alimentación | feeder | |
| conductor | conductor | |
| transformador | transformer | |
| devanado primario, devanado secundario | primary winding, secondary winding | |
| relación de transformación | transformation ratio | Specify which side is the reference |
| impedancia referida al primario | impedance referred to the primary | Ω |
| pérdidas en el cobre | copper losses | W or kW |
| pérdidas en el hierro | core losses, iron losses | W or kW |

## Frequency, voltage and stability

[Two alarms](../modules/01-electrical-systems/exercises/03-events.md)

| Español | English | Symbol or usage |
| --- | --- | --- |
| subestación | substation | |
| zona síncrona | synchronous area | |
| frecuencia | frequency | f (Hz) |
| desviación de frecuencia | frequency deviation | Hz or mHz |
| tensión nominal | nominal voltage | V or kV |
| desviación de tensión | voltage deviation | V or % of nominal voltage |
| medición puntual | snapshot measurement | Reading at a particular instant |
| límite de funcionamiento en régimen permanente | steady-state operating limit | |
| estabilidad dinámica | dynamic stability | |

## Power flow, congestion and N-1

[Supply corridor under N-1](../modules/01-electrical-systems/exercises/04-outages.md)

| Español | English | Symbol or usage |
| --- | --- | --- |
| nudo | bus | Network connection point |
| rama | branch | Connection between buses |
| carga | load | Equipment drawing power |
| circuitos en paralelo | parallel circuits | |
| flujo de potencia | power flow | |
| flujo de potencia en corriente continua (DC) | DC power flow | Linear approximation for an AC network |
| por unidad | per unit (p.u.) | Relative to a specified base |
| potencia base | base power | MVA |
| tensión base | base voltage | kV |
| balance de potencia en un nudo | nodal power balance | |
| porcentaje de carga | percentage loading | Relative to the applicable limit |
| congestión | congestion | |
| margen | margin | MW for an active power limit |
| incumplimiento de un límite | limit violation | |
| caso base | base case | Reference operating condition |
| salida de servicio | outage | A network element becomes unavailable |
| criterio N-1 | N-1 criterion | Checks operation after the loss of one element at a time |
| restricción vinculante | binding constraint | A limit that determines the maximum feasible transfer |

## Numerical modelling with pandapower

| Español | English | Usage |
| --- | --- | --- |
| flujo de potencia en corriente alterna | AC power flow | |
| nudo de referencia | reference bus | Sets the voltage angle reference |
| análisis de contingencias | contingency analysis | |
| método iterativo | iterative method | |
| tolerancia de convergencia | convergence tolerance | Threshold used in a stopping test |
| convergencia | convergence | The solver meets its convergence criterion |
| falta de convergencia | non-convergence | The solver fails to meet that criterion |
| estimación manual | hand estimate | |
