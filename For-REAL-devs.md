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
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
