# Time Series Classification with Bootstrapping, and Feature Selection

🚀 **End-to-End Time Series Classification Project**  
This project demonstrates feature extraction, bootstrapping for confidence intervals, and feature selection techniques applied on the **AReM dataset** for human activity recognition.  
It also includes exercises from **ISLR (Introduction to Statistical Learning in R)** for deeper ML understanding.

---

## 🔧 Tools & Libraries Used
- **Python**
- **Pandas, NumPy, Matplotlib** (Data analysis & visualization)
- **natsort** (Natural sorting of dataset files)
- **bootstrapped** (Bootstrapping for confidence intervals)
- **Scikit-learn** (Random Forest, Recursive Feature Elimination)
- **CSV, OS, Warnings** (Data handling utilities)

---

## 📂 Project Workflow

### 1. Data Import
- Downloaded and imported the **AReM dataset** containing activity recognition sensor data.
- Used **natsort** to naturally sort dataset files by name, including numerical indices.

### 2. Train-Test Split
- Created **train** and **test datasets** with activity-wise file splits.  
- Example: For bending1 and bending2, 2 files were used for testing and the rest for training.

### 3. Feature Extraction
- Extracted **time-domain features** from raw sensor signals:
  1. Minimum
  2. Maximum
  3. Mean
  4. Median
  5. Variance
  6. Standard Deviation
  7. 1st Quartile
  8. 3rd Quartile
  9. Range
  10. Entropy (future scope)
- Features computed for all key sensor readings: `avg_rss12`, `var_rss12`, `avg_rss13`, `var_rss13`, `avg_rss23`, `var_rss23`.

### 4. Feature Combination
- Labeled train and test features.
- Merged into a **combined dataset** with an `Instance` column for indexing.

### 5. Standard Deviation & Confidence Intervals
- Computed **standard deviation** of features.
- Used **bootstrapping (90% CI)** to estimate confidence intervals for variability of each feature.

### 6. Feature Selection
- Applied **Recursive Feature Elimination (RFE)** with **Random Forest Regressor**.
- Target variable defined as binary: `1` for bending activities, `0` for others.
- Identified **Top 3 Features**:
  1. Minimum
  2. Maximum
  3. Third Quartile

---

## 📊 Insights
- **Feature extraction** highlighted meaningful statistical signals from raw time-series.  
- **Bootstrapping** provided robust confidence intervals for feature variability.  
- **RFE with Random Forest** identified the most informative features for classification.  

---

## 🏁 Conclusion
This project demonstrates:  
- End-to-end **time series classification workflow**  
- **Feature extraction & selection** techniques  
- Practical application of **bootstrapping for confidence intervals**  
- Insights into **bias-variance tradeoff** through ISLR exercises  

---

👩‍💻 **Author:** Anushka Vaidya  
📌 Ideal for showcasing **ML, Time Series Analysis, and Feature Engineering skills**.
