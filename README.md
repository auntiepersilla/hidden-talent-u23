# Hidden Talent: Using Data to Find Undervalued U23 Players in Europe

A data-driven exploration of young football talent in Europe’s Top 5 leagues, combining performance statistics, clustering, and machine learning to estimate **Expected Market Values (EMV)** and identify players who may be **mispriced** by the transfer market.

This project merges my work for the **Sports Analytics Group at UC Berkeley (SAGB)** with a full data science workflow: data ingestion, cleaning, modeling, explainability (SHAP), visualization, and a final blog-style article aimed at scouts, analysts, and modern football fans.

---

## Project Goals

- Build a unified dataset of **U23 outfield players** across the Premier League, La Liga, Bundesliga, Serie A, and Ligue 1.
- Compare **actual Transfermarkt valuations** to a data-driven **Expected Market Value (EMV)** using an XGBoost regression model.
- Cluster players into interpretable **archetypes** using t-SNE embeddings and performance metrics.
- Highlight **overvalued** and **undervalued** players across different roles.
- Provide SHAP-based explanations for what drives market value in modern football.
- Deliver a polished data journalism article synthesizing the findings.

---

## 📁 Repository Structure


Raw data is intentionally excluded from version control.

---

## 📊 Data Sources

This project pulls publicly available data from:

- **FBref (StatsBomb / Opta provider):**  
  Per-90 performance metrics including xG, xA, progressive passes, carries, receptions, usage, and more.

- **Transfermarkt:**  
  Outfield player market values as of the latest 2024–25 season snapshot, matched via fuzzy name matching.

Both datasets are respected industry baselines but come with inherent biases, which are discussed in the article.

---

## ⚙️ Methods Summary

### **1. t-SNE Embedding & Player Archetypes**  
Players were mapped into a 2-D t-SNE embedding based on standardized performance metrics. Four natural clusters emerged:

- Developmental Prospects  
- Creators / Technical Playmakers  
- Finishers / Direct Attackers  
- Defensive Anchors (CB/DM)

These archetypes provide context for comparing players **within their functional roles**.

### **2. XGBoost Regression for EMV**  
An XGBoost model predicts market value using:

- goals, assists, xG, xA  
- progressive actions  
- usage (minutes, appearances)  
- league context  
- age  

Model performance on validation set: **R² ≈ 0.57**.

### **3. Mispricing via Residuals**  
EMV is compared to actual values:

- **Positive residual → overvalued**  
- **Negative residual → undervalued**

This identifies data-driven transfer opportunities.

### **4. SHAP Explainability**  
SHAP values were used to quantify feature importance and interpret individual player valuations.  
Top global drivers included **progressive passing**, **minutes played**, **league premium**, **xA**, **xG**, and **age**.

---

## 🔍 Key Findings

- Lamine Yamal appears **significantly overvalued** relative to current production, driven by age and projected ceiling.
- Michael Olise is priced almost **perfectly in line** with his season output and underlying creative numbers.
- Mason Greenwood’s production would justify a valuation much higher than his current Transfermarkt value (model does not consider off-field risk).
- In the €10–30m range, several overlooked creators, direct attackers, and defensive anchors appear **statistically undervalued**.
- Progressive passing is the strongest predictor of market value among U23 players.

See the full article for detailed case studies, figures, and scout-ready insights.

---

## 🧩 Installation & Environment

Clone the repository:

```bash
git clone https://github.com/auntiepersilla/hidden_talent_u23.git
cd hidden_talent_u23

---

## 📬 Contact

For questions or collaboration:

Michael Strommer
Sports Analytics Group Berkeley (SAGB)
UC Berkeley MIDS Program
michael_strommer@berkeley.edu
San Francisco, CA
