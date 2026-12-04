# LaTeX Academic Documentation

Selected academic and engineering documents prepared with LaTeX. Each project includes its source code. The compiled document outputs are intended to be viewed alongside the source.

## Academic Reports

**Fire Alarm System** — A report on an Arduino-based fire alarm system using heat and smoke sensors.

## Engineering Documents

**Thermodynamic Results** — Tables of state-point properties, work and heat-transfer values, and overall cycle results, with T-s and P-v diagrams referenced by the source.

## Mathematical Typesetting

**Recuperative Rankine Cycle** — Description of the cycle, component and overall mass/energy/entropy/exergy balances, and the problem statement. The folder also includes selected Python calculation outputs only; the full Python lab report is not included.

### Selected Python calculation output

**State-point properties**

| State | Pressure (kPa) | Temperature (°C) | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) |
|---|---:|---:|---:|---:|
| 1 | 10 | 40.000 | 167.535 | 0.5724 |
| 2 | 8000 | 40.579 | 177.009 | 0.5770 |
| 2a | 8000 | 295.008 | 1765.826 | 3.9975 |
| 3 | 8000 | 480.000 | 3349.645 | 6.6613 |
| 4 | 10 | 45.806 | 2295.431 | 7.2445 |
| 4a | 10 | 45.806 | 706.615 | 2.2632 |

**Work and heat-transfer values**

| Quantity | Value (kW) |
|---|---:|
| Pump work input | 11.369 |
| Turbine work output | 1265.057 |
| Net work output | 1253.688 |
| Boiler heat input | 1900.584 |
| Condenser heat rejection | 646.895 |
| Recuperator heat transfer | 1906.579 |

**Overall cycle results**

| Quantity | Value |
|---|---:|
| Thermal efficiency | 65.9633% |
| Exergy efficiency | 109.1874% |
| Total entropy generation | −0.457744 kW/K |
| Recuperator entropy generation | −1.872944 kW/K |

The Python values above are reproduced from the submitted calculation output and have not been independently validated. In particular, exergy efficiency above 100% and negative total/recuperator entropy generation require technical verification.
