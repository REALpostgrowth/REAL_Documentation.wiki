## 1. Overview
Short description of what the module does and why it exists.

## 2. Developers / Maintainers
- Original developer: Aljoša Slameršak (@Yoshi3000)
- Current maintainer: Aljoša Slameršak (@Yoshi3000)
- Contact: aljosa.slamersak@uab.cat
- Last updated: 07/10/2026

## 3. Purpose in REAL_IAM
The buildings module estimates the material requirements for the build-out and maintenance of the building stock. It also estimates energy requirements associated with energy services in the homes and commercial buildings. It tracks access to housing and energy services across ten population quantiles over time in each region, and is used to analyse the evolution of decent living gaps under different scenarios.

## 4. Main Inputs
Floor space and Stocks are homogenised in such a way that source data for floor space from Marinova is homogenised with the material data for construction. We adjust the floor space data in such a way that there are no major year-to-yar deviations in material intensity of newly constructed floors.

| Input | Type / Format | Source Module or File | Required? | Notes |
| --- | --- | --- | --- | --- |
| Historical floor space (m²) | CSV | `Stock_floor_data_R10` | Yes | Source: Marinova et al., 2020 for Residential Buildings; Deetman et al., 2020 for Non-residential buildings |
| Historical stocks (Gt) | CSV | `Stock_floor_data_R10` | Yes | Source: Wiedenhofer, 2024 |
| Weibull parameters for replacement dynamics | CSV for a list of parameters | `Building envelope` | Yes | Source: Mastrucci et al., 2019; Mastrucci et al., 2021 (MESSAGEix- Buildings) |
| Transmittance parameters | CSV for a list of parameters | `Building envelope` | Yes | Source: Mastrucci et al., 2019; Mastrucci et al., 2021 (MESSAGEix- Buildings) |
| Shares of single- and multiple-family buildings | CSV for a list of parameters | `Building envelope` | Yes | Source: Mastrucci et al., 2019; Mastrucci et al., 2021 (MESSAGEix- Buildings) |
| Heating and cooling tech | CSV for a list of parameters | `Heating and cooling technologies` | Yes | Source: Different sources for technology shares, Mastrucci et al., 2021 (MESSAGEix- Buildings) and own assumptions|
| Energy and Material requirements for appliances | CSV | `Intensities_apps` | Yes | Source: Bento, 2023 |

| Example input | CSV / dataframe / parameter | Module X | Yes | Brief explanation |

## 5. Main Outputs
| Output | Type / Format | Used By | Notes |
|---|---|---|---|
| `self.Material_demand_histr` | dataframe | Industry | Total material requirements for appliances |
| `self.Energy_demand_hist` | dataframe | Energy | Total energy requirements for appliances |

| Example output | CSV / dataframe / object | Module Y | Brief explanation |

## 6. Connections With Other Modules
Describe dependencies and relationships.

| Connected Module | Direction | What Is Exchanged | Notes |
|---|---|---|---|
| Regional Consumption | Input from | Desired Floor Space | This module specifies the desired aggregate floor space, my module specifies if this can be provided |
| Inequality | Input from | inequality_state[region][quantile]| Floor space and appliance ownership per quantile |


| Module A | Input from | Data / parameters | |
| Module B | Output to | Results / indicators | |

## 7. Key Assumptions
List assumptions made by the module, for example:
- Spatial scale
- Temporal resolution
- Units
- Scenario assumptions
- Data-cleaning assumptions

## 8. Parameters / Configuration
| Parameter | Meaning | Default | Allowed Values | Notes |
|---|---|---|---|---|

## 9. Method Summary
Briefly explain the logic, equations, algorithms, or workflow used by the module.

## 10. How To Run
```bash
# Example command or script
# DLS
# inequality
# regional_consumption
# buildings
# industry
# labour
# AFOLU
# other_demand
```


## 11. Useful reads and references
