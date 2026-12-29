# IEEE30-Hybrid-PV-Battery-Hydrogen-Optimization

Password-protected review archive for the paper's code. The password is not in this repository and is shared through the editorial/review channel; the active repository stays private until publication.

MATLAB framework for sizing and stability studies of PV, battery, and hydrogen systems on the IEEE 30-bus grid using MATPOWER, comparing `ESMA`, `GBO`, `JS`, and `MPA` with sensitivity checks on the top-performing method.

## Files
- `MainOperatingCode_IEEE30.m`: optimization runs, 24-hour AC power flows, cost calculations, and 300 DPI plots.
- `ObjectiveFunction_GridSupport.m`: multi-objective fitness (CAPEX/O&M, CRF-annualized costs, grid purchases, losses, voltage deviation).
- `IEEE30_TechnoEconomic_Sensitivity_Manager.m`: sensitivity and solution-quality checks for the best algorithm.
- `ESMA.m`, `GBO.m`, `JS.m`, `MPA.m`: metaheuristics (`ESMA` uses chaotic initialization and Lévy flight).

## Simulation workflow
1. Unpack the archive locally with the review password; the password-protected package holds the scripts, and MATLAB + MATPOWER must be on the path.
2. Open the project folder in MATLAB and verify the IEEE 30-bus case and algorithm files are visible.
3. Run `MainOperatingCode_IEEE30` to execute the 30-run comparison, 24-hour AC power-flow checks (including Bus 30 and TVD), CRF/CAPEX/O&M accounting, and figure export.
4. Run `IEEE30_TechnoEconomic_Sensitivity_Manager` after the main run finishes to test parameter perturbations and solution stability.

Hedra Saleeb, Mohamed F. Baroma, Ali M. El-Rifaie, Ahmed A. F. Youssef, Almoataz Y. Abdelaziz, Rasha Kassem.
