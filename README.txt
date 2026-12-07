CENG463 Take-Home Midterm
Ekin Toraman - 320201112
=====================================================================

1. EXTRACT THE ZIP FILE FIRST
---------------------------------------------------------------------
The notebooks cannot be run from inside the zip file. Extract
CENG463_Midterm_320201112.zip into a folder first (right-click ->
"Extract All..." on Windows). After extracting, keep all files in the
SAME folder; the notebooks read the datasets from the folder they are
in.

Files:
  Q1_2_4_5-sourceCode.ipynb        Questions 1, 2, 4 and 5
                                   (student depression classification)
  Q3-sourceCode.ipynb              Question 3 (Spotify regression)
  Student_Depression_Dataset.csv   dataset used by Q1_2_4_5-sourceCode.ipynb
  spotify-2023.csv                 dataset used by Q3-sourceCode.ipynb
  requirements.txt                 library versions used for the results
  environment.txt                  hardware / software of the original run
  README.txt                       this file
  report/                          report.pdf, its LaTeX source report.tex
                                   and the figures/ folder it uses


2. ANACONDA ENVIRONMENT
---------------------------------------------------------------------
The code needs an Anaconda (or Miniconda) environment with Python 3.13.
The results in the report were produced with Python 3.13.5 on Windows 11.

Open "Anaconda Prompt", go to the extracted folder, then run:

  conda create -n ceng463 python=3.13
  conda activate ceng463
  pip install -r requirements.txt

(cd "path\to\extracted\folder" before the pip command so that pip finds
requirements.txt.)


3. LIBRARIES USED IN THE CODE
---------------------------------------------------------------------
Third-party libraries (installed by requirements.txt):

  Library        Version used   Used in
  -------------  ------------   ----------------------------------------
  numpy          2.3.3          both notebooks
  pandas         2.2.3          both notebooks
  matplotlib     3.10.6         both notebooks (all figures)
  scikit-learn   1.6.1          both notebooks (pipelines, models, CV,
                                metrics, permutation importance)
  scipy          1.16.2         Q1_2_4_5-sourceCode.ipynb (chi-square /
                                Cramer's V, point-biserial and
                                Spearman correlation)
  notebook       7.5.7          to open and run the .ipynb files
  ipykernel      7.2.0          Jupyter kernel for Python

  psutil         (optional)     only used to print the RAM size and the
                                number of CPU cores in the environment
                                summary; the notebooks still run
                                without it. It is already included in
                                Anaconda; otherwise: pip install psutil

scikit-learn must be version 1.3 or newer (TargetEncoder is used in
Question 1). Using the versions listed above is recommended, because
other versions can give slightly different numbers.

Python standard library modules (no installation needed):
  os, sys, platform, datetime, time, warnings, json, hashlib, pathlib,
  importlib.metadata


4. HOW TO RUN
---------------------------------------------------------------------
In Anaconda Prompt, with the environment activated and inside the
extracted folder:

  jupyter notebook

Open each notebook and choose Kernel -> Restart & Run All. Every
notebook runs from top to bottom without manual steps. To run both
notebooks from the command line instead:

  jupyter nbconvert --to notebook --execute --inplace Q1_2_4_5-sourceCode.ipynb
  jupyter nbconvert --to notebook --execute --inplace Q3-sourceCode.ipynb

Notes:
  - Random seeds are fixed (23 and 123 in Q1_2_4_5-sourceCode.ipynb,
    37 in Q3-sourceCode.ipynb), so the results are reproducible. Only measured
    training/prediction times change from run to run.
  - The test-set evaluation cell in Q1_2_4_5-sourceCode.ipynb (Q5e) is
    protected so that it runs only once per session; use
    Restart & Run All to run it again.



5. OUTPUTS
---------------------------------------------------------------------
  Q1_2_4_5-sourceCode.ipynb  writes figures to  outputs/figures/
                             and tables to      outputs/tables/
                             (including q5e_frozen_config.json, the
                             frozen model settings used for the final
                             test evaluation)
  Q3-sourceCode.ipynb        writes figures to  figures/

These folders are created next to the notebooks when they are run.

Both notebooks also (re)write requirements.txt and environment.txt in
the same folder at the end of the run.
