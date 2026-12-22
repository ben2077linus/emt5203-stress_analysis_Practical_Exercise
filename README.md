# EMT 5203 — 2D Stress & Strain Rosette Analysis Tool

Interactive engineering calculator for two-dimensional plane stress transformations, Mohr's circle visualization, and rectangular/delta strain rosette reduction under isotropic plane-stress assumptions.

## Sign Conventions & Assumptions
- Normal stresses ($\sigma_x, \sigma_y$) and normal strains ($\varepsilon_x, \varepsilon_y$) are positive in tension and negative in compression.
- Counter-clockwise (CCW) rotation angles $\theta$ are positive; on Mohr's circle, rotations are plotted as $2\theta$.
- Positive shear stress $\tau_{xy}$ acts on the $+x$ face in the $+y$ direction (and complementary faces per equilibrium).
- Rosette reduction assumes isotropic, linear-elastic material behavior under plane stress ($\sigma_z = 0$).

## Core Equations
- Mean and radius: $\sigma_{\text{avg}} = (\sigma_x + \sigma_y)/2$, $R = \sqrt{[(\sigma_x - \sigma_y)/2]^2 + \tau_{xy}^2}$.
- Principal stresses: $\sigma_{1,2} = \sigma_{\text{avg}} \pm R$; maximum in-plane shear: $\tau_{\max} = R$.
- Transformation: $\sigma_{x'} = \sigma_{\text{avg}} + \frac{\sigma_x-\sigma_y}{2}\cos 2\theta + \tau_{xy}\sin 2\theta$, $\tau_{x'y'} = -\frac{\sigma_x-\sigma_y}{2}\sin 2\theta + \tau_{xy}\cos 2\theta$.
- Plane-stress hookean conversion: $\sigma_{1,2} = \frac{E}{1-\nu^2}(\varepsilon_{1,2} + \nu\varepsilon_{2,1})$.

## Validation Summary
All four benchmark cases were checked against independent hand calculations and agree within rounding tolerances.

| Case | Type | Key Inputs | Hand-Calculated Reference | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Case 1 | 2D Stress | $\sigma_x=120, \sigma_y=-40, \tau_{xy}=50, \theta=30^\circ$ | $\sigma_1=134.34, \sigma_2=-54.34, \sigma_{x'}=123.30, \tau_{x'y'}=-44.28\text{ MPa}$ | General biaxial + shear |
| Case 2 | 2D Stress | $\sigma_x=0, \sigma_y=0, \tau_{xy}=75, \theta=45^\circ$ | $\sigma_1=75, \sigma_2=-75, \tau_{\max}=75\text{ MPa}, \tau_{x'y'}=0\text{ MPa}$ | Pure shear state |
| Case 3 | Rectangular Rosette | $600, 350, -200\ \mu\varepsilon$; $E=200\text{ GPa}, \nu=0.30$ | $\varepsilon_1=627.20, \varepsilon_2=-227.20\ \mu\varepsilon$; $\sigma_1=122.87, \sigma_2=-8.58\text{ MPa}$ | $0^\circ/45^\circ/90^\circ$ gauges |
| Case 4 | Delta Rosette | $500, 100, -300\ \mu\varepsilon$; $E=70\text{ GPa}, \nu=0.33$ | $\varepsilon_1=561.88, \varepsilon_2=-361.88\ \mu\varepsilon$; $\sigma_1=34.76, \sigma_2=-13.86\text{ MPa}$ | $0^\circ/60^\circ/120^\circ$ gauges |
