# DSC 100 Final Project: Foodborne Outbreak Size (CDC NORS, 2009-2023)

**Author:** Chaeyi Lee

## What this repository contains
- `Chaeyi_Lee_DSC_100_Final_Project_Final_Submission.ipynb`: the full report and code (already run, with outputs).
- `NORS_20261106.csv`: the CDC NORS download used by the notebook (add this file to the repository, next to the notebook).

## How to run
1. Put the notebook and `NORS_20261106.csv` in the same folder.
2. Install the packages: `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`
3. Open the notebook and choose Kernel > Restart & Run All.
4. All random steps use fixed seeds (`np.random.seed(42)`, `random_state = 42`), so results are reproducible.

## Data source
CDC National Outbreak Reporting System (NORS): https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x/about_data

## Notebook map
1 Introduction | 2 Data acquisition | 3 Cleaning | 4 EDA (incl. 4.3.1 on 2020, 4.8 on linearity) | 5 EDA summary | 6 Methods | 7 Results (7.4 time specification, 7.5 error analysis, 7.6 coefficient changes, 7.8 2020 follow-up) | 8 Conclusion | 9 References
