# Hi, I'm Madhav

I build machine learning systems that end in a decision: models that predict what will happen, and optimization that decides what to do about it.

## Featured projects

**[NL2Opt](https://github.com/madhavagrawal356-netizen/nl2opt)** · [live app](https://nl2opt-mk5mjmfpbpkpsdsxnjh4ma.streamlit.app/)<br>
Describe an optimization problem in plain English and get a checked LP or MILP and its solution. A language model writes the formulation, Pyomo compiles it, and HiGHS solves it. With a local 8B model, it solves 76.3% of held-out NL4Opt test problems correctly.<br>
`Python` `Pyomo` `HiGHS` `LLMs` `Ollama` `Streamlit`

**[Predictive Battery Management System](https://github.com/madhavagrawal356-netizen/predictive_battery_management_system)**<br>
A CNN-Transformer predicts lithium-ion battery State of Health from discharge cycles. Remaining useful life and risk then feed an OR-Tools MILP that chooses which batteries to replace within a budget and maintenance hours.<br>
`PyTorch` `Transformers` `OR-Tools` `Streamlit`

**[SmartOps-Health](https://github.com/madhavagrawal356-netizen/smartops-health)**<br>
Probabilistic one-week-ahead forecasts of occupied hospital beds across 5,172 US hospitals, built to inform staffing. LightGBM beat the persistence baseline by 9.15% on test MAE.<br>
`LightGBM` `Quantile regression` `MLflow`

**[AI Stock Predictor](https://github.com/madhavagrawal356-netizen/stock-predictor)**<br>
Forecasts 5-day stock returns by choosing the best model for each ticker (XGBoost, Random Forest, or ARIMA), with Optuna tuning and time-series cross-validation, a FastAPI backend, and a Streamlit dashboard.<br>
`XGBoost` `Optuna` `FastAPI` `Streamlit`

**[Deep-ML practice](https://github.com/madhavagrawal356-netizen/deep-ml)** · [portfolio](https://madhavagrawal356-netizen.github.io/deep-ml/)<br>
188 machine learning problems solved by hand, with an interactive record of my progress.

## Open-source contributions

- [posit-dev/chatlas #544](https://github.com/posit-dev/chatlas/pull/544) (merged): `ChatOllama()` now defaults its base URL to `OLLAMA_BASE_URL`.
- [JdeRobot/PerceptionMetrics #737](https://github.com/JdeRobot/PerceptionMetrics/pull/737) (in review): show each image's own annotations in the detection dataset viewer.
- [Extralit/extralit #401](https://github.com/Extralit/extralit/pull/401) (in review): run the SDK unit tests without CI-only environment variables.

## Tools

- **Machine learning:** PyTorch, scikit-learn, XGBoost, LightGBM, Optuna, MLflow
- **Optimization:** Pyomo, HiGHS, OR-Tools
- **LLMs:** Ollama, OpenAI-compatible APIs, LangChain
- **Apps:** Streamlit, FastAPI
