***disclaimer: recently the industry module has been divided between trade and industry, and therefore a large part of what is explained here is in fact temporarily in the trade module, but I'm going to edit it once we have a more definitive configuration***

## 1. Overview
Short description of what the module does and why it exists.

## 2. Developers / Maintainers
- Original developer: Laura À. Pérez-Sánchez (@lapersanc)
- Current maintainer: Laura À. Pérez-Sánchez (@lapersanc)
- Contact: laura.perez.sanchez[at]uab.cat
- Last updated: 01/10/2026

## 3. Purpose in REAL_IAM
This module implements the Industry component of the broader model. 
Its role is to take the output of the Trade module: the activity in each sector per country of production, country of consumption and quantile, and convert it to energy use. 

## 4. Main Inputs


| Input | Type / Format | Source Module or File | Required? | Notes |
|--------|--------------|----------------------|----------|-------|
| `initial_energy_intensity` | CSV | `initial_energy_intensity_industry.csv` | Yes | Energy intensities per material/sector and energy carrier in the first year |
|` final_energy_intensity` | CSV | `final_energy_intensity_industry.csv` | Yes | Energy intensities per material/sector and energy carrier in the steady state after transition |
| `technology_transition_year` | CSV | `technology_transition_year.csv` | Yes | Year where the transition to the final energy intensity is completed. It has a p10, p50 and p90 values in order to have 3 scenarios (fast/central/slow) and the possibility to perform sensitivity analysis |
| `trade.material_prod_df` | data frame | Trade | Yes | Material demands in the current year from. Keys: sector, region, decile, material, prod_region. |
| Example input | CSV / DataFrame / Parameter | Module X | Yes | Brief explanation |

## 5. Main Outputs
| Output | Type / Format | Used By | Notes |
|--------|--------------|----------------------|----------|
|energy_state|dictionary|Energy|---|
|energy_story|df|Energy|---|

| Example output | CSV / dataframe / object | Module Y | Brief explanation |

## 6. Connections With Other Modules
Describe dependencies and relationships.

| Connected Module | Direction | What Is Exchanged | Notes |
|---|---|---|---|
| Trade | Input from | `material_prod_df` | |
| Energy | Output to | `energy_state` | |

## 7. Key Assumptions
The module works at the global level with 10 regions. It differentiates between region of consumption (following the modules that feed the industry module) and region of production, in order to allocate impacts in the UNFCCC classification and also to define well to which energy system this energy demand will provide to.
The temporal resolution is yearly, as the whole model.
Scenario assumptions:
In the current version, energy intensities are also the same for all regions. Technology transitions are deterministic and linear (adjusted a bit by demand). There are no capacity constraints.

_List assumptions made by the module, for example:_
_- Spatial scale_
_- Temporal resolution_
_- Units_
_- Scenario assumptions_
_- Data-cleaning assumptions_

## 8. Parameters / Configuration
| Parameter | Meaning | Default | Allowed Values | Notes |
|---|---|---|---|---|
|tech_transition_speed|it selects the column of `technology_transition_year` that will be activated (p10, p50, p90) in order to assume a faster or slower technological transition in industry (which year will the steady state energy intensities be reached)|fast/central/slow|---|---|

## 9. Method Summary
_Briefly explain the logic, equations, algorithms, or workflow used by the module._

The Industry module converts final material demands allocated to each region of production and sector (output of the Trade module) to energy demand in industry.

The workflow is:

1. Retrieve material production by region and production region from the trade module.
1. Calculate total global demand for each material.
1. Estimate material-specific energy intensities for the current year.
1. Apply technology transition assumptions and demand-related corrections.
1. Calculate final energy demand by energy carrier.
1. Aggregate results by consumption region, quantile, energy carrier, and production region.
1. Store both current-year results and historical trajectories.

Energy demand is calculated through energy intensities per material reference flow (in ton, units, etc.) is calculated as:

Energy Demand ierqp = Material Production ierqp × Energy Intensity ie

where i = sector, e = energy carrier, r = region of consumption, q = quantile and p = region of production

Energy intensities are estimated dynamically for each material and energy carrier, currently assuming a global average intensity that is applied across all production regions. For each material, carrier-specific intensities evolve over time through a linear interpolation between present-day and future technology-specific values, reaching the target intensity in a scenario-dependent transition year (fast, central, or slow transition pathways). This approach captures gradual technological change, such as electrification, efficiency improvements, fuel switching, or the deployment of hydrogen-based production processes.

In addition, intensity trajectories are adjusted according to changes in material demand relative to the baseline year. The rationale is that the pace of technological transition may depend on the scale of production required. When demand falls substantially, lower energy intensities can be achieved more easily, for example through higher recycled content, faster replacement of existing production capacity, or a greater penetration of best-available technologies. Conversely, when demand grows strongly, part of the production may need to rely on existing less-efficient technologies or additional marginal capacity, resulting in slightly higher average energy intensities. In the current implementation, a simple threshold-based adjustment is applied: intensities decrease by 10% when demand falls below 30% of the baseline level and increase by 10% when demand exceeds 120% of baseline demand.

The module outputs final energy demand by consumption region, quantile, production region, and energy carrier, while storing historical results for scenario analysis and visualization.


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
### 10.1. Standalone industry testing
This version of the code doesn't have standalone testing, but it has some old references from the previous version to reconstruct this feature: look for `self._use_mock` and set to `True`. Optional list of material names for the synthetic inputs, default set to `['Steel', 'Cement']`. The default `mock_value` is = 1 and the same for all the synthetic inputs.

## 11. Useful reads and references
