 Data Quality Log

 File inspected
Karachi_Final_Cleaned_Dataset.csv  12,725 rows and 16 columns. It was produced from PSLM_2019_20_All_Karachi_Working_Adults_18_60.csv (30,116 rows, 37 columns) in the notebook PSLM_cleaned.

Checks and results
| Check | Method / rule | Result | Decision |
| Row and column count | Inspect shape at each stage | Raw 30,116 x 37 after selecting variables 30,116 x 16 after filtering 13,726 x 15 then final 12,725 x 16 | Recorded |
| Row filters | Keep age 18-60 and seaq01 == 1 | 30,116 to 13,726 rows (16,390 removed) | seaq01 is 1 in every final row |
| Missing values (before dropping) | Count nulls by column | years_of_education 106, monthly_income 874; 0 in every other column | Rows with missing education, internet use, gender or income dropped |
| Missing income fill | Where seaq08 was missing, use seaq10 / 12 | Applied before the null count above; the 874 are those still missing after the fill | Assumes seaq10 is annual income; confirm against the data dictionary |
| Missing values (after dropping) | Count nulls by column | 0 in every column | No imputation beyond the fill above |
| Invalid values | Drop monthly_income <= 0 and years_of_education == 28 | Together with the missing-value drops: 13,726 to 12,725 rows (1,001 removed) | Applied; the split between missing, non-positive income and code 28 was not logged |
| Education coding | Set years_of_education to 0 where sc1q01 == 1 | Final range 0-24; 3,055 rows at 0 | Applied; column later renamed sc1q05 |
| Duplicate records | Check fully duplicated rows | 0 duplicate rows | No rows removed |
| Duplicate IDs | hhcode / idc | Not checked; idc runs 1-18, so several people can share a household code | Not verified; hhcode should not be treated as a unique key |
| Data types | Inspect with .info() | hhcode, idc, age, sc2q08 integer; district_name, region_label, gender_label text; remaining measures float | Accepted |
| Plausible ranges | Age 18-60 income positive education 0-24 | Age 18-60 income 250 to 1,700,000 PKR education 0-24 | Accepted; the lowest incomes are still worth a second look |
| Outliers | IQR rule on seaq08 (Q1 18,000; Q3 35,000; upper limit 60,500) | 1,037 values above the limit; top 15 range from 500,000 to 1,700,000 | Retained as plausible; medians and log income used to limit their influence |
| Categorical coding | Value counts | sc2q08 1 = 6,095, 2 = 6,630 (mapped to Yes/No, then restored to 1/2); gender 11,956 male, 769 female; 6 districts | Accepted; gender imbalance recorded below |
| Derived variable | log_monthly_income = natural log of income | 0 nulls; valid because income > 0 | Added |
| Column names | Renamed during cleaning, restored to survey codes at the end | Final names: sc1q05 (education), sc2q08 (internet use), seaq08 (monthly income, PKR) | Recorded |
| Units | Confirm column meanings | Income in PKR per month as labelled in the charts; no data dictionary was supplied | Recorded; confirm codes for sc1q4a, sc2q05, seaq02, seaq06 |

 Cleaning decisions
- Kept working adults aged 18-60 in the six Karachi districts and dropped the 16,390 other rows.
- Filled missing monthly income from annual income divided by 12 where available.
- Dropped rows still missing education, internet use, gender or income, and rows with non-positive income or education code 28.
- Removed 0 duplicate rows. Kept all high-income records.
- Net effect: 30,116 to 12,725 rows.

Remaining concerns
- Only 769 of 12,725 records (about 6%) are female, so gender comparisons rest on a small group.
- Several education codes have very few records (for example code 18 has 1 and code 24 has 3), so their medians are unstable.
- Income is heavily right skewed (mean 33,235.62 vs median 25,000).
- The seaq10 fill is an assumption.
- No survey weights were used in the notebooks, so results describe this cleaned sample and should not be treated as population estimates for Karachi.
