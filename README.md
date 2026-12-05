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

Blue side has a higher observed win rate of 53.57%, compared to 46.43% for red side. Which may indicate that blue side may have other advantages that affects the win rate over red team such as advantage on vision, first pick priority, and more.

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

### NMAR Analysis

There is not sufficient evidence to classify golddiffat10 as not missing at random. The missing values may be caused by differences in data collection procedures across competitive leagues rather than the actual gold difference itself.

If unusually large gold differences were more likely to be unrecorded because of the way match statistics are collected, then the missingness could be NMAR.

Other information about data collection procedures, such as technical issues, and the availability of match statistics could help explain the missingness. If these observed factors explain the missingness, the column could instead be considered missing at random.

### Missingness Dependency

I investigated whether the missingness of golddiffat10 depends on two columns: league and playoffs.

I used only blue side observations to avoid counting the same match twice. Out of 9957 matches, 175 have missing gold difference values at 10 minutes.

Notice that league and playoffs are both categorical variables, so total variation distance is used as the test statistic to measure the difference between their distributions when golddiffat10 is missing and when it is not missing.

**Null Hypothesis:** The missingness of golddiffat10 is independent of league.

**Alternative Hypothesis:** The missingness of golddiffat10 depends on league.

- Test statistic: Total variation distance
- Significance level: 0.05
- Observed TVD: 0.93499
- Simulated p value: 0.0

<iframe src="plots/missingness-league.html" width="800" height="500" frameborder="0"></iframe>

After performing 1000 permutations, simulated TVDs were not as large as the observed TVD. Since the simulated p value of 0.0 is below the significance level of 0.05, we reject the null hypothesis.

There is statistically significant evidence that the missingness of golddiffat10 depends on league. This may be due to differences in data collection procedures across the region.

#### Missingness Dependency on Playoffs

**Null Hypothesis:** The missingness of golddiffat10 is independent of playoffs.

**Alternative Hypothesis:** The missingness of golddiffat10 depends on playoffs.

- Test statistic: Total variation distance (TVD)
- Significance level: 0.05
- Observed TVD: 0.02461
- Simulated p-value: 0.45

<iframe src="plots/missingness-playoffs.html" width="800" height="500" frameborder="0"></iframe>

After performing 1000 permutations, the resulting p value was 0.45. Which is greater than the significance level of 0.05, we fail to reject the null hypothesis. There is not sufficient evidence to conclude that the missingness of golddiffat10 depends on whether the match is a playoff match.

These results tells us that the missingness of golddiffat10 depends on league, suggesting that the missingness is not MCAR. But we cannot conclusively distinguish between MAR and NMAR using these permutation tests. This is important because removing matches with missing earlygame could disproportionately exclude matches from certain leagues.


## Hypothesis Testing

To investigate whether blue or red team has a advantage, I performed a hypothesis test comparing the probabilities of winning.

**Null Hypothesis:** Blue and red sides have an equal probability of winning a match, so with win rate of 50%.

**Alternative Hypothesis:** Blue and red sides have different probabilities of winning a match.

**Test Statistic:** The absolute difference between the observed blue side win rate and 0.5.

**Significance Level:** 0.05

I chose this test statistic because it directly measures how far the observed win rate is from an equal probability of winning. Taking the absolute difference tell us whether either side has an advantage.

I chose a significance level of 0.05 to limit the probability of incorrectly rejecting the null hypothesis to 5% under the assumptions of the test.

Since each match results in win or lose, I used only blue side observations to avoid counting the same match twice.

Under the null hypothesis, simulating 10000 experiments with the assuming of 50% chance of blue side winning and that match outcomes are independent.

- Blue-side win rate: 53.57%
- Red-side win rate: 46.43%
- Observed test statistic: 0.03570
- Simulated p-value: 0.0

<iframe src="plots/hypothesis-test.html" width="800" height="500" frameborder="0"></iframe>

As shown in the graph, the observed test statistic is greater than the simulated statistics under the null hypothesis. None of the 10000 simulations produced a statistic as the observed statistic.

Since the simulated p-value of 0.0 is below the significance level of 0.05, I reject the null hypothesis.

Therefore, we can conclude that there is statistically significant evidence that blue and red sides have different probabilities of winning under the assumptions of this test. Blue side has a higher observed win rate of 53.57%, compared to 46.43% for red side. But this does not necessarily mean that playing on blue side directly causes a higher chance of winning, since other factors such as team strategies and in game performance may influence the game.


## Framing a Prediction Problem

Prediction problem: Predict whether a team will win or lose based on their side and performance during the first 10 minutes of the game.

I will use binary classification problem due to two possible outcomes which is winning or losing. The response variable is result, where True represents a win and False represents a loss. I chose this response variable because it directly represents the match outcome that I want to predict. 

I will use accuracy as the evaluation metric since wins and losses are equally represented in the dataset. Unlike precision and recall, accuracy measures overall prediction performance, which is appropriate because correctly predicting both wins and losses is equally important.

Since the prediction is made at 10 minutes into the match, I will only use information available at or before 10 minutes. Reason why I choose 10 minutes is because at that point, we can observe the team's side, gold difference, experience difference, cs(creep score) difference, kills, and deaths. However, we do not know how long the game was or match outcome, so these will not be used as input features.

## Baseline Model

I used a decision tree classifier with a maximum depth of 2 to predict whether a team will win or lose a match.

The model uses two features: side and golddiffat10.

| Feature | Feature Type | Transformation |
|---|---|---|
| side | Nominal | One-hot encoding |
| golddiffat10 | Quantitative | No transformation |

There is one nominal feature, one quantitative feature, and zero ordinal features.

The side column was transformed using onehot encoding because blue and red are categorical values without a natural ordering. The golddiffat10 column was left unchanged because it's already numerical.

Before training the model, I removed observations with missing values in the selected modeling features. Then splited the dataset into 80% training data and 20% testing data based on gameid to prevent teams from the same match from appearing in separate datasets. All feature transformations and model training were implemented in a single sklearn pipeline.

### Model Performance

| Evaluation Metric | Accuracy |
|---|---:|
| Training Accuracy | 69.69% |
| Testing Accuracy | 68.88% |

I believe the baseline model is a reasonably good starting point because its testing accuracy is considerably higher than random guessing, which would achieve approximately 50% accuracy.

Since the two accuracy scores are close, the model does not appear to substantially overfit the training data. Although the baseline model performs reasonably well using only two features, there is still room for improvement by engineering additional features and tuning hyperparameters.


## Final Model

I continued using a decision tree classifier. In addition to the two features used in my baseline model. I included experience difference (xpdiffat10) and creep score difference (csdiffat10).

Experience difference represents the difference in champion progression, while creep score difference represents the difference in farming. Both features can help identify which team is performing better during the early game.

Two new features:

| Engineered Feature | Calculation |
|---|---|
| Kill Difference | killsat10 - deathsat10 |
| Total Kills | killsat10 + deathsat10 |

Kill difference measures a team's combat advantage during the first 10 minutes. Having more kills than deaths may indicate that a team might gain additional resources and control over enemy territory.

Total kills measures how much combat has occurred during the first 10 minutes, which also shows how intense the game was during the first 10 minutes. A kill difference of 2 in a match with 2 total kills is clearly different than a kill difference of 2 in a match with 20 total kills.

These features can provide additional information about earlygame performance that gold difference alone couldn't explain. Both features are available at the time of prediction, preventing postgame data leakage.


### Hyperparameter Tuning

I used GridSearchCV with fivefold crossvalidation to find the best combination of hyperparameters for my decision tree classifier based on accuracy.

| Hyperparameter | Values Tested | Best Value |
|---|---|---|
| max_depth | 2, 3, 4, 5, 7, 10 | 5 |
| min_samples_split | 2, 20, 50, 100 | 100 |
| criterion | gini, entropy | entropy |

The maximum depth controls the complexity of the decision tree, while the minimum sample split controls the minimum number of observations required to split a node. The criterion determines how the model evaluates the quality of each split.

I separated the crossvalidation folds by gameid to prevent opposing teams having the same match from appearing in separate training and validation sets. All feature transformations and model training were implemented in a single sklearn pipeline.

### Model Performance

The final model was trained and evaluated with the same training and testing datasets as the baseline model.

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| Baseline Model | 69.69% | 68.88% |
| Final Model | 70.75% | 69.09% |

The final model results in a training accuracy of 70.75% and a testing accuracy of 69.09%. Compared to the baseline model's testing accuracy of 68.88%, the final model increased a little.

Although the improvement was small, the additional features and hyperparameter tuning resulted in better prediction performance on unseen data.



## Fairness Analysis

Main goal here is to determine whether my final model predicts match outcomes equally accurately for blue-side and red teams.

- Group X: Blue side teams
- Group Y: Red side teams
- Evaluation Metric: Accuracy

I chose these two groups because my original research question focuses on the advantage of playing on blue or red side. I want to investigate whether my model also performs differently depending on the team's side.

**Null Hypothesis:** The final model has equal prediction accuracy for blue and red, and any observed difference is due to random chance.

**Alternative Hypothesis:** The final model has different prediction accuracies for blue and red.

**Test Statistic:** The absolute difference in prediction accuracy between blue and red.

**Significance Level:** 0.05

I used the predictions from my final model on the testing dataset. Then performed 1000 permutations by randomly swapping prediction correctness between blue and red teams within each match.

| Statistic | Value |
|---|---:|
| Blue-side accuracy | Approximately 69% |
| Red-side accuracy | Approximately 69% |
| Observed test statistic | 0.001022 |
| Number of permutations | 1,000 |
| P-value | 0.945 |
| Significance level | 0.05 |

<iframe src="plots/fairness.html" width="800" height="500" frameborder="0"></iframe>

The observed test statistic is within the distribution of simulated test statistics, which tells us that the observed difference in accuracy is consistent with random variation under the null hypothesis.

The observed difference in prediction accuracy between blue and red was approximately 0.10%. After performing 1000 permutations, the resulting p value was 0.945. Which is greater than the significance level of 0.05, we fail to reject the null hypothesis.

So we can conclude that there is not sufficient evidence to conclude that the final model has different prediction accuracies for blue and red sides. Although the model appears to perform similarly for both sides, it does not prove that the model is fair.


