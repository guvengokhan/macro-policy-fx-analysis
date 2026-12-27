# Macroeconomic Analysis of Inflation, Interest Rates, and Exchange Rates: Euro Area, Poland, and Türkiye (2015–2025)

[![Open In Colab](https://google.com)](https://google.com)
![Python](https://shields.io)
![Data Source](https://shields.io)
![Status](https://shields.io)

## Project Overview
This project investigates the dynamic macroeconomic relationship between **monetary policy (interest rates)**, **consumer price inflation (CPI YoY)**, and **exchange rate performance (`EUR/TRY` and `EUR/PLN`)** across three distinct monetary regimes from **2015 to 2025**:
* **Euro Area:** Advanced economy operating under a unified monetary policy (ECB).
* **Poland:** Emerging European economy with an independent inflation-targeting framework (NBP).
* **Türkiye:** Emerging market experiencing severe inflationary pressures and shifting monetary policy regimes (CBRT).

Using time-series econometrics and statistical visualization in Python, the study evaluates how central bank rate adjustments transmit to consumer prices with time lags and how real interest rate differentials drive currency stability.

---

## Key Objectives & Methodology
1. **Automated Data Pipeline:** Programmatic retrieval of monthly macroeconomic series from FRED, handling date alignment, cross-rate calculation (`EUR/TRY` and `EUR/PLN` derived via USD pairs), and Year-over-Year (YoY) inflation computation.
2. **Real Interest Rate Analysis:** Computing ex-post real interest rates (`r = i - π`) to identify periods of financial repression versus orthodox monetary tightening.
3. **Monetary Transmission Lag Analysis:** Applying cross-correlation functions (CCF) to measure the time lag (in months) between policy rate adjustments and subsequent inflation responses.
4. **Interest Rate Differential & FX Dynamics:** Evaluating how widening or narrowing policy rate spreads against the Euro Area influence nominal exchange rate trajectories.

---

## Visual Results & Analysis

### 1. Inflation vs. Policy Interest Rates (2015–2025)
Comparison of Year-over-Year consumer inflation and short-term interbank/policy rates across the Euro Area, Poland, and Türkiye:

![Inflation vs Policy Rates](chart1_inflation_vs_rates.png)

### 2. Monetary Transmission Lag Structure (Cross-Correlation)
Lead-lag cross-correlation analysis illustrating how many months it takes for interest rate changes to impact headline inflation:

![Lagged Correlation Analysis](chart2_lagged_correlation.png)

### 3. Real Interest Rates & Exchange Rate Performance (`EUR/TRY` & `EUR/PLN`)
Impact of real interest rate differentials and monetary policy divergence on nominal currency depreciation:

![Real Rates and FX Performance](chart3_real_rates_fx.png)

---

## Data Sources (FRED - Federal Reserve Economic Data)
All datasets are retrieved programmatically at a monthly frequency (`2015-01-01` to `2025-12-31`):

| Category | Indicator | Region | FRED Series ID | Frequency |
| :--- | :--- | :--- | :--- | :--- |
| **Inflation** | Consumer Price Index (All Items) | Türkiye | `TURCPIALLMINMEI` | Monthly |
| **Inflation** | Consumer Price Index (All Items) | Poland | `POLCPIALLMINMEI` | Monthly |
| **Inflation** | Harmonized Index of Consumer Prices (HICP) | Euro Area | `CP0000EZ19M086NEST` | Monthly |
| **Interest Rate** | Immediate Rates (< 24 Hrs) / Interbank Rate | Türkiye | `IRSTCI01TRM156N` | Monthly |
| **Interest Rate** | Immediate Rates (< 24 Hrs) / Interbank Rate | Poland | `IRSTCI01PLM156N` | Monthly |
| **Interest Rate** | Immediate Rates (< 24 Hrs) / Interbank Rate | Euro Area | `IRSTCI01EZM156N` | Monthly |
| **Exchange Rate** | National Currency to US Dollar (`USD/TRY`) | Türkiye | `CCUSMA02TRM618N` | Monthly |
| **Exchange Rate** | National Currency to US Dollar (`USD/PLN`) | Poland | `CCUSMA02PLM618N` | Monthly |
| **Exchange Rate** | US Dollar to Euro (`USD/EUR`) | Euro Area | `DEXUSEU` | Monthly |

> **Note on Cross Rates:** Cross exchange rates are computed programmatically as:
> `EUR/TRY = USD/TRY * USD/EUR`
> `EUR/PLN = USD/PLN * USD/EUR`

---

## Repository Structure
```text
├── macro_inflation_interest_analysis.ipynb   # Main interactive Jupyter / Colab Notebook
├── macro_inflation_interest_analysis.py      # Standalone Python script
├── chart1_inflation_vs_rates.png             # Inflation vs. interest rate dynamics
├── chart2_lagged_correlation.png             # Cross-correlation lag structure
├── chart3_real_rates_fx.png                  # Real interest rates & FX performance
├── requirements.txt                          # Python dependencies
└── README.md                                 # Project documentation
```

---

## How to Run
1. **Run directly in Google Colab:**
   Click the **"Open in Colab"** badge at the top of this page to launch and execute the notebook in your browser without local setup.

2. **Run locally:**
   ```bash
   git clone https://github.com/guvengokhan/macro-policy-fx-analysis.git
   cd macro-policy-fx-analysis
   pip install -r requirements.txt
   python macro_inflation_interest_analysis.py
   ```

## Key Business Insights

* **Monetary Policy Credibility & Disinflation Speed:** Synchronized and proactive monetary tightening in the **Euro Area** and **Poland** successfully re-anchored inflation expectations post-2022, demonstrating that positive real interest rate guidance accelerates disinflation without severe currency destabilization.
* **Impact of Negative Real Rates on FX Volatility:** In **Türkiye**, prolonged periods of deeply negative ex-post real interest rates (`r = i - π`) triggered a self-reinforcing inflation-depreciation spiral in `EUR/TRY`, whereas the post-2023 return to orthodox monetary tightening measurably reduced exchange rate volatility and restored real yield attractiveness.
* **Asymmetric Transmission Lags:** Cross-correlation analysis reveals that interest rate adjustments transmit to consumer prices with a noticeable time lag (typically **6 to 12+ months** in anchored regimes), highlighting why premature rate cuts before inflation expectations stabilize carry high reversal risks.
* **Real Rate Differentials as a Currency Anchor:** Comparing `EUR/PLN` and `EUR/TRY` confirms that nominal interest rate hikes alone are insufficient to stabilize an emerging market currency unless the resulting **real interest rate spread** against the Euro Area turns sustainably positive.

---

## Author
* **GitHub:** [@guvengokhan](https://github.com)

---

*Disclaimer: This project is for educational and macroeconomic research purposes only and does not constitute financial or investment advice.*
