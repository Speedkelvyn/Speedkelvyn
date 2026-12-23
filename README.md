<h1 align="center">Kelvin Afful</h1>

<p align="center">
  <b>Credit Risk · Quantitative Finance · Equity Valuation</b><br>
  MS Quantitative Finance &amp; Economics, Texas State University · Former Credit Officer
</p>

<p align="center">
  <a href="https://speedkelvyn.github.io/Speedy.github.io/"><img src="https://img.shields.io/badge/Portfolio-0B2545?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/kelvin-afful-172b29154"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:affulk22@gmail.com"><img src="https://img.shields.io/badge/Email-B08D3C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

Financial analyst who brings frontline lending judgment to quantitative modeling. Credit officer turned graduate researcher, building valuation and risk models that show their working: every input traced to a source, discount rates estimated from the data, and earnings-quality checks that can stop a call before it is made.

**Research focus:** credit risk, financial contagion and machine learning in finance.

## Featured work

| Project | What it does | Links |
|---|---|---|
| **[SBA 7(a) default model](https://github.com/Speedkelvyn/SBA-default-model)** | Five-year default model built on 1.46 million SBA small-business loans, refit every year on loans whose outcomes were already known and tested on FY2016 to FY2021 approvals. AUC 0.69 against 0.64 for loan size alone, with predicted default rates of 3.2% against 3.7% actual, in years when pandemic relief held defaults down. A loan-term field that the SBA overwrites at charge-off had lifted a first version to 0.93; on its own it reaches 0.98 on a published preprint's design, which is why it is excluded. Referring the riskiest 20% of applications to review covers 40% of defaults while touching 5% of approved dollars. Includes a model document in bank model-risk style. | [Model document](https://github.com/Speedkelvyn/SBA-default-model/blob/main/MODEL_DOCUMENT.md) · [Code](https://github.com/Speedkelvyn/SBA-default-model) |
| **[Credit risk rating and bankruptcy backtest](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine/blob/main/backtest/CREDIT_FINDINGS.md)** | A 1-to-9 rating from annual statements and the stock price, with fixed weights and nothing fitted to defaults, tested on 71,853 company-years (2000–2024, 678 failures). A year ahead it scores an AUC of 0.90 against 0.81 for the Altman Z-score; the stock price carries much of that (distance to default alone also scores 0.90, statements alone 0.87). On stocks still above $3, before the market had priced the failure, grades 7 to 9 catch 59% of failures while flagging 9% of companies against 25% for Z. The findings note also lists what it misses. | [Findings](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine/blob/main/backtest/CREDIT_FINDINGS.md) · [Code](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine/blob/main/engine/credit_score.py) |
| **[Credit memos](https://github.com/Speedkelvyn/Credit-memos)** | Three two-page memos, each with its model and a number check: a Houston apartment refinance cut from $18.5M to $13.45M, an LL Flooring review written from its FY2022 10-K 16 months before the bankruptcy and scored against what happened, and a Vistra review ahead of its Cogentrix acquisition. | [Read the memos](https://github.com/Speedkelvyn/Credit-memos) |
| **[Credit spread forecasting](https://github.com/Speedkelvyn/Credit-spread-forecasting-)** | Thirteen ML models and 145 real-time predictors (1995–2026). Shows that a 15% R² on a monthly-average spread is a time-averaging artifact that disappears at month end. A momentum rule lifts the Sharpe ratio of credit from 0.39 to 0.66 before trading costs and 0.47 after, and halves the worst month. | [Read the study](https://speedkelvyn.github.io/Credit-spread-forecasting-/) |
| **[Recession and market-stress prediction](https://github.com/Speedkelvyn/Recession-Risk-Study)** | Nine probability models, 1993–2025. A yield-curve probit (AUC 0.85) is not beaten by any richer model; the 2022–24 inversion signalled 90% for 21 months and no recession followed. | [Read the study](https://speedkelvyn.github.io/Recession-Risk-Study/) |
| **[Stock valuation app](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine)** | Values any listed stock, a watchlist or a portfolio with DCF, Monte Carlo and comparables, every input traced to a source. A live macro tab (yield curve, credit spreads, VIX, jobs) turns a recession probability into Bear/Base/Bull weights; estimate revisions, trend and news tone sit beside each value. Statements can come from SEC filings, banks, insurers and REITs have their own models, and a point-in-time backtest of 12,218 valuations finds that upside to fair value does not predict returns, while the value range held the later price 77% of the time against a target of 80%. Python and JavaScript engines agree to 1e-12, checked by 245 automated tests. A Credit rating tab spreads SEC filings into a 1-to-9 risk rating. Exports to Excel with live formulas and a PDF report. | [Code and setup](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine) |
| **Dell Technologies (DELL) valuation** | Ten-year FCFF DCF with segment revenue and a captive-finance bridge. Beta regressed on daily returns (2.06 raw, 1.71 Blume-adjusted) gives a 12.1% cost of equity and a fair value of **$278.74 against a $326.48 price: overvalued** (5 Nov 2026), after the price fell 31% on Intel's PC forecast. | [Interactive model](https://speedkelvyn.github.io/Dell-and-Sandisk-plus-valuation-engine/dell/) · [Excel](https://speedkelvyn.github.io/Dell-and-Sandisk-plus-valuation-engine/dell/DELL_valuation.xlsx) |
| **Sandisk (SNDK) valuation** | Live-researched model with every input tagged sourced, derived or assumption. Fair value **$1,478.93 against $842.61: undervalued, low confidence** (5 Nov 2026): a record quarter lifted estimates while the price fell 38% on NAND pricing worries; a Beneish M-score of −0.72 keeps confidence low. | [Interactive model](https://speedkelvyn.github.io/Dell-and-Sandisk-plus-valuation-engine/sndk/) · [Notebook](https://github.com/Speedkelvyn/Dell-and-Sandisk-plus-valuation-engine/blob/main/sndk/SNDK_valuation.ipynb) |
| **[The Valuation Ledger](https://github.com/Speedkelvyn/Valuation-gem)** | An interactive course in valuing companies: DCF, DDM, multiples and cost of capital, with quizzes, calculators and charts. | [Read the course](https://speedkelvyn.github.io/Valuation-gem/) |
| **[Volatility forecasting](https://github.com/Speedkelvyn/Volatility-forecasting-Study)** | Nineteen forecasters, 2000–2026. The month-end VIX is the best single predictor since 2013, but no volatility-managed portfolio raises the Sharpe ratio significantly. | [Read the study](https://speedkelvyn.github.io/Volatility-forecasting-Study/) |
| **[Industry ranking](https://github.com/Speedkelvyn/Industry-ranking-study)** | Thirteen models rank 49 US industries monthly, 1980–2026. The skill is small, mostly 12-month momentum, and halves after 1999; after costs the long-short Sharpe ratio is 0.2 to 0.4. | [Read the study](https://speedkelvyn.github.io/Industry-ranking-study/) |
| **[Exchange rate forecasting](https://github.com/Speedkelvyn/Exchange-Rate)** | Can machine learning beat the random walk? GARCH, Elastic Net and a neural network tested out of sample on six currencies; no model does, and an apparent gain in high-risk months is not significant once currencies are clustered by month. | [Read the study](https://speedkelvyn.github.io/Exchange-Rate/) |
| **[Regression tool](https://github.com/Speedkelvyn/Browser-regression-tool)** | OLS, logit and probit on any CSV file in the browser, with robust standard errors and diagnostics, checked against statsmodels. | [Open the tool](https://speedkelvyn.github.io/Browser-regression-tool/) |

*Valuations use data from the dates shown (Sandisk before its 8-for-1 split on 20 November 2026). Educational research, not investment advice.*

## Experience

- **Graduate Research Assistant**, Texas State University (2024 – 2026): tutored undergraduates in five economics courses at the McCoy Hall 504 tutorial center and turned sign-in data into attendance and retention reports for the department; graded 490+ assessments across four course sections with 200+ students; co-authored a forthcoming McGraw-Hill economics publication.
- **Credit Officer**, Lower Pra Rural Bank PLC, Ghana (2024): wrote credit memoranda with lending recommendations on about 10 loan applications a month; monitored the loan portfolio for policy compliance and early risk indicators.
- **Data and Registration Officer**, Social Security and National Insurance Trust (SSNIT), Ghana (2022 – 2023): processed 500+ pension contributions and registered about 160 new clients a month; registered 800+ people and explained benefits at two mass-service community clinics; SAS-based data review.

## Toolkit

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/STATA-1A5F91?style=flat-square" alt="STATA">
  <img src="https://img.shields.io/badge/SAS-0766D1?style=flat-square" alt="SAS">
  <img src="https://img.shields.io/badge/SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white" alt="SAP">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

**Methods:** DCF and DDM valuation · WACC and CAPM · comparables · Monte Carlo · OLS, VAR and DCC-GARCH · Fama-French factor models · fixed income and immunization · credit analysis

---

<p align="center"><sub>Open to analyst roles in valuation, credit risk and quantitative finance.</sub></p>
