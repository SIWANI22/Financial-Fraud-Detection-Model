Financial Fraud Detection - Model Monitoring

Monitoring a deployed fraud-detection model to catch performance decay over time. A bank's fraud model was getting less accurate, and the task was to detect when and why, without waiting for fraud labels to arrive in production.

**Results**


Detected performance drift in April, May, and June 2019 the model's accuracy dropped from 94% to 91% in production.

Estimated this decline using CBPE (Confidence-Based Performance Estimation), which flags accuracy loss before ground-truth labels are available, critical for fraud, where confirmation can lag.

Pinpointed time_since_login_min as the feature most strongly correlated with the degradation (correlation 0.95).

Set up threshold-based alerting on average transaction amount (£3,070) to flag anomalous behavior in production data.


**Approach**


Performance estimation — used NannyML's CBPE to estimate monthly accuracy on the production (analysis) set, then compared it against realized accuracy to confirm the drop was real.

Drift detection — ran univariate drift checks across 5 features using the Kolmogorov–Smirnov test (continuous) and Chi-squared test (categorical).

Root-cause ranking — used a correlation ranker to identify which drifting features were actually tied to the performance loss, rather than just noisy.

Monitoring — added summary-statistic tracking with alert thresholds for ongoing production monitoring.


**Why it matters**

A fraud model that quietly degrades is a real risk it lets fraud through while everything looks fine. This project is about catching that early, and isolating the cause, so the model can be retrained before damage is done.

**Tools**

Python, NannyML, pandas (CBPE, univariate drift detection, correlation ranking).

**Files**


Financial_Fraud_Detection.pdf — full notebook with code, outputs, and the estimated-vs-realized performance charts.


**Note**

Completed as a guided data-science project (DataCamp). Shared here as a sample of my model-monitoring and analytics work.
