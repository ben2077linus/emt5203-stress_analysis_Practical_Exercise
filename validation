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
Include the four benchmark cases above alongside screenshots or exported values from the Validation tab after confirming agreement within rounding tolerance.
