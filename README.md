# 🚕 1,365 Robotaxi Crashes: What Do They Teach Us?

**PROG8431 · Data Analysis, Mathematics, Modeling and Algorithms · Final Group Presentation · Team 3**

| Name | Student ID |
| :--- | :--- |
| Sultan Atanda | 9114837 |
| Ricardo Mohammed | 7500382 |
| Alamir Ibrahim | 9104960 |

## The question

When a driverless car crashes, what decides what kind of crash it is, how fast it was going, and whether anyone gets hurt?

This notebook pulls together all of our term work on that question (Group Presentation 1, Problem Analysis Workshops A, B and C, and Group Presentation 2) into one story, presented in 15 minutes straight from the notebook.

## Data

| Source | What it gives us |
| :--- | :--- |
| [NHTSA Standing General Order 2021-01](https://www.nhtsa.gov/laws-regulations/standing-general-order-crash-reporting) crash reports for automated driving systems | 1,365 crash reports, 116 columns |
| Team cleaned crash table (from Group Presentation 1) | 1,257 crashes, 13 columns |
| GeoNames city table (`geonamescache`) | City population, latitude, longitude and time zone |
| Sun position (`astral`) | Sun elevation at the time and place of each crash, and whether it was dark |

The notebook downloads both CSV files from our earlier team repositories the first time it runs, so nothing needs to be added by hand.

## Notebook structure

| Chapter | What it covers | Presenter |
| :--- | :--- | :--- |
| 1. Setup | Packages, imports, data download | |
| 2. Meet the data | Data sources, data dictionary | Alamir |
| 3. What does a robotaxi crash look like? | EDA charts; Shapiro-Wilk, F-test, Welch t-test, one-way ANOVA, chi-square | Alamir |
| 4. Building the final dataset | Cleaning, augmentation, transformations (Box-Cox, log), PCA, final study dataset | Ricardo |
| 5. Hidden patterns | K-means clustering, monthly crash time series with naive and Holt forecasts | Ricardo |
| 6. Can we see it coming? | Multiple linear regression for crash speed; logistic regression and naive Bayes for injury | Sultan |
| 7. What the data taught us | Hypothesis verdicts, the story in four lines, limits | Sultan |
| 8. Summary and final hypothesis | 500-word summary of the use case | Sultan |

## What we found

- **Most crashes are low-energy.** 55% happen at 0 mph and 92% involve another motor vehicle.
- **The road changes the crash, the weather doesn't.** 39% of parking-lot crashes hit a fixed object, against 4% on streets (chi-square p < 0.001). Weather has no link to crash type (p = 0.62).
- **The road sets the speed.** Moving crashes average 5.0 mph in parking lots and 30.9 mph on highways (ANOVA p < 0.001, η² = 0.10).
- **Three kinds of moving crash.** K-means finds slow (63%), fast (29%) and older-model (7%) groups.
- **Crashes more than doubled in a year,** from 59 a month in Jun 2025 to 127 in Jun 2026, most likely because more robotaxis are driving.
- **Speed is only partly predictable.** A 9-variable regression explains 38% of the variation in training and cuts the test error from 11.4 to 7.6 mph.
- **Injuries are hard to see coming.** The balanced logistic regression catches 61% of injury crashes, but only 17% of its alarms are real.

## Final hypothesis

*Where a robotaxi crashes and who it crashes with, not the weather or the age of the vehicle, decide what kind of crash happens and how fast the robotaxi is moving, while what we know before a crash gives only a weak early warning of injury.*

## How to run it

**Google Colab (what we present from):** open `PROG8431_Final_Project_Team3.ipynb` in Colab and choose **Runtime → Run all**. The first cell installs any missing packages.

**Locally:**

```bash
pip install pandas numpy scipy statsmodels scikit-learn plotly geonamescache astral jupyter
jupyter notebook PROG8431_Final_Project_Team3.ipynb
```

The full notebook runs in under a minute. Running it also saves `final_study_dataset.csv`, the 613-crash table used for PCA and regression.

## Limits

- The reports count crashes, not miles driven, so we compare the mix of crashes, not crash rates.
- The data is self-reported by operators, and injuries are "alleged".
- Some groups are small (12 moving highway crashes, a 123-crash regression test set), so those results are less certain.
