# ✈️ Flight Arrival Delay Prediction
 
**Can we predict how late a flight will arrive using only what is known before departure?**
 
**Short answer:** not reliably with schedule data alone. The best model (Random Forest) explains about 3% of the variation in delays.
 
## 📊 Results

<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/cb13eb1f-1822-4d37-a807-17a8b9d0de65" />

| Model | MAE (min) | RMSE (min) | R² |
|---|---:|---:|---:|
| **Random Forest** | **20.72** | **39.01** | **0.034** |
| Decision Tree | 20.96 | 39.26 | 0.022 |
| k-Nearest Neighbors | 21.44 | 39.70 | 0.000 |
 
*MAE and RMSE: lower is better. R² of 0 means no better than always predicting the average delay.*
 
## 🔍 What mattered most
 
![Feature importance: departure hour ranks first, then month and airline](feature_importance.png)
 
Departure hour, month and airline ranked highest. Importance shows what the model used, not what causes delays.
 
## 🗂️ Data
 
[2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) (US Department of Transportation, via Kaggle)
 
- 5.8 million US domestic flights
- 5.7 million after removing cancelled flights and missing delays
- Random sample of 300,000 for modeling (80% train, 20% test)
 
The data is not stored in this repository.
 
## ⚙️ Method
 
1. **Clean:** remove cancelled flights and rows without an arrival delay
2. **Prevent leakage:** drop variables known only after departure, such as departure delay and taxi-out time
3. **Engineer:** extract the scheduled departure hour, label-encode airline and airports
4. **Explore:** delay distribution, delay by airline and hour, correlations
5. **Model:** compare k-NN, Decision Tree and Random Forest, tuning k and tree depth
 
## ⚠️ Limitations
 
- Settings were chosen using the test set, so scores may be slightly optimistic
- No weather or air traffic data
- Label encoding gives airlines and airports an arbitrary order, which affects k-NN in particular
 
## 🚀 Next steps
 
- Add a separate validation set
- Add weather and airport congestion data
- Try gradient boosting
- Predict *whether* a flight will be late by more than 15 minutes, not by how much
 
## ▶️ Run it
 
1. Download the data from Kaggle and zip the CSV files as `flight delay data.zip`
2. Open `flight_delay_prediction.ipynb` in Google Colab and upload the zip
3. Select **Runtime → Restart session and run all**
 
**Tools:** Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn
 
---
*Data mining course project, Bahçeşehir University, by Nawres Ben Miled.*
 
