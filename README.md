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

My research question focuses on which side has a higher chance of winning, so I decided to use only team level observations. This reduced the dataset from 119484 rows to 19914 rows.

I also selected relevant columns, converted the result column into boolean values, and converted game duration from seconds to minutes to make it easier to read.

There were total 350 missing values in golddiffat10. I kept these missing values because those matches still contain valid match outcomes, and removing them may affect our analysis of win rates.

Below are the first five rows of selected columns from the cleaned DataFrame.

| gameid | league | side | result | game_minutes | golddiffat10 |
|---|---|---|---|---:|---:|
| 13057-13057_game_1 | DCup | Blue | False | 37.9667 | nan |
| 13057-13057_game_1 | DCup | Red | True | 37.9667 | nan |
| 13058-13058_game_1 | DCup | Blue | True | 31.3667 | nan |
| 13058-13058_game_1 | DCup | Red | False | 31.3667 | nan |
| 13059-13059_game_1 | DCup | Blue | False | 27.55 | nan |

### Univariate Analysis

<iframe src="plots/game-duration.html" width="800" height="500" frameborder="0"></iframe>

Most matches last about 25 to 35 minutes as shown above. We can observe the right skewed graph with small number of matches that last longer than 45 minutes.

<iframe src="plots/gold-distribution.html" width="800" height="500" frameborder="0"></iframe>

The distribution of blue side gold difference at 10 minutes is centered near zero. This tell us that many matches are fairly balanced during the early game, although we can also observe that some teams had big gold lead at 10 minutes around 3.5k to 6k.

### Bivariate Analysis

<iframe src="plots/win-rate.html" width="800" height="500" frameborder="0"></iframe>

Blue side has a higher observed win rate of 53.57%, compared to 46.43% for red side. Which may indicate that blue side may have other advantages that affects the win rate over red team such as advantage on vision, first pick priority and more.

<iframe src="plots/gold-by-side.html" width="800" height="500" frameborder="0"></iframe>

Blue side has a slightly higher median gold difference at 10 minutes than red side. However, the two distributions have some overlap, which tell us that the difference in early game gold advantages between the two sides is relatively small.

### Interesting Aggregates

I created a pivot table to investigate whether Blue and Red side win rates vary across different leagues. The following table displays the win rates for the first ten of the 44 leagues in the dataset.

| league | Blue | Red |
|---|---:|---:|
| AC | 0.421053 | 0.578947 |
| AL | 0.545205 | 0.454795 |
| AM | 0.571429 | 0.428571 |
| CBLOL | 0.581940 | 0.418060 |
| CCWS | 0.400000 | 0.600000 |
| CD | 0.523256 | 0.476744 |
| DCGI | 0.492958 | 0.507042 |
| DCup | 0.333333 | 0.666667 |
| EBL | 0.460094 | 0.539906 |
| EM | 0.553435 | 0.446565 |

The table shows that not all blue side have a higher win rate. We can observe that blue side has a higher win rate in CBLOL, while Red side has a higher win rate in AC. This may suggest that the observed side advantage may differs across leagues.


## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
