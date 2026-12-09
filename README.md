# Earning-Management-and-Analyst-Forecast
Research Question: Do S&P 500 firms with internal control weaknesses or restatements manage earnings more and cause worse analyst forecast errors?
Data Sources: The analysis covers S&P 500 firms from  2004 to 2023 using data from Compustat, Audit Analytics, CRSP, and I/B/E/S.
Method: Using R tidyverse, fixest, and ggplot2, the study runs fixed effects regressions with firm and year clustered standard errors to test whether internal control weaknesses and restatements are associated with earning management, measured through modified Jones discretionary accruals, performance matched accruals, Dechow Dichev accrual quality, and Beneish M score.
Main Findings: Both material internal control weaknesses and financial restatements does not show statistically significant differences in discretionary accruals or analyst forecast accuracy and dispersion once firm controls and fixed effects are accounted for.
