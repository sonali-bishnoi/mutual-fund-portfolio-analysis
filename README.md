# NIFTY 50 Portfolio Analysis and Investment Planning Using Python

## Project Overview

This project focuses on analyzing historical NIFTY 50 stock price data and constructing diversified investment portfolios using Python.

The project evaluates individual stocks based on historical returns, annualized returns, volatility, and Sharpe ratio. Based on the analysis, selected stocks are used to construct Conservative, Balanced, and Aggressive portfolios.

The project also uses Monte Carlo simulation to estimate possible future portfolio values and Mean-Variance Optimization to identify a portfolio allocation that maximizes the historical Sharpe ratio.

> **Note:** Although the project was initially designed around mutual fund investment planning, the implemented dataset contains historical closing prices of NIFTY 50 stocks. Therefore, the current implementation is a stock portfolio analysis and investment-planning project.

---

## Objective

The main objective of this project is to answer the following question:

> **How can an investor construct a diversified portfolio that aims to maximize returns while managing risk?**

The project demonstrates how historical financial data can be used to:

* Analyze stock performance
* Measure investment returns
* Evaluate portfolio risk
* Compare different portfolio strategies
* Study diversification using correlation
* Simulate possible future portfolio values
* Optimize portfolio allocation using the Sharpe ratio

---

## Dataset

The project uses historical closing-price data for NIFTY 50 stocks.

### Dataset Details

* **Number of observations:** 348
* **Number of stock columns:** 49
* **Date range:** January 1, 2024 – May 30, 2025
* **Primary feature:** Historical closing price
* **Date column:** `Date`

The dataset contains stocks such as:

* RELIANCE.NS
* HDFCBANK.NS
* TCS.NS
* INFY.NS
* ICICIBANK.NS
* SBIN.NS
* ITC.NS
* TATAMOTORS.NS
* TITAN.NS
* WIPRO.NS

and other NIFTY 50 constituents.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook / Google Colab

---

## Project Workflow

```text
Historical Stock Data
        ↓
Data Understanding
        ↓
Data Cleaning
        ↓
Daily Return Calculation
        ↓
Return & Risk Analysis
        ↓
Sharpe Ratio Analysis
        ↓
Correlation Analysis
        ↓
Stock Selection
        ↓
Portfolio Construction
        ↓
Portfolio Performance Analysis
        ↓
Monte Carlo Simulation
        ↓
Portfolio Optimization
        ↓
Final Risk-Return Comparison
```

---

## 1. Data Understanding and Preparation

The dataset is first loaded using Pandas.

The analysis checks:

* Dataset shape
* Column names
* Data types
* Basic statistical information
* Start and end dates
* Missing values
* Duplicate rows

The `Date` column is converted into a datetime format and used as the dataframe index.

The data is then:

* Sorted chronologically
* Checked for duplicates
* Forward-filled for missing values

---

## 2. Stock Price Analysis

Historical closing prices are visualized for selected NIFTY 50 stocks.

The project uses stocks including:

* RELIANCE.NS
* HDFCBANK.NS
* TCS.NS
* INFY.NS
* ICICIBANK.NS

The visualization helps compare the historical price movement of different stocks.

---

## 3. Daily Return Calculation

Daily returns are calculated using percentage changes in closing prices.

The calculation is:

```text
Daily Return = (Today's Price / Yesterday's Price) - 1
```

Daily returns are used as the basis for further risk and portfolio calculations.

---

## 4. Performance Analysis

The project calculates several important performance indicators.

### Total Return

Total historical return is calculated as:

```text
Total Return = (Final Price / Initial Price) - 1
```

This helps identify stocks with strong historical price appreciation during the analysis period.

### Annualized Return

The historical return is converted into an annualized return based on the length of the investment period.

### Volatility

Annualized volatility is calculated using the standard deviation of daily returns:

```text
Annualized Volatility = Daily Return Standard Deviation × √252
```

Higher volatility indicates greater historical price fluctuation.

### Sharpe Ratio

The project assumes an annual risk-free rate of **6%**.

The Sharpe ratio is calculated as:

```text
Sharpe Ratio = (Annualized Return - Risk-Free Rate) / Volatility
```

A higher Sharpe ratio indicates better historical risk-adjusted performance.

---

## 5. Performance Table

The project combines the major performance indicators into a single table containing:

| Metric            | Description                                             |
| ----------------- | ------------------------------------------------------- |
| Total Return      | Overall historical price return                         |
| Annualized Return | Estimated yearly return based on historical performance |
| Volatility        | Measure of historical price fluctuation                 |
| Sharpe Ratio      | Measure of risk-adjusted return                         |

Stocks are ranked according to their Sharpe ratio to identify strong risk-adjusted performers.

---

## 6. Risk vs Return Analysis

A risk-return scatter plot is created using:

* **X-axis:** Annualized Volatility
* **Y-axis:** Annualized Return

This visualization helps identify stocks that generated relatively high historical returns without taking disproportionately high levels of volatility.

---

## 7. Correlation Analysis and Diversification

A correlation matrix is calculated for the stock returns.

A heatmap is used to visualize the correlations between different NIFTY 50 stocks.

Correlation analysis is important because combining assets that do not move perfectly together can potentially reduce portfolio-level risk.

---

## 8. Portfolio Construction

The project selects the top-performing stocks based on the calculated performance metrics and uses five selected stocks to construct portfolios.

Three portfolio strategies are created.

### Conservative Portfolio

```text
30% → Stock 1
25% → Stock 2
20% → Stock 3
15% → Stock 4
10% → Stock 5
```

### Balanced Portfolio

Each selected stock receives an equal allocation:

```text
20% → Stock 1
20% → Stock 2
20% → Stock 3
20% → Stock 4
20% → Stock 5
```

### Aggressive Portfolio

```text
10% → Stock 1
15% → Stock 2
20% → Stock 3
25% → Stock 4
30% → Stock 5
```

The three portfolios are then evaluated using return, volatility, and Sharpe ratio.

---

## 9. Portfolio Performance Analysis

A reusable `portfolio_metrics()` function calculates:

* Annual return
* Annualized volatility
* Sharpe ratio
* Portfolio daily returns

The historical growth of each portfolio is also visualized.

The portfolio growth chart shows how ₹1 would have grown historically under each portfolio strategy.

---

## 10. Monte Carlo Simulation

Monte Carlo simulation is used to estimate a range of possible future portfolio values.

The current implementation uses:

* **Initial investment:** ₹1,00,000
* **Investment period:** 10 years
* **Number of simulations:** 5,000

Random daily returns are generated using the historical annual return and annual volatility of the Balanced portfolio.

The simulation produces a distribution of possible final portfolio values.

The following percentiles are calculated:

* 10th percentile
* 25th percentile
* Median
* 75th percentile
* 90th percentile

The probability of losing money relative to the initial investment is also estimated.

> Monte Carlo results represent simulated scenarios based on the assumptions in the model. They should not be interpreted as guaranteed predictions of future market performance.

---

## 11. Portfolio Optimization

The project uses Mean-Variance Optimization to find an allocation designed to maximize the Sharpe ratio.

The optimization uses:

* Historical annual returns
* Annualized covariance matrix
* Risk-free rate of 6%
* Portfolio weights
* SciPy's SLSQP optimization algorithm

### Optimization Constraints

The portfolio is subject to the following constraints:

```text
Sum of portfolio weights = 100%
```

and:

```text
0% ≤ Individual asset weight ≤ 100%
```

The resulting allocation represents the portfolio with the highest historical Sharpe ratio under the specified constraints.

---

## 12. Optimized Portfolio

After optimization, the project calculates:

* Optimized annual return
* Optimized volatility
* Optimized Sharpe ratio

An allocation table and pie chart are generated to show the optimized portfolio weights.

---

## 13. Final Portfolio Comparison

The project compares four portfolios:

1. Conservative
2. Balanced
3. Aggressive
4. Optimized

The portfolios are compared using:

* Annual Return
* Volatility
* Sharpe Ratio

A final risk-return chart is also generated to visualize the relationship between portfolio risk and historical return.

---

## Key Concepts Demonstrated

This project demonstrates practical applications of:

* Financial data analysis
* Data cleaning
* Exploratory Data Analysis
* Time-series analysis
* Percentage returns
* Annualized returns
* Volatility measurement
* Sharpe ratio
* Correlation analysis
* Portfolio diversification
* Portfolio construction
* Monte Carlo simulation
* Mean-Variance Optimization
* Risk-return analysis
* Data visualization

---

## Project Structure

```text
mutual-fund-portfolio-analysis/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── Mutual_Fund_Portfolio_Analysis.ipynb
│
└── data/
    └── nifty50_closing_prices.csv
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/mutual-fund-portfolio-analysis.git
```

Move into the project directory:

```bash
cd mutual-fund-portfolio-analysis
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

---

## Running the Project

### Option 1: Google Colab

Upload the notebook to Google Colab and make sure the dataset is available at:

```text
data/nifty50_closing_prices.csv
```

Then run the notebook cells sequentially.

### Option 2: Jupyter Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Mutual_Fund_Portfolio_Analysis.ipynb
```

and run the cells sequentially.

---

## Results

The project produces several analytical outputs and visualizations, including:

* Historical stock price charts
* Top stocks by annualized return
* Risk-return scatter plots
* Correlation heatmap
* Portfolio growth comparison
* Portfolio allocation pie charts
* Monte Carlo future-value distribution
* Probability of loss
* Optimized portfolio allocation
* Final portfolio risk-return comparison

These outputs help compare different investment strategies based on historical risk and return characteristics.

---

## Limitations

The results of this project should be interpreted as historical analysis rather than financial advice.

Important limitations include:

* The analysis uses historical stock prices and does not guarantee future performance.
* The dataset covers January 2024 to May 2025.
* The project uses a fixed 6% risk-free rate assumption.
* The Monte Carlo simulation assumes normally distributed daily returns.
* Transaction costs and taxes are not included.
* Dividends are not explicitly modeled in the portfolio calculations.
* The optimization is based on historical returns and covariance.
* The analysis does not include investor-specific financial circumstances.
* The project does not currently implement a live interactive Streamlit or Dash dashboard.

---

## Future Improvements

The project can be extended by adding:

* Live market-data integration
* Mutual fund NAV data
* Expense ratio analysis
* Dividend-adjusted total returns
* Sortino ratio
* Value at Risk (VaR)
* Conditional Value at Risk (CVaR)
* SIP investment simulation
* Interactive Streamlit dashboard
* Dynamic user-defined portfolio allocations
* Risk-tolerance based recommendations
* Additional portfolio optimization techniques
* Benchmark comparison with NIFTY 50 index performance
* Longer historical datasets
* Automated data collection using financial APIs

---

## Disclaimer

This project is created for educational and analytical purposes only.

The portfolio allocations and simulated results are based on historical data and mathematical assumptions. They should not be considered financial advice or a guarantee of future investment returns.

---

## Author

**Your Name**

GitHub: `https://github.com/YOUR-USERNAME`

---

## License

This project is available for educational and personal portfolio purposes.

