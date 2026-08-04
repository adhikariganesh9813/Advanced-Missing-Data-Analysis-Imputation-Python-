# Advanced Missing Data Analysis & Imputation (Python) - Missing Data Handling

End-to-end notebooks covering advanced missing-data detection and imputation strategies on an Excel dataset. The project explores custom missing-value markers, summary reporting, visualization, statistical imputation, encoding, and KNN-based imputation.

## Dataset
- `D Example 3 - Advanced Missing Data.xlsx` (included in the repo)

## Notebooks
- `C_Advanced_Missing_Values_Part_I.ipynb`
  - Defines custom missing-value markers (`n/a`, `na`, `--`)
  - Builds a missing/zero-value summary table
  - Visualizes missingness with a heatmap
  - Detects numeric values in categorical columns
  - Group-wise and global mean imputation
  - SimpleImputer (mode) for categorical variables
  - Saves an output Excel file
- `C_Advanced_Missing_Values_Part_II.ipynb`
  - Reinforces missing-value handling
  - Label encoding for categorical variables
  - KNN imputation with `KNNImputer`
  - Converts imputed arrays back to DataFrame
  - Saves an output Excel file

## Requirements
- Python 3.x
- pandas
- numpy
- seaborn
- scikit-learn
- openpyxl (for `.xlsx`)
- Jupyter Notebook (or Google Colab)

Install locally:
```bash
python3 -m pip install pandas numpy seaborn scikit-learn openpyxl jupyter
```

## How to run
### Option 1: Google Colab
1. Open either notebook in Colab.
2. Upload the dataset when prompted.

### Option 2: Local Jupyter
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open the notebook.
3. If needed, replace the Colab upload cells with a local path:
   ```python
   import pandas as pd
   df = pd.read_excel("D Example 3 - Advanced Missing Data.xlsx")
   ```

## Outputs
- Missing/zero-value summary tables
- Missingness heatmaps
- Imputed datasets (exported as `output.xlsx`)

## Project structure
- `C_Advanced_Missing_Values_Part_I.ipynb` — advanced missing-data techniques, SimpleImputer
- `C_Advanced_Missing_Values_Part_II.ipynb` — encoding + KNN imputation
- `D Example 3 - Advanced Missing Data.xlsx` — dataset
