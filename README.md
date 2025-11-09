# Equity-index-builder

This project constructs and analyzes three different "Top 500" US stock market indices from scratch using monthly CRSP data from the WRDS database (2000-2020).

The primary goal is to replicate the performance of different index-weighting methodologies and benchmark them against real-world ETFs.

The process involves:
1.  **Data Extraction:** Pulling monthly price, return, and shares outstanding for all US common stocks on the NYSE, AMEX, and NASDAQ exchanges.
2.  **Data Cleaning:** Correcting for survivorship bias by merging the main stock file with the delisting returns file to create an "effective return".
3.  **Index Construction:** Building three distinct indices based on the Top 500 stocks by market cap, rebalanced monthly:
    * **Value-Weighted (VW):** Weighted by market capitalization (like the S&P 500).
    * **Equal-Weighted (EW):** All 500 stocks are given an equal 0.2% weight.
    * **Price-Weighted (PW):** Weighted by share price (like the Dow Jones).
4.  **Benchmarking:** The performance of these three custom indices is plotted against benchmark ETFs (SPY, IWM, QQQ).
5.  **Analysis:** The notebook concludes by generating a time-series plot and a correlation matrix, which confirms the accuracy of the model (e.g., the 0.996 correlation between the custom VW index and SPY).

\
