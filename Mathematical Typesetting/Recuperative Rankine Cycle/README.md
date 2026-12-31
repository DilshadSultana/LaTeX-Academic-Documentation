# Recuperative Rankine Cycle

LaTeX coursework document describing a recuperative Rankine cycle and setting out its component and overall mass, energy, entropy, and exergy balances. The problem statement specifies water as the working fluid; the earlier Organic Rankine Cycle wording was incorrect and has been removed from the source.

## Selected Python calculation output

The following values are transcribed from the submitted calculation report. The full Python lab report is intentionally not included.

### State-point properties

| State | Pressure (kPa) | Temperature (°C) | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) |
|---|---:|---:|---:|---:|
| 1 | 10 | 40.000 | 167.535 | 0.5724 |
| 2 | 8000 | 40.579 | 177.009 | 0.5770 |
| 2a | 8000 | 295.008 | 1765.826 | 3.9975 |
| 3 | 8000 | 480.000 | 3349.645 | 6.6613 |
| 4 | 10 | 45.806 | 2295.431 | 7.2445 |
| 4a | 10 | 45.806 | 706.615 | 2.2632 |

### Cycle performance

| Quantity | Value |
|---|---:|
| Pump work input | 11.369 kW |
| Turbine work output | 1265.057 kW |
| Net work output | 1253.688 kW |
| Boiler heat input | 1900.584 kW |
| Condenser heat rejection | 646.895 kW |
| Recuperator heat transfer | 1906.579 kW |
| Thermal efficiency | 65.9633% |

**Verification required:** The source report also gives an exergy efficiency of 109.1874%, total entropy generation of −0.457744 kW/K, and recuperator entropy generation of −1.872944 kW/K. These are reproduced as reported, not validated. The exergy and entropy balances should be checked before these values are used as engineering conclusions.

## Files

- [LaTeX source](main.tex)
- The complete Python lab report is deliberately excluded.
- The compiled LaTeX PDF and standalone plot/result image files are not currently included.
