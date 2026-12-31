# Predicting Employee Attrition (Kaggle Playground S6E12)

I was kind of bored, so I decided to predict who's going to quit their job. lol

This is my notebook for Kaggle's Playground Series, Season 6 Episode 12. Given 27 facts about an employee, such as their pay, overtime and burnout, the goal is to predict the probability that they leave.

## Results so far

| Model | ROC AUC (5-fold CV) |
|---|---|
| Logistic regression | 0.8310 ± 0.0004 |
| **LightGBM, small trees** | **0.8361 ± 0.0006** |

Both models use the same shuffled, stratified folds. These are my own validation scores, not leaderboard scores.

## The data

- 699,689 training rows and 299,867 test rows
- 20 numeric features and 7 categorical ones
- No missing values
- About 17.8% of employees leave, so always guessing "stays" is already 82% accurate. That's why I use ROC AUC instead of accuracy.

## What I found

**Mood beats money.** I split each numeric feature into up to 10 groups and compared how often people left in each one. These five separated people the most:

| Feature | Lowest group | Highest group |
|---|---|---|
| Engagement score | 1.6% left | 52.2% left |
| Burnout score | 1.7% left | 51.8% left |
| Manager support score | 3.8% left | 42.5% left |
| Work-life balance score | 4.9% left | 37.6% left |
| Overtime hours per week | 6.8% left | 38.2% left |

Monthly income only ranged from 14.1% to 21.1%, and job role barely mattered on its own.

**Small trees beat big ones.** Going from LightGBM's default 31 leaves to 8, with more trees and some extra regularization, raised the score from 0.8350 to 0.8361.

## Run it yourself

1. Download `train.csv`, `test.csv` and `sample_submission.csv` from the competition's Kaggle page and put them in this folder.
2. Install the packages (I used Python 3.12):

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn lightgbm ipykernel
   ```

   On a Mac, LightGBM may also need `libomp` (`brew install libomp`).
3. Open `train.ipynb` and run the cells from top to bottom. The last one writes `submission.csv`.

## If I'm still bored

- [ ] Tune LightGBM a bit more
- [ ] Try CatBoost and XGBoost
- [ ] Blend the boosted models
- [ ] Average a few random seeds
