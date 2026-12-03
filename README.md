# E-commerce customers: KNN and K-Means

Class exercise (Module 3). It uses a fictional dataset of 300 customers with their monthly spending (fruit, snacks, drinks, cleaning), visits per month, a customer type and a favorite product.

## What is inside
- `KNN_KMeans_Ecommerce_Allan_Canales.ipynb`: the notebook with code, results and my answers
- `KNN_KMeans_Ecommerce_Allan_Canales.pdf`: the same notebook as a PDF
- `ecommerce_customers_student.csv`: the data

## What I did
1. Explored the data (no missing values, 100 customers per type).
2. KNN to predict the customer type (features scaled, 75/25 split).
3. K-Means with 3 groups, without using the customer type.
4. A small recommendation example with nearest neighbors.

## Results
- KNN accuracy: 0.973 (only 2 mistakes in 75 test customers).
- K-Means (K = 3) silhouette: 0.472. The 3 groups are almost the same as the known customer types.

## How to run
```bash
pip install pandas scikit-learn matplotlib
jupyter notebook KNN_KMeans_Ecommerce_Allan_Canales.ipynb
```
Keep the CSV in the same folder as the notebook.

Author: Allan Antonio Canales Corea
