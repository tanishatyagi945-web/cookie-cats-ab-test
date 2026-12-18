# Mobile Game A/B Test: Cookie Cats Gate Placement

A two-proportion z-test comparing player retention when the first progression gate moves from level 30 to level 40.

![Day 7 retention by gate](day7_retention.png)

## Question
Does moving the first gate from level 30 to level 40 change how many players return after 1 and 7 days?

## Data
Source: [Mobile Games A/B Testing - Cookie Cats on Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing). Check the dataset's licence before reusing it.

- 90,189 players, each assigned to one group
- gate_30: 44,700 players
- gate_40: 45,489 players
- No missing values or duplicate user IDs

## Method
1. Checked the data for missing values, duplicates and group sizes.
2. Calculated Day 1 and Day 7 retention for each group.
3. Reviewed the distribution of game rounds, which has a few very heavy players (up to 49,854 rounds). I kept the 116 players above 1,000 rounds because they are genuine players and the retention test doesn't depend on rounds.
4. Ran a two-proportion z-test on Day 7 retention, with significance level 0.05. Day 7 was chosen as the main measure because it shows whether players stay for a week.

## Results

| Measure | gate_30 | gate_40 | Difference |
|---|---|---|---|
| Day 1 retention | 44.8% | 44.2% | 0.6 points |
| Day 7 retention | 19.0% | 18.2% | 0.8 points |

Day 7 difference: z = 3.16, p = 0.0016.

## Conclusion
Day 7 retention was higher for gate_30 than gate_40. The difference is statistically significant (p < 0.05), so it is unlikely to be chance. However, the effect is small, so the team should weigh it against other factors before deciding.

## Limitations
- The test covers only players who installed the game during this period.
- It shows that retention differed, but not why.
- The Day 1 difference was not formally tested, and is reported as a secondary result.
- Retention is not the same as revenue, so this result doesn't show the business impact.

## Tools
Python, pandas, scipy, matplotlib, Jupyter Notebook (VS Code)

## Files
- `analysis.ipynb`: the full analysis notebook
- `day7_retention.png`: the retention chart

## How to run
1. Download `cookie_cats.csv` from the dataset link in the Data section.
2. Place it in the same folder as `analysis.ipynb`.
3. Open `analysis.ipynb` in Jupyter Notebook or VS Code and run the cells from top to bottom.

Requires Python 3 with `pandas`, `numpy`, `scipy` and `matplotlib`. Install them with:

```
pip install pandas numpy scipy matplotlib
```
