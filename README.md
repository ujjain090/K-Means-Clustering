# K-Means Clustering - Mall Customer Segmentation

Grouping mall customers into segments based on their spending behavior.

## What's in here

The notebook takes Mall_Customers.csv (200 records) and clusters customers using K-Means. It looks at Annual Income and Spending Score to find natural groupings.

- Used the elbow method to figure out the right number of clusters (turned out to be 5)
- Visualized the clusters with a scatter plot

The 5 customer groups roughly represent things like high income/high spending, low income/high spending, etc. Useful for targeted marketing.

## Libraries Used
- pandas, numpy
- scikit-learn (KMeans)
- matplotlib
