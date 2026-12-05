league-side-advantage

An analysis of Blue and Red side advantages and match outcome prediction in competitive League of Legends. Project for DSC80 at UCSD.

Blue vs. Red: Does Side Matter in League of Legends?

A data analysis project exploring side advantages and match outcome prediction in competitive League of Legends.

By Daniel Lee

## Introduction

The dataset used in my project is from [Oracle's Elixir](https://oracleselixir.com/tools/downloads), which contains competitive League of Legends match data from 2026. League of Legends is a multiplayer competitive game where two teams of five players compete against each other on the map and each side is also known as blue side and red side.

Some question that I thought of: Which side has a higher chance of winning in League of Legends matches?

Even though both teams have the same amount of resources and objective, their map differs, the order of champion selection differs, and the has different pros and cons when competes for each objectives, and these may contribute to differences in win rates. Understanding whether one side has an advantage over another is important for players, coaches, and viewers because it provides insight into the competitive balance of the game.

The original dataset contains 119484 rows and 165 columns, as well as 9957 unique matches. My project will focus on team performance rather than how individual performs, because of that, I will primarily analyze team level observations.

### Relevant Columns

| Column | Description |
|---|---|
| gameid | Unique identifier for each match |
| position | Player role or team-level observation |
| league | Competitive league of the match |
| side | Blue or Red side |
| result | Whether the team won or lost |
| gamelength | Duration of the match in seconds |
| datacompleteness | Completeness of recorded match data |
| playoffs | Whether the match is a playoff match |
| golddiffat10 | Gold difference between teams at 10 minutes |
| xpdiffat10 | Experience difference between teams at 10 minutes |
| csdiffat10 | Creep score difference between teams at 10 minutes |
| killsat10 | Number of kills at 10 minutes |
| deathsat10 | Number of deaths at 10 minutes |

## Data Cleaning and Exploratory Data Analysis

<iframe
  src="plots/win-rate.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
