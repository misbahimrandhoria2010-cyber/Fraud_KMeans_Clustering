# Fraud_KMeans_Clustering
 **Author:** Misbah Imran  
 
1. Problem & Dataset Overview

"I built a custom dataset of 114 real-world fraud types across 14 categories, focusing on their warning signs. Instead of using a simple numeric dataset, I tackled unsupervised text clustering to automatically group frauds based on their behavioral patterns."

2. Data Cleaning & Leakage Prevention

"I removed non-predictive columns like serial numbers and reporting helplines so the model wouldn't cluster on noise. Crucially, I performed the 80/20 train-test split before TF-IDF encoding so the model learned its vocabulary strictly from training data without any data leakage."

3. Handling High-Dimensional Text (TF-IDF + TruncatedSVD)

"Raw text creates hundreds of sparse word columns, which hurts K-Means distance calculations. By applying TruncatedSVD to reduce the TF-IDF matrix into 12 dense semantic components, I eliminated noise and boosted my Silhouette Score from 0.016 to 0.250."

4. Choosing Optimal Clusters (K=6 vs. K=4)

"While the Elbow curve showed an initial bend at K=4, the Silhouette Score continued rising and jumped at K=6. Because the dataset spans 14 distinct fraud categories, K=4 would have merged unrelated scams together, whereas K=6 produced clean, domain-accurate clusters."

5. Strong Model Validation Results

"Even without labels during training, my cross-tabulation check proved the model achieved 100% cluster purity on major categories—grouping all Banking frauds, Phishing attacks, and Job scams into their own dedicated clusters, and accurately predicting brand-new unseen fraud examples."
