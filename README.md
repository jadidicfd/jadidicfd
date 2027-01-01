# Mohammad Jadidi

**Lecturer (Fluids & Environment), School of Civil, Aerospace and Design Engineering, University of Bristol, UK**

I study turbulent flow and heat transfer in porous media with pore-resolved simulations, and I publish the data and the code with the papers.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--5104--1505-a6ce39.svg)](https://orcid.org/0000-0001-5104-1505)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285f4.svg)](https://scholar.google.com/citations?user=87MNqd8AAAAJ&hl=en)
[![University of Bristol](https://img.shields.io/badge/University%20of%20Bristol-profile-b01c2e.svg)](https://www.bristol.ac.uk/people/person/Mohammad-Jadidi-7c6000c4-4ac6-4f01-bd57-fe48f74a3adc/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-profile-0a66c2.svg)](https://www.linkedin.com/in/mohammad-jadidi-03ab8399/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-datasets-ffcc4d.svg)](https://huggingface.co/m-jadidi)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-profile-00ccbb.svg)](https://www.researchgate.net/profile/Mohammad-Jadidi)

![Unit cells of six lattices based on triply periodic minimal surfaces](banner.png)

*Unit cells of six lattices based on triply periodic minimal surfaces (TPMS), from [arXiv:2612.42999](https://arxiv.org/abs/2612.42999).*

## Research interests

- Inertial drag, permeability and flow deflection in porous media and additively manufactured lattices
- Turbulent flow and heat transfer over and through porous media
- Large-eddy simulation, lattice Boltzmann method and OpenFOAM
- Physics-informed neural networks for turbulent flow
- Environmental and urban flows, phase change materials

## Open data and code

| Paper | Code | Data | What you can do with it |
|---|---|---|---|
| The origin and growth of inertial drag in porous media, [arXiv:2612.49286](https://arxiv.org/abs/2612.49286) | [two-number-drag-law](https://github.com/jadidicfd/two-number-drag-law) | [Zenodo](https://doi.org/10.5281/zenodo.25660796), [Hugging Face](https://huggingface.co/datasets/m-jadidi/two-number-drag-law) | Predict the pressure drop of a lattice from creeping flow and geometry, or compare with 4025 pore-resolved simulations |
| Inertial drag and flow deflection in rotated and graded porous lattices, [arXiv:2612.42999](https://arxiv.org/abs/2612.42999) | [tpms-rotated-graded-lattices](https://github.com/jadidicfd/tpms-rotated-graded-lattices) | [Zenodo](https://doi.org/10.5281/zenodo.25660835), [Hugging Face](https://huggingface.co/datasets/m-jadidi/tpms-rotated-graded-lattices) | Predict the drag and the flow direction in rotated and graded lattices, generate the geometries, or compare with 2564 simulations |

## Software

| Repository | Language | Purpose |
|---|---|---|
| [mjPassiveScalarPimpleFoam](https://github.com/jadidicfd/mjPassiveScalarPimpleFoam) | C++ (OpenFOAM) | Large-eddy simulation with a passive scalar, with the budget of turbulent kinetic energy, turbulent heat flux and wall heat flux |
| [postProcessingOfOpenFOAMResults](https://github.com/jadidicfd/postProcessingOfOpenFOAMResults) | MATLAB | Spectra, probability densities, joint probability densities and autocorrelations of OpenFOAM probe signals |

## Selected publications

**Porous media and lattices**

- M. Jadidi, *The origin and growth of inertial drag in porous media*, [arXiv:2612.49286](https://arxiv.org/abs/2612.49286) (2026).
- M. Jadidi, *Inertial drag and flow deflection in rotated and graded porous lattices*, [arXiv:2612.42999](https://arxiv.org/abs/2612.42999) (2026).
- M. Jadidi and Y. Mahmoudi, *Data-driven modal analysis of turbulent momentum exchange and heat transfer in composite porous fluid systems*, Physics of Fluids (2024), [doi:10.1063/5.0200085](https://doi.org/10.1063/5.0200085).
- W. Alruwaili, M. Jadidi, A. Keshmiri and Y. Mahmoudi, *Pore-scale conjugate heat transfer analysis of turbulent flow over stochastic open-cell metal foams*, International Journal of Thermal Sciences (2024), [doi:10.1016/j.ijthermalsci.2024.109061](https://doi.org/10.1016/j.ijthermalsci.2024.109061).
- M. Jadidi, H. Khalili Param and Y. Mahmoudi, *On the mechanism of turbulent heat transfer in composite porous-fluid systems with finite length porous blocks: Effect of porosity and Reynolds number*, International Journal of Heat and Mass Transfer (2023), [doi:10.1016/j.ijheatmasstransfer.2023.124006](https://doi.org/10.1016/j.ijheatmasstransfer.2023.124006).
- M. Jadidi, H. Khalili Param, A. Revell and Y. Mahmoudi, *Large eddy simulations of turbulent heat transfer in packed bed energy storage systems*, Journal of Energy Storage 59, 106449 (2023), [doi:10.1016/j.est.2022.106449](https://doi.org/10.1016/j.est.2022.106449).
- M. Jadidi, H. Khalili Param, A. Revell and Y. Mahmoudi, *Flow leakage and Kelvin–Helmholtz instability of turbulent flow over porous media*, Physics of Fluids 34, 105114 (2022), [doi:10.1063/5.0111195](https://doi.org/10.1063/5.0111195).
- M. Jadidi, A. Revell and Y. Mahmoudi, *Pore-scale large eddy simulation of turbulent flow and heat transfer over porous media*, Applied Thermal Engineering 215, 118916 (2022), [doi:10.1016/j.applthermaleng.2022.118916](https://doi.org/10.1016/j.applthermaleng.2022.118916).

**Neural networks and turbulence modelling**

- D. Jalili, S. Jang, M. Jadidi, G. Giustini, A. Keshmiri and Y. Mahmoudi, *Physics-informed neural networks for heat transfer prediction in two-phase flows*, International Journal of Heat and Mass Transfer 221, 125089 (2024), [doi:10.1016/j.ijheatmasstransfer.2023.125089](https://doi.org/10.1016/j.ijheatmasstransfer.2023.125089).
- D. Jalili, M. Jadidi, A. Keshmiri, B. Chakraborty, A. Georgoulas and Y. Mahmoudi, *Transfer learning through physics-informed neural networks for bubble growth in superheated liquid domains*, International Journal of Heat and Mass Transfer 232, 125940 (2024), [doi:10.1016/j.ijheatmasstransfer.2024.125940](https://doi.org/10.1016/j.ijheatmasstransfer.2024.125940).
- S. Jang, M. Jadidi and Y. Mahmoudi, *Hidden field discovery of turbulent flow over porous media using physics-informed neural networks*, Physics of Fluids (2024), [doi:10.1063/5.0241362](https://doi.org/10.1063/5.0241362).
- S. Jang, M. Jadidi, S. Rezaeiravesh, A. Revell and Y. Mahmoudi, *Physics-informed neural network for turbulent flow reconstruction in composite porous-fluid systems*, Machine Learning: Science and Technology (2024), [doi:10.1088/2632-2153/ad63f4](https://doi.org/10.1088/2632-2153/ad63f4).
- A. Man, M. Jadidi, A. Keshmiri, H. Yin and Y. Mahmoudi, *Non-unique machine learning mapping in data-driven Reynolds-averaged turbulence models*, Physics of Fluids (2024), [doi:10.1063/5.0220444](https://doi.org/10.1063/5.0220444).
- A. Man, M. Jadidi, A. Keshmiri, H. Yin and Y. Mahmoudi, *A divide-and-conquer machine learning approach for modeling turbulent flows*, Physics of Fluids (2023), [doi:10.1063/5.0149750](https://doi.org/10.1063/5.0149750).

**Environmental flow, heat transfer and phase change**

- N. Taouil, M. Almeida, H. D. Lim, M. Jadidi and M. Azarpeyvand, *On the effects of realistic terrain on flow characteristics over a heterogeneous urban canopy*, Building and Environment (2027), [doi:10.1016/j.buildenv.2026.115476](https://doi.org/10.1016/j.buildenv.2026.115476).
- M. A. Neshat and M. Jadidi, *RANS-Informed Synthetic-Eddy Inflow for LES over Isolated Hills: Accuracy Across Hill Steepness and Computational Savings*, Advances in Wind Engineering (2026), [doi:10.1016/j.awe.2026.100173](https://doi.org/10.1016/j.awe.2026.100173).
- H. Khaliliparam, M. Jadidi, S. Wongwises and Y. Mahmoudi, *Spatiotemporal coupling of wall heat-flux mechanisms and melting–interface dynamics in a phase change material*, International Journal of Heat and Mass Transfer (2026), [doi:10.1016/j.ijheatmasstransfer.2026.128903](https://doi.org/10.1016/j.ijheatmasstransfer.2026.128903).
- M. Saadatbakhsh and M. Jadidi, *Turbulent flow and heat transfer of superhydrophobic cylinders with measured slip length*, Physics of Fluids (2025), [doi:10.1063/5.0249945](https://doi.org/10.1063/5.0249945).
- M. Jadidi, F. Bazdidi-Tehrani and M. Kiamansouri, *Scale-adaptive simulation of unsteady flow and dispersion around a model building: spectral and POD analyses*, Journal of Building Performance Simulation 11(2), 241–260 (2018), [doi:10.1080/19401493.2017.1326165](https://doi.org/10.1080/19401493.2017.1326165).
- M. Jadidi, F. Bazdidi-Tehrani and M. Kiamansouri, *Embedded large eddy simulation approach for pollutant dispersion around a model building in atmospheric boundary layer*, Environmental Fluid Mechanics 16(3), 575–601 (2016), [doi:10.1007/s10652-016-9444-5](https://doi.org/10.1007/s10652-016-9444-5).
- F. Bazdidi-Tehrani, A. Ghafouri and M. Jadidi, *Grid resolution assessment in large eddy simulation of dispersion around an isolated cubic building*, Journal of Wind Engineering and Industrial Aerodynamics 121, 1–15 (2013), [doi:10.1016/j.jweia.2013.07.003](https://doi.org/10.1016/j.jweia.2013.07.003).

**Conference papers, Air Pollution 2026**

- N. A. Abu Bakar, C. Nicolai, N. Taouil, D. H. Lim, M. Jadidi and M. Azarpeyvand, *Wind tunnel characterisation of the indoor dispersion from an outdoor point-source pollutant*, WIT Transactions on Ecology and the Environment 266, 171–182 (2026), [doi:10.2495/air260141](https://doi.org/10.2495/air260141).
- M. Almeida, M. Jadidi and M. Azarpeyvand, *PIV-validated large eddy simulation of upstream roughness effects on flow around a cubical building*, WIT Transactions on Ecology and the Environment 266, 209–220 (2026), [doi:10.2495/air260171](https://doi.org/10.2495/air260171).
- M. Jadidi and M. Azarpeyvand, *Physics-informed neural networks for thermal modelling in urban street canyons*, WIT Transactions on Ecology and the Environment 266, 221–233 (2026), [doi:10.2495/air260181](https://doi.org/10.2495/air260181).
- R. Nodder, M. Jadidi and M. Azarpeyvand, *Data augmented physics-informed neural networks for turbulent flow modelling in urban street canyons*, WIT Transactions on Ecology and the Environment 266, 235–247 (2026), [doi:10.2495/air260191](https://doi.org/10.2495/air260191).
- N. Taouil, D. H. Lim, M. Jadidi and M. Azarpeyvand, *Impact of urban terrain topography on airflow and pollutant dispersion*, WIT Transactions on Ecology and the Environment 266, 159–170 (2026), [doi:10.2495/air260131](https://doi.org/10.2495/air260131).

The full list is on [Google Scholar](https://scholar.google.com/citations?user=87MNqd8AAAAJ&hl=en) and [ORCID](https://orcid.org/0000-0001-5104-1505).

## Contact

Questions and comparisons with other data are welcome as issues in the repositories. Contact details are on my [University of Bristol page](https://www.bristol.ac.uk/people/person/Mohammad-Jadidi-7c6000c4-4ac6-4f01-bd57-fe48f74a3adc/).
