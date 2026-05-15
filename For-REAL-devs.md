# Data Standardization Summary

## Overview
All input data files have been standardized to follow a consistent naming convention and format (CSV). This improves version control, data accessibility, and code maintainability.

## Standardization Rules
1. **Format**: All data is now in CSV format (previously mixed Excel and CSV)
2. **Naming Convention**: `[Category]_[Subcategory]_[Description].csv`
   - Underscores replace spaces and special characters
   - PascalCase for readability
   - Sheet names included in filename for Excel conversions
3. **Benefits**:
   - Improved Git version control (CSV vs binary Excel)
   - Easier scripting and automated data pipelines
   - Better collaboration and reproducibility
   - Reduced dependency on openpyxl library

## Standardized Data Files

### Socioeconomic Data
- **Socioeconomic_Inputs_Population.csv** - Regional population by scenario and year
- **Socioeconomic_Inputs_GDP.csv** - Regional GDP per capita by scenario and year
- **Socioeconomic_Inputs_Inequality.csv** - Gini coefficients by region and scenario
- **Socioeconomic_Inputs_Urbanisation.csv** - Urbanization rates by region and scenario

### Demand Parameters
- **Demand_Inputs_Shape_Image.csv** - IMAGE model demand shapes
- **Demand_Inputs_Shape_ODYM.csv** - ODYM model demand shapes
- **Demand_Inputs_Buildings.csv** - Building floor area and energy parameters
- **Demand_Inputs_Water.csv** - Water demand parameters
- **Demand_Inputs_Appliances.csv** - Appliance ownership and intensity data
- **Demand_Inputs_Other.csv** - Other demand sectors
- **Demand_Inputs_Water_waste_stocks.csv** - Water and waste infrastructure stock data
- **Demand_Inputs_Model_setup.csv** - Model configuration variables
- **Demand_Inputs_Scenarios.csv** - Scenario definitions

### DLS (Decent Living Standards)
- **DLS_Kcal_Protein.csv** - Food requirements (kcal and protein) by age group

### Building Data
- **Stock_floor_data_R10_Stock&floor sheet (res urb).csv** - Urban residential building stocks
- **Stock_floor_data_R10_Stock&floor sheet (res rur).csv** - Rural residential building stocks
- **Stock_floor_data_R10_Stock&floor sheet (res agg).csv** - Aggregated residential building stocks
- **Stock_floor_data_R10_Material data.csv** - Building material intensities
- **Stock_floor_data_R10_Population historical.csv** - Historical population data
- **Stock_floor_data_R10_Population future.csv** - Future population projections
- **Stock_floor_data_R10_Sheet1.csv** - Additional stock data

### Appliances and Equipment
- **Appliances_data.csv** - Appliance penetration rates by region
- **Appliances_data_pc.csv** - Per-capita appliance data
- **Appliances_population.csv** - Population distribution data
- **Intensities_Apps_Material_2020.csv** - Material intensities for appliances
- **Intensities_Apps_Energy_2020.csv** - Energy intensities for appliances
- **Intensities_Apps_Activity_2020.csv** - Activity levels for appliances

### Climate Data
- **CDD_Monthly_Sheet1.csv** - Cooling degree days (monthly average 1991-2020)
- **CDD_Monthly_Sheet2.csv** - Alternative CDD dataset
- **CDD_Monthly_Country_names.csv** - Country mapping for CDD data
- **HDD_Monthly_Sheet1.csv** - Heating degree days (monthly average 1991-2020)
- **Regional_Monthly_Weighted_CDD_Sheet1.csv** - Regionally-weighted CDD data
- **Regional_Monthly_Weighted_HDD_Sheet1.csv** - Regionally-weighted HDD data

### Heating and Cooling Technologies
- **Heating_Cooling_Technologies_Heating_technologies_urb.csv** - Urban heating technology mix
- **Heating_Cooling_Technologies_Heating_technologies_rur.csv** - Rural heating technology mix
- **Heating_Cooling_Technologies_Cooling_technologies.csv** - Cooling technology data
- **Heating_Cooling_Technologies_Share_of_services_per_floor.csv** - Service allocation to floor space
- **Heating_Cooling_Technologies_Hour_of_services_operation.csv** - Operating hours for services

### Regional Definitions
- **R10_Regional_Definition_R10_regions.csv** - R10 region definitions
- **R10_Regional_Definition_R10_to_R26-IMAGE_correspondence.csv** - Mapping to IMAGE regions
- **R10_Regional_Definition_R10_name_variations.csv** - Alternative region names

### Transport Data
- **Transport_Modal_Parameters_Simple.csv** - Modal parameters (cost, speed, intensity)
- **Transport_Modal_Parameters.csv** - Detailed modal parameters
- **OECD_DF_ITF_Outlook_2023_Urban_Passenger.csv** - Urban passenger mode shares (OECD)
- **OECD_DF_ITF_Outlook_2023_Regional_Passenger.csv** - Regional passenger mode shares (OECD)
- **OECD_DF_ITF_Outlook_2023_International_Passenger.csv** - International passenger mode shares (OECD)
- **Transport_Infrastructure_Stock_Feuil1.csv** - Transport infrastructure stock data

### Other Data
- **SSP_Basic_Drivers_data.csv** - SSP scenario drivers (population, GDP, urbanization)

## Code Updates
The following files were updated to use the new standardized CSV filenames:
- `scripts/DLS/DLS_module.py` - Updated DLS_kcal_protein.csv → DLS_Kcal_Protein.csv
- `scripts/transport/transport_module.py` - Updated transport modal parameter and OECD file references
- `scripts/other_demand/other_demand_module.py` - Updated water_waste_stocks reference
- `scripts/data_prepper/data_prepper_module.py` - Already using standardized CSV format
- `scripts/inequality/inequality_module.py` - Updated Model_setup reference to `Demand_Inputs_Model_setup.csv`

## Module-specific data requirements

### data_prepper
Required CSV files:
- `data/Socioeconomic_Inputs_Population.csv`
- `data/Socioeconomic_Inputs_GDP.csv`
- `data/Socioeconomic_Inputs_Inequality.csv`
- `data/Socioeconomic_Inputs_Urbanisation.csv`
- `data/Demand_Inputs_Shape_Image.csv`
- `data/Demand_Inputs_Shape_ODYM.csv`
- `data/Demand_Inputs_Buildings.csv`
- `data/Demand_Inputs_Water.csv`
- `data/Demand_Inputs_Appliances.csv`
- `data/Demand_Inputs_Other.csv`
- `data/Demand_Inputs_Water_waste_stocks.csv`
- `data/Demand_Inputs_Model_setup.csv`

Expected format:
- Columns: `Scenario`, `Region`, `Variable`, `Unit`, year columns (e.g. `2025`, `2030`, ...)
- Scenarios are filtered by the model configuration and `study_frame.csv`
- The output is used by downstream modules as region-variable-year activity levels.

### DLS
Required CSV file:
- `data/DLS_Kcal_Protein.csv`

Expected format:
- Food requirements by age group
- Columns should include age categories and kcal/protein values needed to compute regional DLS intensity.

### regional_consumption
Required data:
- No direct data files; uses processed output from `data_prepper`
- Relies on `data_prepper.activity_levels` and `data_prepper.gini`

### inequality
Required CSV files:
- `data/Demand_Inputs_Model_setup.csv`
- Indirectly uses outputs from `data_prepper` (activity levels and Gini coefficients)

Expected format:
- `Sectors to extract`, `Inequality model`, and `Elasticities` columns
- The file drives distribution type selection and elasticity assumptions for each sector.

### transport
Required CSV files:
- `data/Transport_Modal_Parameters_Simple.csv`
- `data/OECD_DF_ITF_Outlook_2023_Urban_Passenger.csv`

Optional/legacy files:
- `data/Transport_Modal_Parameters.csv` (detailed modal parameters)

Expected format:
- Modal parameters file should include mode names, cost, speed, energy intensity, and other technical parameters
- OECD file should include `TIME_PERIOD`, `SCENARIO`, `Country group`, `TRANSPORT_MODE`, `OBS_VALUE`, and multiplier fields for mode share calibration.

### other_demand
Required CSV file:
- `data/Demand_Inputs_Water_waste_stocks.csv`

Expected format:
- Infrastructure stock additions and lifetimes for water and waste systems.

### industry
Required files:
- `scripts/industry/mock_demands.csv`
- `scripts/industry/production_pathways.csv`
- `scripts/industry/capacity_per_region.csv`
- `scripts/industry/processors.csv`

Legacy Excel dependencies:
- `scripts/industry/coefficient_harmonize_materials.xlsx`
- `scripts/industry/initial_material_coefficients.xlsx`
- `scripts/industry/coefs_regional_dist_production.xlsx`

Expected format:
- Industry CSVs contain material demand, production pathways, regional capacity, and processor characteristics.
- The legacy Excel files are currently used for material harmonization and initialization coefficients.

### buildings
Required data files:
- `data/Stock_floor_data_R10.xlsx` (stock, floor, material, population sheets)
- `data/Building envelope.xlsx` (building envelope and technology sheets)
- `data/Heating and cooling technologies.xlsx` (heating/cooling and service shares)
- `data/Intensities_apps.xlsx` (appliance material/energy intensities)

Current state:
- Buildings modules still rely on Excel sheets and require a targeted migration to standardized CSV files.
- Several converted CSVs already exist and can be mapped into the building module once the code is updated.

## Next Steps
1. Remove remaining Excel files once all modules have been migrated
2. Document module-specific data requirements
3. Create automated data validation scripts
4. Consider HDF5 format for large datasets if needed for performance
