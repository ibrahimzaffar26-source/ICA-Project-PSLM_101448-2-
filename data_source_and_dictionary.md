 Dataset source
 File: PSLM_2019_20_All_Karachi_Working_Adults_18_60
Creator: Pakistan Bureau of Statistics (PBS)
Collection date: October 2019 – March 2020 (PSLM 2019–20 District-Level Survey)
Source URL: https://www.pbs.gov.pk/content/pakistan-social-and-living-standards-measurement
License/permission: Official publicuse microdata released by the PBS for research and academic purpose

 Data dictionary
| Field | Meaning | Type | 
| hhcode | Survey household identification code | Numeric ID|
| idc | Individual member serial code within household | Numeric ID |
| district_name | Karachi administrative district | East, South, Central, Korangi, Malir, West |
| region_label | Urban or rural stratum classification  | Urban, Rural |
| gender_label | Respondent sex/gender | Male, Female |
| age | Respondent age in completed years | 18–60 years |
| sc1q01 | Whether respondent ever attended school  | 1 = Yes, 2 = No |
| sc1q05 | Highest educational level completed  | 0–27 (0 = None, 1–5 = Primary, 6–8 = Middle, 9–10 = Matric, 11–12 = Inter, 13–21 = Bachelor, 22–24 = Masters/PhD, 25–27 = Non-formal) |
| sc1q4a | Whether respondent received vocational/technical training  | 1 = Yes, 2 = No |
| sc2q05 | Type of mobile phone owned/used | 1 = Basic Phone, 2 = Smartphone, 3 = No Phone |
| sc2q08 | Used internet in the last 3 months | 1 = Yes, 2 = No |
| seaq01 | Economic activity / employment status indicator| 1 = Employed |
| seaq02 | Number of days worked during the last month | Days (1–31) |
| seaq06 | Employment status / occupation category  | 1 = Employer (<10 workers), 2 = Employer (10+ workers), 3 = Self-Employed, 4 = Paid Employee, 5 = Contributing Family Worker, 6 = Own Cultivator, 9 = Livestock |
| seaq08 | Gross monthly cash earnings from main occupation  | PKR (Pakistani Rupees) |
| log_monthly_income | Natural logarithm of monthly earnings (ln(seaq08)) | Log PKR |

 Data handling
All personal names and street addresses are excluded from public PBS microdata households and individuals are identified solely by anonymous numeric codes (hhcode and  idc). The dataset has been cleaned to remove missing values, invalid income entries, and out of scope ages, yielding 12,725 complete records suitable for descriptive, visual, and regression analysis.