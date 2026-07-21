# Cantilever Bracket FEA Validation

Static structural validation of a 6061-T6 aluminum cantilever benchmark in ANSYS Mechanical Student 2025 R2, cross-checked with Fusion 360 Simulation and Euler-Bernoulli beam theory.

![ANSYS equivalent stress contour](results/ansys-equivalent-stress.png)

## Why this study

The goal was to verify that a simple finite-element model produces the expected cantilever response before treating its stress and deflection outputs as design evidence. The model is an engineering benchmark, not a claim about a fabricated production part.

## Model setup

| Item | Value |
| --- | --- |
| Material | 6061-T6 aluminum |
| Young's modulus | 68.9 GPa |
| Poisson's ratio | 0.33 |
| Density | 2700 kg/m^3 |
| Length | 170.053 mm |
| Height | 29.388 mm |
| Thickness | 6.35 mm |
| Constraint | One 186.61 mm^2 end face fixed |
| Load | 444.82 N downward force on the free-end vertical edge |

## Validation method

For the rectangular cross section, the analytical comparison uses:

```text
I = b*h^3/12
sigma_max = P*L*(h/2)/I
delta_tip = P*L^3/(3*E*I)
```

The comparison uses the maximum stress and free-end displacement from each solver.

## Results

| Metric | ANSYS Mechanical | Fusion 360 | Euler-Bernoulli |
| --- | ---: | ---: | ---: |
| Maximum displacement | 0.822 mm | 0.796 mm | 0.788 mm |
| Maximum von Mises stress | 85.94 MPa | 80.13 MPa | 82.76 MPa |

- ANSYS differs from beam theory by 3.8% for maximum stress and 4.4% for tip displacement.
- Using a 276 MPa yield-strength reference for 6061-T6, the ANSYS peak stress gives a 3.21 yield safety factor.
- Peak stress occurs at the fixed end and maximum displacement at the free end, matching the expected cantilever response.

![ANSYS total deformation contour](results/ansys-total-deformation.png)

## Repository contents

- `ansys-workbench/`: editable ANSYS Workbench project and associated project files.
- `results/`: exported ANSYS equivalent stress and total deformation contours.

## Tools

ANSYS Mechanical Student 2025 R2, Fusion 360 Static Stress, Euler-Bernoulli beam theory.
