# Torque Wrench Design: MAE 3270 Design Project

**Olivia Polsky and Constance Argenson**, Cornell University, MAE 3270 Mechanics of Engineering Materials, Fall 2026

Design of a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated at 600 in-lbf. The design was sized by hand using beam bending, fracture mechanics and fatigue, then checked with a finite element model in ANSYS.

![CAD model of the final wrench design](images/cad-model.png)

## Design at a glance

| | |
| :- | :- |
| Material | AISI 6150 steel, oil quenched and tempered at 540 C |
| Handle length from drive center to load point, L | 21 in |
| Handle width (bending direction), h | 0.375 in |
| Handle thickness, b | 0.625 in |
| Drive | 3/8 in square, 0.5 in tall |
| Deflection at 600 in-lbf | 1.07 in by hand, 1.15 in in FEM (requirement: at least 1 in) |
| Weight | 1.43 lb |
| Material cost | about $0.86 |

### Requirements

- Deflection of at least 1 in at the load point at 600 in-lbf
- Safety factor of 2 against yield or brittle failure
- Safety factor of 2 against crack growth from a 0.04 in crack
- Fatigue safety factor of 1.5 for fully reversed T = ±600 in-lbf at 10^5 cycles
- Goals: low cost, good machinability, low weight, recyclable, corrosion resistant

---

## Part 1: Baseline design

The baseline is a provided design (M42 steel, L = 16 in, h = 0.45 in, b = 0.5 in, E = 32 Msi) used to learn the ANSYS workflow and to check the hand calculations. It does not meet the deflection or fracture requirements.

### Hand calculation

The handle is modeled as a cantilever with the load at the free end, so $F = T/L$.

$$F = \frac{M}{L} = \frac{600}{16} = 37.5\ \text{lbf}$$

$$I = \frac{b h^{3}}{12} = \frac{(0.5)(0.45)^{3}}{12} = 0.003797\ \text{in}^{4}$$

$$\sigma_{\max} = \frac{6M}{b h^{2}} = \frac{6(600)}{(0.5)(0.45)^{2}} = 35{,}556\ \text{psi} = 35.56\ \text{ksi}$$

$$\delta = \frac{F L^{3}}{3 E I} = \frac{(37.5)(16)^{3}}{3(32\times 10^{6})(0.003797)} = 0.421\ \text{in}$$

At the outer surface of the bar, $\sigma_y = 0$ and $\tau = 0$, so the maximum principal stress equals the bending stress:

$$\sigma_1 = \frac{\sigma_x + \sigma_y}{2} + \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^{2} + \tau^{2}} = \sigma_x = 35.56\ \text{ksi}$$

### Results: hand calculation vs FEM

| Result | Hand calculation | FEM (ANSYS) |
| :- | :-: | :-: |
| Maximum principal stress, anywhere | 35.56 ksi | 101,040 psi (101 ksi) |
| Deflection | 0.421 in | 0.462 in |
| Force reaction | 37.5 lbf | 37.5 lbf |
| Max normal stress in the bar, away from the corner | 35.56 ksi | 35.1 ksi |

### Questions

**1. How do the FEM and hand calculated maximum normal stresses compare?**

The FEM maximum principal stress is 101 ksi, much higher than the hand calculated 35.56 ksi. The peak is at the sharp inside corner where the drive meets the bar. The hand calculation treats the bar as a plain beam with no corner, while the FEM resolves the corner, and the stress there depends on the mesh size, so it is a numerical stress concentration and not the bending stress. Away from the corner, the FEM bar stress of 35.1 ksi is within about 1.3% of the hand calculation, which shows the model is set up correctly. It only disagrees at the corner peak.

**2. How do the FEM and hand calculated displacements compare?**

The FEM displacement is 0.462 in and the hand calculation is 0.421 in, a difference of about 9.7%. The hand calculation assumes an ideal cantilever with a perfectly rigid support. The FEM includes the actual drive and clamp geometry, where the support holds only part of the drive, so the drive bends and rotates a little at the root and adds flexibility. That small rotation is multiplied by the length of the bar at the load point. Shear deformation is negligible for a bar this slender. The two values are close, so the FEM model gives a reasonable prediction of the overall displacement.

---

## Part 2: Final design

### CAD model and key dimensions

![Dimensioned drawing of the final wrench](images/cad-dimensions.png)

- Bar length from drive center to load point: L = 21 in (the bar starts 0.1875 in behind the drive center, so the total length is 21.1875 in)
- Width in the bending direction, h = 0.375 in (y direction), the same as the drive so the drive sits flush
- Thickness, b = 0.625 in (z direction)
- Drive: 3/8 in by 3/8 in square, 0.5 in tall, with the upper 0.4 in being the clamped region
- Load point: 21 in from the drive center, force applied in the y direction

### Material: AISI 6150, oil quenched and tempered at 540 C

Properties from Granta EduPack 2026 R1 (Level 3):

| Property | Value |
| :- | :- |
| Young's modulus, E | 29.95 Msi |
| Poisson's ratio, ν | 0.29 |
| Density, ρ | 0.2835 lb/in³ |
| Yield strength | 139 to 171 ksi (139 ksi used, conservative) |
| Tensile strength | 151 ksi (conservative) |
| Fatigue strength, 10^7 cycles, R = -1 | 63.7 ksi (conservative) |
| Fracture toughness | 33.7 ksi√in |
| Price | 0.476 to 0.726 USD/lb |

**Why this material:** it passes every requirement, it is among the cheapest options, and it machines better than titanium. I also compared AISI 4340 at 540 C (same weight, about 20% more expensive), 4340 at 650 C (lower strength, heavier), and Ti-6Al-4V annealed (about half the weight at 0.86 lb, but about $9 of material and harder to machine).

### Hand calculation of the final design

$$F = \frac{M}{L} = \frac{600}{21} = 28.6\ \text{lbf}$$

$$\sigma_{\max} = \frac{6M}{b h^{2}} = \frac{6(600)}{(0.625)(0.375)^{2}} = 40{,}960\ \text{psi} \approx 41.0\ \text{ksi}$$

$$I = \frac{b h^{3}}{12} = 0.002747\ \text{in}^{4},\qquad \delta = \frac{F L^{3}}{3 E I} = \frac{(28.6)(21)^{3}}{3(29.95\times 10^{6})(0.002747)} = 1.07\ \text{in}$$

$$K_I = 1.12\,\sigma_{\max}\sqrt{\pi a} = 1.12(40{,}960)\sqrt{\pi(0.04)} \approx 16{,}300\ \text{psi}\sqrt{\text{in}}$$

Safety factors, using the conservative Granta values:

$$X_O = \frac{S_u}{\sigma_{\max}} = \frac{151}{41.0} = 3.7,\qquad X_K = \frac{K_{IC}}{K_I} = \frac{33.7}{16.3} = 2.07,\qquad X_S = \frac{S_f}{\sigma_{\max}} = \frac{63.7}{41.0} = 1.56$$

| Check | Requirement | Result |
| :- | :-: | :-: |
| Load point deflection | at least 1.00 in | 1.07 in |
| Strength safety factor | 2.0 | 3.7 |
| Crack growth safety factor | 2.0 | 2.07 |
| Fatigue safety factor | 1.5 | 1.56 |

The design is limited by crack growth and fatigue together. The dimensions were rounded so that every requirement still passes at the worst end of each Granta range.

### Loads and boundary conditions

![Fixed support on the drive](images/bc-fixed-support.png)

**Boundary condition:** fixed support (Ux = Uy = Uz = 0) on the top 0.4 in of the 3/8 in square drive, shown in magenta. This represents the socket holding the drive.

![Applied force on the free end](images/bc-force.png)

**Load:** a force of 28.571 lbf in the +Y direction on the free end face of the bar, at L = 21 in from the drive axis. This produces the rated torque, T = F·L = 600 in-lbf.

### FEM stress contour

![Maximum principal stress contour](images/fem-stress.png)

Maximum principal stress near the drive. The peak value of 143,960 psi occurs at the sharp inside corner where the drive meets the bar. The stress there depends on mesh size, so it is a singularity and not a true design stress. Away from the corner, the bar carries about 40 ksi.

### FEM results summary

| Result | Hand calculation | FEM |
| :- | :-: | :-: |
| Maximum normal (principal) stress, anywhere | 41.0 ksi | 143,960 psi (about 144 ksi) at the sharp corner |
| Normal stress along the bar, away from the corner | 41.0 ksi | about 39.8 ksi |
| Load point deflection (Y) | 1.07 in | 1.151 in |
| Reaction force | 28.6 lbf | 28.571 lbf |
| Reaction moment | 600 in-lbf | 599.99 in-lbf |

The peak is at the corner and depends on mesh size, so it is a singularity and not the real design stress. The deflection of 1.15 in meets the 1 in requirement, and the bar stress agrees with the hand calculation to within about 3%. In a real wrench, a fillet at the drive and bar junction would cap the corner stress at a finite value, and that is the first change I would make.

### Weight, cost and environmental summary

| Property | Value |
| :- | :- |
| Weight | 1.43 lb |
| Cost | $0.86 |
| Recyclability | Recyclable steel, with a recycled fraction of about 40% |
| Machinability | Machining speed is about 46 sfm. It is an alloy steel, so it is best annealed and is harder to machine after quenching and tempering. |
| Corrosion resistance | Acceptable in fresh water, limited use in salt water. Slightly susceptible to stress corrosion cracking, so a coating or plating would be needed in service. |

---

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider?**

For environmental factors, I would consider the manufacturing process and how much heat and energy it takes. I would also look into how the material is recycled after use. For economic factors, I would consider the cost of materials, the cost of manufacturing, the heat treatment costs, and the cost of entering a competitive market. For safety, I would test the wrench to see whether it can withstand repeated loading without fatigue failure or permanent deformation. For aesthetics, I would consider the overall proportions of the wrench, the grip, and the surface finish.

**2. What additional information, knowledge, and skills would you need?**

I would need real fatigue data at the actual surface finish and stress ratio, not just handbook values, plus standards for torque wrench accuracy and calibration. I would also need knowledge of heat treatment and residual stress, how to design the indicator bar and scale, tolerance and manufacturing process planning, supply chain costs, and how to run physical tests to validate the FEM.

**3. Beyond Google and AI, how would you acquire that knowledge?**

I would learn from experienced mechanical engineers, machinists, and materials specialists who have worked with similar tools and manufacturing processes. I would also consult engineering standards and technical references, such as ASTM and ISO standards for torque tools, ASM materials handbooks, and resources through the Cornell library and ASME. Lastly, I could build and test a prototype, measuring its deflection and torque accuracy under different loading conditions.

**4. Why is lifelong learning essential for engineers?**

Engineering requires continuously adapting to new materials, manufacturing processes, technologies, and industry standards. Understanding the calculations alone is not enough. Engineers also need to recognize the limitations of their assumptions and validate their designs in real-world conditions. This project showed that even a straightforward mechanical design involves several interconnected considerations, and new ones keep appearing.
