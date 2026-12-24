# Premier League Player Statistics

Probability and statistics project analyzing all-time Premier League player statistics in Python. The notebook covers:

- descriptive statistics and quantiles,
- unconditional and conditional probabilities (including Bayes' rule),
- covariance and correlation,
- histogram and comparison with a normal distribution,
- confidence intervals,
- linear, multiple and polynomial regression.

The notebook, comments and interpretations are written in Serbian.

## Data

The dataset is included at `data/premier_league_players-2020-09-24.csv` and comes from [Premier League Player Statistics](https://www.kaggle.com/datasets/rishikeshkanabar/premier-league-player-statistics-updated-daily) on Kaggle.

## Project structure

```
premier-league-player-statistics.ipynb
data/premier_league_players-2020-09-24.csv
requirements.txt
README.md
```

## Requirements and running

Tested with Python 3.10.11 (Windows). Create a virtual environment, install the dependencies and start JupyterLab from the project root:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `premier-league-player-statistics.ipynb` and run all cells (**Run → Run All Cells**). Start JupyterLab from the project root so the relative data path resolves correctly.
