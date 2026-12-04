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

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
