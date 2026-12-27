# Personal Health Data Analyzer

A Python program that takes eight months of real data from my Amazfit smartwatch (steps, sleep and heart rate), cleans it, and compares every day with goals chosen by the user. It then ranks the best and worst days, gives recommendations, draws four charts and writes a text report.

Final project for **Fundamentals of AI Programming for Engineering Applications** at Dong-A University (Busan, South Korea), Fall 2026, made during my Erasmus exchange semester.

![The four charts created by the program](outputs/plots.png)

## What it does

| Step | What happens |
| --- | --- |
| Input | reads three CSV files exported from the Zepp app, and asks the user for three goals (sleep hours, steps, maximum resting heart rate) |
| Cleaning | removes the days and nights when the watch was not worn, and turns 170,237 heart rate measurements into one resting value per day |
| Combining | merges the three tables by date into one table: 167 complete days, 11 columns |
| Analysis | overall averages, sleep quality (deep and REM sleep), monthly trends |
| Scoring | one point for each goal reached, so every day gets a score from 0 to 3; ranks the 5 best and 5 worst days |
| Output | rule-based recommendations, four charts (`plots.png`) and a text report (`report.txt`) |

Every function receives the goals as a parameter, so changing the goals changes the scores, the ranking and the recommendations.

## Main results (default goals: 7.5 h sleep, 8,000 steps, 50 bpm)

- Average day: **7,916 steps, 7.4 hours of sleep, resting heart rate 43.3 bpm**
- Cleaning mattered most: before removing the nights without the watch, the average sleep looked like **5.3 hours**
- Goals reached: sleep on 53% of nights, steps on 41% of days, heart rate on 98% of days
- With stricter goals (8 h, 10,000 steps, 42 bpm) the average score drops from 1.92 to 1.15 out of 3

The full sample report is in [`outputs/report.txt`](outputs/report.txt).

## How to run it

**On your computer**

```bash
git clone <this repository's URL>
cd personal-health-data-analyzer
pip install -r requirements.txt
jupyter notebook Personal_Health_Data_Analyzer.ipynb
```

Then **Run All**. Under the Part 11 cell, answer the three questions or press Enter to use the default goals.

**In Google Colab**

1. File → Upload notebook → `Personal_Health_Data_Analyzer.ipynb`
2. Upload `activity.csv`, `sleep.csv` and `heartrate.csv` from the `data` folder with the Files panel on the left
3. Runtime → Run all

The first cell finds the data by itself, in the `data` folder or next to the notebook.

## Repository structure

```
personal-health-data-analyzer/
├── Personal_Health_Data_Analyzer.ipynb   the program (with saved outputs)
├── data/
│   ├── activity.csv      one row per day: steps, distance, calories
│   ├── sleep.csv         one row per night: deep, light, REM and awake minutes
│   └── heartrate.csv     one measurement about every minute
├── outputs/
│   ├── plots.png         the four charts (default goals)
│   └── report.txt        the automatic report (default goals)
├── docs/
│   ├── Project_Report.pdf / .docx   project description
│   └── Presentation.pdf / .pptx     final presentation
└── requirements.txt
```

## Python concepts used

Variables and type casting, input/output, lists and dictionaries, conditionals (`if/elif/else`), loops, functions with parameters and return values, exception handling (`try/except ValueError`), file handling (reading CSV, writing `report.txt`), sorting, pandas (`read_csv`, filtering, `groupby`, `merge`, `describe`) and matplotlib (`subplots`, line, bar, histogram, scatter).

## Limitations

- The data comes from one person, so the results can't be generalized.
- The resting heart rate is an estimate (the lowest value of each day), and the watch seems not to record values below about 40 bpm.
- Only 171 of 245 days have all three measurements, and November is incomplete (the data ends on 23 November).
- The limits used in the recommendations are our own choices, not medical standards.

## Course

Final project for Fundamentals of AI Programming for Engineering Applications, Prof. Rey Jalbuena, Dong-A University.

## Use of AI tools

ChatGPT was used to understand the project instructions and develop the idea, and Claude (Anthropic) to help write and debug the code and to help write the report. All the results come from running the notebook on the data in this repository.

## Data

The dataset is my own Amazfit data, exported from the Zepp app (27 March – 26 November 2026). It contains only dates, steps, distance, calories, sleep phases and heart rate values: no name, account or location data.
