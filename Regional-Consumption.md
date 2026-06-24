## 1. Overview
The module sets target activity-levels, and income Gini coefficients, for each region (at each timestep). It does this based upon exogenously defined scenarios, e.g., convergence scenarios where all regions reach the same average activity-levels by a particular year (and the same income Gini coefficient), or scenarios where the lowest consumers in each region reach Decent Living Standards by a given target year.

## 2. Developers / Maintainers
- Original developer: Joel Millward-Hopkins
- Current maintainer: TBC
- Contact:
- Last updated:

## 3. Purpose in REAL_IAM
This module is upstream of all other modules, aside from the DLS module (and the data prepper that is run prior to any model run). The regional activity levels it produces as targets (and the income Gini coefficients) are thus passed to all other modules to work with for a given timestep. These activity-levels are understood as _targets_, as they can be overidden by constraints implemented in other modules.

## 4. Main Inputs
| Input | Type / Format | Source Module or File | Required? | Notes |
|---|---|---|---|---|
| consumption_scenario | Dictionary | TBC | yes | A dictionary specifying and parameterising the exogenous scenario |
| convergence_levels | Dictionary | TBC | Optional | A dictionary specifying convergence levels if a convergence scenarios is being ran |
| gini_scenario | Dictionary | TBC | Yes | A dictionary specifying and parameterising the exogenous scenario for income Gini evolution |

## 5. Main Outputs
| Output | Type / Format | Used By | Notes |
|---|---|---|---|
| activity_state | Dictionary | All downstream modules | This contains target activity levels for all demand sectors in all regions in the given year |
| gini_state | Dictionary | Inequality module | This contains Gini coefficients for all regions in the given year |

## 6. Connections With Other Modules
As the second-most upstream of all modules, it has numerous interconnections.

For a worked example, consider a scenario that aims for all world regions to converge, such that by 2080, activity-levels in each are 2x the minimum required to meet Decent Living Standards. The model flow for a given year is as follows:

1. The DLS module produces estimates of how much residential floorspace, for example, is needed on average (in m2/capita), to meet decent living standards in each region.
2. The regional consumption module can access both this DLS level and the average floorspace in each region in the previous year; from these, it can calculate how much average floorspace in each region should change this year to be on track to meet 2x DLS levels by 2080.
3. All downstream modules can then access these target activity-levels for each region: the inequality module can estimate how regions' residential floorspace may be distributed across income deciles within each region; the buildings module can use these target regional activity levels to calculate how much additional floorspace must be added to the stock in a given region, and if this stock increase is historically unpreceedented, or could apply a constraint, thus deeming the target floorspace of the regional consumption module unrealistic and overriting it.

| Connected Module | Direction | What Is Exchanged | Notes |
|---|---|---|---|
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

Main methods:

    calculate_activity_levels():
        This method makes a copy of the previous years activity-levels, across
        regions and sectors, then recalculates these for the present timestep.
        Currently, two scenarios are implemented:
            
            1) A simple convergence scenario, where all regions converge
               linearly, by a given year, to specified multiples of their DLS
               levels, where levels exist, and the given values where they
               don't. For example:
                   i) passenger mobility may be set to converge to 2*DLS by
                      2050 in every region;
                   ii) military footprints may be set to converge to X t/cap.
        
            2) A DLS-based floor, where the lowest consumers in all regions
               converge to DLS levels (or specified multiples, as above) by a
               target year. In this scenario, targets for non-DLS sectors are
               achieved by regions' averages, not their bottom quantiles.
    
    calculate_ginis():
        This method makes a copy of the previous years income Gini coefficients
        by region, then recalculates these for the present timestep. Currently
        only a simple convergence scenario is implemented, where all regions
        converge linearly, by a given year, to a specified Gini coefficient.
        
        The scenario parameters are currently specified as instance attributes;
        this needs be improved, and other scenario designs must be developed.
        
Standard and/or minor methods:

    extract_initial_year():
        This simply extracts activity-levels and Gini coefficients for the
        initial year, and assigns these as attributes whenever the class is
        instantiated.
        
    dict_to_output():
        This converts the dictionary for the module state in each year into a
        dataframe with year and region columns.
        
    compute_step():
        This calls the calculate_activity_levels and calculate_ginis methods to
        compute the new outputs at each timestep and add these to the output
        state dictionaries, then calls dict_to_output to update the output dfs.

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
