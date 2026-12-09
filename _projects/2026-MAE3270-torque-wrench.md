---
layout: project
title: Torque Wrench Design
description: Design for a Torque wrench to maximize deflection without material failure
technologies:
  - Ansys Granta EdPack
  - Ansys Mechanical
  - Ansys SpaceClaim
featured: false   # change to true to always show this project on your home page
image: /assets/images/new_mod_wrench_image.png
imagealt: Design of a torque wrench with a 0.25 in by 0.85 in rectangular handle with a 0.45 in head holding a 0.375 in drive
---
### Worked Individually

### Design Requirements
- Deflection of at least 1 inch at the rated torque of 600 in-lbf
- Safety factor of X<sub>o</sub> = 2 for yield or brittle failure
- Safety factor of X<sub>K</sub> = 2 for crack growth from an assumed crack of depth 0.04 inches
- Fatigue stress safety factor of X<sub>S</sub> = 1.5
- A material with low cost and good machinability
- A material that is recyclable and corrosion resistant
- Weight is not critical, but a lighter design is better


# Base Design

![Base Design Sketch]({{ "/assets/images/Base-design-scetch.png" | relative_url }})
*Figure 1. Geometry of Non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf.*

### Geometry
- M = 600 in-lbf
- L = 16 in
- h = 0.45 in
- b = 0.5 in

### Material: M42 Steel
- E = 32e6 psi
- ν = 0.29
- σ<sub>ULT</sub> = 370e3 psi
- K<sub>IC</sub> = 15e3 psi√in
- Fatigue Strength for 1e5 cycles, R=-1 = 150e3 psi
- ρ = 0.29 lb/in<sup>3</sup>
- cost = $6 per lb
- Recyclable
- Fresh Water Resistance = Acceptable
- Machinability = Average

## Result from hand calculation of normal stress and deflection

-----BASELINE DESIGN-----<br>
  h = 0.45 in, b = 0.50 in, a/h = 0.089<br>
  Max normal stress = 35.56 ksi <br>
  deflection = 0.421 in <br>
  Xo = 10.41, XK = 1.06, XS = 4.22 <br>
  weight = 1.04 lb, cost = $6.26<br>

  This design fails the deflection, and safety factor against crack growth requirements.

### Assumptions and Methods
- The wrench is modeled as a cantilever beam. Fixed at one end, loaded at the other.
- The load acts 16 inches from the fixed end.
- F = 1.12 for α ≤ 0.4
- Small deformation & linear elastic material
- Used σ = Mc/I, I = bh<sup>3</sup>/12, δ = PL<sup>3</sup>/(3EI)

### Code
```python
import math

'''
BASELINE DESIGN
'''
M = 600
cycles = 1e5
L = 16 
a = 0.04
M = 600
L = 16
h = 0.45
b = 0.5
E = 32E6
nu = 0.29
sigma_yield = 370e3
KIC = 15E3
F = 1.12

fatigue_strength = 150e3
density = 0.29
cost_per_lb = 6
recyclable = 'yes'
fresh_water_resistance = 'acceptable'
machinability = 'average'


P = M / L
I = b * h**3 / 12
sigma = M * (h / 2) / I
delta = P * L**3 / (3 * E * I)
K = F * sigma * math.sqrt(math.pi * a)
weight = density * b * h * L

print("-----BASELINE DESIGN-----")
print(f"h = {h:.2f} in, b = {b:.2f} in, a/h = {a/h:.3f}")
print(f"Max normal stress = {sigma/1000:.2f} ksi")
print(f"deflection = {delta:.3f} in")
print(f"Xo = {sigma_yield/sigma:.2f}, XK = {KIC/K:.2f}, XS = {fatigue_strength/sigma:.2f}")
print(f"weight = {weight:.2f} lb, cost = ${weight*cost_per_lb:.2f}")
```

## Results from FEM Analysis
### Normal Stress
![Base design FEM normal stress]({{ "/assets/images/Base-design-stress-numbers-max-probe.png" | relative_url }})
*Figure 2. Normal stress in base design from FEM analysis.*
- Maximum Normal Stress: 67.17 ksi
- Normal Stress on Handle from Probe: 35.33 ksi

### Deflection
![Base Design FEM deflection]({{ "/assets/images/Base-Design-deflection-Numbers-Max.png" | relative_url }})
*Figure 3. Deflection of base design from FEM analysis.*
- Maximum Deflection: 0.467 in (at point of application of the load)

### Question 1: Normal Stress
  The FEM and hand calculated maximum normal stresses differ greatly, with the FEM results being about 90% larger. This is because the FEM analysis models the drive and its connection to the handle, while the hand calculations approximate the object as a uniform beam. The connection between drive and handle creates a stress concentration where the magnitude exceeds the result of the hand calculations. When using the probe tool on the area of the handle under the drive, the normal stress is much closer to the calculated value (35.33 ksi with the probe, 35.56 ksi from hand calculation). 

### Question 2: Displacement
  The FEM and hand calculated deflection are similar. They differ by about 10%, which is much less than the difference for normal stress. The difference comes because the hand calculations used an approximation of the wrench as a cantilever beam with a fixed connection at one end. The simulated object has different geometry and boundary conditions. It models deflection from shear stress, and deflection due to the drive.
<br>
<br>
<br>

# New Design
## CAD Model
![New Design CAD dimensions top view]({{ "/assets/images/new-design-top-view-better.png" | relative_url }})
*Figure 4. Top view of new design dimensions.*

![New Design CAD dimensions side view]({{ "/assets/images/new-design-side-view-dimension.png" | relative_url }})
*Figure 5. Side view of new design drive dimensions and handle thickness.*

![New Design CAD dimensions fillets]({{ "/assets/images/new-design-fillets-yes.png" | relative_url }})
*Figure 6. Side view of new design fillet dimensions.*

### Material: D6AC Low Alloy Steel
- E = 29e6 psi
- ν = 0.32
- σ<sub>y</sub> = 190e3 psi
- K<sub>IC</sub> = 56.4e3 psi√in
- Fatigue Strength for 1e5 cycles, R=-1 = 122e3 psi
- ρ = 0.282 lb/in<sup>3</sup>
- cost = $0.92 per lb

## Results from Hand Analysis
-----NEW DESIGN-----<br>
best h = 0.25 in, best b = 0.85 in, a/h = 0.160<br>
Max normal stress = 67.76 ksi<br>
deflection = 1.595 in<br>
Xo = 2.80, XK = 2.10, XS = 1.80<br>
weight = 0.96 lb, cost = $0.88<br>

### Code
```python
import math
'''
New Design
'''
#Constants (in, psi, lbs)
Xo_req = 2 #brittle fracture or yield
Xk_req = 2 #crack growth
Xs_req = 1.5 #Fatigue 
M = 600
cycles = 1e5
L = 16 
a = 0.04 #crack depth
delta_req = 1 #inch
F = 1.12
alpha_max = 0.4
b_max = 1 #inches

#Material Properties
E = 29e6 
sigma_yield = 190e3 
KIC = 56.4e3 
fatigue_strength = 122e3 
density = 0.282
cost_per_lb = 0.92

best_delta = 0
best_h = 0
best_b = 0
best_ratio = 0
h = 0.1

while h <= 1:
    b = 0.1
    while b<= b_max:
        P = M / L
        I = b * h**3 / 12
        sigma = M * (h / 2) / I
        delta = P * L**3 / (3 * E * I)
        K = F * sigma * math.sqrt(math.pi * a)
        alpha = a / h

        Xo = sigma_yield / sigma
        XK = KIC / K
        XS = fatigue_strength / sigma

        if (delta >= 1.0 and Xo >= 2.0 and XK >= 2.0 and XS >= 1.5 and alpha <= alpha_max):
            if delta > best_delta:
                best_delta = delta
                best_h = h
                best_b = b
                
        b = b + 0.05
    h = h + 0.05   
    



h = best_h
b = best_b
P = M / L
I = b * h**3 / 12
sigma = M * (h / 2) / I
delta = P * L**3 / (3 * E * I)
K = 1.12 * sigma * math.sqrt(math.pi * a)
weight = density * b * h * L

print("-----NEW DESIGN-----")
print(f"best h = {h:.2f} in, best b = {b:.2f} in, a/h = {a/h:.3f}")
print(f"Max normal stress = {sigma/1000:.2f} ksi")
print(f"deflection = {delta:.3f} in")
print(f"Xo = {sigma_yield/sigma:.2f}, XK = {KIC/K:.2f}, XS = {fatigue_strength/sigma:.2f}")
print(f"weight = {weight:.2f} lb, cost = ${weight*cost_per_lb:.2f}")
```
### Design Justification
- Used iteration within code to find geometry that maximizes deflection while still meeting safety factor requirements, and keeping α ≤ 0.4
- D6AC steel was chosen because it combines a high yield strength with high enough fracture toughness and fatigue strength to meet design requirements.
- This design meets deflection and safety factor requirements.

## Results from FEM Analysis

### Diagram of Boundary Conditions for FEM Model:
![New Design FEM boundary conditions]({{ "/assets/images/new-design-displacement-force-condition.png" | relative_url }})
*Figure 7. Boundary Conditions on new design FEM model.*<br>
The yellow tag and surfaces show the area set to 0 deflection. The red tag and surface shows the location of load application.

### Normal Stress
![New Design FEM Normal Stress]({{ "/assets/images/new-design-stress-numbers-min-max-probe.png" | relative_url }})
*Figure 8. Contour plot of normal stress on new design.*

### Deflection
![New Design FEM Displacement]({{ "/assets/images/new-design-deflection-min-max-numbers.png" | relative_url }})
*Figure 9. Plot of deflection on new design.*

### Summary of FEM Results
- Maximum Normal Stress: 79.26 ksi (17% higher than hand calculation)
- Normal Stress from Probe: 65.22 ksi (3.7% lower than hand calculation)
- Maximum Deflection: 1.585 in (0.6% lower than hand calculation)

### Weight, Cost, and Material Considerations
- Weight: 1.12 lbs (from CAD volume)
- Cost: $1.03
- Recyclable
- Fresh Water Resistance = Acceptable
- Machinability = 30 sfm
<br>
<br>
<br>

# Reflection

### Question 1: Other Factors to Consider
One other factor to consider is that a usable tool requires a handle with adequate grip. This creates more manufacturing time, and there could be reactions between the metal and grip depending on material used. Another factor to consider is general aesthetics. The tool must look like it belongs in a hardware store in order for it to sell well. This means the color and packaging must also be taken into consideration.

### Question 2: Additional Information Needed
Additional information to address these other factors could include things like common materials used for tool grips, and their material properties. This will make it easier to select a material for the handle that provides grip and will not react with the metal. Information about which colors and shapes are commonly used for tools and their packaging will also be useful to determine how to design the handle and the tool's package. 

### Question 3: How to Acquire this Information
Excluding Google and AI, material information can be acquired through databases like Ansys Granta. Experimental data could also be useful for machining and reaction information. Market research studies can provide insight on consumer behavior regarding aesthetics.

### Question 4: Engineers and Lifelong Learning
Lifelong learning is essential for engineers because technology is always changing and improving. Designing something that is already obsolete due to technological advancements the engineer was not aware of is a costly mistake. Being knowledgeable about the newest technologies and methods is important for creating designs relevant to the needs of society. I envision myself committing to lifelong learning through things like seminars and conventions throughout my career, asking questions to mentors and other professionals, and taking on projects outside of my comfort zone. 