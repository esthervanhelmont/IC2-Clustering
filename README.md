# IC2-Clustering

**Unsupervised Machine Learning for User Engagement Pattern Discovery in Online Job Platforms**

By clustering candidate interaction data — such as saved vacancies, applications, and activity timing — we can uncover hidden **engagement patterns** that explain how users behave on the platform.  
This helps recruitment teams understand **which candidates are active job seekers vs. passive browsers**, enabling better personalization, smarter campaign targeting, and more efficient employer matching.

In line with **SDG 8 (Decent Work and Economic Growth)** and **SDG 9 (Industry, Innovation & Infrastructure)**, this project demonstrates how AI can enhance digital recruitment ecosystems and improve labor market efficiency.

---

## Impact

By identifying behavioral clusters among candidates, recruitment platforms can:

- **Personalize recommendations** and job suggestions for each engagement type.  
- **Reduce drop-off** by understanding where users disengage or delay.  
- **Increase match success** by connecting vacancies to the most relevant candidate groups.  

For job seekers, this means a more personalized and supportive platform experience.  
For employers, it enables **faster access to qualified and active candidates** — improving both conversion and satisfaction.

---

## Dataset Index

| Dataset | Rows | Columns | Description |
| --- | --- | --- | --- |
| `applications.csv` | 87,052 | 22 | Job applications with timestamps and candidate IDs |
| `saved_content.csv` | 6,122,791 | 5 | Saved or viewed vacancies per user |
| `users.csv` | 197,392 | 6 | User accounts with role and last activity |
| `vacancies.csv` | 17,583 | 87 | Job listings with extensive metadata |

**Focus:** Only candidate-side behavior (applications, saves, engagement).  
Sensitive text fields (e.g., resume, motivation) were removed for privacy compliance before analysis.

---

## Stakeholder Report

Platform engagement is heavily **skewed toward low activity**:
- ~95% of users show minimal engagement (0–1 interactions).  
- ~5% represent the **core activity drivers** (frequent applicants and savers).  

Clustering confirmed **two dominant user groups**:
1. **Low Engagement (Cluster 0)** — rare applications, short activity span, low hire rate.  
2. **High Engagement (Cluster 1)** — frequent applications, longer activity span, **higher likelihood of being hired**.

📈 **Conclusion:**  
Candidates who apply more frequently are **significantly more likely to be hired**, confirming that **sustained engagement predicts success**.

---

## Summary

This project applies **unsupervised clustering** to reveal behavioral segments in online job search activity.  
Rather than predicting labels, it discovers **natural patterns of engagement** using engineered activity features (applications, saves, delays, recency, and span).

By identifying these clusters, the platform can tailor user experiences, recommend vacancies more effectively, and support employers with actionable audience insights.

**Model selected:** `KMeans (k=2)` — chosen for its:
- High silhouette score  
- Stable and interpretable segmentation  
- Clear low vs. high engagement split  

---

## Hypothesis

Candidate engagement behavior naturally forms distinct patterns:
- **Low-engagement users**: browse, save few vacancies, rarely apply.  
- **High-engagement users**: apply often, remain active over time.  

If clustering confirms this, these groups can be used to **personalize engagement and retention strategies**.

---

## Dataset Info

**Source:** Internal job platform database (anonymized SQL export)  
**Scope:** User-side engagement data only  
**Features:**  
- Applications count  
- Saved vacancies count  
- Rejected / hired count  
- Activity span (first–last application)  
- Days since last activity  

---

## Notebook Index

**01. IC2_clustering.ipynb**  
- Load data and merge user/application tables  
- Remove irrelevant or sensitive fields  
- Feature engineering (time deltas, ratios, engagement counts)  
- Handle outliers, missing values, and skewed distributions  
- Apply scaling and transformations (RobustScaler + PowerTransformer)  
- Run clustering algorithms: KMeans, GMM, HDBSCAN  
- PCA visualization of clusters  
- Cluster size comparison and interpretability check  
- Evaluate silhouette scores  
- Z-score heatmaps of key behavioral features  
- Select best-performing model (KMeans k=2)  
- Save model (`final_kmeans_model.pkl`) for reuse  

