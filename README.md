# Mall Customer Clustering

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

---

## Project Overview

This project aims to segment mall customers into distinct groups based on their demographic and financial characteristics using unsupervised machine learning. By applying **K-Means Clustering** and **Principal Component Analysis (PCA)** for dimensionality reduction, the project uncovers hidden patterns in customer behavior. The resulting clusters are then analyzed to provide actionable data storytelling and targeted marketing recommendations for mall management.

---

## Dataset

- **Source**: [Kaggle - Customer Clustering Dataset](https://www.kaggle.com/datasets/dev0914sharma/customer-clustering)
- **File**: `segmentation data.csv`
- **Size**: 2000 rows × 8 columns

### Features Description

| Feature | Type | Description |
|---|---|---|
| `id` | int | Unique customer identifier |
| `sex` | categorical | Customer's gender (0 = Male, 1 = Female) |
| `marital_status` | categorical | Marital status (0 = Single, 1 = Ever Married) |
| `age` | int | Customer's age |
| `education` | categorical | Education level (0 = Other/Unknown, 1 = High School, 2 = University, 3 = Graduate School) |
| `occupation` | categorical | Employment status (0 = Unemployed, 1 = Employee, 2 = Management Level) |
| `settlement_size` | categorical | Type of city of residence (0 = Small City, 1 = Medium City, 2 = Large City) |
| `income` | float | Customer's income level |

---

## Project Workflow

```
Data Understanding → Data Preparation → Data Storytelling (EDA) → Dimensionality Reduction (PCA) → Modelling (K-Means) → Cluster Profiling
```

### 1. Data Understanding
Exploring the structure of the dataset, checking data types, identifying missing values, and understanding unique value distributions across all features.

### 2. Data Preparation
- Standardizing column names (lowercase + underscore format)
- Checking and removing duplicate rows
- Feature normalization using MinMaxScaler to scale all variables into a consistent range before clustering

### 3. Exploratory Data Analysis (EDA)
Visualizing demographic patterns to extract initial business insights, including:
- Distribution of mall visitors by gender
- Customer age distribution

### 4. Dimensionality Reduction (PCA)
Principal Component Analysis (PCA) is applied to reduce 7 features into 3 principal components, enabling interactive 3D scatter plot visualization of the resulting clusters.

### 5. Modelling — K-Means Clustering
- The optimal number of clusters is determined using the Elbow Method (WCSS / Inertia)
- A K-Means model is built with the optimal k = 4
- Cluster labels are assigned back to the original dataset for profiling

### 6. Cluster Profiling & Evaluation
Each cluster is profiled across all demographic and financial dimensions (gender, marital status, age, education, occupation, settlement size, income) to generate targeted marketing recommendations.

---

## Key Findings from EDA

- **54.3% of mall visitors are male** and 45.7% are female — a fairly balanced distribution, suggesting the mall should maintain proportional product offerings for both genders
- **Young adults aged 20–40 dominate** the visitor distribution, making them the primary target demographic for marketing strategies

---

## Cluster Profiles & Recommendations

### Cluster 0 — 12.8% of Customers
**Profile:** Young married males (~33 years old), relatively low education, varied occupational levels, mixed city sizes, lower-middle income.

**Recommendations:**
- Offer bundled promotions for family-related products and daily necessities
- Implement loyalty programs with discounts for frequent purchases

### Cluster 1 — 36.8% of Customers
**Profile:** Young married females (~33 years old), high education, mostly employees or unemployed, predominantly from small cities, middle income.

**Recommendations:**
- Offer quality fashion, beauty, and household products
- Provide membership programs with reward points for repeat purchases

### Cluster 2 — 26.2% of Customers
**Profile:** Unmarried adult males (~39 years old), medium-to-high education, employee to management level, medium-to-large cities, high income.

**Recommendations:**
- Offer premium products and tenants (branded fashion, premium F&B)
- Provide VIP membership with exclusive access and special privileges

### Cluster 3 — 24.2% of Customers
**Profile:** Mostly males (~36 years old), unmarried, low education, unemployed or entry-level employees, small cities, low income.

**Recommendations:**
- Offer flash sale promotions and significant discounts at affordable tenants
- Provide shopping voucher programs to encourage repeat mall visits

---

## 🛠️ Tools & Libraries

| Library | Purpose |
|---|---|
| `pandas` | Data manipulation and analysis |
| `plotly.express` | Interactive data visualization |
| `scikit-learn` | Machine learning — K-Means, PCA, MinMaxScaler |

---

## 🚀 How to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/fathan-alf/mall-customer-clustering.git
   cd mall-customer-clustering
   ```

2. **Install required libraries**
   ```bash
   pip install pandas numpy plotly scikit-learn
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/dev0914sharma/customer-clustering) and place `segmentation data.csv` in the project directory

4. **Open and run the notebook**
   ```bash
   jupyter notebook mall_customer_clustering.ipynb
   ```

---

## 📁 Project Structure

```
mall-customer-clustering/
│
├── data/                                   # Dataset directory
├── notebook/                               # Jupyter notebooks
│   └── mall_customer_clustering.ipynb      # Main notebook
├── images/                                 # Saved visualization outputs
├── requirements.txt                        # Required Python libraries
└── README.md                               # Project documentation

---

## 👤 Author

**Fathan Alfariel Adhyaksa**
- GitHub: [@fathan-alf](https://github.com/fathan-alf)
- LinkedIn: [fathan-alfariel](https://www.linkedin.com/in/fathan-alfariel)