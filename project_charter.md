Team and project
Team ID: 101448-2
Project title: Drivers of monthly earning across karachi
Team members:  [Daniya] (Data Lead); [Ibrahim] (Analysis Lead + Github); [Hareem] (Documentation & Presentation)
Course: Introduction to Computer Applications
Status: Cleaned survey dataset (`Karachi_Final_Cleaned_Dataset.csv')

Problem and research question
Household and individual earnings vary substantially across urban and rural neighborhoods, education levels, and employment characteristics, yet raw survey responses require careful descriptive analysis before drawing conclusions. Our question is:

In this Karachi survey dataset , how do monthly income (seaq08 and log_monthly_income) and years of education (sc1q05) differ across Karachi districts,  regions, and gender?

 Objectives
1. Load, inspect and clean  PSLM_2019_20_All_Karachi_Working_Adults_18_60  using pandas.
2. Verify data types, confirm zero missing values, check household/member IDs (hhcode, idc), and inspect possible ranges.
3. Summarize monthly income (mean and median seaq08, plus log_monthly_income) and education (sc1q05) grouped by district_name (Karachi Central, Karachi East, Karachi Malir, Karachi South, Karachi West, Korangi), region_label (Urban vs. Rural), and gender_label (Male vs. Female).
4. Create two clear, labeled charts comparing income and education patterns across districts and demographic groups, and explain what they show and build and evaluate a Linear Regression model to estimate monthly income and compare actual vs. predicted .
5. State dataset limitations and avoid generalizing beyond the sample.

Scope
Included: 12,725 cleaned individual records across 6 Karachi districts (Karachi Central, Karachi East, Karachi Malir, Karachi South, Karachi West, Korangi), descriptive summaries (mean, median, IQR), and two visualization and a baseline Linear Regression model predicting monthly income with test set evaluation and Actual vs. Predicted. 
Excluded: causal claims (e.g., proving education causes higher wages), inflation adjustments, and claims about unrepresented populations outside this survey.

 Team responsibilities
| Role | Responsibility | Owner |
| Data Lead | Loads PSLM_2019_20_All_Karachi_Working_Adults_18_60 and records cleaning/coding decisions | [Daniya] |
| Analysis Lead | Produces group summary tables, charts ,predictive analysis and github setup| [Ibrahim] |
| Documentation & Presentation | Prepares report/slides | [Hareem] |

All members review the final claims and code.

 Milestones
| Week | Milestone | Completion evidence |
| 1 | Question, scope, and data plan | Charter approved by team |
| 2 | Data loaded and checked | Data quality and variable coding log completed |
| 3 | Descriptive analysis | Group summary tables by district, region, and gender |
| 4 | Visualizations and interpretation |  labeled charts with units and captions |
| 5 | Draft findings and limitations | Peer reviewed report draft |
| 6 | Final report and presentation | Submitted GitHub repository and Q&A |

Success criteria
 All displayed values can be traced directly to Karachi_Final_Cleaned_Dataset.csv and the analysis notebook.
 Charts have clear titles, currency/measurement units (e.g., PKR, years of schooling), and readable labels.
 Findings distinguish direct observations (such as median vs mean income differences due to high income outliers) from interpretations.
 Limitations (such as survey questionnaire variable codes like sc1q01–seaq08 and sample boundaries) are explicit no population wide or causal claims are made.