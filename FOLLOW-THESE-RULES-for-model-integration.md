-Call the start year, the actual year time step, and the final year with respectively self.model.start_year, self.model.year and self.model.horizon_year
-State of (output) variables for each module
-Story of (output) variables

**Units**

Throughout all modules, units should be consistent for consumption, production, imports and exports

Materials: Mt
Energy: TJ

**State object structure**

State objects should have a consistent structure:

dictionaries with region as the first key, quantile as the second if applicable

Inside should be dataframes, where the index is the variable (e.g., energy carrier or material category), and a 'value' column contains the data, and 'unit' column the units, which for materials and energy should match the canonical units.

**Story object structure**
(numpy array with I think variable structure, but Vivian can confirm)

**Energy carriers considered**

**Materials considered**

**Emissions considered**

**Useful ways of access shared data**

self.model.data_prepper.regions
self.quantiles, etc.
