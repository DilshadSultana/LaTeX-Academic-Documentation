# Thermodynamic Results

This document presents calculated state-point properties and cycle performance quantities in LaTeX tables. The source references a T-s diagram and a P-v diagram.

## Selected results

### State-point properties

| State | Pressure (kPa) | Temperature (°C) | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) |
|---|---:|---:|---:|---:|
| 1 | 10 | 40.000 | 167.535 | 0.5724 |
| 2 | 8000 | 40.579 | 177.009 | 0.5770 |
| 2a | 8000 | 295.008 | 1765.826 | 3.9975 |
| 3 | 8000 | 480.000 | 3349.645 | 6.6613 |
| 4 | 10 | 45.806 | 2295.431 | 7.2445 |
| 4a | 10 | 45.806 | 706.615 | 2.2632 |

### Work and heat transfer

| Quantity | Value (kW) |
|---|---:|
| Pump work input | 11.369 |
| Turbine work output | 1265.057 |
| Net work output | 1253.688 |
| Boiler heat input | 1900.584 |
| Condenser heat rejection | 646.895 |
| Recuperator heat transfer | 1906.579 |

### Overall cycle results

| Quantity | Value |
|---|---:|
| Thermal efficiency | 65.9633% |
| Exergy efficiency | 109.1874% |
| Total entropy generation | −0.457744 kW/K |
| Recuperator entropy generation | −1.872944 kW/K |

**Technical note:** These values are transcribed from the existing calculation document and have not been independently checked. Exergy efficiency above 100% and negative entropy generation are thermodynamic warning signs; do not present them as validated performance.

## Source and output files

- [LaTeX source](main.tex)
- The source references image 3.png (T-s diagram) and image 4.png (P-v diagram), but those image files are not currently in the repository.
- The compiled PDF is not currently included.
