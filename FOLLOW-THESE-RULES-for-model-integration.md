**Canonical Units**

Throughout all modules, units should be consistent for consumption, production, imports and exports

* Materials: **Mt**
* Energy: **TJ**

**State object structure**

State objects should have a consistent structure:

* Type: Dictionaries
* Keys: first is **Region**, second is **Quantile**, if applicable.
* Leaf: dataframes, where the index is the variable (e.g., energy carrier or material category), and a **'value'** column contains the data, and **'unit'** column the units, which for materials and energy should match the canonical units

**Story object structure**

numpy array with dim 1 region, dim 2 quantiles, dim 3 the subcategory (e.g passenger modes), dim 4 the years. Use the method from the module parent class (with super() )

**Energy carriers considered**

_To finish, details in module class_

**Materials considered**

_To finish, details in module class_

**Emissions considered**

_To finish, details in module class_

**Other shared assumptions**

_To finish, including, e.g., conversion factors for materials (like concrete to cement) and energy (gasoline to crude oil)_

**Useful ways of access shared data**

All attributes in the (parent) module class are inherited, so can be accessed simply via: self.attribute_name

Attributes in the model class must be accessed via self.model.attribute_name

Attributes from other modules are accessed via self.model.module_name.attribute_name

Below are some key attributes and how to access these:

* self.model.data_prepper.regions
* self.quantiles, etc.


_Notes to be integrated into the above_

-Call the start year, the actual year time step, and the final year with respectively self.model.start_year, self.model.year and self.model.horizon_year

-State of (output) variables for each module

-Story of (output) variables
