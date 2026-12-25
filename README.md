# Used Car Listings — Exploratory Data Analysis (EDA)

Completed notebook for **VirtualWorks Data Science Internship — Task 1**.

## Project files
- `used_car_eda.ipynb` — completed EDA notebook (run from top to bottom).
- `used_car_listings.csv` — supplied synthetic dataset (4,269 rows).
- `data_dictionary.csv` — supplied column descriptions.
- `requirements.txt` — Python dependencies.

## Run in VS Code
1. Extract this ZIP file.
2. Open the extracted `used_car_eda_project` folder in VS Code (**File → Open Folder**).
3. Install the VS Code **Python** and **Jupyter** extensions if they are not already installed.
4. Open the VS Code terminal (**Terminal → New Terminal**).
5. Create and activate a virtual environment (Windows PowerShell):

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

6. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

7. Open `used_car_eda.ipynb`, choose the `.venv` Python kernel, and click **Run All**.
8. Save the notebook after all cells finish successfully.

## Dataset source and licence
The dataset is the **VirtualWorks practice dataset (synthetic)** supplied in the task's Project Files. The supplied `README.txt` states it is free to use for this internship. It contains 4,269 synthetic listings from 12 Indian cities.

## What the notebook covers
- Dataset dimensions, preview, data types, and column meanings.
- Missing-value counts and percentages.
- Summary statistics and categorical value counts.
- Data-quality checks for duplicates, repeated IDs, missing fields, and suspicious values.
- Eight charts: histogram, box plot, make bar chart, scatter plot, correlation heatmap, fuel bar chart, seller-type bar chart, and median price by year.
- Five evidence-based insights and three questions for further analysis.

## Important note
This is exploratory analysis of the original, uncleaned data. Category spelling/capitalization variations and unusual values are intentionally shown rather than silently corrected. Correlation does not prove causation.
