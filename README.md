#  Ultramarathon Race Analysis (USA, 2020)

Exploratory data analysis of USA ultramarathon results (50km & 50mi races, 2020),
built with **pandas** and **seaborn**.

##  Project Overview

This project cleans and analyzes race-result data from the
[*Two Centuries of Ultra Running*](https://www.kaggle.com/datasets/aiaiaidavid/the-big-dataset-of-ultra-marathon-running) dataset,
filtered down to 50km and 50mi USA events held in 2020.

The notebook walks through:

- **Data cleaning** — filtering by event distance, year, and country; stripping
  extra text from event names and finish times; fixing dtypes; dropping
  irrelevant columns and null/duplicate rows.
- **Feature engineering** — deriving `athlete_age` from birth year and
  `race_season` from race date.
- **Exploratory visualization** — distribution plots, violin plots, and
  regression plots comparing race length, gender, age, and average speed.
- **Analysis questions**, including:
  - How does average speed differ between male and female finishers in the
    50km vs. 50mi races?
  - Which age groups perform best (and worst) in the 50mi race?
  - Does average speed change by season (spring/summer/fall/winter)?

##  Repository Structure

```
.
├── Race_analysis.ipynb   # Main analysis notebook
├── README.md
└── .gitignore
```

> **Note:** The raw dataset (`TWO_CENTURIES_OF_UM_RACES.csv`) is not included
> in this repo. Download it from Kaggle (link above) and place it in the
> project root before running the notebook.

##  Tech Stack

- Python 3
- pandas
- seaborn / matplotlib
- Jupyter Notebook

##  Key Findings

- **Peak age:** Fastest average speeds in the 50mi race came from athletes
  in their late 20s–30s, with performance declining gradually after 40.
- **Season matters:** Spring/fall races were consistently faster than summer
  (~7.5+ mph vs. ~6.5–6.9 mph) — heat looks like a real drag on pace.
- **Aging is gradual, not a cliff:** Even 60+ athletes averaged 6+ mph,
  only ~15–30% slower than peak-age finishers.

##  Getting Started

```bash
git clone https://github.com/marmieym/race-analysis.git
cd race-analysis
pip install pandas seaborn matplotlib jupyter
jupyter notebook Race_analysis.ipynb
```

