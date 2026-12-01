# DS 400 Bayesian Statistics – Final Project Proposal

**Name: Izack Takazawa**

**Date: 11/30/26**

------------------------------------------------------------------------

Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at flight loads" is too vague, but "I'll model the relationship between ticket price and available seats 2 days before departure" is better.

Download this file and add it to your DS400 Repository, then edit right in the github browser or in R Studio.

------------------------------------------------------------------------

## 1. My research question

What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.

<!-- Write your answer below this line -->

How has weekly food rescue volume at Aloha Harvest changed from January 2022 through September 2026?

------------------------------------------------------------------------

## 2. The dataset(s) I will use to approach my research question

List each dataset and where it comes from (agency, website, link). Note the format (ex .csv)

<!-- Write your answer below this line -->

I will use a de-identified dataset of Aloha Harvest food rescue records provided by Victoria. The dataset is stored as a CSV file (coded_data_2008_sep_2026.csv) and contains food rescue data spanning 2008 through September 2026. For this project, I will restrict the data to January 2022 through September 2026 and use weekly aggregated food rescue totals consisting of the week starting date (week_start) and total pounds rescued (total_lbs). I will use this weekly dataset to investigate changes in food rescue volume over time.

------------------------------------------------------------------------

## 3. The specific bayesian model I will use to answer my research question

What methods will you actually run? For example, bayesian logistic regression, naive bayes, etc.

<!-- Write your answer below this line -->

I will use Bayesian linear regression (BLR) in R using the rstanarm package to investigate changes in weekly food rescue volume at Aloha Harvest from January 2022 through September 2026. I fitted two Gaussian normal regression models using Markov Chain Monte Carlo (MCMC) sampling. The first model uses a standardized weekly time index as the predictor to estimate the overall temporal trend in weekly pounds rescued, with the response variable scaled by 10,000 pounds. The second model extends the simple regression by incorporating annual sine and cosine predictors to investigate potential patterns in food rescue volume.

I wanted to compare the predictive performance of the two models using Leave-One-Out Cross-Validation (LOO). This approach allows me to evaluate the overall trend in weekly food rescue volume while investigating whether incorporating annual cyclical predictors improves the model's performance.

------------------------------------------------------------------------

## 4. 3-5 peer-reviewed publications or news articles surrounding my research question

Give the link below. Add a sentence or two on why each source is relevant to your project.

1.  **FoodRL** (arXiv, 2026) — reinforcement-learning and genetic-algorithm ensembling of forecast models for in-kind donation forecasting; good for the "novel methods" angle and has a clean related-work section covering the classical literature (ARIMA/ETS/SVR studies).<https://arxiv.org/pdf/2511.04865>

2.  **Ghandour, Krishnaswamy & Loukili — "Estimating surplus food supply for food rescue and delivery"** — closest direct analog: OzHarvest (Sydney) donation forecasting using MLR, structural equation modeling, and neural nets. Very relevant as a comparable-scale rescue nonprofit study.<https://www.sciencedirect.com/science/article/abs/pii/S0038012116300453>

3.  **"Forecasting Donated Food Supply in Food Bank Logistics Using a Hybrid Methodology"** — ARIMA + NNAR hybrid, walk-forward validation methodology worth replicating.<https://www.researchgate.net/publication/364337065>

4.  **"Forecasting Donated Food Supply in Food Bank Logistics Using a Hybrid Methodology"** — ARIMA + NNAR hybrid, walk-forward validation methodology worth replicating.<https://www.researchgate.net/publication/364337065>

5.  **GMM clustering paper (arXiv 2202.01347)** — donor clustering by reliability/quantity/wastage before demand modeling; useful for the donor-segmentation step.<https://arxiv.org/pdf/2202.01347>

------------------------------------------------------------------------
