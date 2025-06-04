⚡ Ontario Energy Demand Forecasting
Comparing LSTM, Prophet, and SARIMA for predicting hourly energy demand in Ontario.


🔍 What I built
I wanted to see how well an LSTM could forecast energy demand compared to traditional methods like Prophet and SARIMA. Used 4 years of Ontario's hourly demand data (2021-2024) to test this out.


📊 Results
20% holdout test (7 months of 2024 data):

🏆 LSTM: 1,362 MW error (8.5% MAPE)
🔮 Prophet: 2,453 MW error (15.2% MAPE)
📈 SARIMA: 2,669 MW error (17.6% MAPE)

Last week test (168 hours) :

🏆 LSTM: 994 MW error (6.4% MAPE)
🔮 Prophet: 1,280 MW error (8.1% MAPE)
📈 SARIMA: 1,821 MW error (11.7% MAPE)

LSTM won both tests by a big margin.
🧠 The LSTM setup
Built a bidirectional LSTM with 9 features:

⏰ Lag values (1hr, 24hr, 1 week)
💼 Market demand data
🔄 Time encodings (hour, day, month cycles)

Optuna found that simple models work better - just 32 hidden units and 1 layer beat bigger architectures.
🔍 Key finding
LSTM is great for days 1-3 but degrades by days 5-7. You can see this clearly in the forecast plots - it starts strong but loses accuracy over time due to error accumulation.
