I'll open your notebook and read through it so I can describe it.

# Description of `Oishiki_Maity.ipynb`

This notebook is an **exploratory data analysis (EDA) of an employee HR dataset**. It covers loading the data, cleaning it, and then visualising relationships between a few employee attributes. It uses Python with pandas, NumPy, Matplotlib and Seaborn.

## Dataset
The data comes from an Excel file (`Oishiki_Maity.xlsx`) with **2,000 rows and 9 columns**:

- **Categorical:** `Employee_ID`, `Joining_Month`, `Department`, `Job_Level`, `Education`, `Work_Mode`
- **Numeric:** `Experience_Years`, `Leaves_Taken`, `Training_Hours`

## Data cleaning
- The raw data had **990 missing cells**, spread across `Department`, `Education`, `Experience_Years`, `Leaves_Taken` and `Training_Hours` (about 200 each), plus **100 duplicate rows**.
- Duplicates were dropped, leaving **1,900 rows**.
- Missing numeric values were filled with the **median** of their column, and missing text values with the **mode**.
- Afterwards the notebook confirms there are zero nulls, zero duplicates, and 1,900 unique Employee IDs.

## Analysis and visualisations
1. **Leaves taken by education level (strip plot):** Diploma and Doctorate holders take almost the same leave. The mean is about 13.3 days for Diploma and 13.5 for Doctorate. The plot is drawn twice, once with the cleaned data and once with the raw data.
2. **Training hours vs. leaves taken (scatter plot):** There is a **moderate positive correlation of 0.506**, so employees with more training hours tend to take more leave.
3. **Experience distribution (histogram):** Experience averages about 14.7 years, with a median of about 14.6 and a range of roughly 2 to 30 years. The distribution is fairly symmetric.
4. **Training hours by work mode (box plot):** Office and Remote employees get similar training. The mean is about 70 hours for Office and 68 for Remote, with similar spread.

Each main chart is also saved as a PNG file (`graph1` to `graph4`).

## Notes
- The second strip plot uses the raw `df` rather than `df_clean`, so it still includes nulls and duplicates. You may want to switch it to `df_clean` for consistency.
- The notebook has no markdown cells, so adding short headings and conclusions would make it easier to read.

I can also write this up as a short report, a README, or a project summary for submission. Let me know which format you need.
