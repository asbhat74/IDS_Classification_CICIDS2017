# Network Traffic Analysis for Intrusion Detection

## Project Overview

This project aims to answer a primary research question: **Can network flow data show a security attack?** 

To answer this, we build models to detect and classify security attacks in network traffic using machine learning techniques.

---

## Dataset

The model is trained and evaluated using labeled network traffic data. The dataset contains both normal (benign) and attack traffic, allowing the model to learn and distinguish between regular traffic and malicious activity.

### Candidate Source: CICIDS2017
We use the **CIC-IDS2017** dataset from the Canadian Institute for Cybersecurity, which contains labeled flow-level records satisfying the following criteria:
* **Flow-level records**: Each record describes one network connection rather than one raw packet.
* **Traffic attributes**: Includes connection duration, packet count, byte count, protocol type, and other features.
* **Timestamps**: Each record includes a start time to allow analyzing traffic over time.
* **Labeled data**: Each record is tagged with its traffic type (either `BENIGN` or a specific attack type).
* **Multiple attack types**: The dataset contains multiple attack categories to support multi-class classification.

The raw CSV data files are located in the [data/](file:///Users/ashishb/Work/ucberkeley/capstoneproj1/IDS_Classification_CICIDS2017/data) directory.

### Citation
> Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*. Proceedings of the 4th International Conference on Information Systems Security and Privacy (ICISSP 2018), 108-116.

---

## Techniques

This project explores up to three machine learning techniques:

1. **Classification**
   * **Goal**: Assign a label to each traffic flow (e.g., benign or a specific attack type).
   * **Example Models**: Random Forest Classifier compared against a Logistic Regression baseline.

2. **Regression**
   * **Goal**: Estimate a continuous value from traffic features (e.g., estimating flow duration or byte count).
   * **Example Models**: Random Forest Regressor compared against a Linear Regression baseline.

3. **Time Series Analysis**
   * **Goal**: Track traffic volume over fixed time windows to identify bursts or patterns linked to attacks.
   * **Example Models**: ARIMA (AutoRegressive Integrated Moving Average) for forecasting values over time.
