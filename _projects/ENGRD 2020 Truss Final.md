---
layout: project
title: "ENGRD 2020 Truss Final"
permalink: /projects/truss-final/
---
## Executive Summary and Design Objectives

The objective of this project was to design a lightweight pedestrian bridge spanning a 12 m gorge in Ithaca while minimizing the total structural weight. The bridge must support a uniformly distributed pedestrian load of 30 kN while maintaining a minimum factor of safety of 2.0 and a maximum vertical deflection of 25 mm.

A Warren truss configuration was selected due to its relatively simple geometry, symmetric arrangement, and efficient distribution of axial forces. The design uses isosceles triangles instead of the traditional equilateral triangles to accommodate the selected dimensions and simplify geometric calculations.

## Design Requirements

| Parameter | Design Specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0-3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

## Proposed Truss Geometry

The proposed bridge consists of two identical longitudinal Warren trusses spaced 2 m apart. Each truss has a span of 12 m and a height of 2.5 m, with four equally spaced panels measuring 3 m each.

The bottom joints A through E are spaced 3 m apart, while the upper joints F through I are centered above each respective panel. A height of 2.5 m was selected for ease of calculation while remaining within the specified height range. This results in isosceles triangles with diagonal members measuring approximately 2.9155 m and horizontal members measuring 3 m.

The triangular configuration maintains rigidity and allows members to carry purely axial forces under the idealized pin-jointed loading assumptions. The symmetry of the structure also simplifies the member-force analysis.

| Geometric Property | Value |
|---|---|
| Horizontal member length | 3 m |
| Diagonal member length | 2.9155 m |
| Diagonal angle | 59.04° |
| Number of horizontal members per truss | 7 |
| Number of diagonal members per truss | 8 |
| Total members per truss | 15 |
| Total joints per truss | 9 |

## Dimensioned Engineering Drawings

<img width="1612" height="954" alt="image" src="https://github.com/user-attachments/assets/98d8d399-24ef-4d9c-888d-71433f1a2172" />

## Free-Body Diagram and Loading Analysis

The uniformly distributed pedestrian load of 30 kN is transferred symmetrically between the two longitudinal trusses. Consequently, each truss supports a total pedestrian load of 15 kN, equivalent to a distributed load of 1.25 kN/m.

The distributed load was converted into equivalent concentrated forces acting at the bottom joints. Interior joints support a tributary length of 3 m, while the two end joints support a tributary length of 1.5 m each.

The self-weight of the aluminum truss members was also incorporated by distributing half of each member's weight to each of its endpoints.

<img width="4004" height="1652" alt="image" src="https://github.com/user-attachments/assets/bb3159a9-3a8a-47d9-be5c-145adcf53067" />

### Equivalent Joint Loads

| Joints | Pedestrian Load (kN) | Self-Weight (kN) | Total Downward Load per Joint (kN) |
|---|---:|---:|---:|
| A, E | 1.875 | 0.0536 | 1.9286 |
| B, C, D | 3.750 | 0.1072 | 3.8572 |
| F, I | 0 | 0.0800 | 0.0800 |
| G, H | 0 | 0.1072 | 0.1072 |



The total downward load acting on each longitudinal truss, including member self-weight, is approximately 15.803 kN.

### Support Reactions

Due to the symmetric geometry and loading conditions, the vertical support reactions are equal. Since there are no externally applied horizontal loads, the horizontal reaction at A is zero.
<img width="5316" height="2044" alt="image" src="https://github.com/user-attachments/assets/a3eae000-bfd0-464b-accf-0eaae6df934d" />

Reaction Forces:
<img width="1428" height="446" alt="image" src="https://github.com/user-attachments/assets/4abb224f-ca4d-43b7-a00f-63041aba739c" />


| Support Reaction | Magnitude |
|---|---:|
| Ax | 0 kN |
| Ay | 7.9015 kN |
| Ey | 7.9015 kN |

## Member-Force Analysis

The method of joints was used to determine the internal axial forces acting within each truss member. Since the structure is in static equilibrium, the summation of forces in both the horizontal and vertical directions must equal zero.

All unknown member forces were initially assumed to act in tension. Positive results indicate tension, while negative results indicate compression.

The analysis began at joint A and proceeded through joints F, B, and G. Due to the symmetry of the geometry and applied loading, corresponding members on the opposite half of the truss experience equal axial forces.

<img width="1732" height="2296" alt="image" src="https://github.com/user-attachments/assets/f608cd6d-671b-4c53-9113-d3e5f6e89883" />

<img width="864" height="238" alt="image" src="https://github.com/user-attachments/assets/fd8bc519-cbf0-42e8-909b-90f5b7711e2a" />

### Member-Force Results

| Members | Axial Force per Member (kN) | Classification |
|---|---:|---|
| AB, DE | 3.584 | Tension |
| BC, CD | 8.341 | Tension |
| FG, HI | 7.120 | Compression |
| GH | 9.498 | Compression |
| AF, IE | 6.966 | Compression |
| FB, DI | 6.872 | Tension |
| BG, HD | 2.374 | Compression |
| GC, CH | 2.249 | Tension |

The maximum tensile force occurs in members BC and CD, with a magnitude of 8.341 kN. The maximum compressive force occurs in member GH, with a magnitude of 9.498 kN. These members were subsequently evaluated to determine whether the selected material and cross section satisfy the required factor of safety.

## Material and Cross-Section Selection

### Material Selection

6061-T6 aluminum was selected due to its low density, favorable strength-to-weight ratio, and corrosion resistance. These properties make it a suitable candidate for minimizing the structural weight of an outdoor pedestrian bridge while maintaining sufficient strength.

| Material Property | Value |
|---|---:|
| Material | 6061-T6 Aluminum |
| Density | 2700 kg/m³ |
| Yield strength | 240 MPa |
| Young's modulus | 69 GPa |
| Required factor of safety | 2.0 |

[Material Property Reference](https://www.trueprecisionmachining.com/engineering/materials/aluminum-6061/)

### Cross-Section Selection

A hollow square cross section was selected to minimize material consumption while maintaining resistance to buckling. Distributing material farther from the centroid increases the second moment of area relative to a solid square of equal cross-sectional area.

Additionally, the flat surfaces of the square tubing facilitate connections between individual truss members.

| Cross-Section Property | Value |
|---|---:|
| Outer width | 60 mm |
| Outer height | 60 mm |
| Wall thickness | 3 mm |
| Inner width | 54 mm |
| Inner height | 54 mm |
| Cross-sectional area | 684 mm² |
| Second moment of area | 371,412 mm⁴ |

<img width="3944" height="1680" alt="image" src="https://github.com/user-attachments/assets/97064203-0a5d-40cf-a9a0-179683b93e26" />

## Stress Analysis

The maximum tensile and compressive stresses were calculated using the largest axial forces obtained from the member-force analysis. The calculated stresses were compared against the allowable stress of 120 MPa, determined using the material yield strength and the required factor of safety of 2.0.

<img width="1340" height="984" alt="image" src="https://github.com/user-attachments/assets/04172cb1-9239-4d27-a00c-daff1faf41f1" />

### Buckling Analysis

Since members under compression can buckle, member GH was analyzed because it experiences the greatest compressive force and has a length of 3 m. Assuming pinned connections and lateral restraint at both endpoints, the critical buckling load was calculated using the equation derived in Lecture 40.

<img width="1076" height="474" alt="image" src="https://github.com/user-attachments/assets/ef1536a3-294c-469a-9a3b-57b65dad5e10" />

### Factor of Safety Verification

| Failure Mode | Calculated Factor of Safety | Required Factor of Safety | Result |
|---|---:|---:|---|
| Tensile yielding | 19.69 | 2.0 | Pass |
| Compressive yielding | 17.28 | 2.0 | Pass |
| Buckling | 2.96 | 2.0 | Pass |

Buckling was identified as the governing failure mode, with a minimum calculated factor of safety of 2.96. Therefore, the selected aluminum hollow square cross section satisfies the minimum factor of safety requirement under the modeled conditions.

## Vertical Deflection Calculation

The unit-load method, also known as the virtual work method, was used to determine the vertical deflection at joint C, located at the midpoint of the bridge.

A hypothetical downward load of 1 kN was applied at joint C in a separate virtual loading case. Due to symmetry, the resulting vertical support reactions were 0.5 kN each. The method of joints was then used to determine the virtual member forces.

<img width="1268" height="966" alt="image" src="https://github.com/user-attachments/assets/fbc28664-33b3-46ec-a706-c0aba15efbc7" />
<img width="1366" height="694" alt="image" src="https://github.com/user-attachments/assets/2cb28f03-b6eb-4956-900f-328de8b3fa1d" />


### Virtual Work Analysis

The actual member forces were obtained from the previous member-force analysis, including pedestrian loading and member self-weight. Positive values represent tension, while negative values represent compression.

| Members | Quantity | Actual Force (kN) | Virtual Force Coefficient | Length (mm) | Total NnL (kN·mm) |
|---|---:|---:|---:|---:|---:|
| AB, DE | 2 | 3.584 | 0.300 | 3000 | 6450.76 |
| BC, CD | 2 | 8.341 | 0.900 | 3000 | 45041.21 |
| FG, HI | 2 | -7.120 | -0.600 | 3000 | 25630.24 |
| GH | 1 | -9.498 | -1.200 | 3000 | 34193.22 |
| AF, IE | 2 | -6.966 | -0.5831 | 2915.5 | 23682.93 |
| FB, DI | 2 | 6.872 | 0.5831 | 2915.5 | 23365.74 |
| BG, HD | 2 | -2.374 | -0.5831 | 2915.5 | 8071.87 |
| GC, CH | 2 | 2.249 | 0.5831 | 2915.5 | 7646.93 |
| Total | 15 | | | | 174082.90 |

Unrounded member forces were retained for the calculations.

<img width="1370" height="932" alt="image" src="https://github.com/user-attachments/assets/8090b662-7408-4ced-b982-31e97eb8f0d0" />


The calculated maximum vertical deflection at joint C is 3.69 mm, which is below the maximum allowable vertical deflection of 25 mm. Therefore, the proposed truss satisfies the specified deflection requirement.

## Total Structural Mass Calculation
The total mass of the two longitudinal trusses was calculated using the density of 6061-T6 aluminum, the cross-sectional area, and the combined length of all truss members.

Each truss consists of seven horizontal members and eight diagonal members.
<img width="1144" height="404" alt="image" src="https://github.com/user-attachments/assets/dfc8e655-9f01-42e8-bb5e-9dcb41194208" />

The combined mass of both longitudinal trusses is approximately 163.7 kg, excluding the decking, transverse crossbeams, and connection hardware.

## Design Comparison

A solid aluminum square member with the same outer dimensions would have a cross-sectional area of 3,600 mm². The selected hollow square member has a cross-sectional area of 684 mm², reducing member mass by 81% while satisfying the calculated strength, buckling, and deflection requirements.
## Final Engineering Recommendations
The proposed Warren truss design satisfies the specified strength and deflection requirements under the assumed loading conditions. The two longitudinal trusses have a combined mass of approximately 163.7 kg, a minimum calculated factor of safety of 2.96, and a maximum vertical deflection of 3.69 mm. Hollow aluminum members were selected to reduce structural weight while maintaining sufficient resistance to buckling. Further design considerations would include connection design, lateral stability, and the additional weight of the bridge decking and transverse members.
git status




