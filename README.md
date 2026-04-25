# ACC102 Track 2: Debt Ratio & ROE Analysis
This is the GitHub repository for my ACC102 Track 2 data analysis project.

---

## 1. Project Purpose
This project analyzes the relationship between **debt ratio** (financial leverage) and **return on equity (ROE)** for U.S. listed companies from 2020 to 2024. The goal is to explore how corporate leverage impacts firm profitability using Python.

## 2. Data Source
- **Database**: WRDS Compustat Funda
- **Sample Period**: 2020–2024
- **Key Variables**:
  - `total_liabilities`, `total_assets`, `total_equity`, `net_income`

## 3. Repository Files
- `raw_data.csv`: Original dataset downloaded from WRDS
- `cleaned_data.csv`: Final dataset after cleaning and winsorization
- `analysis.py`: Full Python analysis script (written and run in VS Code)
- `debt_roe_correlation.png`: Scatter plot with regression line

## 4. Data Cleaning Process
1.  Removed duplicate observations using `gvkey` and `fyear` as unique identifiers
2.  Calculated core financial ratios:
    - `debt_ratio = total_liabilities / total_assets`
    - `roe = net_income / total_equity`
3.  Applied 1% winsorization to handle extreme outliers
4.  Dropped rows with missing values in key variables

## 5. Analysis Steps
1.  Data loading and initial inspection
2.  Descriptive statistics for debt ratio and ROE
3.  Correlation and linear regression analysis
4.  Visualization of the relationship between leverage and profitability

## 6. How to Run
1.  Install required Python libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn scipy
    ```
2.  Run the analysis script in VS Code:
    ```bash
    python analysis.py
    ```

---
Course: ACC102 
Student: RanXing 2470739
