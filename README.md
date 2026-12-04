# Road Lane Detection and Verification Under Challenging Conditions

ECE 4554/5554 Computer Vision course project, Virginia Tech, Fall 2026
Dongho Kim, Tyler Hayworth, Garrette Ritz

This repo has our project website and our code.

| Folder or file | What it is |
| --- | --- |
| `index.html`, `images/` | The project website |
| `code/Lane_detection_verification.ipynb` | Our code: all 3 parts and 14 steps, explained step by step |
| `code/photos/` | The 17 test pictures |
| `code/requirements.txt` | The Python packages the code needs |

## Run the code

You need Python 3.10 or newer, Git, and VS Code with the **Python** and **Jupyter** extensions.

1. Get the code and go into the folder:

   ```
   git clone https://github.com/garrett03vt/ECE4554-5554-Lane-Detection-Website.git
   cd ECE4554-5554-Lane-Detection-Website
   ```

2. Make a virtual environment and install the packages.

   Windows:

   ```
   python -m venv .venv
   .venv\Scripts\python -m pip install -r code\requirements.txt
   ```

   macOS or Linux:

   ```
   python3 -m venv .venv
   .venv/bin/python -m pip install -r code/requirements.txt
   ```

   If `python` is not found on Windows, use `py` instead.

3. Open the folder in VS Code (File > Open Folder), then open `code/Lane_detection_verification.ipynb`.
4. Click **Select Kernel** at the top right and pick the `.venv` environment.
5. Click **Run All**. The last cell runs every picture in `code/photos`.

To try your own picture, put it in `code/photos` and change `filename` in the notebook.
