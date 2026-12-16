# Polarization & Changepoints in Signed Graphs

This project analyzes 35,592 trust and distrust ratings from the Bitcoin OTC network. It examines how negative rating patterns changed over time and tests whether historical network features can predict a later negative rating.

## Changepoint analysis

I used PELT on monthly distrust share and average rating. Lower penalties flagged candidate shifts, while the selected penalty of 10 found no changepoints. Distrust share measures how common negative ratings were.

## Prediction results

I derived rating-history features and SVD embeddings from an earlier portion of the signed network, then trained and evaluated the models on separate, later time blocks. The tuned Random Forest achieved **0.702 ROC-AUC** and **0.384 average precision** on 7,119 test ratings.

## Dataset

[Stanford SNAP Bitcoin OTC trust network](https://snap.stanford.edu/data/soc-sign-bitcoinotc.html)
