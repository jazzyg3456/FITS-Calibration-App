========================================================================
ASTRONOMICAL FITS IMAGE CALIBRATOR - By Jazmin Elizabeth Gutierrez
========================================================================

1. WHAT THIS PROGRAM DOES
------------------------------------------------------------------------
This is a local desktop web app built with Python and Streamlit that 
calibrates raw astronomical FITS images from a telescope camera. 

It takes raw Bias, Dark, Flat, and Science frames, combines the 
calibration frames into Master Bias, Master Dark, and Normalized Master 
Flat frames, and applies standard CCD reduction math:

  Calibrated Science = (Science - Master Bias - Master Dark) / Master Flat

Once calibrated, the app displays a contrast-stretched preview and lets 
you download the clean scientific image as a new .fits file.


2. SYSTEM COMPATIBILITY & FOLDER CONTENTS
------------------------------------------------------------------------
* Cross-Platform: The main script (fits_calibrator.py) works on Windows, 
  Mac, and Linux. Users do NOT need PyCharm or any coding IDE installed—
  only Python, the four required libraries, and a standard web browser 
  (Chrome, Edge, Firefox, or Safari).
* Start_Calibrator.bat is a Windows-only one-click shortcut. Mac and 
  Linux users launch the app using a single terminal command (see below).

Files in this folder:
* fits_calibrator.py   - Main Python application code.
* Start_Calibrator.bat - Windows one-click launcher that starts the app 
                         and opens it in your web browser.
* README.txt           - This instruction manual.
* .idea                - Automatic settings folder created by PyCharm 
                         (safe to ignore).


3. FIRST-TIME SETUP (INSTALLING PYTHON & LIBRARIES)
------------------------------------------------------------------------
Minimum Requirements: Python 3.11 or higher (and macOS, or Linux, or Windows 10/11 recommended; older Windows versions might require Python 3.8 or earlier).

Step A: Install Python (if not already installed)
* Windows & Mac: Download Python 3.11+ from https://www.python.org
  (On Windows, check the box "Add Python to PATH" during installation).
* Linux (Ubuntu/Debian): Run "sudo apt update && sudo apt install python3 python3-pip"

Step B: Install Streamlit & Required Libraries (One-Time Setup)
This app requires four Python packages: streamlit (v1.34+), astropy, 
numpy, and matplotlib.

* On Windows (open PowerShell or Command Prompt and run):
    pip install streamlit astropy numpy matplotlib

* On Mac / Linux (open Terminal and run):
    pip3 install streamlit astropy numpy matplotlib


4. HOW TO RUN THE APP
------------------------------------------------------------------------
On Windows (One-Click Method):
1. Double-click "Start_Calibrator.bat" inside this folder.
2. A black terminal window will open and start the local server. 
   (Keep this window open while using the app; closing it stops the app).
3. Your default web browser will automatically open the app interface.

On Mac / Linux (or Manual Terminal Launch on Windows):
1. Open Terminal inside this project folder.
2. Run:
     streamlit run fits_calibrator.py
   (If that command is not recognized on Mac/Linux, run:
     python3 -m streamlit run fits_calibrator.py)
3. Your browser will open the local app automatically.


5. HOW TO USE THE APP
------------------------------------------------------------------------
* Upload Frames: Drag and drop your .fits, .fit, or .fts files into the 
  Bias, Dark, Flat, and Science upload boxes.
* Auto-Scanner (Sidebar): Click "Choose Folder & Scan" to let the app 
  inspect a folder, check image dimensions and exposure times, and 
  suggest which files belong in each category.
* Quick File Inspector (Sidebar): Upload specific FITS files just to 
  check their pixel stats (Min, Median, Max, Std) and likely frame type 
  without adding them to your calibration queue.
* Test & Experiment: Use the "Include" and "Preview" toggles under any 
  uploaded file to inspect individual images or exclude specific frames 
  before calibrating.
* Calibrate & Download: Click "Run Calibration" to process the active 
  frames, view the final image, and download "calibrated_science.fits".
* In-App Help: Click the "?" button in the top-right corner of the app 
  for a beginner's guide to frame types, stats columns, and chart axes.
========================================================================
