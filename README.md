# Event Study on Tesla (TSLA): Tesla’s Stock Performance During Musk’s Political Involvement with the Trump Administration

### 1. Overview

After the 2024 election, the close relationship between Elon Musk and Donald Trump had been the focal point on the news. 

That public buzz made me wonder: did Tesla’s stock actually reacted to Musk’s political involvement? And if yes, in which way? 

This project therefore aims to investigate how Tesla's stock reacted to Donald Trump winning the 2024 election and, hence, Musk joining the White House. To explore this, this event study will look at abnormal returns (ARs) and cumulative abnormal returns (CARs) around different phases of Trump’s presidency and key policy announcements, like the notorious series of tariffs. These numbers are then tested with both parametric (t-test) and non-parametric (bootstrap) significance tests to evaluate the robustness of the results. 

The project doesn’t try to claim that “Musk's political role caused Tesla’s stock to move.” or establish any causation relationship. Instead, it looks at how Tesla’s performance lined up with Musk’s political role and other overlapping shocks (like trade policies). 

### 2. Data

For this project, I worked with daily returns data for:

- Tesla (TSLA) – the main stock under study.

- S&P500 – used as a benchmark to represent the overall market.

- NASDAQ Composite – an alternative benchmark, since Tesla is a NASDAQ-listed company.

The S&P 500 is broader and better represents the overall market, while the NASDAQ is more tech-heavy and thus intuitively closer to Tesla. 

The data covers the estimation window (used to fit the market model), the buffer, and the event windows with some sub-events. These were defined based on key political and economic developments around Elon Musk’s involvement in the 2024 Trump Administration and U.S. announcements.

The stock price and market index data were sourced from Yahoo Finance. The raw closing prices are converted into daily returns to run the regressions and event study calculations.

### 3. Methodology

The period examined is from 2024/11/5 (Trump elected, Musk joins the councils) until 2025/05/28 (Musk officially leaves the White House) with some sub-events:
- Phase A: 2024/11/05  2025/01/19 (post-election rally)

- Phase B: 2025/01/20 - 2025/04/21 (Trump’s series of policies & tariffs)

- Phase C: 2025/04/22 - 2025/05/28 (Musk reduces his involvement in DOGE till 5 days after Musk exits).
A buffer phase of 10 days is applied between the estimation window and the event window. 

I estimated normal returns by finding the alpha and beta values using the market model via OLS regression against both the S&P500 and NASDAQ during the estimation window.The model also explains the behavior of Tesla during the estimation window as well as its relationship to each benchmark.

Abnormal Returns (ARs) are then computed as residuals, and Cumulative Abnormal Returns (CARs) are aggregated across phases.

Statistical significance is assessed using:
- t-tests (parametric, for ARs)
- bootstrap resampling (non-parametric, for CARs)

### 4. Results

The OLS model shows that Tesla’s stock was more aligned with the broader market (S&P 500) than with the tech-heavy NASDAQ in the estimation window. Moreover, Tesla is strongly sensitive to the market movements, which means it had very little potential to exhibit significant abnormal returns that drift from the market in this period. 

Both benchmarks show that Tesla experienced noticeable abnormal movements during certain phases, particularly after the election and during the tariff announcements. However, the overall treatment effects were muted as the trends cancel each other out (positive during Phase A and negative during Phase B). Moreover, the NASDAQ benchmark produced more extreme test statistics despite weaker correlation.

Nevertheless, both of the significance tests demonstrate that these values are not extreme enough to be considered as abnormal behavoir. An exception is Phase B using NASDAQ benchmark, suggesting some evidence of significance — but given the weak fit of the NASDAQ model, this result should be treated cautiously.

### 5. Visualizations
- Regression outputs (OLS tables)
- CARs over time
- Distributions of bootstrapped CARs compared to actual CARs
- ARs over time
- Summary statistics tables

### 6. Conclusion
Overall, this event study suggests that Tesla’s stock showed some short-term reactions around Elon Musk’s political involvement in the Trump administration, but the effects were not consistently strong or statistically significant. With the S&P500 as benchmark, Tesla appeared more correlated with the broader market, and its cumulative abnormal returns ended up modest. Using the NASDAQ benchmark produced more extreme test results, but the regression fit was much weaker, making those signals less reliable. 

Taken together, the findings imply that while Tesla’s stock may have responded to political developments (positively after the election's result), other factors — such as tariff announcements and general market noise — limited the overall impact, leaving no clear evidence of a lasting abnormal return.

### 7. How to Run

**Requirements**
Make sure you have Python 3.9+ installed, and install the following libraries:
- yfinance  
- pandas  
- numpy  
- matplotlib  
- statsmodels  
- scipy  

You can install everything at once using:

```bash
pip install -r requirements.txt
```
**How to run**
1. Clone or download this repository.
2. Install the required libraries.
3. Open the notebook:

```bash
jupyter notebook event-study-tesla.ipynb
``` 
4. Run the cells in order or run all.
    - When prompted, select a benchmark index (1 for S&P500 or 2 for NASDAQ)
    - The notebook will output:
        - Tables with ARs, CARs, and significance test results
        - Plots (saved in the results/ folder as .png files)
        - Model summaries for OLS regressions

**What happens**
- Results are displayed directly in the notebook.
- Figures and tables are also saved in the results/ folder for reference.
