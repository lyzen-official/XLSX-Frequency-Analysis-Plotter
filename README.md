# XLSX-Frequency-Analysis-Plotter
A desktop application built with Python (CustomTkinter, Pandas, Matplotlib) for loading, plotting, and analyzing experimental data from .xlsx files. It automatically sorts files by date to establish a stable baseline, then generates comparative bar charts for RMSD %, MAPD %, and Correlation (R).

Features

Modern UI: Built with CustomTkinter for a clean, modern look.

Multi-File Loading: Load one or more .xlsx files at once.

Automatic Baseline: Automatically sorts loaded files by modification date, using the oldest file as the stable baseline for all comparisons.

Interactive Line Plots:

Plot Frequency vs. G (Conductance) for all files.

Plot Frequency vs. B (Susceptance) for all files.

All plots are interactive (zoom, pan, save) thanks to Matplotlib.

Statistical Analysis (Bar Charts):

Plot RMSD % (Bar): A single bar for each test file showing the Root Mean Square Deviation percentage against the baseline. (100 - 100 * NRMSE)

Plot MAPD % (Bar): A single bar for each test file showing the Mean Absolute Percentage Deviation against the baseline. (100 - MAPD)

Plot Correlation (R) (Bar): A single bar for each test file showing the Pearson Correlation Coefficient (R) against the baseline.

Tech Stack

Python 3

CustomTkinter: For the user interface.

Pandas: For loading and managing Excel data.

NumPy: For all mathematical and statistical calculations.

Matplotlib: For embedding interactive plots within the UI.

How to Run

Clone the repository:

git clone [https://github.com/YourUsername/YourRepoName.git](https://github.com/YourUsername/YourRepoName.git)
cd YourRepoName


Create a virtual environment (Recommended):

python -m venv venv
venv\Scripts\activate  # On Windows
source venv/bin/activate  # On macOS/Linux


Install dependencies:

pip install customtkinter pandas openpyxl matplotlib numpy


Run the application:

python plotter.py


How to Build an Executable

You can package this application into a single .exe file using PyInstaller.

Install PyInstaller:

pip install pyinstaller


Run the build command:
Note: You must find the path to your customtkinter library first.

# (Find your customtkinter path first, then run)
pyinstaller --onefile --windowed --add-data "path/to/customtkinter;customtkinter" plotter_app.py


Your .exe file will be in the dist folder.
