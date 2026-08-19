#  Ultramarathon Race Analysis (USA, 2020)

Exploratory data analysis of USA ultramarathon results (50km & 50mi races, 2020), built with **pandas** and **seaborn**.

##  Overview

This project cleans and analyzes race-result data from the [*Two Centuries of Ultra Running*](https://www.kaggle.com/datasets/aiaiaidavid/the-big-dataset-of-ultra-marathon-running) dataset, filtered to 50km and 50mi USA events in 2020. It covers data cleaning, feature engineering (athlete age, race season), and exploratory visualization with seaborn.

##  Tech Stack

Python 3 · pandas · seaborn / matplotlib · Jupyter Notebook

##  Getting Started

```bash
git clone https://github.com/marmieym/race-analysis.git
cd race-analysis
pip install pandas seaborn matplotlib jupyter
jupyter notebook Race_analysis.ipynb
```

> The raw dataset (`TWO_CENTURIES_OF_UM_RACES.csv`) isn't included — download it from Kaggle (link above) and place it in the project root.

##  Key Findings

- **Peak age:** Fastest average speeds in the 50mi race came from athletes in their late 20s–30s, with performance declining gradually — not sharply — after 40.
- **Season matters:** Spring and fall races were consistently faster than summer, suggesting heat is a real drag on ultra-distance pace.
- **Aging is gradual, not a cliff:** Even 60+ athletes averaged 6+ mph, only ~15–30% slower than peak-age finishers.

##  Extra Analysis

Two questions I added beyond the original tutorial:

- **Does race size affect performance?** Correlation between number of finishers and average speed was near zero for both distances — bigger races aren't meaningfully faster or slower.
- **Which race was fastest overall?** Caumsett Park 50K's Championships heat led at ~11.3 mph average — a flat, fast course paired with a competitive field, rather than a data artifact.

## 🙏 Acknowledgments

Built by following ["Data Analyst Portfolio Project (Exploratory Data Analysis With Python Pandas)"](https://www.youtube.com/watch?v=4sZFkPw87ng) on YouTube, then extended with the two questions above, key findings, and this documentation.
