# Olist E-Commerce Data Mining and Analytics

## Project Overview
This project applies data mining and machine learning techniques to the
Olist Brazilian E-Commerce dataset to identify purchasing patterns,
segment sellers, detect unusual orders and improve delivery reliability.

## Academic Information
- University: Uganda Christian University
- Programme: MSc Data Science and Analytics
- Course: Data Mining, Modelling and Analytics (DSC8307)
- Semester: Advent 2026

## Project Objectives
1. Explore, clean and integrate the e-commerce datasets.
2. Discover purchasing patterns using association rule mining.
3. Segment sellers using K-Means and Hierarchical Clustering.
4. Detect unusual orders using Isolation Forest and Local Outlier Factor.
5. Predict late deliveries and delivery duration using machine learning.

## Dataset
The Brazilian E-Commerce Public Dataset by Olist is available on Kaggle:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Key Findings
- Association rule mining revealed limited cross-category purchasing.
- K-Means identified three distinct seller segments.
- Anomaly detection identified 134 high-priority orders for operational review.
- Random Forest achieved a ROC-AUC of 0.7213 for late-delivery classification.
- Random Forest regression achieved an MAE of 4.03 days.

## Installation and Execution
1. Clone or download this repository.
2. Download and extract the dataset.
3. Install the required dependencies:

   pip install -r requirements.txt

4. Update the dataset paths in the notebook if necessary.
5. Open the Jupyter notebook and run all cells sequentially.

## Limitations
The findings are subject to data quality, class imbalance, temporal
changes and limited predictive performance. Identified anomalies
represent candidates for operational review rather than confirmed fraud.

## Acknowledgements
Olist and Kaggle for providing the publicly available dataset.
