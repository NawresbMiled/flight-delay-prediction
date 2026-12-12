# Flight Arrival Delay Prediction

Can we predict how late a flight will arrive using only information known before departure?

## Data
[2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) (US DOT, via Kaggle): 5.8 million flights. Models use a random sample of 300,000.

## Method
- Removed cancelled flights and missing delays
- Excluded post-departure variables to avoid data leakage
- Features: month, weekday, departure hour, airline, airports, distance, scheduled duration
- Compared k-NN, Decision Tree and Random Forest regression

## Results
| Model | MAE (min) | RMSE (min) | R² |
|---|---|---|---|
| k-NN | 21.44 | 39.70 | 0.000 |
| Decision Tree | 20.96 | 39.26 | 0.022 |
| Random Forest | 20.72 | 39.01 | 0.034 |

## What I learned
Random Forest performed best, but it explains only about 3% of the variation. These features alone are not enough to predict delays reliably. Departure hour, month and airline were the most important features.

## Limitations and next steps
- Settings were chosen using the test set, so scores may be slightly optimistic
- No weather or congestion data
- Next: a separate validation set, weather data and gradient boosting

## Tools
Python, pandas, scikit-learn, Matplotlib, Seaborn
