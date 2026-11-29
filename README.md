# F1 Race Predictor

Can a driver's starting position and recent form predict where they finish? This project tests a simple model on two Formula 1 seasons.

## Method

- **Data:** race results from 2023 and 2024, pulled with the [FastF1](https://github.com/theOehrly/Fast-F1) Python library (`results_2023.csv`, `results_2024.csv`).
- **Model:** each driver gets a score = 80% starting grid position + 20% average finishing position over their previous 3 races. Drivers are ranked by score within each race to predict finishing order.
- **Tuning:** I tried different weights on the 2024 season, including a team-form factor. I then tested the best weights on 2023, which the model had not seen.
- **Metrics:** mean absolute error of predicted vs actual finishing position (lower is better) and Spearman rank correlation.

## Results

| 2023 test | Rank correlation | Avg error (positions) |
|---|---|---|
| Grid position only | 0.586 | 3.75 |
| Grid + recent form | 0.598 | 3.69 |

Starting position does almost all the work. Adding recent form helps only slightly, and the gain is small enough that it could be noise. Team form did not help.

## Limits

- Only 2 seasons of data, and the weights were chosen from one year.
- The model ignores weather, safety cars, crashes, strategy and car upgrades.
- Pit-lane starts are treated as grid position 20.
- One race in 2024 (round 3) is missing a driver whose finishing position was not recorded.

## How to run

1. Open `f1_race_predictor.ipynb` in Google Colab.
2. Upload `results_2023.csv` and `results_2024.csv`.
3. Run the cells.

## Possible next steps

- Add more seasons and test on several held-out years.
- Add qualifying pace and tire strategy data.
- Compare against a simple machine-learning model.
