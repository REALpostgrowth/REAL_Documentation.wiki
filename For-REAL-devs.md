# Installation (cloning the repo for the first time)

1. Clone the repository and open the project folder:
   ```bash
   git clone <repository-url>
   cd REAL_IAM
   ```

2. Create a Python virtual environment named `venv`.

   Use only one environment folder for this project. If you use VS Code, make sure it selects this same `venv` interpreter.

   - On Windows PowerShell:
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
   - On Windows Command Prompt:
     ```cmd
     python -m venv venv
     .\venv\Scripts\activate.bat
     ```
   - On macOS/Linux:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

   After activation, your terminal prompt should usually show `(venv)`.

3. Install all required Python packages:
   ```bash
   python -m pip install -r requirements.txt
   ```

   This installs the packages listed in `requirements.txt`, including `pandas`, `numpy`, `scipy`, `openpyxl`, and `pyomo`.

4. Optional: install Jupyter for notebook use:
   ```bash
   python -m pip install jupyter
   ```

5. If you use Visual Studio Code:
   1. Press `Ctrl + Shift + P`.
   2. Select `Python: Select Interpreter`.
   3. Choose the interpreter inside this project:
      ```text
      REAL_IAM\venv\Scripts\python.exe
      ```
   4. Open a new VS Code terminal and check that it shows `(venv)`.

6. Run the main script:
   ```bash
   python run_script2.py
   ```

If Python reports `ModuleNotFoundError`, check that you are using the `venv` interpreter and reinstall the dependencies with `python -m pip install -r requirements.txt`.

Make sure that your .gitignore includes `.venv` so you do not push the `venv` folder to GitHub
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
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


# Git hub working flow
This is a workflow to be sure that: 

- you work with the last code version   

-you don’t erase the work of others 

 

    Develop & Commit Locally 

    Make changes, run tests, and git commit them to your local feature branch. 

    Status: Changes are safe on your computer but not on the server yet. 

    Push to Remote  

    click "Push origin" in GitHub Desktop. 

    Why: This backs up your work and allows others to see your progress. 

    Crucial Note: Do not merge yet. Just push. 

    The "Sync" Step  

    Before you initiate the merge into main, you must update your feature branch with the very latest changes from main. 

    In GitHub Desktop: 

    Switch to main branch -> Click Pull origin. (sometimes this is optional...) 

    Switch back to your feature branch. 

    Click Branch/Update from main  

    What this does: It merges the latest main (including changes made by others while you were working) into your feature branch. 

    Conflict Check: If others changed the same files you did, GitHub Desktop will ask you to resolve conflicts now, not later. 

    Final Push (If you had conflicts) 

    If you resolved conflicts in Step 3, you must commit and then git push your feature branch again to update the remote version. 

    Merge to Main 

    Now, go to GitHub (website) or use GitHub Desktop to merge your feature branch into main. 

    Result: Since your branch already contains the latest main changes (from Step 3), the merge will be clean, and no files will be overwritten. 

 

