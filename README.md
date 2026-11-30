# 🎬 Movie Segmentation Using K-Means Clustering

### Discovering Patterns in Movie Data Using Unsupervised Machine Learning

## 📌 Project Overview

This project explores how Unsupervised Machine Learning can identify patterns and group movies based on their characteristics.

Using a movie dataset containing production budgets, domestic box office earnings, release dates and MPAA ratings, I implemented **K-Means Clustering** to segment movies into different groups.

The objective was to explore similarities between movies without using predefined labels.

## 🎯 Project Objectives

- Perform data preprocessing and feature engineering.
- Prepare numerical features for clustering.
- Apply feature standardization using StandardScaler.
- Implement K-Means clustering.
- Identify an appropriate number of clusters using the Elbow Method.
- Evaluate clustering quality using the Silhouette Score.
- Visualize clusters using Principal Component Analysis (PCA).

## 📊 Dataset

The project uses a movie dataset containing 3,201 records.

Original features include:

| Feature | Description |
|---|---|
| Title | Movie title |
| Release_Date | Movie release date |
| Production_Budget | Production budget |
| US_Gross | Domestic box office earnings |
| MPAA_Rating | Movie content rating |

## ⚙️ Data Preprocessing & Feature Engineering

The following steps were performed:

1. Removed records with missing movie titles, production budgets or domestic earnings.
2. Converted production budget and domestic gross into millions of USD.
3. Filtered movies with positive domestic earnings and production budgets of at least $1 million.
4. Extracted release month to identify summer and holiday releases.
5. Created a sequel indicator using movie title patterns.
6. Created a binary indicator for R-rated movies.

### Features Used

- `budget_m`
- `summer`
- `holiday`
- `sequel`
- `rated_r`

## 🤖 K-Means Clustering Implementation

### 1. Feature Standardization

Applied `StandardScaler` to standardize numerical features before clustering.

This ensures that features with larger numerical ranges do not disproportionately influence distance calculations.

### 2. Optimal Cluster Selection — Elbow Method

Implemented the Elbow Method to examine Within-Cluster Sum of Squares (WCSS) for different values of K, ranging from 1 to 10.

The results indicated a potential elbow around K = 4.

### 3. K-Means Model

Implemented K-Means using:

- Number of clusters: 4
- Random state: 42
- Number of initializations: 10

### 4. Model Evaluation — Silhouette Score

Evaluated the clustering performance using the Silhouette Score.

**Obtained Silhouette Score: 0.4745**

This indicates a moderate degree of separation and cohesion among the identified clusters.

### 5. Cluster Visualization Using PCA

Applied Principal Component Analysis (PCA) to reduce the standardized feature space to two dimensions.

Visualized the resulting movie clusters using a scatter plot to explore their distribution and separation.

## 📈 Results

- Identified four movie clusters using K-Means.
- Used the Elbow Method to guide cluster selection.
- Achieved a Silhouette Score of 0.4745.
- Visualized cluster distributions using PCA.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- K-Means Clustering
- StandardScaler
- PCA
- Silhouette Score

3. Place the dataset `movies_project.csv` in the appropriate directory.

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Run the notebook cells sequentially.

## 💡 Key Learning Outcomes

- Understanding unsupervised machine learning.
- Applying K-Means clustering to real-world movie data.
- Understanding why feature scaling matters.
- Selecting cluster counts using the Elbow Method.
- Evaluating clustering using the Silhouette Score.
- Reducing dimensionality and visualizing clusters using PCA.

## 👨‍💻 Author

**Saneet R. Nikharge**

Data Science | Machine Learning | Python

GitHub: https://github.com/saneet09

Medium: https://medium.com/@saneet09

---

⭐ Feedback and suggestions are welcome!
