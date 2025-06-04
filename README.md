# ⚡ Ontario Energy Demand Forecasting

*Comparing LSTM, Prophet, and SARIMA for predicting hourly energy demand in Ontario*

---

## 🔍 What I Built

I wanted to see how well an LSTM could forecast energy demand compared to traditional methods like Prophet and SARIMA. Used 4 years of Ontario's hourly demand data (2021-2024) to test this out.


## 🔬 Methodology

**Data preprocessing:** Standard scaling and feature engineering applied. Stationarity testing was initially coded but removed as it's only relevant for SARIMA - hourly energy demand data is inherently stationary at this resolution.

**Train/test split:** 80/20 chronological split (Jan 2021 - Jun 2024 for training)

**Evaluation:** Out-of-sample testing on 7 months of 2024 data plus last week (169 hours) analysis

## 📊 Results

### 20% Holdout Test (7 months of 2024 data)
| Model | MAE (MW) | MAPE | Result |
|-------|----------|------|--------|
| 🏆 **LSTM** | **1,362** | **8.5%** | **Winner** |
| 🔮 Prophet | 2,453 | 15.2% | |
| 📈 SARIMA | 2,669 | 17.6% | |

### Last Week Test (168 hours)
| Model | MAE (MW) | MAPE | Result |
|-------|----------|------|--------|
| 🏆 **LSTM** | **994** | **6.4%** | **Winner** |
| 🔮 Prophet | 1,280 | 8.1% | |
| 📈 SARIMA | 1,821 | 11.7% | |

*Note: R² values omitted as they're misleading for noisy electricity data - MAE/MAPE are more meaningful metrics for evaluating forecast accuracy in energy systems.*


**LSTM won both tests by 30-60% margin! 🎉**

## 🧠 The LSTM Setup

Built a bidirectional LSTM with **9 engineered features**:

- ⏰ **Lag values**: 1hr, 24hr, 1 week back
- 💼 **Market demand data** + its lags  
- 🔄 **Time encodings**: cyclical hour/day/month patterns

**Hyperparameters** (found via Optuna):
```
Hidden units: 32
Layers: 1  
Dropout: 0.016
Learning rate: 0.00184
Batch size: 23
```

*Surprisingly, simple architectures beat complex ones for this task!*

## 🔍 Key Finding: Forecast Degradation

**LSTM excels for days 1-3 but degrades by days 5-7**

This happens because errors accumulate over time as the model uses its own predictions as inputs for future steps. Classic autoregressive problem!



## 💡 What I Learned

- **LSTMs can beat traditional methods by 30-60%** for short-term energy forecasting
- **But they're not magic** - performance degrades significantly after day 3
- **For practical use**: LSTM for 1-3 day forecasts, ensemble approach for longer horizons
- **Simple models often win** - don't overcomplicate the architecture

 ## Next Steps

* **Ensemble modeling**: Combine LSTM (days 1-3) with Prophet (days 4-7) to leverage each model's strengths
* **External features**: Add weather data, holidays, and economic indicators for better accuracy
* **Multi-horizon approach**: Train separate models optimized for different forecast periods
* **Attention mechanisms**: Experiment with Transformers that might handle long sequences better
* **Production pipeline**: Build real-time forecasting with model monitoring and retraining
* **Error analysis**: Figure out when/why models fail to improve robustness
* **Probabilistic forecasting**: Add uncertainty quantification for confidence intervals

## 📍 Data Source

Historical hourly energy demand from Ontario's electricity system operator (IESO) 🇨🇦

**Dataset**: 42k+ hours from Jan 2021 - Dec 2024
              https://reports-public.ieso.ca/public/Demand/

---

*Built this mostly out of curiosity to see how modern deep learning stacks up against traditional forecasting methods. Turns out neural networks can learn energy patterns pretty well!*
