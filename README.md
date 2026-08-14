# Heart Disease Data Mining & Fuzzy-GA Optimization System

##  Project Overview
An end-to-end Data Mining and Soft Computing study on a real-world Heart Disease dataset (>1000 instances). The system integrates Unsupervised Clustering with Fuzzy Logic Decision Support and Genetic Algorithm Optimization.

---

## System Architecture & Workflow

1. Exploratory Data Analysis & Preprocessing:
   - Multi-feature distribution, correlation analysis, and missing value/outlier treatment.
   - Categorical encoding, feature scaling, and optional dimensionality reduction.
2. Clustering Analysis (Unsupervised Learning):
   - K-Medoids & Hierarchical Clustering: Grouping patients into risk profiles evaluated via Elbow Method and Silhouette Scores.
3. Fuzzy Logic Inference System (FLIS):
   - Designed domain-specific membership functions and a 9+ rule IF-THEN rule base.
   - Integrated cluster outputs for medical decision-making using Centroid Defuzzification.
4. Genetic Algorithm (GA) Optimization:
   - Optimized feature subsets/parameters with custom chromosome encoding, fitness functions, crossover, and mutation operators.
5. Integrated System Pipeline:
   - End-to-end execution function accepting patient records to output risk tier and recommendations.

---

##  Tech Stack
- Languages: Python
- Libraries: Pandas, NumPy, Scikit-learn, Scikit-fuzzy, Matplotlib, Seaborn
- Techniques: K-Medoids, Hierarchical Linkages, Fuzzy Logic, Genetic Algorithms (GA)

---

