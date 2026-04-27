NBA Win Factors: A Data-Driven Look at What Actually Wins Games
Overview
What separates winning teams from losing teams in the NBA? As someone who works full-time for a college basketball team, I wanted to know whether the same principles apply at the professional level — or if the NBA is fundamentally different.

This project analyzes NBA team statistics from the 2020–2025 seasons to identify which metrics most strongly correlate with win percentage. The goal wasn't just to build a predictive model, but to understand why certain stats matter more than others in the modern NBA.

Key insight: In the NBA, shooting efficiency (both offensive and defensive) overwhelmingly drives success — while traditional "effort" stats like offensive rebounding and turnovers play a much smaller role than they do in college basketball.

Data Source
NBA team statistics from the 2020–21 through 2024–25 seasons. Data includes traditional box score stats (points, rebounds, assists, turnovers, shooting percentages, etc.) as well as opponent-adjusted metrics.

Methodology
1. Exploratory Data Analysis (EDA)
Computed correlation matrices to identify relationships between numeric variables and win percentage

Performed Principal Component Analysis (PCA) to reduce dimensionality

Used a scree plot to determine that the first two principal components captured most of the variance

2. PCA Loading Interpretation
PC1 represented offensive stats (scoring, shooting percentage, assists)

PC2 represented defensive stats (opponent shooting percentage, opponent scoring)

This clean separation validated the offensive/defensive framework

3. Linear Regression (PCA-Based)
Built a model predicting win percentage using only PC1 and PC2

Achieved R² = 0.85 — strong evidence that most winning variance is captured by broad offensive and defensive efficiency

4. Inference: Bootstrapping Key Stats
Focused on three stats often emphasized in basketball: Turnover differential, Offensive Rebound differential, and Shooting Percentage differential

Bootstrapped 1,000 samples for each to construct 95% confidence intervals

Result: Zero (no effect on winning) fell outside the interval for turnover differential and shooting percentage differential — but inside for offensive rebound differential, suggesting offensive rebounding does not significantly predict winning in the NBA

5. K-Fold Cross-Validation
Built a second regression model using raw stats (not PCA components)

Sequentially added predictors using K-fold CV to track accuracy improvements

Validated that shooting-related metrics consistently improved model performance more than other stats

Key Findings
Finding	Implication
Shooting percentage differential is the strongest predictor of winning	Create open shots; force contested shots
Opponent shooting percentage is nearly as important as your own	Defense = making every shot difficult
Offensive rebounding differential does not significantly predict wins	NBA length and athleticism neutralize the offensive glass
Turnover differential does predict wins (unlike college)	NBA transition opportunities are too valuable
PC1 (offense) and PC2 (defense) alone explain 85% of winning variance	The game is simpler than raw stats suggest
NBA vs. College Basketball: A Key Difference
Based on my experience as a student manager for Oregon Men's Basketball, I expected turnovers and offensive rebounding to matter more. They don't — at least not in the NBA.

Why? The talent gap is compressed. Every NBA team has a 7-footer with a 7'5" wingspan who can vacuum up defensive rebounds. Sending extra players to crash the offensive glass creates transition liabilities without enough marginal gain.

In college, where size and length vary wildly, effort stats matter more. The NBA is a shooting efficiency league — period.

Future Work
Shot chart analysis: Combine spatial shot data with team stats to identify which specific shots (corner threes, mid-range, paint touches) most influence winning

College comparison: Run the same analysis on NCAA Division I data to quantify the difference between professional and amateur basketball

Clustering: Group teams by playing style (pace, three-point rate, defensive scheme) and test whether optimal strategies differ by cluster

Tools Used
Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)

Jupyter Notebook

PCA, linear regression, bootstrapping, K-fold cross-validation

How to Run
Clone this repository:

bash
git clone https://github.com/danieljporter34/NBA-Win-Factors-ML-Project.git
Install required packages:

bash
pip install pandas numpy scikit-learn matplotlib seaborn
Launch Jupyter and open P2.ipynb

About the Author
I am a Data Science student (4.0 GPA) at the University of Oregon and was the Head Student Manager for Oregon Men's Basketball. I combine technical analytics with real-world basketball operations experience. This project reflects my interest in using data to understand what actually drives team success.
