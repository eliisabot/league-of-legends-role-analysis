---
title: "Bot or Mid: Which Role Carries More Often in Professional League of Legends?"
---

**By: Eric Li**

## Introduction

League of Legends is a competitive multiplayer online game in which two teams of five players compete to destroy the opposing team's Nexus. Each player is assigned one of five roles: top, jungle, mid, bot, or support.

Mid laners and bot laners are often considered the main damage dealers and are expected to carry their teams to victory. This made me wonder whether one of these roles has a stronger relationship with winning than the other.

**Research Question: Is an early-game gold advantage in the mid lane or bot lane more strongly associated with winning a professional League of Legends match?**

I chose gold difference at 15 minutes as my primary measure of early-game performance because gold allows players to purchase items and become stronger. Comparing a player's gold to that of their opponent provides a way to measure their relative performance.

Understanding which role's early-game performance is more closely associated with winning could help players, coaches, and teams decide how to distribute resources and prioritize different lanes.

### Dataset Overview

This analysis uses the 2022 professional League of Legends dataset provided by [Oracle's Elixir](https://oracleselixir.com/).

The original dataset contains **150,228 rows and 165 columns**, representing **12,519 unique professional games**. Each game contains 10 individual player observations and two team-level observations. Since this project focuses on mid and bot laners, I primarily analyze observations from these two positions.

### Relevant Columns

| Column | Description |
| --- | --- |
| `gameid` | Unique identifier for each game. |
| `league` | Professional league in which the game was played. |
| `position` | The player's assigned role. |
| `side` | Whether the player belongs to the blue or red team. |
| `result` | Whether the player's team won (1) or lost (0). |
| `golddiffat15` | Gold difference between a player and their opponent at 15 minutes. |
| `xpdiffat15` | Experience difference at 15 minutes. |
| `csdiffat15` | Creep score difference at 15 minutes. |
| `kills` | Total kills earned by the player. |
| `deaths` | Total deaths of the player. |
| `assists` | Total assists earned by the player. |
| `datacompleteness` | Whether the recorded data is complete or partial. |


## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Since my research question focuses on comparing mid laners and bot laners, I filtered the original dataset to include only players from these two positions. I also selected the 12 columns relevant to my analysis and created a separate DataFrame called `cleaned_lol` so that the original dataset remained unchanged.

The following cleaning steps were performed:

- Selected the 12 relevant columns described in the introduction.
- Filtered the dataset to include only mid and bot laners.
- Reset the index after filtering.
- Examined the data types and checked for missing values.
- Checked for duplicate observations using `gameid`, `side`, and `position`, since each team should only have one player assigned to each position in a game. No duplicates were found.

After filtering, the dataset contained **50,076 rows and 12 columns**, with 25,038 observations for each position.

### Handling Missing Values

The columns `golddiffat15`, `xpdiffat15`, and `csdiffat15` each contained 7,552 missing values, accounting for approximately 15.08% of the filtered dataset. All other selected columns had no missing values.

| Column | Missing Count | Missing Percentage |
|---|---:|---:|
| `golddiffat15` | 7,552 | 15.08% |
| `xpdiffat15` | 7,552 | 15.08% |
| `csdiffat15` | 7,552 | 15.08% |

Every observation marked as partial was missing all three statistics at 15 minutes, while observations marked as complete had no missing values in these columns. This suggests that the missing values may be related to how the game data was collected.

I chose to leave these values as NaN because replacing them with zero would be misleading. A gold difference of zero means that both players have the same amount of gold, not that their gold information is missing.

Since my research question focuses on gold difference at 15 minutes, I created a separate DataFrame called `analysis_lol` that excludes observations with missing gold differences. This resulted in **42,524 rows and 12 columns**, with 21,262 observations for each position. I retained the missing values in `cleaned_lol` for the assessment of missingness.

### Cleaned DataFrame

The following table shows the first five rows of my cleaned DataFrame.

| gameid | league | datacompleteness | position | side | result | kills | deaths | assists | golddiffat15 | xpdiffat15 | csdiffat15 |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| ESPORTSTMNT01_2690210 | LCKC | complete | mid | Blue | 0 | 2 | 2 | 3 | -475.0 | 153.0 | 1.0 |
| ESPORTSTMNT01_2690210 | LCKC | complete | bot | Blue | 0 | 2 | 4 | 2 | -793.0 | -1343.0 | -34.0 |
| ESPORTSTMNT01_2690210 | LCKC | complete | mid | Red | 1 | 6 | 3 | 12 | 475.0 | -153.0 | -1.0 |
| ESPORTSTMNT01_2690210 | LCKC | complete | bot | Red | 1 | 8 | 2 | 10 | 793.0 | 1343.0 | 34.0 |
| ESPORTSTMNT01_2690219 | LCKC | complete | mid | Blue | 0 | 2 | 4 | 0 | -384.0 | -409.0 | 0.0 |

### Univariate Analysis

Before comparing mid and bot laners, I wanted to better understand what early-game performance typically looks like in professional League of Legends.

#### Distribution of Gold Difference at 15 Minutes

<iframe src="gold_distribution.html" width="100%" height="500" frameborder="0"></iframe>

The distribution of gold difference at 15 minutes is roughly symmetric and centered around zero. Most players are within 2,000 gold of their opponents, while larger gold differences are less common. The symmetry makes sense because one player's gold advantage is their opponent's gold disadvantage.

#### Distribution of Creep Score Difference at 15 Minutes

Creep score (CS) measures the number of minions and jungle monsters a player has killed. Creep score difference measures how far ahead or behind a player is compared to their opponent in terms of farming.

<iframe src="cs_distribution.html" width="100%" height="500" frameborder="0"></iframe>

Similar to gold difference, the distribution of creep score difference is roughly symmetric and centered around zero. Most players are within 30 CS of their opponent at 15 minutes, while differences greater than 50 CS in either direction are much less common. This shows that most players stay relatively close to their opponents in terms of farming during the early game.

### Bivariate Analysis

After examining the distributions of individual variables, I wanted to see how gold difference at 15 minutes relates to winning a game and whether there are noticeable differences between mid and bot laners.

#### Gold Difference at 15 Minutes by Game Outcome

<iframe src="gold_by_outcome.html" width="100%" height="500" frameborder="0"></iframe>

Players who won generally had a higher gold difference at 15 minutes than players who lost. However, there is still overlap between the two groups, meaning that being ahead in gold early on does not always guarantee a win. This suggests that early-game gold advantage is associated with winning, but it is not the only factor related to the outcome of a game.

#### Gold Difference at 15 Minutes by Position

<iframe src="gold_by_position.html" width="100%" height="500" frameborder="0"></iframe>

Both mid and bot laners have a median gold difference of around zero, but bot laners have a noticeably wider distribution. This means that bot laners tend to experience larger gold leads and deficits than mid laners at 15 minutes. However, this does not necessarily mean that bot laners have a stronger relationship with winning.

### Interesting Aggregates

After seeing that bot laners tend to have larger gold differences than mid laners, I wanted to see how often players from each position win when they are ahead or behind in gold at 15 minutes.

I created a new column called `gold_status` that categorizes players based on their gold difference at 15 minutes:

- **Ahead:** Gold difference is greater than zero.
- **Behind:** Gold difference is less than zero.
- **Even:** Gold difference is equal to zero.

I then created a pivot table grouping players by their position and gold status. Since `result` is a binary variable, taking its mean gives the proportion of games won. I multiplied these proportions by 100 to obtain win percentages.

#### Win Rate (%) by Position and Gold Status

| Position | Ahead | Behind | Even |
|---|---:|---:|---:|
| Bot | 65.44% | 34.56% | 50.00% |
| Mid | 66.08% | 33.92% | 50.00% |

Both mid and bot laners win more often when they are ahead in gold at 15 minutes. What I found interesting was that mid laners had a slightly higher win rate of 66.08% compared to bot laners at 65.44%, even though the previous box plot showed that bot laners tend to have larger gold differences.

However, the difference between the two win rates is only 0.64 percentage points. I want to investigate whether this difference is statistically significant or if it could simply be due to random chance.


## Assessment of Missingness

### NMAR Analysis

I don't believe that `golddiffat15` is NMAR (Not Missing At Random). From my earlier data cleaning, I found that every match record labeled as partial was missing its 15-minute statistics, while complete records had all of these statistics available.

I think this has more to do with how the match data was collected than how well a player performed. For example, certain leagues may not have access to the same data collection tools as other leagues.

Since the missingness can be explained by an existing column, `datacompleteness`, I believe that `golddiffat15` is more likely MAR (Missing At Random) than NMAR. However, having more information about how each league collects its match statistics would help explain why certain records are incomplete.

### Missingness Dependency

I investigated whether the missingness of `golddiffat15` depends on three other variables: league, game duration, and which side wins the game.

Since each game contains multiple player observations, I grouped the data by `gameid` before running my permutation tests. I found that gold difference was either missing for all analyzed players in a game or recorded for all of them. Because of this, I shuffled missingness across games rather than individual players.

For each test, I ran 1,000 permutations using a significance level of 0.05.

#### 1. Does Missingness Depend on League?

One thing that stood out to me was that some leagues, such as LPL and LDL, were missing all of their gold difference statistics at 15 minutes, while most other leagues had no missing values at all.

- **Null Hypothesis:** The missingness of `golddiffat15` does not depend on league.
- **Alternative Hypothesis:** The missingness of `golddiffat15` depends on league.
- **Test Statistic:** Total Variation Distance (TVD) between the distribution of leagues when gold difference is missing and when it is not missing.
- **Significance Level:** 0.05
- **Observed Statistic:** 0.9926
- **Empirical P-value:** 0.000

<iframe src="missingness_league.html" width="100%" height="500" frameborder="0"></iframe>

After running 1,000 permutations, none of the simulated TVDs were as large as my observed TVD of 0.9926. Since my empirical p-value is below my significance level of 0.05, I reject the null hypothesis.

There is strong evidence that the missingness of `golddiffat15` depends on league. This supports what I noticed earlier about certain leagues having completely missing gold difference statistics.

#### 2. Does Missingness Depend on Game Duration?

I originally expected game duration to have little to do with whether gold difference was recorded. I wanted to investigate whether this was actually the case.

- **Null Hypothesis:** The missingness of `golddiffat15` does not depend on game duration.
- **Alternative Hypothesis:** The missingness of `golddiffat15` depends on game duration.
- **Test Statistic:** Absolute difference in mean game duration between games with and without missing gold difference statistics.
- **Significance Level:** 0.05
- **Observed Statistic:** 46.19 seconds
- **Empirical P-value:** 0.000

<iframe src="missingness_duration.html" width="100%" height="500" frameborder="0"></iframe>

Games with missing gold difference statistics were about 46 seconds shorter on average than games without missing values.

None of the 1,000 simulated differences were as large as my observed difference. Since my empirical p-value is below 0.05, I reject the null hypothesis.

One possible explanation is that different leagues have different average game durations. Since I already found that missingness depends on league, this relationship could also be related to league rather than game duration itself.

#### 3. Does Missingness Depend on Which Side Wins?

I would not expect the winning side to affect whether gold difference statistics are recorded.

- **Null Hypothesis:** The missingness of `golddiffat15` does not depend on whether the blue side wins.
- **Alternative Hypothesis:** The missingness of `golddiffat15` depends on whether the blue side wins.
- **Test Statistic:** Absolute difference in blue side win rates between games with and without missing gold difference statistics.
- **Significance Level:** 0.05
- **Observed Statistic:** 0.0132
- **Empirical P-value:** 0.277

<iframe src="missingness_side.html" width="100%" height="500" frameborder="0"></iframe>

After running 1,000 permutations, I obtained an empirical p-value of 0.277. The observed difference in blue side win rates between games with and without missing gold difference statistics was only about 1.32 percentage points.

Since my p-value is greater than my significance level of 0.05, I fail to reject the null hypothesis. There is not enough evidence to suggest that the missingness of `golddiffat15` depends on which side wins the game.

### Missingness Conclusion

Based on my permutation tests, I found strong evidence that the missingness of `golddiffat15` is associated with league and game duration, but I did not find significant evidence that it depends on which side wins.

I believe that `golddiffat15` is likely MAR because its missingness can be partially explained by other observed columns, particularly league. However, my tests cannot completely rule out NMAR.

This is important for my research question because removing rows with missing gold difference statistics excludes certain leagues entirely. As a result, my comparison of mid and bot lane performance may not be representative of all professional League of Legends games.



## Hypothesis Testing

Now that I have explored the dataset and investigated its missingness, I want to determine whether having an early gold advantage in mid lane or bot lane is more strongly associated with winning a game.

**Null Hypothesis:** The win rates of teams with a gold advantage at 15 minutes are the same for mid and bot lane.

**Alternative Hypothesis:** The win rates of teams with a gold advantage at 15 minutes are different between mid and bot lane.

**Test Statistic:** The absolute difference in win rates between teams with a positive gold difference at 15 minutes in mid lane and bot lane.

I chose this test statistic because it directly measures how differently an early gold advantage in each role is associated with winning. I am using an absolute difference because I want to investigate whether either role has a stronger association with winning, rather than assuming one role is more influential.

**Significance Level:** 0.05

I performed a permutation test by randomly swapping the mid and bot lane gold advantage indicators within each game while keeping the game outcomes unchanged. This preserves the relationship between players participating in the same game. Under the null assumption that the two roles' gold advantage indicators are exchangeable within games, I generated an empirical distribution of the absolute difference in win rates using 1,000 permutations.

| Position | Win Rate When Ahead at 15 Minutes |
| --- | --- |
| Mid Lane | 66.08% |
| Bot Lane | 65.44% |

**Observed Test Statistic:** 0.00643

**P-value:** 0.305

<iframe
  src="hypothesis_test.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Conclusion

After performing 1,000 permutations, I obtained a p-value of 0.305 and an observed test statistic of approximately 0.00643. Since the p-value is greater than my significance level of 0.05, I fail to reject the null hypothesis.

Although teams with a gold advantage in mid lane at 15 minutes had a slightly higher win rate (66.08%) than teams with a gold advantage in bot lane (65.44%), there is insufficient statistical evidence to conclude that an early gold advantage in either role is more strongly associated with winning.

This suggests that the observed difference could be explained by random variation under the permutation test's null assumption. However, this does not prove that both roles are equally influential.


## Framing a Prediction Problem

I want to predict whether a player's team will win or lose a game based on how well they perform in mid or bot lane during the first 15 minutes.

**Prediction Type:** Binary classification.

**Response Variable:** `result` (1 for a win and 0 for a loss). I chose this variable because I ultimately want to know whether an early-game advantage translates into winning the game.

**Evaluation Metric:** Accuracy. I chose accuracy over F1-score because my cleaned dataset contains an equal number of wins and losses (50% each), and I care about predicting both outcomes equally.

**Time of Prediction:** 15 minutes into the game.

At the time of prediction, I have access to the following features:

- `position`: Player's role (mid or bot).
- `side`: Blue or Red team.
- `golddiffat15`: Gold difference at 15 minutes.
- `xpdiffat15`: Experience difference at 15 minutes.
- `csdiffat15`: Creep score difference at 15 minutes.

I will not include total kills, deaths, or assists because these end-of-game statistics would not be available at the time of prediction. Including them would introduce data leakage.

## Baseline Model

For my baseline model, I decided to use logistic regression with two features: `position` and `golddiffat15`. I chose these features because I want to see how well a player's role and early gold advantage alone can predict whether their team will win.

### Features and Preprocessing

| Feature | Feature Type | Transformation |
| --- | --- | --- |
| `position` | Nominal | One-hot encoding |
| `golddiffat15` | Quantitative | StandardScaler |

My baseline model contains one nominal feature, one quantitative feature, and no ordinal features.

The `position` column is nominal because mid and bot lane do not have a natural ordering, while `golddiffat15` is quantitative because it measures the difference in gold between a player and their opponent.

I combined the preprocessing steps and logistic regression into a single sklearn Pipeline. I also split my data into 80% training and 20% testing by game ID using `GroupShuffleSplit` so that players from the same game would not end up in both sets.

### Baseline Model Performance

| Evaluation Metric | Accuracy |
| --- | --- |
| Training Accuracy | 65.82% |
| Testing Accuracy | 65.47% |

My baseline model had a training accuracy of 65.82% and a testing accuracy of 65.47%. I think this is a decent starting point considering that I am only using the player's position and gold difference at 15 minutes. Since my cleaned dataset has an equal number of wins and losses, the model performs better than randomly guessing.

The training and testing accuracies are also very close, which suggests that my model is not overfitting much. However, gold difference alone does not capture everything that happens during the first 15 minutes. I want to see if adding other features, such as XP difference and CS difference, can improve my model.

## Final Model

For my final model, I wanted to see if adding more information about a player's early-game performance could improve my predictions. My baseline model only looked at position and gold difference, but being ahead in gold isn't the only way a player can gain an advantage over their opponent.

### Feature Engineering

The two new features I decided to add were:

- **`xpdiffat15` (Experience Difference at 15 Minutes):** This measures how much more or less experience a player has compared to their lane opponent at 15 minutes. Experience allows players to level up and unlock or upgrade abilities, so being ahead in experience can give a player an advantage in fights. I used StandardScaler to standardize this feature.
- **`csdiffat15` (Creep Score Difference at 15 Minutes):** Creep Score (CS) measures the number of minions and jungle monsters a player has killed. Players with higher CS generally earn more gold, allowing them to purchase stronger items. I used QuantileTransformer to measure how a player's CS difference compares to others in the training data.

My final model used the following four features:

| Feature | Feature Type | Transformation |
| --- | --- | --- |
| `position` | Nominal | One-hot encoding |
| `golddiffat15` | Quantitative | StandardScaler |
| `xpdiffat15` | Quantitative | Median imputation and StandardScaler |
| `csdiffat15` | Quantitative | Median imputation and QuantileTransformer |

I filled missing XP and CS differences using their training medians and combined all preprocessing steps with logistic regression in a single sklearn Pipeline.

### Hyperparameter Tuning

I continued using logistic regression but tuned two hyperparameters:

- **C:** Controls the strength of regularization. Smaller values apply stronger regularization, while larger values apply weaker regularization.
- **Penalty:** Determines how the model penalizes its coefficients. I compared L1 and L2 because some of my features may contain similar information.

| Hyperparameter | Values Tested | Best Value |
| --- | --- | --- |
| C | 0.01, 0.1, 1, 10, 100 | 100 |
| Penalty | L1, L2 | L1 |

I used GridSearchCV with 5-fold cross-validation to find the best combination based on accuracy. I used GroupKFold to keep players from the same game together during cross-validation. I also used the same training and testing sets from my baseline model to make the comparison fair.

The best combination was C = 100 with an L1 penalty, which achieved a cross-validation accuracy of 65.93%.

### Final Model Results

| Evaluation Metric | Baseline Model | Final Model |
| --- | --- | --- |
| Training Accuracy | 65.82% | 65.94% |
| Testing Accuracy | 65.47% | 65.96% |

My final model was slightly better than my baseline model, with the testing accuracy increasing from 65.47% to 65.96%, an improvement of approximately 0.49 percentage points. I think one reason the improvement was so small is that gold, experience, and creep score are already related to each other.

Even though the improvement was small, the final model correctly predicted more outcomes on the testing set. The training and testing accuracies were also very close, which suggests that my model is not overfitting much.

## Fairness Analysis

For my fairness analysis, I wanted to see whether my final model is better at predicting game outcomes for mid lane players or bot lane players.

- **Group X:** Mid lane players
- **Group Y:** Bot lane players
- **Evaluation Metric:** Accuracy

I chose accuracy because I want to see how often my model correctly predicts wins and losses for each role.

**Null Hypothesis:** My model performs equally well for mid and bot lane players, and prediction correctness is exchangeable between roles within games.

**Alternative Hypothesis:** My model has different accuracies for mid and bot lane players.

**Test Statistic:** Absolute difference in accuracy between mid and bot lane players.

**Significance Level:** 0.05

### Permutation Test

I performed 1,000 permutations by randomly swapping mid and bot lane labels within selected games while keeping the predictions and actual outcomes unchanged.

| Position | Accuracy |
| --- | --- |
| Mid Lane | 66.38% |
| Bot Lane | 65.54% |

**Observed Test Statistic:** 0.00846

**P-value:** 0.5255

<iframe
    src="fairness_test.html"
    width="800"
    height="600"
    frameborder="0"
></iframe>

### Conclusion

After running 1,000 permutations, I got a p-value of 0.5255. Since this is greater than my significance level of 0.05, I fail to reject the null hypothesis.

My model was slightly more accurate for mid lane players than bot lane players, but the difference was less than one percentage point. Based on my permutation test, there isn't enough evidence to say that my model performs better for one role than the other.

