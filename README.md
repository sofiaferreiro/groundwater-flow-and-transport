
# Groundwater Flow, Contaminant Transport and Saltwater Intrusion

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MODFLOW 6](https://img.shields.io/badge/MODFLOW_6-0053A1?style=for-the-badge)
![FloPy](https://img.shields.io/badge/FloPy-3776AB?style=for-the-badge)
![COMSOL](https://img.shields.io/badge/COMSOL_Multiphysics-E87722?style=for-the-badge)
![ParaView](https://img.shields.io/badge/ParaView-6A5ACD?style=for-the-badge)
![Numerical Simulation](https://img.shields.io/badge/Numerical_Simulation-238636?style=for-the-badge)
![Scientific Computing](https://img.shields.io/badge/Scientific_Computing-00599C?style=for-the-badge)

[![Read Full Thesis](https://img.shields.io/badge/Read_Full_Thesis-PDF-238636?style=for-the-badge)](./Master_Thesis_Sofia_Ferreiro_Bello.pdf)

## Project Overview

This project was developed as part of my Master's Thesis in Industrial Mathematics, specialising in Numerical Simulation, completed in July 2026.

The research focuses on the mathematical modelling and numerical simulation of groundwater flow, contaminant transport and saltwater intrusion in porous media.

The main objective was to develop a general mathematical framework for groundwater dynamics and assess its numerical implementation using two different simulation platforms: MODFLOW 6 and COMSOL Multiphysics.

The project combines mathematical modelling, partial differential equations, scientific programming, numerical methods, computational model assessment and multidimensional data visualisation, with applications to environmental science and sustainable water resource management.

## Key Contributions

- Development of a general three-dimensional mathematical model for groundwater flow and contaminant transport.
- Mathematical formulation of saturated and unsaturated porous media.
- Implementation of coupled groundwater flow and solute transport models.
- Adaptation of a COMSOL groundwater contamination benchmark to MODFLOW 6.
- Implementation of the classical Henry saltwater intrusion benchmark in COMSOL Multiphysics.
- Comparative analysis of finite difference and finite element methods.
- Mesh sensitivity and physical parameter sensitivity analysis.
- Investigation of hydraulic and dispersive anisotropy.
- Scientific visualisation and quantitative comparison of numerical results.

## Mathematical Framework

The theoretical framework describes groundwater flow and contaminant transport through coupled partial differential equations derived from physical conservation principles.

### Groundwater Flow

For constant-density groundwater flow, Darcy's law can be expressed as:

<p align="center">
  <b>q</b> = −<b>K</b>∇h
</p>

where:

- **q** is the Darcy flux.
- **K** is the hydraulic conductivity tensor.
- *h* is the hydraulic head.

The general water mass conservation equation is:

<p align="center">
  ∂(θρ<sub>f</sub>)/∂t + ∇·(ρ<sub>f</sub><b>q</b>) = ρ<sub>f</sub>Q
</p>

where:

- θ is the volumetric water content.
- ρ<sub>f</sub> is the fluid density.
- **q** is the Darcy flux.
- Q is the volumetric source or sink term per unit bulk volume, assuming the source or sink fluid has the local fluid density.
- *t* is time.

The mathematical formulation considers:

- Saturated and unsaturated flow.
- Hydraulic conductivity and porosity.
- Hydraulic sources and sinks.
- Groundwater recharge and extraction.
- Transmission conditions at the water table.
- Variable-density flow in coastal aquifers.

### Contaminant Transport

The transport model is based on mass conservation and advection-dispersion processes.

For a conservative solute, a simplified formulation is:

<p align="center">
  ∂(θc)/∂t + ∇·(<b>q</b>c − θ<b>D</b><sub>h</sub>∇c) = S<sub>c</sub>
</p>

where:

- *c* is the solute concentration.
- θ is the volumetric water content.
- **q** is the Darcy flux.
- <b>D</b><sub>h</sub> is the hydrodynamic dispersion tensor.
- S<sub>c</sub> represents contaminant sources and sinks.

The general theoretical framework also considers:

- Molecular diffusion.
- Hydrodynamic dispersion.
- Adsorption and retardation.
- Chemical reactions and degradation.
- Contaminant sources and sinks.

The numerical case studies employ particular formulations adapted to their physical assumptions.

## Numerical Methodology

Two numerical simulation platforms were used to implement and compare the mathematical models.

| Feature | MODFLOW 6 | COMSOL Multiphysics |
|---|---|---|
| Numerical method | Control-volume finite differences | Finite element method |
| Groundwater flow | GWF model | Darcy's Law |
| Solute transport | GWT model | Transport of Diluted Species |
| Model configuration | Python and FloPy | Multiphysics modelling environment |
| Flow-transport coupling | Coupled numerical models | Coupled physics interfaces |
| Main application | Groundwater simulation | General multiphysics simulation |

The computational workflow included:

1. Mathematical formulation of the physical problem.
2. Definition of geometry and physical parameters.
3. Specification of initial and boundary conditions.
4. Spatial and temporal discretisation.
5. Numerical implementation.
6. Solution of coupled flow and transport equations.
7. Post-processing and scientific visualisation.
8. Sensitivity analysis and cross-platform comparison.

## Case Study 1 — Three-Dimensional Groundwater Contamination

### Objective

The first case study investigates the propagation of a contaminant plume through a saturated aquifer and its potential impact on an extraction well.

The problem was adapted from an existing COMSOL Multiphysics example and implemented in MODFLOW 6 using Python and FloPy.

### Numerical Implementation

The study includes:

- Three-dimensional computational geometry.
- Structured spatial discretisation.
- Groundwater flow simulation.
- Transient contaminant transport.
- Coupling between hydraulic and transport models.
- Mesh refinement and sensitivity analysis.
- Equivalent implementation in COMSOL Multiphysics.

### Results Analysis

The numerical results were analysed through:

- Hydraulic head distributions.
- Groundwater velocity fields.
- Three-dimensional contaminant plume evolution.
- Vertical concentration profiles.
- Temporal evolution of contaminant concentration at the extraction well.
- Comparison of concentration distributions between numerical platforms.

### Main Findings

Both numerical implementations reproduced the principal mechanisms governing groundwater contamination and plume propagation.

The comparison showed satisfactory agreement between MODFLOW and COMSOL, supporting the consistency of the implemented flow and transport models.

Local differences were associated with the numerical discretisation and the treatment of concentration gradients.

## Case Study 2 — Henry Saltwater Intrusion Benchmark

### Objective

The second case study focuses on density-dependent groundwater flow and saltwater intrusion in coastal aquifers.

The classical Henry problem was used as a benchmark to assess the numerical implementation of coupled flow and transport processes.

### Physical Model

The problem describes the interaction between freshwater entering an aquifer and seawater penetrating from the coastal boundary.

The difference in fluid density produces a characteristic saltwater wedge.

The study considers:

- Two-dimensional saturated porous media.
- Density-dependent groundwater flow.
- Freshwater and seawater interaction.
- Coupled flow and solute transport.
- Steady-state concentration distributions.

### Numerical Scenarios

Two parameterisation approaches were investigated for the isotropic Henry problem, together with three related physical scenarios.

| Scenario | Description |
|---|---|
| Classical Henry problem | Isotropic reference configuration |
| Method 1 | Dimensionless parameter-based formulation |
| Method 2 | Dimensional physical parameter-based formulation |
| Case I | Strongly reduced vertical diffusivity |
| Case II | Reduced freshwater inflow |
| Case III | Hydraulic and dispersive anisotropy |

### Sensitivity Analysis

The influence of several physical parameters was investigated:

- Freshwater inflow rate.
- Hydraulic conductivity.
- Molecular diffusion and mixing.
- Vertical diffusivity.
- Hydraulic anisotropy.
- Dispersive anisotropy.

### Results Analysis

The numerical solutions were compared through:

- Salt concentration distributions.
- Freshwater-saltwater transition zones.
- Saltwater wedge geometry.
- Concentration contours and isolines.
- Saltwater intrusion length.
- Interface position.
- Response to changes in physical parameters.

### Main Findings

MODFLOW and COMSOL produced consistent results for the classical Henry benchmark and the related physical scenarios.

The comparative study reproduced the expected influence of diffusion, freshwater inflow and anisotropy on saltwater intrusion.

Differences between the numerical solutions were mainly associated with the discretisation methods and the implementation of boundary conditions.

## Scientific Computing and Data Visualisation

Python and FloPy were used to configure numerical models and support computational workflows.

Post-processing and visualisation techniques included:

- Processing of numerical simulation outputs.
- Computational mesh analysis.
- Hydraulic head and velocity field visualisation.
- Scalar concentration field analysis.
- Two-dimensional and three-dimensional visualisation.
- Spatial cross-sections.
- Concentration contours.
- Temporal concentration profiles.
- Comparative analysis of numerical solutions.

ParaView was used as a scientific visualisation tool for the interpretation of spatially distributed simulation results.

## Key Outcomes

| Research component | Outcome |
|---|---|
| Mathematical modelling | General coupled flow and transport framework |
| Groundwater contamination | Three-dimensional transient simulation |
| Saltwater intrusion | Two-dimensional density-dependent simulation |
| Numerical methods | Finite difference and finite element comparison |
| Model implementation | MODFLOW 6 and COMSOL Multiphysics |
| Sensitivity analysis | Mesh resolution and physical parameters |
| Benchmark assessment | Cross-platform numerical agreement |
| Scientific visualisation | Spatial and temporal analysis of simulation results |

## Technical Skills Demonstrated

### Programming and Scientific Computing

- Python
- FloPy
- Numerical simulation workflows
- Scientific data processing
- Computational model configuration
- Numerical results analysis

### Applied Mathematics

- Partial differential equations
- Mathematical modelling
- Conservation laws
- Coupled multiphysics systems
- Fluid mechanics
- Transport phenomena
- Tensor-based formulations

### Numerical Methods

- Finite difference methods
- Finite element methods
- Spatial and temporal discretisation
- Mesh sensitivity analysis
- Benchmark comparison
- Computational model assessment

### Scientific Visualisation

- ParaView
- Computational meshes
- Scalar and vector fields
- Concentration contours
- Spatial and temporal data analysis
- Two-dimensional and three-dimensional visualisation

## Limitations and Future Research

The numerical case studies are idealised models designed to investigate fundamental physical mechanisms and compare computational approaches.

Cross-platform agreement supports numerical consistency but does not constitute independent validation against field measurements.

Potential future developments include:

- More complex aquifer geometries.
- Heterogeneous geological formations.
- Additional transport and geochemical processes.
- Application to real hydrogeological systems.
- Further numerical validation and sensitivity studies.

## Applications

The methodology developed in this project is relevant to:

- Environmental modelling.
- Groundwater resource management.
- Water quality assessment.
- Contaminant risk analysis.
- Coastal aquifer protection.
- Scientific computing.
- Computational fluid dynamics in porous media.
- Multiphysics simulation.
- Research and development.

## Academic Information

| | |
|---|---|
| Author | Sofía Ferreiro Bello |
| Degree | MSc in Industrial Mathematics |
| Specialisation | Numerical Simulation |
| Academic year | 2025–2026 |
| Presentation date | 17 July 2026 |
| Supervisor | María González Taboada |
| Collaborating institution | CITMAga |
| Research group | M2NICA — Universidade da Coruña |
| Research framework | AquiNum — PID2023-150390OB-I00 |

## Full Master's Thesis

**Original title:**

Aplicación de modelos de flujo subterráneo y transporte de contaminantes a la simulación numérica de la dinámica y calidad de acuíferos.

**English title:**

Application of Groundwater Flow and Contaminant Transport Models to the Numerical Simulation of Aquifer Dynamics and Water Quality.

[Read the complete Master's Thesis (PDF)](./Master_Thesis_Sofia_Ferreiro_Bello.pdf)

The original thesis is written in Spanish and contains the complete mathematical derivations, numerical implementations, simulation results, figures and bibliographic references.

## Repository Status

This repository provides research documentation and a summary of the numerical methodology and results.

Source code and simulation files are not currently included.

## Acknowledgements

This research was developed in collaboration with CITMAga, within the scientific environment of the M2NICA research group at the Universidade da Coruña, with computational support from CITIC.

Special thanks to my academic supervisor, María González Taboada, for her guidance and support throughout the project.

## Author

**Sofía Ferreiro Bello**

Physics Graduate | MSc in Industrial Mathematics | PhD Student

[GitHub](https://github.com/sofiaferreiro) | [LinkedIn](https://www.linkedin.com/in/sofía-ferreiro-bello-9a2826189) | [Email](mailto:sofiaferbello@gmail.com)
