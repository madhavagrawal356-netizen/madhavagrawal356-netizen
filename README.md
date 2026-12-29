# Madhav Agrawal

### Machine learning × operations research: I build systems that predict, then decide.

I work where deep learning meets mathematical optimization: language models that write and solve mathematical programs, neural forecasts that drive mixed-integer decisions, and probabilistic models that size real staffing plans. I care about evaluation that holds up (held-out test sets, leakage audits, grouped splits) and about shipping: deployed apps, tests, and CI.

| **76.3%** | **1M+** | **Merged** | **188** |
| :---: | :---: | :---: | :---: |
| held-out NL4Opt accuracy with a local 8B model, nearly 2× the first version | hospital reports modeled across 5,172 US hospitals | open-source contribution to Posit's chatlas | ML problems solved from scratch |

## Featured work

### [NL2Opt](https://github.com/madhavagrawal356-netizen/nl2opt): an LLM-to-solver compiler for optimization · [**live app**](https://nl2opt-mk5mjmfpbpkpsdsxnjh4ma.streamlit.app/)

Turns a plain-English problem into a verified LP/MILP and its optimal solution.

- Natural language → schema-constrained formulation → Pyomo → HiGHS, with a restricted AST parser that never executes model output.
- A self-repair loop of compiler diagnostics, targeted expression rewrites, and a semantic reviewer backed by deterministic checks. Data stays private: the model sees column names, never rows.
- **76.3%** on held-out NL4Opt test problems with a local 8B model, up from 40.1% for the first version. Also includes PDF retrieval (LangChain + Chroma), majority-vote sampling, and a QLoRA fine-tuning pipeline.
- Deployed on Streamlit Cloud with bring-your-own-key access to any OpenAI-compatible host, plus SSRF protection, rate limits, upload validation, compute budgets, and 121 tests in CI.

`Python` `Pyomo` `HiGHS` `LLMs` `Ollama` `LangChain` `Streamlit` `GitHub Actions`

### [Predictive Battery Management System](https://github.com/madhavagrawal356-netizen/predictive_battery_management_system): deep learning meets maintenance optimization

- A hybrid **CNN-Transformer** predicts lithium-ion State of Health for every discharge cycle from six-channel sensor signals (NASA Li-ion aging data), trained on battery-level splits so no battery leaks across train and test.
- Converts predictions into remaining useful life, risk scores, and health tiers, then solves a **budget-, labor-, and capacity-constrained replacement MILP** with OR-Tools and SCIP.
- Includes Optuna-tuned Random Forest and XGBoost baselines for comparison. On the sample fleet, the optimal plan removes **98.9% of fleet risk** using 19 of 20 maintenance hours.

`PyTorch` `Transformers` `OR-Tools` `SCIP` `Optuna` `XGBoost` `Streamlit`

### [SmartOps-Health](https://github.com/madhavagrawal356-netizen/smartops-health): probabilistic hospital capacity forecasting

- One-week-ahead forecasts of occupied inpatient beds from **1,045,406 HHS reports across 5,172 US hospitals**.
- LightGBM beats the persistence baseline by **9.15%** on test MAE (4.414 beds), and a quantile MLP produces calibrated 80% intervals for staffing to uncertainty.
- Built with leakage audits, chronological splits, a held-out set of 1,034 unseen hospitals, and MLflow experiment tracking.

`LightGBM` `PyTorch` `Quantile regression` `MLflow` `DuckDB`

### [AI Stock Predictor](https://github.com/madhavagrawal356-netizen/stock-predictor): automated per-ticker forecasting service

- Automatic model selection for each ticker across XGBoost, Random Forest, and ARIMA, tuned with Optuna inside time-series cross-validation (chronological, no look-ahead).
- A FastAPI backend with background jobs, scheduled retraining (APScheduler), and a model cache; quick predictions in 5 to 15 seconds through a Streamlit dashboard.

`XGBoost` `statsmodels` `Optuna` `FastAPI` `APScheduler` `Streamlit`

### [Deep-ML](https://github.com/madhavagrawal356-netizen/deep-ml) · [portfolio](https://madhavagrawal356-netizen.github.io/deep-ml/)

**188** machine learning problems implemented by hand, from optimizers and convolutions to mixture-of-experts, with an interactive progress portfolio. Currently building **AlphaZero from scratch** (PUCT Monte Carlo Tree Search, a policy-value network, and self-play) for Connect-4.

## Open source

- **Merged** into [posit-dev/chatlas #544](https://github.com/posit-dev/chatlas/pull/544): `ChatOllama()` now defaults its base URL to `OLLAMA_BASE_URL`.
- **In review** at [JdeRobot/PerceptionMetrics #737](https://github.com/JdeRobot/PerceptionMetrics/pull/737): show each image's own annotations in the detection dataset viewer.
- **In review** at [Extralit/extralit #401](https://github.com/Extralit/extralit/pull/401): run the SDK unit tests without CI-only environment variables.

## Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B)
![Optuna](https://img.shields.io/badge/Optuna-2C5BB4)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![Pyomo](https://img.shields.io/badge/Pyomo-4B8BBE)
![HiGHS](https://img.shields.io/badge/HiGHS-2E7D32)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?logo=google&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
