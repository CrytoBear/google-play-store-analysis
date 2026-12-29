# Google Play Store Analysis: What Should a Small Developer Build?

**Course:** IIB40303 Programming for Data Analytics

**Group:** Play Store Analysts

**Members:** Hilmi Haikal bin Hasan (Leader), Noor Fatin Aqilah binti Amat Roslan, Syed Fikri Syaddad bin Syed Izwan Shariman

## Project summary
We studied 9,659 apps from the Google Play Store. We wanted to know what kind of app a small developer should build. We looked at category, price type, app size and last update, and how they are linked to installs and ratings. Some categories, such as EDUCATION, have few apps but many of them have 1M+ installs. Paid apps and recently updated apps have slightly higher ratings.

## Research questions
**Main question:** For apps on the Google Play Store, how are category, price type, app size and update date linked to installs and ratings, and what should a small app developer build?
1. Which categories have high installs but fewer competing apps?
2. Do paid apps have different ratings from free apps, after considering category?
3. Are app size and last update linked to ratings?

## Data
- **Source:** Google Play Store Apps by Lavanya Gupta, https://www.kaggle.com/datasets/lava18/google-play-store-apps
- **Licence:** Creative Commons Attribution 3.0 (CC BY 3.0)
- **Retrieved:** (date you downloaded it)
- **Size:** 10,841 rows and 13 columns before cleaning, 9,659 apps after cleaning
- **Changes:** we removed duplicates and one broken row, changed text to numbers and added new columns

## Key findings
- 57.9% of EDUCATION apps have 1M+ installs, with only 107 apps in the data.
- Paid apps have slightly higher ratings than free apps (effect 0.158, p < 0.001).
- Apps not updated for a long time have slightly lower ratings (rho = -0.182).

## Folders
- `data/raw`: original data and licence
- `data/processed`: clean data
- `notebooks`: our analysis, run in order from 01 to 04
- `reports`: final report and figures
- `presentation`: slides and video link
- `docs`: Self-Check, Team Charter, contribution log, cleaning log and data dictionary

## How to run
1. Clone this repository.
2. Create a Python 3.13 environment: `python -m venv .venv`
3. Activate it on Windows: `.venv\Scripts\activate`
4. Install the packages: `pip install -r requirements.txt`
5. Run the notebooks in order: 01, 02, 03, 04.

## Links
- **Report:** (add link)
- **Slides:** (add link)
- **Video:** (add YouTube link)

## Team
| Member | Role | Main work |
|---|---|---|
| Hilmi Haikal bin Hasan | Leader | GitHub, notebook 01, Q1 |
| Noor Fatin Aqilah binti Amat Roslan | Data cleaning | Notebook 02, cleaning log, data dictionary, Q2 |
| Syed Fikri Syaddad bin Syed Izwan Shariman | Insights and checks | Project documents, Q3, notebook 04 |

## Limitations
- The data is from 2018, so it does not show the market today.
- Installs are rounded down, so they are not exact.
- The data does not have every app on the Play Store.
- Our results show links, not causes.