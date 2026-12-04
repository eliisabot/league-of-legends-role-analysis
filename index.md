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

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
