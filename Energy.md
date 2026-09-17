## 1. Overview
The Energy Supply Module handles the electricity generation sector of the REAL-IAM framework. It dynamically aggregates bottom-up final electricity demand from upstream sectors, determines the evolving technology mix (renewables vs. fossil fuels) based on empirically grounded baselines and exogenous scenarios, and calculates the resulting physical requirements, including primary energy inputs and installed physical capacity (GW).

## 2. Developers / Maintainers
- **Original developer:** Yannick Oswald 
- **Current maintainer:** REAL Team
- **Contact:** y-oswald@web.de
- **Last updated:** September 11, 2026

## 3. Purpose in REAL_IAM
This module bridges the gap between end-use energy demand and physical energy supply. It ensures strict energy accounting, converting aggregate "at-the-plug" electricity demand into secondary generation requirements, primary energy, and generation capacity. It also simulates the transition of the grid toward renewable energy.

## 4. Main Inputs
| Input | Type / Format | Source Module or File | Required? | Notes |
|---|---|---|---|---|
| `energy_state` (Electricity) | Nested dict (Region/Quantile/DF) | `buildings`, `transport`, `industry`, `other_demand`, `labour` | Yes | Disaggregated final electricity demand. |
| Scenario Target Year ($t_{target}$) | Parameter (Int) | Exogenous Scenario Data | Yes | E.g., 2050 or 2100. |
| Target Generation Share ($s_i$) | Parameter (Float) | Exogenous Scenario Data | Yes | Percentage share for each carrier at $t_{target}$. |
| Total Target Demand ($D_{target}$) | Parameter (Float) | Exogenous Scenario Data | Yes | Absolute demand reference used *only* for curve calibration. |
| Empirical Growth Rates ($g_0$) | Parameter (Float) | Historic Data / Prepper | Yes | Base-year growth rate for each energy carrier. |
| `data_to_load_for_energy_mappings.csv` | CSV File | `data/energy/` | Yes | Contains physical constants, thermal efficiencies, regional capacity factors, emission factor mappings, and lifecycle upstream emission rates. |

## 5. Main Outputs
| Output | Type / Format | Used By | Notes |
|---|---|---|---|
| `energy_state` | Nested dict | Downstream Modules | Allocated generation (TWh) by region and quantile. |
| `material_state` | Nested dict | Downstream Modules | Material resource footprints for grid infrastructure? NOT DONE YET |
| `capacity_state` | Nested dict | Downstream Modules | Required installed capacity (GW) by region/quantile. |


## 6. Connections With Other Modules
| Connected Module | Direction | What Is Exchanged | Notes |
|---|---|---|---|
| `buildings`, `transport`, `industry`, `other_demand`, `labour` | Input from | Final electricity demand (TWh, TJ, GJ, MJ) | Dynamic demand aggregated per timestep. |
| Inequality / Downstream | Output to | `energy_state`, `capacity_state` | Quantile-level footprint distributions. |

## 7. Key Assumptions
- **Trajectory Dynamics:** Renewable energy carriers (including nuclear) follow S-curve dynamics (accelerating then saturating). Fossil fuel carriers follow a linear phase-out trajectory, peaking in the near future and declining toward zero.
- **Optimization Constraint ($c$ vs $k$):** In the renewable S-curve equation, the acceleration parameter $c$ is strictly fixed, while the decay parameter $k$ is optimized. Allowing both to vary would create infinite solutions; $k$ is chosen as the free variable because it dictates the saturation level.
- **Fossil Phase-Out Penalty:** This is just a technical issue. For fossil fuels targeting a complete phase-out (target = 0), a heavy algorithmic penalty ($1 \times 10^9$) is applied if the simulated trajectory reaches zero prematurely. This forces the solver to yield a managed decline extending exactly to the target year. Without a penalty, the solver might randomly pick a $\lambda$ that causes coal to completely vanish by 2032, triggering a massive, unrealistic shock.
- **Runtime Decoupling (Dynamic Scaling):** The absolute energy targets ($D_{target}$) from exogenous scenarios are *only* used to calibrate the shape of the technology mix curves. During runtime, actual generation volumes are scaled dynamically to match endogenous bottom-up demand.
- **Grid Stability:** Grid transmission losses are assumed to be a constant flat rate ($\eta_{loss} = 7\%$) globally.
- **Capacity Factors:** Installed capacity calculations rely on constant, region-specific capacity factors that average out climate variability and maintenance downtime over the year.

## 8. Parameters / Configuration
| Parameter | Meaning | Default | Allowed Values | Notes |
|---|---|---|---|---|
| `transmission_loss_factor` ($\eta_{loss}$) | Grid efficiency loss | 0.07 | 0.0 - 1.0 | Scales final demand to secondary generation. |
| `thermal_efficiencies` | Primary energy conversion | Carrier specific | 0.0 - 1.0 | Penalizes combustible carriers (e.g., Coal = 0.38). |


### Transition Curve Parameters

| Parameter | Meaning | Low Ambition (Slow Transition) | High Ambition (Rapid Transition) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **$V_0$** | Initial baseline volume | *Empirical* | *Empirical* | Exogenous starting condition in the base year (TJ). |
| **$g_0$** | Initial empirical growth rate | **~0.05** (Renewables)<br>**> 0.0** (Fossils) | **> 0.20** (Renewables)<br>**< 0.0** (Fossils) | Current trajectory. Renewables start fast; fossils are forced into immediate decline. |
| **$c$** | Renewable momentum | **0.01 - 0.03** | **0.05 - 0.15** | Captures positive feedback (e.g., Wright's Law). Higher values allow growth to accelerate before saturating. |
| **$k$** | Renewable saturation limit | *Optimized (High)* | *Optimized (Low)* | Solved endogenously. A highly constrained grid forces a large $k$, halting exponential growth early. |
| **$\lambda$** | Fossil phase-out inertia | **> 50.0** (High structural lock-in) | **5.0 - 15.0** (Low structural lock-in) | Denominator in the penalty term. A small $\lambda$ drags the growth rate negative very quickly, forcing rapid retirement. |

## 9. Method Summary

The module executes generation modeling in two distinct phases: exogenous scenario calibration (Step 1-4) and endogenous runtime scaling (Step 5-6).

### 9.1 Modeling Renewable Trajectories
Growth rates for renewables $g(t)$ surge before decaying to zero, modeled via a modified Gaussian function:

$$g(t) = g_0 \cdot \exp\left[ c(t-t_0) - k(t-t_0)^2 \right]$$

Where $g_0$ is the base-year growth rate and $t_0$ is the base year. The time at which the growth rate reaches its global maximum occurs exactly at $t_{peak} = t_0 + \frac{c}{2k}$. The total energy generated from a renewable source $RE_t$ is updated discretely:

$$RE_t = RE_{t-1} \left( 1 + g_0 \cdot \exp\left[ c(t-t_0) - k(t-t_0)^2 \right] \right)$$

### 9.2 Modeling Fossil Fuel Trajectories
Fossil fuels are modeled using a linear phase-out growth rate:

$$g(t) = g_0 - \frac{t - t_0}{\lambda}$$

The peak year $t_{peak}$ occurs the moment the growth rate crosses zero ($t_{peak} = t_0 + g_0 \cdot \lambda$). The absolute generation volume $FE_t$ contracts when the rate becomes negative, bound by zero:

$$FE_t = \max\left(0, FE_{t-1} \left[ 1 + g_0 - \frac{t - t_0}{\lambda} \right]\right)$$

### 9.3 Scenario Calibration Algorithm
To connect empirical baselines to future scenario targets, the model utilizes `scipy.optimize` (Brent's algorithm). For every carrier $i$, the target energy volume $E_{i}^*$ at the target year is established:

$$E_{i}^* = s_i \cdot D_{target}$$

The solver minimizes a squared-error loss function $L(x_i)$ by adjusting the shape parameter $x_i$ ($k$ for renewables, $\lambda$ for fossils) to match the target:

$$L(x_i) = \left( \hat{E}_{i, t_{target}}(x_i) - E_{i}^* \right)^2$$

Once optimized, the relative share $s_{i,t}$ for any carrier at any intermediate year $t$ is normalized against the sum of all simulated carriers:

$$s_{i,t} = \frac{\hat{E}_{i,t}(x_i^*)}{\sum_{j} \hat{E}_{j,t}(x_j^*)}$$

### 9.4 Dynamic Scaling to Endogenous Demand
To ensure strict energy/material balance across the REAL-IAM framework, the absolute volumes Ê<sub>i,t</sub> are **not** used at runtime. Instead, final electricity demand D<sub>final,t</sub> is aggregated from upstream sectors and converted to secondary generation demand D<sub>sec,t</sub> via the loss factor &eta;<sub>loss</sub>::

$$D_{sec, t} = \frac{D_{final, t}}{1 - \eta_{loss}}$$

The actual allocated generation $E_{i,t}^{actual}$ is calculated by multiplying the theoretical calibrated share by the dynamic endogenous demand:

$$E_{i,t}^{actual} = s_{i,t} \cdot D_{sec, t}$$

### 9.5 Physical Derivations (Capacity & Primary Energy)
The module reasons backward from final energy to determine physical requirements. Primary energy is derived by dividing secondary generation by thermal efficiency. Installed capacity (GW) is calculated using region-specific capacity factors ($CF$) based on an 8,760-hour non-leap year:

$$Capacity\ (GW) = \frac{Generation\ (TWh)}{8.76 \times CF}$$

**Thermal Efficiencies**
Combustible carriers are penalized by their thermal conversion efficiencies to calculate raw primary fuel requirements. 

| Energy Carrier | Thermal Efficiency |
|---|---|
| Gas | 45% |
| Coal | 38% |
| Oil | 35% |
| Liquid Biomass | 35% |
| Solid Biomass | 30% |

> Non-combustible renewables (e.g., Solar, Wind, Hydro, Nuclear) do not undergo thermal conversion in this module and operate at a 1:1 ratio (efficiency = 100%) for accounting purposes.

**Capacity Factors**
Capacity factors represent the long-run annual generation potential, accounting for weather intermittency, maintenance availability, and grid curtailment. The module defines distinct capacity factors across 10 global IAM regions (e.g., UPV is 25% in Africa but 13% in Europe). 

Below is a snapshot of the **World** average baseline parameters used in the model:

| Generation Carrier | World Average Capacity Factor |
|---|---|
| Nuclear | 90% |
| Coal | 60% |
| Gas | 50% |
| Liquid Biomass | 50% |
| Hydro | 45% |
| Offshore Wind | 45% |
| Onshore Wind | 35% |
| Oil | 30% |
| Utility Solar PV (UPV) | 20% |
| Distributed Solar PV (DPV) | 15% |

### 9.6 Material Footprint Derivation
To track the physical resource implications of the evolving grid, the module calculates the material footprints (e.g., steel, concrete, aluminum, copper, neodymium) required to build and maintain the installed generation capacity. 

**Source Data:**
Material intensity parameters are sourced from Deetman et al. (2021). This dataset provides material intensities in ton/MW peak capacity for 27 distinct electricity generation technologies used in the IMAGE/TIMER integrated assessment framework.

**Technology Mapping Logic:**
Because the REAL-IAM framework aggregates energy generation into a streamlined set of primary carriers to maintain agent predictability, a many-to-one dictionary maps the 27 highly specific technologies from the Deetman dataset to the module's endogenous energy carriers. 

*   **Direct Matches:** Standard technologies map identically to their IAM carriers (e.g., `Wind onshore` $\rightarrow$ `Onshore`, `Hydro` $\rightarrow$ `Hydro`).
*   **Behavioral Proxies:** Technologies lacking a direct 1:1 match are assigned based on operating behavior and capacity factor profiles. For example, `Waste` and `Other Renewables` (such as geothermal) operate as dispatchable thermal plants; they are mapped to `Solid_Biomass` to preserve a steady baseload profile rather than being mismatched with intermittent renewables. `CSP` is mathematically mapped to `UPV`.
*   **Primary Feedstock Grouping:** Variants incorporating Combined Heat and Power (CHP) or Carbon Capture and Storage (CCS) are mapped strictly to their primary underlying fuel carrier. For example, both `IGCC` (Integrated Gasification Combined Cycle) and `Coal + CCS` map to `Coal`, ensuring that upstream primary energy accounting correctly reflects the root feedstock being consumed.

## 10. How To Run
```bash
# The module is instantiated and executed dynamically by the overarching model runner.
# Ensure upstream modules are executed prior to triggering the supply compute step.

# 1. Initialize with target demand and bounds
energy_supply = EnergySupplyModule(model=REAL_IAM, total_target_demand=60000)

# 2. Run calibration for carriers (Exogenous Setup Phase)
energy_supply.calibrate_and_add_carrier(name='UPV', carrier_type='renewable', V0=1500, target_share_pct=40, g0=0.15, fixed_param=0.02)

# 3. Execute runtime step (Endogenous Loop)
energy_state, material_state = energy_supply.compute_step()
```

## 11. Useful reads and references

Zhu, Z., Mao, H., Yu, R. et al. (2026). Integrated planning of net-zero power systems for all. Nat Energy. https://doi.org/10.1038/s41560-026-02054-1

SciPy Optimization Documentation (Brent's Algorithm): https://docs.scipy.org/doc/scipy/reference/optimize.html

Deetman, S., de Boer, H. S., Van Engelenburg, M., van der Voet, E., & van Vuuren, D. P. (2021). Projected material requirements for the global electricity infrastructure – generation, transmission and storage. *Resources, Conservation and Recycling*, 164, 105200. https://doi.org/10.1016/j.resconrec.2020.105200
