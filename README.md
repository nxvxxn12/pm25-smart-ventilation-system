# AI-Based Predictive Smart Window for PM2.5 Control

A machine learning-based predictive smart window system that forecasts outdoor PM2.5 pollution levels and uses the predictions to support automated window control. The project combines multi-horizon forecasting, quantile prediction, virtual sensor estimation, and Wokwi-based microcontroller simulation.

## 1. Project Overview

Traditional smart windows generally react to current pollution levels. This project explores a predictive approach in which future PM2.5 levels are forecast before making window-control decisions.

The system:
- Forecasts PM2.5 levels 1, 3, and 6 hours ahead.
- Compares multiple machine learning models to identify suitable forecasting models.
- Uses weather, historical pollution readings, time patterns, and geographical features.
- Applies quantile forecasting to investigate uncertainty-aware control.
- Estimates PM2.5 when the physical pollution sensor is unavailable.
- Evaluates forecasting accuracy against simulated window-control performance.
- Uses Wokwi to simulate the smart window controller.

## 2. Project Objectives

- Develop machine learning models for PM2.5 forecasting.
- Compare models using MAE, RMSE, R², and additional evaluation metrics.
- Investigate whether the model with the lowest forecasting error also provides the best window-control decisions.
- Evaluate generalisation to previously unseen cities.
- Explore quantile-based forecasting under different control cost ratios.
- Simulate an automated smart window using a microcontroller-based system.

## 3. Dataset and Sources

The project uses air-quality and meteorological data from the following sources:

| Source | Data used |
|---|---|
| [OpenAQ](https://openaq.org/) | PM2.5 air-quality observations from monitoring stations |
| [Open-Meteo](https://open-meteo.com/) | Historical weather information |

The modelling workflow uses observations from monitoring stations across India. The dataset preparation includes:
- PM2.5 readings and historical lag features.
- Temperature, humidity, wind speed, wind direction, and rainfall.
- Hour-of-day, weekend, and month features.
- Latitude and longitude.
- Data preparation for training, validation, test, and unseen-city evaluation.

## 4. Machine Learning Models

The model comparison experiment evaluates **28 candidate models** across four prediction tasks: 1-hour, 3-hour, and 6-hour forecasting, and virtual sensor estimation.

The candidate models cover different machine learning families:

- **Linear models:** Ridge, Lasso, Elastic Net, Huber, SGD and SVR.
- **Tree-based models and ensembles:** Decision Tree, Random Forest, Extra Trees, Bagging and AdaBoost.
- **Boosting models:** Gradient Boosting, HistGradientBoosting, LightGBM and XGBoost.
- **Other approaches:** K-Nearest Neighbours and neural-network models.

The complete candidate model list and individual scores are available in the project leaderboard.

### Selected forecasting models

| Forecast horizon | Best model |
|---|---|
| 1 hour | HistGradientBoosting – Absolute Error |
| 3 hours | LightGBM – L1 |
| 6 hours | LightGBM – L1 |

A separate lightweight model export was developed for microcontroller deployment.

## 5. Forecasting Results

The following are test-set results from the final forecasting evaluation. Lower MAE and RMSE indicate better performance; higher R² indicates better explanatory performance.

| Horizon | Selected model | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| 1 hour | HistGradientBoosting | 4.88 | 12.76 | 0.85 |
| 3 hours | LightGBM L1 | 8.98 | 22.68 | 0.58 |
| 6 hours | LightGBM L1 | 10.78 | 25.37 | 0.48 |

### Unseen-city evaluation

| Horizon | Selected model | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| 1 hour | HistGradientBoosting | 3.05 | 6.66 | 0.93 |
| 3 hours | LightGBM L1 | 6.12 | 10.91 | 0.82 |
| 6 hours | LightGBM L1 | 7.70 | 13.13 | 0.74 |

The results show that forecasting performance varies across prediction horizons and evaluation locations.

## 6. Quantile Forecasting

Quantile forecasting was explored to investigate whether conservative pollution predictions can improve window-control decisions.

The experiments include:
- LightGBM quantile forecasting.
- Lightweight Gradient Boosting quantile forecasting.
- Quantile levels derived from different control cost ratios, including Q67, Q75, Q83, and Q91.
- Comparison of dirty-air exposure and lost fresh-air ventilation.
- Trade-off curve analysis and paired comparisons.

For the 5:1 control cost ratio, the Q83 models achieved the following reported control costs per 100 hours:

| Model | 3h test | 3h unseen | 6h test | 6h unseen |
|---|---:|---:|---:|---:|
| LightGBM Q83 | 19.4 | 18.7 | 24.7 | 20.7 |
| GB small Q83 | 20.8 | 17.9 | 26.2 | 20.6 |

Lower control cost is better. These are simulated control metrics, not measurements of real indoor pollution reduction.

## 7. Window-Control Evaluation

Historical replay experiments simulate how different controllers would operate using historical PM2.5 observations.

Controllers include:
- Reactive control.
- Yesterday-based baseline.
- Lowest-MAE forecasting model.
- Best-control model.
- Lightweight Pico-compatible model.
- Quantile forecasting models.

The evaluation measures:
- Dirty hours with the window open.
- Clean hours with the window closed.
- Excess PM exposure-related metric.
- Overall simulated control cost.

Trade-off curves compare pollution exposure against lost fresh-air ventilation across different operating thresholds.

## 8. Virtual Sensor Estimation

A virtual sensor model estimates current PM2.5 levels using available historical readings and weather information when the physical PM sensor is unavailable.

This provides a backup estimation approach for sensor-failure scenarios.

## 9. Wokwi Smart Window Simulation

The project also includes a microcontroller-based smart window simulation using Wokwi.

The planned simulation architecture uses:
- Raspberry Pi Pico W.
- PM and environmental sensor inputs.
- Servo motor for window movement.
- OLED display for showing pollution information.
- LEDs for indicating window status.

The controller supports simulated window states such as:
- OPEN
- PARTIAL
- CLOSED

The predictive control logic uses pollution information to support early window-closing decisions. The Wokwi simulation demonstrates the control workflow; it does not represent physical hardware validation.

## 10. Technologies Used

- **Programming:** Python, MicroPython
- **Machine Learning:** Scikit-learn, LightGBM, XGBoost
- **Data Processing:** Pandas, NumPy
- **Evaluation and Visualisation:** Matplotlib
- **Simulation:** Wokwi
- **Development:** Google Colab, Jupyter Notebook
- **Data Sources:** OpenAQ, Open-Meteo


## 12. Limitations and Future Scope

- Validate the forecasting models with additional monitoring stations and longer observation periods.
- Improve spike detection and false-alarm performance.
- Evaluate model performance on additional unseen cities.
- Test the exported model on actual Raspberry Pi Pico W hardware.
- Integrate real-time PM2.5 sensor readings.
- Validate window-control decisions using indoor and outdoor air-quality measurements.

## 13. Research Focus

The central research question is:

**Does the model with the lowest forecasting error also provide the best decisions for predictive smart window control?**

