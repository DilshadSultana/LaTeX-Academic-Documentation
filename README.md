# LaTeX Academic Documentation

A curated collection of selected academic and engineering documents prepared using LaTeX and Overleaf. This repository demonstrates practical document preparation, mathematical typesetting, technical tables, equations, and the integration of figures into engineering reports.

These materials are coursework and academic exercises. They are **not presented as peer-reviewed publications or independently validated research**.

## Repository structure

```text
LaTeX-Academic-Documentation/
├── README.md
├── 01_Academic_Reports/
│   └── Project_01_Fire_Alarm_System/
├── 02_Engineering_Documents/
│   └── Project_02_Thermodynamic_Results/
├── 03_Mathematical_Typesetting/
│   └── Project_03_Recuperative_Rankine_Cycle/
├── 04_Templates/
├── LICENSE
└── .gitignore
```

## Projects

### 01 — Fire Alarm System Technical Report
An academic report draft describing an Arduino-based fire alarm concept integrating an MQ-2 smoke/gas sensor, a temperature sensor, a 16×2 LCD, a buzzer, and an LED. The source is retained as originally exported. The Introduction is empty and LaTeX commands are incorrectly placed inside a table, so the document requires repair before it can compile reliably.

### 02 — Thermodynamic Results and Graphs
A LaTeX results document containing state-point properties, work and heat-transfer tables, overall cycle results, and T–s/P–v diagrams for a recuperative Rankine-cycle analysis. The source references two image assets, `image 3.png` and `image 4.png`, from the original Overleaf export. Those image files are not yet included in this initial source-only upload; add them to this folder before compiling.

The source reports an exergy efficiency of 109.1874%, total entropy generation of −0.457744 kW/K, and recuperator entropy generation of −1.872944 kW/K. These values are reproduced as reported, **not endorsed as physically valid**; they require independent thermodynamic verification.

### 03 — Recuperative Rankine Cycle Mathematical Model
A LaTeX document presenting mass, energy, entropy, and exergy balance equations for the pump, evaporator, turbine, condenser, recuperator, and overall system. The source is preserved from the Overleaf export. It contains a duplicated document-ending command and requires a compile check.

## Skills represented

- LaTeX document structure and sectioning
- Mathematical typesetting and engineering notation
- Technical tables and tabular formatting
- Figure insertion, captions, and labels
- Scientific units, symbols, and equation formatting

## Source, figures, and attribution

The LaTeX source files are preserved from the supplied Overleaf exports. Some figures in the original thermodynamic project were obtained or adapted from external sources. Their provenance and reuse permissions have not yet been fully established. Before public redistribution, verify the original sources and licenses, and provide attribution where required or replace assets that cannot be shared.

No claim is made that externally sourced figures were created using LaTeX.

## Compilation

Open each project folder in Overleaf or compile its `main.tex` using a LaTeX distribution. The Fire Alarm report and Recuperative Rankine mathematical model currently contain source issues. The Thermodynamic Results document also needs its referenced image files restored.

## Scope and limitations

This repository documents selected learning and coursework artifacts and demonstrates LaTeX usage. Original calculations and technical claims have not been silently corrected. Known limitations are disclosed in the relevant project README files.
