# PCOS Risk Factor Analysis

An exploratory analysis of a public Kaggle dataset of 541 patients from hospitals in Kerala, India, using Python, pandas, SQL (SQLite), and Matplotlib. The question: **do patients with PCOS look different from patients without it?**

**Data source:** Kaggle, "Polycystic ovary syndrome (PCOS)" by Prasoon Kottarathil. The original file is not included here; download it from Kaggle (`PCOS_data_without_infertility.xlsx`). `pcos_clean.csv` is my cleaned version.

## What's in this repo

- `PCOS_risk_factor_analysis.ipynb`: loading, cleaning, and checking the data
- `Analysis.ipynb`: group comparisons, outlier checks, SQL queries, and charts
- `pcos_clean.csv`: the cleaned dataset
- `images/`: the charts used below

## What I did

1. **Cleaned the data** in pandas: converted numeric columns that contained typos (such as a letter in the AMH column), removed an empty column, standardized column names, and checked for duplicates and missing values.
2. **Compared the two groups** (364 patients without PCOS, 177 with PCOS) on body measurements, hormones, and symptoms.
3. **Checked for outliers** with medians and maximums, and handled impossible values.
4. **Repeated the analysis in SQL** (SQLite) using `SELECT`, `WHERE`, `GROUP BY`, `CASE`, `ORDER BY`, and `JOIN`, and confirmed the results matched pandas.
5. **Made charts** with Matplotlib.

## Key findings

- **BMI and weight:** Patients with PCOS had a higher average BMI (25.47 vs. 23.75, about 7% higher) and were about 5 kg heavier on average. The two groups overlap heavily, so BMI alone does not separate them.
- **AMH:** Higher in the PCOS group on both the mean (7.84 vs. 4.54 ng/mL) and the median (5.9 vs. 3.2). The result held when I removed the highest value (66.0): the PCOS mean only dropped to 7.51.
- **Symptoms:** All five symptoms I checked were more common in the PCOS group. Skin darkening showed the biggest gap (62.1% vs. 15.4%), and hair growth was the most lopsided by ratio (57.1% vs. 12.9%, about 4.4 times as common).
- **Hormones that did not differ:** After cleaning, FSH, LH, TSH, prolactin, and vitamin D3 looked similar between groups.
- **BMI above 30:** 13.6% of patients with PCOS vs. 5.2% without (24 of 177 vs. 19 of 364).

## Charts

![AMH by group](images/amh_boxplot.png)
![BMI distribution](images/bmi_histogram.png)
![Symptoms by group](images/symptoms_chart.png)

## Data quality: what I caught

Checking medians and maximums caught entries that created false differences:

- One patient had an **FSH of 5052** (the FSH/LH ratio was calculated from it), which made FSH look much higher in the non-PCOS group. After setting it to missing, the groups looked the same.
- One patient had an **LH of 2018**, which made LH look much higher in the PCOS group. The same fix removed the difference.
- Two patients had **vitamin D3 values above 5000**.
- In each case I set the bad cells to missing instead of deleting the patient or guessing the true value, and noted the reason in the notebook.
- A few very high FSH/LH ratios came from very low LH values, so I kept them and relied on the median.
- Beta-HCG is mostly driven by pregnancy, so I left it out of the comparison.

## Limitations

- The data comes from hospitals in one region of India, so it may not match other populations.
- Hospital patients are not a random sample, so the 33% PCOS share does not show how common PCOS is.
- I did not run statistical tests, so differences are described as "higher on average," not "significant."
- These are **associations, not causes**. The data cannot show whether higher BMI leads to PCOS, whether PCOS leads to weight gain, or whether something else drives both. No single symptom or measurement can diagnose PCOS.
- This is a learning project and is not medical advice.

## Tools

Python, pandas, NumPy, SQLite, Matplotlib, Google Colab, Jupyter Notebook

## Contact

Bhumika Khadka | [LinkedIn](https://www.linkedin.com/in/bhumika-khadka) | [Portfolio](https://bhumika2004-cloud.github.io/Bhumika-portfolio/)
