# ⚡ Ontario Energy Demand Forecasting

*Comparing an LSTM, Prophet, SARIMA and a naive baseline for forecasting Ontario's hourly energy demand a week ahead*

*Built this mostly out of curiosity to see how deep learning stacks up against traditional forecasting methods. Turns out a simple LSTM does pretty well, and simpler beat complex!*

---

## 🔍 What I Built

A model that takes the last week of hourly demand and forecasts the next 7 days (168 hours). I compared 4 approaches:

- 🧠 **LSTM**: small neural network, 1 week in → next week out
- 📋 **Naive**: just copy last week. The "is this even worth it" baseline.
- 🔮 **Prophet**: Facebook's seasonality-based forecaster
- 📈 **SARIMA**: classic statistical time series model

Data is 4 years of Ontario hourly demand from IESO (2021-2024), plus real January 2025 data for a final check.

## 🧹 Data Cleaning

Checked for text in number columns, missing values, duplicates, missing hours and impossible values. The IESO data came back clean on every check.

Outliers were flagged with the IQR method, and all 104 turned out to be **summer peaks** (June-September heatwaves). I **kept them**. That's not bad data, it's exactly what an energy company needs to forecast. Fun finding: Ontario is a **summer-peaking grid**. A lot of homes heat with natural gas, but AC is all electric, so heatwaves push demand way past anything winter does.

## 🔬 Methodology

**Split by time** so the model never sees the future:
| Set | Period | Used for |
|-----|--------|----------|
| Train | Jan 2021 - Oct 2023 | Training |
| Validation | Oct 2023 - May 2024 | Early stopping only |
| Test | Jun - Dec 2024 | Final evaluation, touched once |

**Fair comparison:** all 4 models forecast the same 30 weeks (Jun 3 - Dec 30, 2024). Each forecast starts at the same hour and only uses data from before that hour.

**No leakage:** scalers fit on training data only, and training windows never overlap the test period.

## 📊 Results

### 30-week test (Jun - Dec 2024)
| Model | MAE (MW) | RMSE (MW) | MAPE | Day 1 MAPE | Day 7 MAPE |
|-------|----------|-----------|------|------------|------------|
| 🏆 **LSTM** | **1,003** | **1,335** | **6.0%** | 4.2% | **7.9%** |
| 📋 Naive (last week) | 1,412 | 1,968 | 8.5% | 9.2% | 9.6% |
| 🔮 Prophet | 1,616 | 1,902 | 10.4% | 11.1% | 11.1% |
| 📈 SARIMA | 1,638 | 2,237 | 10.3% | **4.1%** | 14.8% |

**LSTM is ~29% better than just copying last week**, and the best model from day 2 onward.

### Real 2025 test (Jan 1-7, 2025)
Forecast the first week of 2025 and checked it against real IESO data the model had never seen: **1,771 MW MAE (9.9%)**. Days 1-2 were spot on (~700 MW off), then a cold snap pushed demand to 20,000-21,000 MW while the forecast stayed around 17,000-18,000.

## 🧠 The LSTM Setup

Kept it as simple as possible:

- **1 LSTM layer** (64 hidden units) + **1 linear layer** that outputs all 168 hours at once
- **Early stopping** on the validation set, no hyperparameter search
- ~30,000 parameters, trains in a few minutes on a laptop

**9 features:**
- ⚡ **Ontario Demand**: the actual recent demand
- 💼 **Market Demand**: includes exports, 0.96 correlated with Ontario Demand
- ⏰ **Same hour last week** (lag 168)
- 🔄 **Time encodings**: sin/cos for hour, day of week and month

```
Hidden units:  64
Layers:        1
Learning rate: 0.001
Batch size:    64
Input:         168 hours (1 week)
Output:        168 hours (next week)
```

## 🔍 Key Findings

**Each model fails differently:**
- **SARIMA** ties the LSTM on day 1, then falls apart (~15% by day 7). Great at "right now", bad at a week out.
- **Prophet** is flat at ~11% every day. It ignores recent demand, so day 1 is no better than day 7.
- **Naive** beats both Prophet and SARIMA. The weekly pattern in this data is really strong.
- **LSTM** goes from ~4% on day 1 to ~8% on day 7, and stays ahead of everything from day 2 on.

**Simpler won.** My first version had Optuna tuning, a bidirectional LSTM and extra layers. It was actually slightly *worse* than copying last week. The simple version is ~29% better.

**Weather is the main weakness.** The worst misses are heatwaves and cold snaps that start mid-forecast. The model only sees the past week, so it can't see them coming. It also over-forecasts holidays like Christmas week.

## 💡 What I Learned

- **Always compare against a naive baseline.** It's the only way to know if a model is actually adding value.
- **Simple models often win.** Don't overcomplicate the architecture.
- **Watch for leakage.** Tuning on the test set, fitting scalers on all the data and overlapping windows can all quietly inflate your results.
- **Outliers aren't always errors.** In energy data, the extremes are often the most important part.

## 🚀 Next Steps

- **Temperature data**: biggest possible win. Heatwaves and cold snaps cause the worst misses.
- **Holiday flag**: quick fix for the holiday over-forecasting.
- **SARIMA + LSTM blend**: they tie on day 1, so averaging them early on might squeeze out a bit more accuracy.
- **Prediction intervals**: give a range instead of a single number, so operators know how much to trust each forecast.

## 🛠️ How to Run

```bash
git clone https://github.com/3twezzy/Ontario-Energy-Demand-Forecasting.git
cd Ontario-Energy-Demand-Forecasting

conda create -n energy python=3.11 -y
conda activate energy
conda install -c conda-forge pandas numpy matplotlib seaborn scikit-learn statsmodels prophet pytorch notebook -y

jupyter notebook Ontario-Energy-Demand-Forecasting.ipynb
```

Then **Kernel → Restart Kernel and Run All Cells**. The whole notebook runs in a few minutes.

## 📍 Data Source

Hourly energy demand from Ontario's Independent Electricity System Operator (IESO) 🇨🇦

**Dataset**: 35,064 hours from Jan 2021 - Dec 2024, plus Jan 2025 for the real-world test
https://reports-public.ieso.ca/public/Demand/
