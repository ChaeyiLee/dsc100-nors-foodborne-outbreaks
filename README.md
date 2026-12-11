# DSC 100 Final Project: Foodborne Outbreak Size (CDC NORS, 2009-2023)

**Author:** Chaeyi Lee

This project analyzes reported foodborne disease outbreaks from the CDC's National Outbreak Reporting System (NORS). It explores what explains the number of reported illnesses per outbreak, and it compares two models, OLS linear regression and Ridge regression, using cross-validation on a log-transformed target.

## Files in this repository
| File | Description |
|:--|:--|
| `Chaeyi_Lee_DSC_100_Final_Project_Final_Submission.ipynb` | The full report and code (already run, so the outputs are visible when you open it). |
| `NORS_20261106.csv` | The CDC NORS download used by the notebook. It must be in the **same folder** as the notebook. |
| `README.md` | These instructions. |

## Data source
CDC National Outbreak Reporting System (NORS): https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x/about_data

## How to run the notebook

The notebook needs Python 3 with these packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, and `scikit-learn`. Choose the option that matches your workflow.

### Option A: JupyterHub
1. Download the two files from this repository (on GitHub, open each file and click the download button, or use **Code > Download ZIP** and unzip it on your computer).
2. Log in to JupyterHub. In the file browser on the left, go to the folder where you want to work.
3. Click the **Upload** button (up-arrow icon) and upload **both** the notebook and `NORS_20261106.csv`. Check that they appear side by side in the same folder.
4. Open the notebook by double-clicking it.
5. Choose **Kernel > Restart Kernel and Run All Cells** (in some versions: **Kernel > Restart & Run All**).

**If you see `ModuleNotFoundError`:** a package is missing from your JupyterHub environment. Add a new code cell at the very top of the notebook, run it once, then restart the kernel and run all cells again:

```python
%pip install numpy pandas matplotlib seaborn scikit-learn
```

**If you see `FileNotFoundError: NORS_20261106.csv`:** the CSV is not in the same folder as the notebook. Upload it to that folder, or move it there with the file browser (right-click, then Cut and Paste).

### Option B: Google Colab
1. Go to https://colab.research.google.com and choose **File > Upload notebook**.
2. Upload the notebook, then click the folder icon on the left and upload `NORS_20261106.csv` to the default folder (`/content`).
3. Choose **Runtime > Run all**.

### Option C: Jupyter on your own computer
1. Put the notebook and `NORS_20261106.csv` in the same folder.
2. Install the packages once: `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`
3. Start Jupyter (`jupyter notebook`), open the notebook, and choose **Kernel > Restart & Run All**.

## Reproducibility
All random steps use fixed seeds (`np.random.seed(42)` and `random_state = 42`), so you should get the same numbers each time you run the notebook. The notebook never modifies the original CSV file.

## Notebook map
1. Introduction
2. Data acquisition and initial exploration
3. Data cleaning and preparation
4. Exploratory data analysis (including 4.3.1 on 2020 and 4.8 on the linear time trend)
5. Summary of EDA findings and modeling plan
6. Methods
7. Results (including 7.4 time specification, 7.5 error analysis, 7.6 coefficient changes, 7.8 2020 follow-up)
8. Conclusion
9. References

The notebook begins with a **Revision Log**. Text that is new or revised since Check-in 2 is written in *italics*.
