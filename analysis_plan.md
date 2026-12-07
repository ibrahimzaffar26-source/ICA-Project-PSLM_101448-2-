Analysis Plan

Questions
1. What are the mean, median, and spread (IQR) of monthly income (seaq08, PKR) in the cleaned PSLM 2019-20 Karachi working adult sample?
2. How do the district medians and distributions of income differ across the six Karachi districts?
3. How does median income differ by education code (sc1q05), internet use (sc2q08), mobile device (sc2q05), gender, age, and employment type (seaq06)?
4. How well can age, education, device, internet use, employment type, district, and gender predict log monthly income, and what does a simple education only model estimate?

Planned steps
1. Load Karachi_Final_Cleaned_Dataset.csv with pandas and inspect its shape, columns, and data types.
2. Confirm the quality checks in the data quality log (missing values, duplicates, valid ranges).
3. Calculate overall mean, median, quartiles, and IQR for seaq08 and sc1q05.
4. Group by district name and calculate record count, mean, median, quartiles, and IQR of seaq08 to make a bar chart of median income by district.
5. Calculate median income by education code, by education and internet use, by education and gender, by mobile device, by employment type, and by age; chart each.
6. Compare income by gender with record counts shown alongside the medians.
7. Build a linear regression of log_monthly_income on age, education, device, internet use, employment type, district, and gender .Report MAE and R squared on the test set and plot actual vs predicted.
8. Fit a simple regression of seaq08 on sc1q05 and estimate income for one example education code.
9. Explain what the tables and charts show and state what they cannot establish.

Interpretation rules
- Describe results as coming from the cleaned PSLM 2019-20 sample of employed adults aged 18-60 in six Karachi districts every time results are presented.
- Prefer medians and IQR to means because income is right skewed; mention the 1,037 high-income outliers when quoting means.
- Do not claim that education, internet use, device ownership, gender, or district causes higher income; these are associations.
- Show record counts next to group statistics and flag groups with few records (for e.g 769 female records).
- Report the regression as a descriptive fit, MAE is in log units, and R squared describes the test split of this sample only. Do not call it a forecast.
- Treat the single value income estimate from the education only model as an illustration, not a prediction for any real person.
- Do not generalize to all of Karachi or Pakistan, since no survey weights were applied.
- Check the data dictionary before labelling codes in charts (sc2q05 devices, seaq06 employment types) and fix axis labels.
- If a result appears surprising, such as very high medians for small education or employment groups, check the underlying rows before interpreting it.
