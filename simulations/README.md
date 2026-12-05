# BIONOx - Cold Plasma Reactor Multiphysics Simulations

This directory contains the finite element method (FEM) multiphysics simulation setups developed in **COMSOL Multiphysics 6.1** for the **BIONOx** cold plasma reactor. The reactor is designed to synthesize Nitric Oxide ($\text{NO}$) from ambient air via cold plasma discharge for medical inhalation delivery.

## Model Files

| File | Geometry | Coupled Physics | Study Type | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `NOx_Projesi_2D.mph` | 2D Axisymmetric ($r = 0$) | Plasma (`plas`), Laminar Flow (`spf`), Heat Transfer in Fluids (`ht`) | Stationary & Time-Dependent | Reduced-order geometry for rapid parametric analysis and gas-phase reaction modeling. |
| `NOx_Projesi_3D_withoutDATA.7z` | 3D Cylindrical Pin-to-Pin Reactor | Plasma (`plas`), Laminar Flow (`spf`), Heat Transfer in Solids and Fluids (`ht`) | Time-Dependent (BDF) | Compressed full 3D COMSOL model archive (75.74 MB). |
| `NOx_Projesi_3D.mph` ([Download via Releases](https://github.com/BurhanKARADUMAN/BIONOx-Plasma-NO-Synthesis/releases/tag/v1.0-models)) | 3D Cylindrical Pin-to-Pin Reactor | Plasma (`plas`), Laminar Flow (`spf`), Heat Transfer in Solids and Fluids (`ht`) | Time-Dependent (BDF) | Full 3D COMSOL model hosted via GitHub Releases due to the 100 MB repository file size limit. |
| `NOx_Projesi_3D_2.mph` | 3D Reactor Configuration (v2) | Plasma (`plas`), Laminar Flow (`spf`), Heat Transfer (`ht`) | Time-Dependent | 3D geometry/configuration setup within GitHub file size limits. |

## Multiphysics Architecture

1. **Plasma (`plas`):** Solves electron density, electron temperature, electric potential distribution, and heavy-species transport/chemistry between the opposing electrodes.
2. **Laminar Flow (`spf`):** Models ambient air/gas flow transport through the cylindrical reactor volume.
3. **Heat Transfer (`ht`):** Evaluates thermal distribution and heat dissipation across the gas phase and solid reactor components.

## Computational Scale & Hardware Constraints

* **Software Environment:** COMSOL Multiphysics 6.1 (`v6.1.0.282`)
* **Local Test Workstation:** 6-core Intel CPU, 16 GB RAM
* **3D Discretization Scale:** The full 3D multiphysics mesh comprises **3,133,851 domain elements** (132,764 boundary elements, minimum element quality `0.1247`), yielding **13,074,005 solved degrees of freedom** (plus 3,083,718 internal DOFs).
* **Memory Bottleneck:** During time-dependent BDF solver initialization on the 16 GB RAM local machine, peak virtual memory demand reached **44.86 GB**, preventing full transient convergence locally.

## Known Solver Refinements & Next Steps

* **3D Mesh Optimization:** Coarsen the bulk fluid domain while applying localized mesh refinement strictly within the inter-electrode plasma gap to reduce total DOFs below 16 GB RAM limits.
* **Pressure Reference Constraint:** Add an explicit `Outlet` boundary condition or a `Pressure Point Constraint` under `Laminar Flow (spf)` to eliminate null-space solver overhead.
* **2D Species Initialization:** Verify heavy-species mass constraint (`From mass constraint`) and non-zero initial temperature/pressure values under `Plasma (plas)` to avoid $t = 0$ molar mass division-by-zero errors during transient coupling.

## How to Reproduce

1. Open the desired `.mph` file in **COMSOL Multiphysics 6.1** (or newer) with the **Plasma Module** and **CFD / Heat Transfer** interfaces enabled.
2. Navigate to **Component 1 -> Mesh 1** and click **Build All**.
3. Navigate to **Study 1** and click **Compute** (`F8`).


