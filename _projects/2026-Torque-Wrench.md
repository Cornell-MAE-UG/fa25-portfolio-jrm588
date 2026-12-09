---
title: "MAE 3270 - Torque Wrench Design"
---

# Torque Wrench Design and Material Selection

**Jawad Mohamed | MAE 3270 | Fall 2026**

## Project Overview

The objective of this project was to design and analyze a
non-ratcheting, horizontally indicating torque wrench with
a 3/8-inch square drive rated for 600 in-lbf of torque.

The primary design objective is to maximize the deflection
of the wrench handle to improve measurement sensitivity
while maintaining sufficient resistance to static failure,
fracture, and fatigue.

The project integrates analytical calculations, material
selection, MATLAB, CAD modeling in Autodesk Fusion, and
finite element analysis in ANSYS. Economic and environmental
considerations, including material cost, weight, machinability,
recyclability, and corrosion resistance, are also evaluated.

## Design Requirements

| Design Parameter | Requirement |
|---|---|
| Rated torque | 600 in-lbf |
| Drive size | 3/8 in |
| Minimum deflection | 1.00 in |
| Strength safety factor | ≥ 2.0 |
| Fracture safety factor | ≥ 2.0 |
| Fatigue safety factor | ≥ 1.5 |
| Fatigue life | 100,000 cycles |
| Loading ratio | R = -1 |
| Assumed crack depth | 0.04 in |

# 1. Baseline Design

## 1.1 Material Properties and Geometry

The baseline torque wrench uses M42 steel with a rectangular
handle cross section. The analytical model assumes that the
handle behaves as a cantilever beam subjected to a lateral
force at the load point.

| Parameter | Value |
|---|---|
| Material | M42 Steel |
| Effective length | 16 in |
| Overall CAD length | 17 in |
| Handle width | 0.45 in |
| Handle thickness | 0.50 in |
| Young's modulus | 32,000,000 psi |
| Poisson's ratio | 0.29 |
| Ultimate tensile strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |
| Density | 0.29 lb/in³ |
| Material cost | $6/lb |

## 1.2 Baseline CAD Model

The baseline geometry was modeled in Autodesk Fusion
following the provided instructional video. The handle
width was adjusted to 0.45 inches to match the dimensions
specified in the assignment.

<!-- Insert baseline CAD image here -->

## 1.3 Analytical Calculations

### Applied Force

The applied lateral force was determined using the rated
torque and effective handle length.

F = T/L

F = 600/16 = **37.5 lbf**

### Area Moment of Inertia

For horizontal bending of the rectangular cross section:

I = bh³/12

I = 0.50(0.45)³/12

**I = 0.003797 in⁴**

### Maximum Normal Stress

The maximum nominal bending stress was calculated using:

σ = Mc/I

σ = 600(0.45/2)/0.003797

**σ = 35.56 ksi**

### Load Point Deflection

Using the cantilever beam deflection equation:

δ = FL³/(3EI)

δ = 37.5(16)³/[3(32 × 10⁶)(0.003797)]

**δ = 0.421 in**

### Strength Safety Factor

Xo = 370/35.56

**Xo = 10.40**

### Fracture Safety Factor

An edge crack geometry factor of 1.12 was assumed,
consistent with the provided baseline calculation.

KI = 1.12(35.56)√(π × 0.04)

KI = 14.12 ksi√in

XK = 15/14.12

**XK = 1.06**

### Fatigue Safety Factor

Under fully reversed loading, the mean stress is zero.

XS = 150/35.56

**XS = 4.22**

### Estimated Weight and Material Cost

Using the simplified analytical handle geometry:

W = 0.29(16)(0.45)(0.50)

**Weight = 1.044 lb**

Cost = 1.044 × 6

**Material Cost = $6.26**

## 1.4 Baseline Analytical Results

| Parameter | Requirement | Result | Status |
|---|---|---|---|
| Maximum normal stress | -- | 35.56 ksi | -- |
| Deflection | ≥ 1.00 in | 0.421 in | Fail |
| Strength safety factor | ≥ 2.0 | 10.40 | Pass |
| Fracture safety factor | ≥ 2.0 | 1.06 | Fail |
| Fatigue safety factor | ≥ 1.5 | 4.22 | Pass |
| Estimated weight | -- | 1.044 lb | -- |
| Estimated material cost | -- | $6.26 | -- |

The analytical results indicate that the baseline design
satisfies the strength and fatigue requirements but fails
to meet the minimum deflection and fracture safety factor
requirements. Therefore, changes to the material and
geometry are necessary to improve the performance and
sensitivity of the torque wrench.

## 1.5 Baseline Finite Element Analysis

<!-- Insert ANSYS boundary conditions image -->

<!-- Insert ANSYS normal stress contour plot -->

<!-- Insert ANSYS deformation contour plot -->

## 1.6 Comparison of Analytical and FEM Results

| Parameter | Analytical | FEM | Percent Difference |
|---|---|---|---|
| Maximum normal stress | 35.56 ksi | Pending | Pending |
| Load point deflection | 0.421 in | Pending | Pending |

### Stress Comparison

Pending completion of baseline FEM analysis.

### Deflection Comparison

Pending completion of baseline FEM analysis.

# 2. Improved Design

## 2.1 Design Considerations

Based on the baseline analytical results, the primary
objectives of the improved design are to increase handle
deflection and improve fracture resistance.

Potential improvements include increasing the effective
handle length, modifying the rectangular cross section,
and selecting a material with greater fracture toughness.

Increasing the effective length increases the handle
deflection without increasing the nominal bending stress
under the same applied torque. Reducing the handle width
also increases deflection, although this increases bending
stress and must be evaluated against the required safety
factors.

Localized reinforcement and fillets near the square drive
will also be considered to reduce stress concentrations.

## 2.2 Material Selection

Pending Granta material evaluation.

## 2.3 Analytical Design Iterations

Pending MATLAB design iterations.

## 2.4 Improved CAD Model

<!-- Insert dimensioned improved CAD model -->

## 2.5 Improved Finite Element Analysis

<!-- Insert loads and boundary conditions -->

<!-- Insert maximum normal stress contour plot -->

<!-- Insert deformation contour plot -->

## 2.6 Final Design Verification

Pending final analytical and FEM results.

## 2.7 Economic and Environmental Considerations

Pending final material selection and geometry.

# 3. Reflection

To be completed following the final design analysis.

# References

- MAE 3270, Fall 2026, Last HW Design Project,
  Cornell University.
- MAE 3270, Torque Wrench CAD and FEM Instructional
  Materials, Cornell University.
