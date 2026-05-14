# Digital Payment Fraud Risk Analysis

## Purpose

Analyze real e-commerce payment data (IEEE-CIS Fraud Detection) to understand fraud patterns, clean messy transaction and identity data, build fraud-risk features, and apply simple machine learning to segment risky transactions.

## Result

Built a fraud risk analysis project that explores 500K+ e-commerce payment records, identifies key fraud signals (product type, card attributes, email domain, device info), and uses K-Means, PCA, and Isolation Forest to flag risky and abnormal transactions.

## Technique used:

### Exploratory Data Analysis

- pandas, matplotlib, and seaborn to create charts showing fraud distribution across product type, card type, email domain, and device type.
- pd.groupby() to calculate fraud rate per category and uncover risky transaction groups.

### Feature Engineering and Machine Learning

- Cleaned and merged `train_transaction.csv` and `train_identity.csv` on `TransactionID`.
- Engineered features: `amount_bin`, `has_identity`, `email_domain_type`, `card_type`, `device_available_flag`, `transaction_hour`, `email_domain_fraud_rate`, `product_fraud_rate`, `device_fraud_rate`.
- Built a weighted `fraud_risk_score` combining transaction amount, email, product, and device risk signals.
- Applied K-Means clustering to segment transactions into Low / Medium / High risk groups.
- Used PCA to visualize the clusters in 2D.
- Applied Isolation Forest to flag anomalous transactions and compared them against actual fraud labels.
- Compared review strategies and built a final recommended fraud review queue.

## Dataset

IEEE-CIS Fraud Detection (Kaggle). Two files merged on `TransactionID`:
- `train_transaction.csv` — transaction-level data (amount, product code, card info, address, email domains, fraud label).
- `train_identity.csv` — device and identity metadata for a subset of transactions.
