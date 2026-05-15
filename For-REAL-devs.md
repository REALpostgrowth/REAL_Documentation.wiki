# Cross-Platform Path Handling
## Overview

To ensure the model works seamlessly on both Windows and Linux/macOS, we've introduced a centralized path utility module (`scripts/path_utils.py`) that uses Python's `pathlib.Path` for OS-agnostic file handling.

## Why This Matters

- **Windows** uses backslashes (`\`) for paths: `data\file.csv`
- **Linux/macOS** use forward slashes (`/`) for paths: `data/file.csv`

Hard-coded path strings fail when moving code between operating systems. `pathlib.Path` automatically handles the correct separator for each OS.

## Usage in Your Code

### Importing Path Utilities

```python
from scripts.path_utils import data_path, output_path, study_frame_path, repo_path
```

### Common Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `data_path(*parts)` | Path under `data/` directory | `data_path('DLS_Kcal_Protein.csv')` |
| `output_path(*parts)` | Path under `outputs/` directory | `output_path('scenario_1', 'results.csv')` |
| `study_frame_path()` | Path to `study_frame.csv` | `study_frame_path()` |
| `repo_path(*parts)` | Path under repository root | `repo_path('scripts', 'module.py')` |

### Example: Reading a CSV File

**Old (OS-specific):**
```python
df = pd.read_csv('data/DLS_Kcal_Protein.csv')
```

**New (OS-agnostic):**
```python
from scripts.path_utils import data_path
df = pd.read_csv(data_path('DLS_Kcal_Protein.csv'))
```

### Example: Creating Output Directories

**Old (OS-specific):**
```python
import os
os.makedirs(f'outputs/{scenario_key}', exist_ok=True)
```

**New (OS-agnostic):**
```python
from scripts.path_utils import output_path
output_path(str(scenario_key)).mkdir(parents=True, exist_ok=True)
```

## Notes

- All paths return `pathlib.Path` objects, which are automatically converted to strings by pandas and other I/O functions.
- The utility module calculates `REPO_ROOT` dynamically from the location of `path_utils.py`, so paths remain valid regardless of where the code is run from.