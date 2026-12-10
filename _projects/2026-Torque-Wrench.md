---
title: "MAE 3270 – Torque Wrench Design"
---

<style>
.tw {
    max-width: 1080px;
    margin: auto;
    line-height: 1.75;
}
.tw h2 {
    color: #31536c;
    border-bottom: 2px solid #b9cbd5;
    padding-bottom: 8px;
    margin-top: 38px;
}
.tw h3 {
    color: #31536c;
}
.tw table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
}
.tw th {
    background: #29465c;
    color: white;
    text-align: left;
}
.tw td, .tw th {
    padding: 12px;
    border-bottom: 1px solid #d2d9df;
}
.tw tr:nth-child(even) {
    background: rgba(120,145,165,.09);
}
.tw figure {
    margin: 24px 0;
    text-align: center;
}
.tw img {
    max-width: 100%;
    border-radius: 6px;
}
.tw figcaption {
    font-size: 0.9em;
    margin-top: 8px;
}
.tw .eq {
    padding: 18px;
    border-left: 4px solid #31536c;
    background: rgba(120,145,165,.09);
    text-align: center;
    margin: 18px 0;
}
.tw .metrics {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
}
.tw .metrics div {
    flex: 1;
    min-width: 150px;
    padding: 18px;
    border: 1px solid #b9cbd5;
    border-radius: 8px;
}
.tw .metrics strong {
    font-size: 1.6em;
    display: block;
}
</style>

<div class="tw" markdown="1">

# Torque Wrench Design and Material Selection

**Jawad Mohamed | MAE 3270 | Cornell University | Fall 2026**

## 1. Project Overview

The objective of this project was to design and analyze a non-ratcheting, horizontally indicating torque wrench with a 3/8-inch square drive rated for 600 in-lbf of torque.

The primary objective was to increase the deflection of the wrench handle to improve measurement sensitivity while maintaining sufficient resistance to yielding, fracture, and fatigue.

This project integrates analytical calculations, material selection through Ansys Granta EduPack, MATLAB-based design calculations, CAD modeling in Autodesk Fusion 360, and finite element analysis in ANSYS. Economic and environmental considerations were also evaluated throughout the design process.

<div class="metrics">
<div>
<strong>600 in-lbf</strong>
Rated Torque
</div>
<div>
<strong>1.1986 in</strong>
Redesigned FEM Deflection
</div>
<div>
<strong>157%</strong>
Increase in Deflection
</div>
</div>

## 2. Design Requirements

| Design Parameter | Requirement |
|---|---:|
| Rated torque | 600 in-lbf |
| Square drive size | 3/8 in |
| Minimum deflection | 1.00 in |
| Static safety factor | 2.0 |
| Fracture safety factor | 2.0 |
| Assumed crack length | 0.040 in |
| Fatigue safety factor | 1.5 |
| Fatigue life | 100,000 cycles |
| Loading condition | Fully reversed |

The design must balance flexibility and structural strength. Increasing handle flexibility improves measurement sensitivity, but excessive stress can compromise the reliability of the wrench.

## 3. Original Design Analysis

### Original Geometry and Material

The original torque wrench was evaluated using M42 steel and a rectangular handle cross section.

| Parameter | Value |
|---|---:|
| Effective handle length | 16.00 in |
| Handle width | 0.450 in |
| Handle thickness | 0.500 in |
| Applied torque | 600 in-lbf |

### Analytical Calculations

The torque wrench was initially modeled as a cantilever beam subjected to a transverse force at the end of the handle.

The applied force is determined from the relationship between torque and moment arm.

<div class="eq">
F = T/L<br>
F = 600/16<br>
<strong>F = 37.5 lbf</strong>
</div>

The rectangular cross-sectional moment of inertia is calculated using:

<div class="eq">
I = bh³/12
</div>

The maximum nominal bending stress is determined from:

<div class="eq">
σ = Mc/I<br>
σ = 6T/(bh²)<br>
<strong>σ = 35.56 ksi</strong>
</div>

The theoretical handle deflection is calculated using Euler-Bernoulli beam theory:

<div class="eq">
δ = FL³/(3EI)<br>
<strong>δ ≈ 0.421 in</strong>
</div>

The analytical results indicate that the original design does not provide sufficient deflection to satisfy the minimum one-inch requirement.

### Original Finite Element Analysis

The original geometry was analyzed in ANSYS Mechanical to evaluate the stress distribution and total deformation.

<figure>
<img src="{{ site.baseurl }}/assets/images/Orginal_Deformation_TorqueWrench.png" alt="Original torque wrench deformation">
<figcaption>Figure 1. Total deformation of the original torque wrench.</figcaption>
</figure>

The maximum deformation obtained from ANSYS was 0.46647 inches, which is below the required minimum deflection.

<figure>
<img src="{{ site.baseurl }}/assets/images/Original_NormalStress_TorqueWrench.png" alt="Original torque wrench normal stress">
<figcaption>Figure 2. Z-direction normal stress distribution of the original torque wrench.</figcaption>
</figure>

The maximum tensile normal stress was 67.10 ksi, while the maximum compressive normal stress was approximately -66.70 ksi. A stress probe positioned along the handle reported a normal stress of 34.70 ksi.

## 4. Comparison of Analytical and FEM Results

| Result | Analytical | ANSYS | Difference |
|---|---:|---:|---:|
| Nominal bending stress / probe | 35.56 ksi | 34.70 ksi | -2.42% |
| Maximum normal stress | 35.56 ksi | 67.10 ksi | +88.70% |
| Maximum deformation | 0.421 in | 0.46647 in | +10.80% |

The analytical bending stress closely agrees with the stress probe obtained from ANSYS. However, the maximum FEM stress is significantly greater than the analytical prediction.

This difference can be attributed to the simplified assumptions associated with beam theory. The analytical model assumes a uniform cross section and idealized loading conditions, whereas the FEM model captures the three-dimensional geometry and localized stress concentrations associated with the square drive.

The difference in deformation may also be influenced by the representation of the boundary conditions and local compliance near the square drive.

Both methods demonstrate that the original wrench does not satisfy the minimum deflection requirement. Therefore, a redesign was necessary.

## 5. Improved Design and Material Selection

### Material Selection

Ansys Granta EduPack was used to evaluate alternative materials based on their mechanical properties, fatigue resistance, fracture toughness, density, and economic considerations.

AISI 4340 alloy steel was selected for the redesigned torque wrench because of its combination of strength, toughness, and relatively low raw material cost.

| Material Property | AISI 4340 Steel |
|---|---:|
| Young's modulus | 30.9 Mpsi |
| Poisson's ratio | 0.29 |
| Yield strength | 140 ksi |
| Ultimate tensile strength | 152 ksi |
| Fracture toughness | 33.7 ksi√in |
| Fatigue strength at 100,000 cycles | 75 ksi |
| Density | 0.285 lb/in³ |
| Material cost | $0.889/lb |

The selected material provides a favorable combination of mechanical properties for the intended application. However, the material properties depend on the specific heat treatment and condition of the selected alloy.

### Geometry Optimization

The redesigned wrench increases the overall handle length while slightly reducing its width. This increases the bending compliance of the handle without requiring a substantial reduction in its cross-sectional dimensions.

| Parameter | Redesigned Geometry |
|---|---:|
| Overall length | 26.000 in |
| Effective moment arm | 25.000 in (assumed) |
| Handle width | 0.440 in |
| Handle thickness | 0.500 in |
| Square drive | 0.375 in |
| Applied force | 24 lbf |

Increasing the handle length was selected as the primary method of improving deflection because beam deflection is strongly dependent on the effective length.

### Final CAD Geometry

<figure>
<img src="{{ site.baseurl }}/assets/images/NewTorqueWrench.png" alt="Redesigned torque wrench length">
<figcaption>Figure 3. Illustrative CAD view showing the redesigned overall handle length of 26 inches.</figcaption>
</figure>

<figure>
<img src="{{ site.baseurl }}/assets/images/New_TorqueWrench_2.png" alt="Redesigned torque wrench width">
<figcaption>Figure 4. Redesigned handle width of 0.440 inches.</figcaption>
</figure>

<figure>
<img src="{{ site.baseurl }}/assets/images/New_TorqueWrench_3.png" alt="Redesigned torque wrench thickness">
<figcaption>Figure 5. Redesigned handle thickness of 0.500 inches.</figcaption>
</figure>

The rectangular geometry was retained to simplify manufacturing and provide a predictable bending response.

## 6. Analytical Verification of the Redesigned Wrench

### Applied Force

The applied force used in ANSYS was 24 lbf. Assuming the intended rated torque of 600 in-lbf, the effective moment arm is calculated as:

<div class="eq">
L = T/F<br>
L = 600/24<br>
<strong>L = 25.00 in</strong>
</div>

The effective moment arm should be confirmed against the actual distance between the square drive and the applied force.

### Area Moment of Inertia

For horizontal bending, the 0.440-inch dimension is treated as the bending depth.

<div class="eq">
I = 0.500(0.440)³/12<br>
<strong>I = 0.0035493 in⁴</strong>
</div>

### Maximum Nominal Bending Stress

<div class="eq">
σ = 6T/(bh²)<br>
σ = 6(600)/(0.500 × 0.440²)<br>
<strong>σ = 37.19 ksi</strong>
</div>

### Maximum Analytical Deflection

<div class="eq">
δ = FL³/(3EI)<br>
δ = 24(25³)/(3 × 30.9 × 10⁶ × 0.0035493)<br>
<strong>δ = 1.140 in</strong>
</div>

The analytical deflection exceeds the minimum requirement of one inch.

### Static Failure Analysis

The nominal static safety factor is calculated using the yield strength of the selected material.

<div class="eq">
N<sub>y</sub> = S<sub>y</sub>/σ<br>
N<sub>y</sub> = 140/37.19<br>
<strong>N<sub>y</sub> = 3.76</strong>
</div>

### Fracture Analysis

An assumed edge crack length of 0.040 inches was used to estimate the stress intensity factor.

<div class="eq">
K<sub>I</sub> = Yσ√(πa)<br>
K<sub>I</sub> = 1.12(37.19)√(π × 0.040)<br>
<strong>K<sub>I</sub> = 14.77 ksi√in</strong>
</div>

The nominal fracture safety factor is:

<div class="eq">
N<sub>f</sub> = K<sub>IC</sub>/K<sub>I</sub><br>
N<sub>f</sub> = 33.7/14.77<br>
<strong>N<sub>f</sub> = 2.28</strong>
</div>

The geometry correction factor of 1.12 is an approximate edge-crack correction. A more detailed fracture analysis would require a geometry-specific correction factor.

### Fatigue Analysis

For fully reversed loading, the nominal alternating stress is assumed to equal the calculated bending stress.

<div class="eq">
N<sub>fatigue</sub> = S<sub>fatigue</sub>/σ<sub>a</sub><br>
N<sub>fatigue</sub> = 75/37.19<br>
<strong>N<sub>fatigue</sub> = 2.02</strong>
</div>

### Analytical Design Summary

| Design Requirement | Required | Calculated | Status |
|---|---:|---:|---|
| Minimum deflection | 1.00 in | 1.140 in | Pass |
| Static safety factor | 2.00 | 3.76 | Pass |
| Fracture safety factor | 2.00 | 2.28 | Approximate pass |
| Fatigue safety factor | 1.50 | 2.02 | Pass |

The nominal analytical calculations indicate that the redesigned handle satisfies the primary design requirements under the stated assumptions. However, these calculations do not account for the localized stress concentrations at the square drive.

## 7. Redesigned Finite Element Analysis

### Boundary Conditions

The redesigned CAD geometry was imported into ANSYS Mechanical for static structural analysis.

A displacement constraint was applied at the square drive, and a transverse force of 24 lbf was applied at the opposite end of the handle.

<figure>
<img src="{{ site.baseurl }}/assets/images/New_Torque_Wrench_Force.png" alt="Redesigned torque wrench boundary conditions">
<figcaption>Figure 6. Applied force and displacement constraint for the redesigned torque wrench.</figcaption>
</figure>

### Normal Stress Distribution

<figure>
<img src="{{ site.baseurl }}/assets/images/ANSYS%20Normal%20Stress%20Beam%20Analysis.png" alt="Redesigned normal stress">
<figcaption>Figure 7. Z-direction normal stress distribution and stress probe near the square drive.</figcaption>
</figure>

The maximum tensile normal stress obtained from ANSYS was 106.78 ksi, while the minimum normal stress was -103.02 ksi.

The selected stress probe reported a normal stress of 36.271 ksi, which is approximately 2.47% lower than the analytical nominal bending stress of 37.19 ksi.

The agreement between these values supports the use of beam theory for preliminary handle sizing. However, localized stresses near the square drive are significantly greater than the nominal bending stress.

### Total Deformation

<figure>
<img src="{{ site.baseurl }}/assets/images/Ansys%20Total%20Deformation%20Beam%20Analysis.png" alt="Redesigned torque wrench total deformation">
<figcaption>Figure 8. Total deformation of the redesigned torque wrench.</figcaption>
</figure>

The maximum deformation obtained from ANSYS was 1.1986 inches. The maximum displacement occurred at the free end of the handle.

This exceeds the minimum deflection requirement of one inch and represents a substantial increase compared with the original geometry.

<div class="eq">
Percentage increase = [(1.1986 - 0.46647)/0.46647] × 100<br>
<strong>Increase in deformation = 156.95%</strong>
</div>

### Equivalent Stress Distribution

<figure>
<img src="{{ site.baseurl }}/assets/images/ANSYS%20Equivalent%20Stress%20Beam%20Analysis.png" alt="Redesigned equivalent stress">
<figcaption>Figure 9. Equivalent von Mises stress concentration near the square drive.</figcaption>
</figure>

The maximum equivalent stress was 176.73 ksi and occurred near the connection between the square drive and the handle.

The allowable equivalent stress for a static safety factor of two is:

<div class="eq">
σ<sub>allowable</sub> = 140/2<br>
<strong>σ<sub>allowable</sub> = 70 ksi</strong>
</div>

Although the nominal handle stress satisfies the analytical safety factor requirement, the localized equivalent stress exceeds the allowable stress.

Further investigation of the connection geometry, boundary conditions, and mesh convergence is necessary before the localized structural integrity can be verified.

### Analytical and FEM Comparison

| Result | Analytical | ANSYS |
|---|---:|---:|
| Nominal bending stress / probe | 37.19 ksi | 36.271 ksi |
| Maximum deformation | 1.140 in | 1.1986 in |
| Maximum tensile normal stress | — | 106.78 ksi |
| Minimum normal stress | — | -103.02 ksi |
| Maximum equivalent stress | — | 176.73 ksi |

The FEM deformation is approximately 5.14% greater than the analytical prediction. This relatively close agreement demonstrates that the analytical model provides a useful approximation of the global bending response.

## 8. Fillet Design Investigation

To investigate whether the localized stress concentration could be reduced, a 0.020-inch fillet was introduced near the connection between the square drive and the handle.

The objective of introducing the fillet was to create a smoother geometric transition and potentially improve the local stress distribution.

<figure>
<img src="{{ site.baseurl }}/assets/images/Ansys%20Stress%20Analysis%20with%20Joint%20Hotspot.png" alt="Filleted torque wrench normal stress">
<figcaption>Figure 10. Normal stress distribution of the filleted design.</figcaption>
</figure>

<figure>
<img src="{{ site.baseurl }}/assets/images/Equivalent%20Stress%20Analysis%20of%20Beam%20Joint.png" alt="Filleted torque wrench equivalent stress">
<figcaption>Figure 11. Equivalent stress distribution of the filleted design.</figcaption>
</figure>

### Evaluation of the Filleted Geometry

| Performance Parameter | Redesigned Wrench | Filleted Wrench |
|---|---:|---:|
| Peak tensile normal stress | 106.78 ksi | 145.96 ksi |
| Peak compressive normal stress | -103.02 ksi | -150.93 ksi |
| Peak von Mises stress | 176.73 ksi | 180.69 ksi |
| Maximum handle deflection | 1.1986 in | Not evaluated |

Although the addition of a 0.020-inch fillet was intended to improve the stress distribution near the square drive, the simulation produced higher peak stresses than the redesigned geometry without the fillet.

These results highlight the sensitivity of localized stresses to geometric transitions, mesh resolution, and the modeling of constraints. Additional mesh refinement would be necessary to determine the effectiveness of the fillet.

I selected the redesigned wrench without the fillet as my final proposed geometry because it achieved the desired handle deflection while exhibiting lower peak stresses than the filleted alternative.

If I were to continue developing this wrench, I would focus on reinforcing the region surrounding the square drive while preserving the flexibility of the remaining handle. This would potentially improve structural performance without sacrificing measurement sensitivity.

Although the redesigned wrench satisfies the deflection requirement and nominal analytical safety factors, further analysis is necessary to verify resistance to localized yielding, fracture, and fatigue.

## 9. Overall Design Performance

| Performance Parameter | Original Wrench | Final Redesigned Wrench |
|---|---:|---:|
| Effective handle length | 16.00 in | 25.00 in (assumed) |
| Material | M42 steel | AISI 4340 steel |
| Maximum FEM deformation | 0.46647 in | 1.1986 in |
| Nominal FEM stress probe | 34.70 ksi | 36.271 ksi |
| Maximum FEM normal stress | 67.10 ksi | 106.78 ksi |
| Minimum deflection requirement | Not satisfied | Satisfied |

The redesigned torque wrench provides a substantial increase in deflection while maintaining a similar nominal handle bending stress.

The increased deflection improves the theoretical measurement sensitivity of the torque wrench.

<div class="eq">
Sensitivity = δ/T<br>
Sensitivity = 1.1986/600<br>
<strong>Sensitivity = 0.001998 in/(in-lbf)</strong>
</div>

This sensitivity is based on the modeled response at the rated torque and assumes approximately linear elastic behavior.

## 10. Economic and Environmental Considerations

### Material Cost and Weight

The volume of the redesigned rectangular handle was estimated using its overall dimensions.

<div class="eq">
V = Lbh<br>
V = 26 × 0.440 × 0.500<br>
<strong>V = 5.72 in³</strong>
</div>

Using the selected material density:

<div class="eq">
Weight = 5.72 × 0.285<br>
<strong>Estimated handle weight = 1.63 lb</strong>
</div>

The estimated raw material cost is:

<div class="eq">
Material cost = 1.6302 × 0.889<br>
<strong>Estimated material cost = $1.45</strong>
</div>

The redesigned wrench provides an estimated reduction in raw material cost compared with the original material selection.

These calculations represent the rectangular handle only and do not include the additional volume of the square drive, machining waste, heat treatment, labor, or finishing costs.

### Manufacturing Considerations

AISI 4340 steel can be manufactured using conventional machining processes. Retaining a rectangular handle geometry simplifies the manufacturing process and reduces the complexity associated with producing the wrench.

The square drive and its transition into the handle would require additional attention to dimensional tolerances and surface finish because of the localized stresses observed in the FEM analysis.

### Environmental Considerations

Steel is recyclable, allowing the material to be recovered and reused at the end of the product's service life.

Improving the durability of the wrench could also reduce the need for replacement and minimize long-term material consumption. Appropriate corrosion protection and maintenance would be necessary to extend the useful life of the product.

The environmental impact would also depend on the manufacturing process, heat treatment, material sourcing, and energy consumption.

## 11. Reflection

### Additional Design Considerations

If this torque wrench were developed into a commercial product, I would investigate ergonomics, calibration accuracy, manufacturing tolerances, corrosion resistance, surface finish, and long-term reliability.

The increased handle length improves sensitivity but may also affect the usability of the wrench in confined spaces. Therefore, the final design would require a balance between mechanical performance and practical usability.

### Additional Knowledge and Skills

To further develop this design, I would need to improve my understanding of nonlinear finite element analysis, mesh convergence, fatigue testing, fracture mechanics, and the effects of heat treatment on material properties.

Additional knowledge of manufacturing processes and torque calibration would also be beneficial in developing a functional prototype.

### Acquiring Additional Engineering Knowledge

I would obtain additional knowledge by consulting engineering handbooks, technical literature, material suppliers, experienced engineers, and machinists.

Physical prototype testing would also provide an independent method of evaluating the accuracy of the analytical and numerical models.

### Lifelong Learning

This project demonstrated the importance of combining theoretical knowledge with practical engineering tools.

Although analytical calculations provide an efficient method of developing an initial design, finite element analysis can identify localized effects that are not captured by simplified models.

Throughout my engineering career, I intend to continue developing my technical knowledge through hands-on design experience, collaboration, technical research, and feedback obtained from physical testing.

## 12. Conclusion

The torque wrench was redesigned through a combination of analytical calculations, material selection, CAD modeling, and finite element analysis.

By increasing the handle length and modifying the cross-sectional geometry, the maximum FEM deformation increased from 0.46647 inches to 1.1986 inches, representing an improvement of approximately 157%.

The nominal analytical calculations indicate that the redesigned handle satisfies the deflection, static safety factor, fracture safety factor, and fatigue safety factor requirements under the stated assumptions.

However, localized stress concentrations identified near the square drive require further investigation before the design can be considered fully validated.

Overall, this project demonstrated the importance of combining analytical and numerical methods to evaluate engineering designs and identify opportunities for future improvement.

## References

1. Cornell University, MAE 3270, Fall 2026, Final Design Project Instructions.
2. Ansys Granta EduPack, M42 Steel and AISI 4340 Alloy Steel Material Records.
3. Autodesk Fusion 360, Torque Wrench CAD Models.
4. Ansys Mechanical 2026 R1, Static Structural Analysis.
5. MAE 3270 Course Notes, Beam Bending, Fracture Mechanics, and Fatigue Analysis.

</div>
