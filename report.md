Final project report

How Did Education, Digital Access, and Demographic Factors Impact Monthly Earnings in Karachi?

Hareem Hamza 33664  
daniya baig 37335
Ibrahim Zaffar Karim 36135

Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Research Question](#2-research-question)
- [3. Data and Method](#3-data-and-method)
- [4. Key Findings](#4-key-findings)
- [5. Interpretation](#5-interpretation)
- [6. Limitations](#6-limitations)
- [7. Conclusion](#7-conclusion)
- [8. Team Contribution Statement](#8-team-contribution-statement)
- [References](#references)
- [Appendix A. Code used](#appendix-a-code-used)
- [Appendix B. Regression model summary](#appendix-b-regression-model-summary)
- [Appendix C. Use of generative AI](#appendix-c-use-of-generative-ai)

1. Executive Summary

This report asks how education, digital access and demographic factors are associated with the monthly earnings of employed adults aged 18–60 in Karachi’s six districts. We used 12,725 records from the Pakistan Social and Living Standards Measurement (PSLM) Survey 2019–20, collected between October 2019 and March 2020. Earnings (seaq08) are strongly right skewed (mean PKR 33,236; median PKR 25,000), so we first compared group medians (descriptive analysis) and then fitted a regression of log monthly earnings on all factors together, using heteroscedasticity robust standard errors. This full sample model explains 46.1% of the variation in log earnings (R² = 0.461). We then used the same factors for predictive analysis: a linear regression was trained on 80% of the workers and tested on the remaining 20% that it had never seen.

Main results, each holding the other factors fixed:

-Education shows the clearest and most consistent gradient. Compared with workers at education code 0 (3,055 workers), earnings are about 16% higher at code 10, 33% at code 12, 67% at code 13 and 134% at code 16.

- Employment type matters a great deal: workers in employment type codes 2, 3, 4, 6, 7 and 8 earn about 29% to 59% less than workers in code 1.

- Gender: men earn about 75% more than women (95% interval 66% to 84%), a larger gap than the raw median gap of 67%. Only 769 workers (6.0%) are women, so this result needs care.

- Digital access: smartphone owners earn about 12% more than basic phone owners, workers with no mobile phone about 27% less, and internet non users about 8% less than users. The smartphone gap is much smaller than the raw median gap (+36%), so part of it reflects education and job type; the no phone gap changes little (−32% raw).

- Age: earnings rise with age at a diminishing rate and are almost flat in the 50s.

- District: raw medians differ (Karachi East PKR 30,000; West and Malir PKR 22,000), but after controls the differences from Karachi Central shrink to between −5% and +7%, and West and Korangi are not statistically different from Central. Most of the raw district gap reflects who works where, not the district itself.

-Prediction: on 2,545 unseen test workers the model explains 41% of the variation in log earnings (R² = 0.41) with a mean absolute error of 0.37 log points, which corresponds to a typical miss of roughly 45% above or below actual earnings. The model predicts typical earnings reasonably well but is least accurate for the highest and lowest earners. A simple education only model estimates PKR 48,605 per month for a worker at education code 16, somewhat below the observed group median of PKR 54,000.

These are associations in a cross sectional, unweighted sample; they do not show that education, a smartphone or any other factor causes higher earnings. The predictions describe patterns in the 2019–20 Karachi sample and are not guarantees of what an individual will earn.*

 2. Research Question

How did education, digital access, and demographic factors impact monthly earnings for employed adults (ages 18–60) across all 6 Karachi districts between October 2019 and March 2020 (PSLM 2019–20)?

In this report “impact” means “is associated with”. Our data come from one survey at one point in time, so we cannot separate the effect of a factor from other differences between the people who have it and those who do not. A second question follows from the first: if these factors are associated with earnings, how well can they be used to predict the earnings of workers the model has not seen?

 2.1 Objectives

1.  Describe the distribution of monthly earnings and the make up of the sample.

2.  Compare median earnings across education levels, digital access, gender, age, employment type and district.

3.  Estimate how large each association is once the other factors are held fixed, using a regression on log earnings.

4.  Use the descriptive findings to build a predictive model of earnings, and test how accurately it predicts earnings for workers not used to fit it.

5.  Judge how far the results can be trusted, and state what the data cannot show.

 2.2 Scope

Included: 12,725 employed adults aged 18–60 in all six Karachi districts; descriptive summaries; group medians; one multiple regression with diagnostics; predictive modelling with a train and test split (a multiple linear regression on log earnings and a simple education only linear regression on earnings in PKR).

Excluded: causal claims, survey weighted estimates, forecasts of earnings in future years, and claims about Pakistan as a whole or about cities other than Karachi. The regression is used in two ways: to describe associations, and to predict earnings for workers who were not used to fit the model.

 3. Data and Method

 3.1 Data

The data come from the PSLM Survey 2019–20 of the Pakistan Bureau of Statistics, collected between October 2019 and March 2020. The cleaned Karachi file contains 12,725 employed adults aged 18–60 and 16 variables, with no missing values in any column. Table 1 lists the variables used in this report.

Table 1. Variables used

| Variable     | Name in data   | Meaning / coding                                                                                                                                                                                |
| Monthly earnings | seaq08             | Monthly earnings in PKR (outcome in descriptive work)                                                                                                                                               |
| Log earnings     | log_monthly_income | Log of monthly earnings (outcome in the regression and prediction models)                                                                                                                           |
| Education        | sc1q05             | Education code, 0 to 24; higher codes mean more schooling                                                                                                                                           |
| Mobile device    | sc2q05             | 1 = basic phone, 2 = smartphone, 3 = no mobile phone                                                                                                                                                |
| Internet use     | sc2q08             | 1 = uses internet, 2 = does not                                                                                                                                                                     |
| Employment type  | seaq06             | 1 = employer (10+ persons), 2 = employer (\<10), 3 = self employed (non agriculture), 4 = paid employee, 6 = owner cultivator, 7 = tenant, 8 = contract cultivator, 9 = other / livestock / special |
| Age              | age                | Age in years (18 to 60)                                                                                                                                                                             |
| Gender           | gender_label       | Female or Male                                                                                                                                                                                      |
| District         | district_name      | Karachi Central, East, Malir, South, West, Korangi                                                                                                                                                  |

 3.2 Descriptive method

Earnings are strongly right skewed, so a few very high earners pull the mean (PKR 33,236) well above the median (PKR 25,000). We therefore compare groups using the median, and describe spread using the interquartile range (IQR, the 75th minus the 25th percentile). Group medians were plotted as bar charts, and age as a line chart.

 3.3 Regression method

To estimate each association while holding the other factors fixed, we regressed log monthly earnings on education, mobile device, internet use, employment type, age, gender and district together, with heteroscedasticity robust standard errors. Using the log of earnings reduces the skew and lets each coefficient be read as an approximate percentage difference in earnings. The results are summarised in Appendix B.

3.4 Predictive method

The descriptive analysis identified which factors differ most across earnings groups. The predictive analysis uses those same factors as inputs to predict earnings, and then checks the predictions on workers that were held back. The steps were:

1.  Choose predictors from the descriptive findings: age, education code, mobile device, internet use, employment type, district and gender. The outcome is log monthly earnings.

2.  Convert the text variables (district and gender) into 0/1 dummy variables, dropping one category of each as the reference group.

3.  Split the data at random into 80% for training (10,180 workers) and 20% for testing (2,545 workers), using a fixed random seed (42) so the split can be repeated.

4.  Fit a linear regression on the training data only, then predict log earnings for the test workers.

5.  Judge accuracy on the test workers using two measures: the mean absolute error (MAE), the average size of the miss in log points, and R², the share of variation in actual log earnings that the predictions explain.

6.  Plot actual against predicted log earnings to see where the model is accurate and where it is not.

As a second, simpler illustration, we fitted a linear regression of earnings in PKR on the education code alone and used it to estimate the monthly earnings of a worker at education code 16. All modelling was done in Python with pandas, scikit-learn and matplotlib (Appendix A).

4. Key Findings

 4.1 Sample and earnings distribution

Median monthly earnings are PKR 25,000, with half of workers earning between PKR 18,000 and PKR 35,000 (IQR PKR 17,000). The mean of PKR 33,236 is well above the median, confirming the right skew. The median education code is 10 (mean 8.1), with half of workers between codes 4 and 12.

 4.2 District

Karachi East has the highest median earnings (PKR 30,000) and the widest spread; Karachi West and Karachi Malir have the lowest (PKR 22,000).

Table 2. Monthly earnings by district (PKR)**

| District    | Workers | Mean | Median | 25th % | 75th % ||IQR |
| Karachi Central | 2,935       | 35,898   | 25,000     | 18,000       | 40,000       | 22,000  |
| Karachi East    | 2,501       | 44,788   | 30,000     | 20,000       | 50,000       | 30,000  |
| Karachi Malir   | 1,361       | 26,218   | 22,000     | 17,000       | 30,000       | 13,000  |
| Karachi South   | 2,035       | 31,487   | 24,000     | 18,000       | 35,000       | 17,000  |
| Karachi West    | 2,431       | 25,843   | 22,000     | 17,000       | 30,000       | 13,000  |
| Korangi         | 1,462       | 29,389   | 25,000     | 18,000       | 35,000       | 17,000  |

![Figure 1. Median monthly earnings by district (PKR)](media/image2.png)

Figure 1. Median monthly earnings by district (PKR)

 4.3 Education

Education shows the strongest pattern in the descriptive results. Median earnings are flat at roughly PKR 14,000 to 22,000 for education codes 0 to 9, then rise steadily: PKR 25,000 at code 10, PKR 40,000 at code 13, PKR 54,000 at code 16, and PKR 70,000 to 80,000 at the highest codes. The rise is not a straight line, because the gains only begin after code 9 and then accelerate.

![Figure 2. Median monthly earnings by education code (sc1q05)](media/image3.png)

*Figure 2. Median monthly earnings by education code (sc1q05)*

 4.4 Digital access

Smartphone owners have the highest median earnings (PKR 30,000), followed by basic phone owners (PKR 22,000) and workers with no mobile phone (PKR 15,000). Within most education levels, internet users also earn more than non users, though a few levels reverse (for example codes 14, 17 and 20), where the groups are small and medians unstable.

![Figure 3. Median monthly earnings by mobile device](media/image4.png)

*Figure 3. Median monthly earnings by mobile device*

![Figure 4. Median earnings by education and internet use (1 = yes, 2 = no)](media/image5.png)

*Figure 4. Median earnings by education and internet use (1 = yes, 2 = no)*

4.5 Gender

Women are only 769 of the 12,725 workers (6.0%). Their median earnings (PKR 15,000) are 40% below those of men (PKR 25,000), which is the same as saying men’s median is 67% higher. Men earn more at most education levels, but several education groups have very few women (none at codes 1, 18 and 21), so the gaps and the exceptions at individual codes should not be over read.

Table 3. Monthly earnings by gender (PKR)

| Gender | Workers | Mean | Median | 25th pct | 75th pct | IQR |
| Female     | 769         | 23,029   | 15,000     | 8,000        | 30,000       | 22,000  |
| Male       | 11,956      | 33,892   | 25,000     | 18,000       | 36,000       | 18,000  |

![Figure 5. Median earnings by education code and gender](media/image6.png)

Figure 5. Median earnings by education code and gender

4.6 Age and employment type

Median earnings rise from about PKR 15,000 at age 18 to about PKR 30,000 by the early 40s, then level off. After age 49 the line becomes jagged because each age has fewer workers, so individual spikes (such as the peak at 59) are not reliable. Employment type also separates earnings sharply: employers of 10 or more persons have the highest median (PKR 60,000), paid employees PKR 22,000 and contract cultivators PKR 18,000. Because employment type is a set of categories and not a ranked scale, the code numbers do not follow earnings order.

![Figure 6. Median monthly earnings by age (18–60)](media/image7.png)

*Figure 6. Median monthly earnings by age (18–60)*

![Figure 7. Median monthly earnings by employment type (seaq06)](media/image8.png)

Figure 7. Median monthly earnings by employment type (seaq06)

4.7 Regression results (holding other factors fixed)

When all factors are entered together (Appendix B), education, employment type and gender remain strongly associated with earnings. Digital access effects shrink once education and job type are controlled (smartphone +12% against a raw gap of +36%), and district differences nearly disappear (−5% to +7%). This tells us that much of the raw district and digital gap reflects who works where and what job they hold.

4.8 Predictive analysis

4.8.1 Predicting log earnings from all factors

The factors identified in the descriptive analysis were used to predict earnings of workers outside the training data. The model was trained on 10,180 workers and tested on 2,545 workers it had not seen. Table 4 shows how accurate it was.

Table 4. Test set accuracy of the multiple linear regression

| Measure               | Value | What it means                                                                                       |
| Training records          | 10,180    | Workers used to fit the model                                                                            |
| Testing records           | 2,545     | Workers held back to check accuracy                                                                      |
| Mean absolute error (MAE) | 0.37      | Average miss of 0.37 on the log earnings scale, about 45% above or below actual earnings (e^0.37 ≈ 1.45) |
| R² (test set)             | 0.41      | The predictors explain 41% of the variation in log earnings of unseen workers                            |

An R² of 0.41 on unseen workers is somewhat lower than the 0.461 from the full sample regression. That is expected: a model always fits the data it was built on better than new data, so the test figure is the more honest guide to how well the model would predict new workers.

![Figure 8. Actual versus predicted log monthly earnings, test set (red dashed line = perfect prediction)](media/image9.png)

*Figure 8. Actual versus predicted log monthly earnings, test set (red dashed line = perfect prediction)*

Figure 8 shows how the predictions behave. Most points sit in a band between about 9 and 11.5 on the predicted axis (roughly PKR 8,000 to PKR 100,000), and the cloud follows the red line through the middle, so typical earners are predicted well. At the edges the model is weaker: workers with very high actual earnings (log earnings above 12) are predicted much lower, around 10.5 to 11, and workers with very low actual earnings (below 8) are predicted much higher. In other words, predictions are pulled toward the average, so the model under predicts the best paid and over predicts the lowest paid. One extreme low value (actual log earnings near 5.5) is predicted at about 9, and may be a recording error or an unusual case.

 4.8.2 Predicting earnings from education alone

To show the education gradient in simple terms, a linear regression of monthly earnings (PKR) on the education code alone was fitted on the training data. For a worker at education code 16 it estimates monthly earnings of PKR 48,605. The observed median at code 16 in the descriptive results is PKR 54,000, so the simple model is about PKR 5,400 (10%) lower. This is expected, because a straight line cannot follow the pattern in Figure 2 where earnings are flat at low education codes and then rise faster. Accuracy of this second model on the test set was not measured here, so its estimate should be treated as an illustration, not a reliable forecast.

4.8.3 From descriptive findings to predictions

**Table 5. How each descriptive finding feeds the prediction model**

| **Factor**                 | **Descriptive finding**                                    | **Role in the predictive model**                                                     |
| Education                  | Medians flat to code 9, then rise to PKR 54,000 at code 16 | Main driver; education alone predicts PKR 48,605 at code 16                          |
| Employment type            | Medians from PKR 18,000 to PKR 60,000                      | Included as a predictor; entered as a numeric code (see Section 6)                   |
| Gender                     | Female median PKR 15,000 vs male PKR 25,000                | Included as a 0/1 dummy; limited by only 769 women                                   |
| Mobile device and internet | Smartphone PKR 30,000, none PKR 15,000                     | Included; effect shrinks once education is known                                     |
| Age                        | Rises from PKR 15,000 to 30,000 by early 40s, then flat    | Included as a straight line term, so the flattening after 45 is only partly captured |
| District                   | Median PKR 22,000 to 30,000                                | Included as dummies; small effect after controls                                     |

5. Interpretation

Education is the factor most consistently linked to higher earnings in Karachi, in both the descriptive and the predictive results. The link is strongest above education code 9, so completing higher levels of schooling is associated with much larger earnings differences than the early years. Employment type is the second major factor: being an employer is associated with far higher earnings than working as a paid employee or on the land.

Digital access is associated with higher earnings, but a large share of this appears to be a stand-in for education and job type. Smartphone owners and internet users tend to be more educated and to hold different jobs, so the smartphone gap falls from 36% to 12% once these are held fixed. The gender gap, in contrast, grows after controls (from 67% to 75%), which means it is not explained by women having less education or different jobs in this sample, although the small number of women means this should be treated with caution. District differences are mostly explained by differences in the workforce, not by location itself.

The predictive analysis adds a practical check. Knowing a worker’s education, job type, gender, age, phone and internet use and district lets the model explain 41% of the variation in earnings for people it has not seen. That is a substantial amount for a survey of this kind, and it confirms that the patterns found in the descriptive analysis are not just features of the particular workers examined. But it also means about 59% of the variation is unexplained. Factors the survey does not capture in this model, such as hours worked, skills, experience in the job, sector, and the employer, plausibly account for much of the rest. The model is therefore useful for estimating typical earnings of a group, and not for predicting what one individual will earn: the average miss of roughly 45% is too large for that.

6. Limitations

- Association, not causation. The data come from one survey at one time, so we cannot say that education, a smartphone or any other factor causes higher earnings.

- Unweighted sample. We did not apply survey weights, so results describe the sample and may not match the Karachi workforce exactly.

- Few women. Only 769 workers (6.0%) are women, so gender comparisons, especially within individual education codes, rest on small groups.

- Small groups. Medians for rare education codes, ages in the 50s and some employment types are based on few workers and are unstable.

- Self reported earnings and a pre pandemic period. Earnings are reported by respondents, and the data cover October 2019 to March 2020, so they may not reflect current earnings.

- Single train and test split. Accuracy was measured on one random 80/20 split. A different split, or cross validation, could give a slightly different R² and MAE.

- Coding of categories in the prediction model. In the prediction model, only district and gender were converted to dummy variables. Education, mobile device, internet use and employment type were entered as numbers. For employment type and mobile device in particular, the code numbers are labels and not a ranked scale (Figures 3 and 7 show earnings do not rise or fall in code order), so a straight line term fits them poorly. This is a likely reason the test R² (0.41) is lower than the full sample R² (0.461), and converting these to dummy variables would probably improve the predictions.

- Straight line assumptions. The model assumes each additional year of age or education code adds the same amount to log earnings, which does not match the flat then rising education pattern or the levelling of earnings after the mid 40s.

- Pull toward the average. The model under predicts the highest earners and over predicts the lowest earners (Figure 8), so it should not be used to identify individuals at either extreme.

- Education only model not tested. The PKR 48,605 estimate for education code 16 comes from a simple model whose test accuracy was not reported.

7. Conclusion

Education, employment type, gender and digital access are all associated with monthly earnings in Karachi, with education showing the clearest gradient and district differences largely disappearing once the workforce is accounted for. Descriptive medians identified these patterns, and a regression quantified each one with the others held fixed.

Predictive analysis showed that these same factors can be used to estimate earnings for workers outside the training data: the model explained 41% of the variation in log earnings on 2,545 unseen workers, with an average error of about 0.37 log points. It captures typical earnings well but pulls extreme values toward the average. We recommend that future work encodes categorical variables as dummies, tests nonlinear terms for education and age, uses cross validation, and applies survey weights, to improve accuracy and generalisability. All results remain associations in a single 2019–20 sample, and the predictions should be read as estimates for groups, not guarantees for individuals.

References

Pakistan Bureau of Statistics. Pakistan Social and Living Standards Measurement (PSLM) Survey 2019–20. Islamabad: Government of Pakistan.

Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825–2830.

McKinney, W. (2010). Data structures for statistical computing in Python. Proceedings of the 9th Python in Science Conference, 56–61.

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90–95.

 Appendix A. Code used

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
karachi = pd.read_csv(r"C:\Users\user\Karachi_Final_Cleaned_Dataset.csv")
karachi.info()

# Descriptive: median earnings by group
dist = karachi.groupby("district_name")["seaq08"].median().sort_values(ascending=False)
edu  = karachi.groupby("sc1q05")["seaq08"].median()
dev  = karachi.groupby("sc2q05")["seaq08"].median()
emp  = karachi.groupby("seaq06")["seaq08"].median()
age_med = karachi.groupby("age")["seaq08"].median()

# Predictive analysis 1: multiple linear regression on log earnings
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, r2_score
X = pd.get_dummies(
    karachi[["age", "sc1q05", "sc2q05", "sc2q08", "seaq06",
             "district_name", "gender_label"]],
    drop_first=True
)
y = karachi["log_monthly_income"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42)
print("Training records:", len(X_train))   # 10180
print("Testing records:", len(X_test))     # 2545
model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
mae = mean_absolute_error(y_test, predictions)   # 0.37
r2  = r2_score(y_test, predictions)              # 0.41
plt.scatter(y_test, predictions, alpha=0.3)
lo = min(y_test.min(), predictions.min())
hi = max(y_test.max(), predictions.max())
plt.plot([lo, hi], [lo, hi], linestyle="--", color="red")
plt.xlabel("Actual Log Monthly Income")
plt.ylabel("Predicted Log Monthly Income")
plt.show()

# Predictive analysis 2: education-only model (earnings in PKR)
X = karachi[["sc1q05"]]
y = karachi["seaq08"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42)
model = LinearRegression()
model.fit(X_train, y_train)
new_person = pd.DataFrame({"sc1q05": [16]})
predicted_income = model.predict(new_person)   # PKR 48,604.80
```

 Appendix B. Regression model summary

Part 1. Full sample regression of log monthly earnings (robust standard errors; R² = 0.461). Percentages are approximate differences in earnings, holding the other factors fixed.

| **Factor**                       | **Comparison group** | **Difference in earnings**                          |
|----------------------------------|----------------------|-----------------------------------------------------|
| Education code 10                | Education code 0     | about +16%                                          |
| Education code 12                | Education code 0     | about +33%                                          |
| Education code 13                | Education code 0     | about +67%                                          |
| Education code 16                | Education code 0     | about +134%                                         |
| Employment type 2, 3, 4, 6, 7, 8 | Employment type 1    | about −29% to −59%                                  |
| Male                             | Female               | about +75% (95% interval 66% to 84%)                |
| Smartphone                       | Basic phone          | about +12%                                          |
| No mobile phone                  | Basic phone          | about −27%                                          |
| Does not use internet            | Uses internet        | about −8%                                           |
| Other districts                  | Karachi Central      | −5% to +7%; West and Korangi not significant        |
| Age                              | —                    | Rises at a diminishing rate; almost flat in the 50s |

Part 2. Predictive model (80/20 train and test split, random seed 42).

| **Item**                      | **Result**                                                                          |
|-------------------------------|-------------------------------------------------------------------------------------|
| Outcome                       | Log monthly earnings                                                                |
| Predictors                    | Age, education code, mobile device, internet use, employment type, district, gender |
| Training / testing records    | 10,180 / 2,545                                                                      |
| Mean absolute error (test)    | 0.37                                                                                |
| R² (test)                     | 0.41                                                                                |
| Education only model, code 16 | Estimated monthly earnings PKR 48,604.80                                            |

Appendix C. Use of generative AI

Generative AI (Claude) was used to help integrate the predictive analysis results into the written report, including drafting the predictive analysis text, tables and limitations, and organising the report structure. The data cleaning, descriptive analysis, regression and predictive modelling code were written and run by the team, and the team reviewed all figures and interpretations.
