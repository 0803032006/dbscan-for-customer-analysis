# dbscan-for-customer-analysis

# DBSCAN Clustering on Mall Customer Data

This project demonstrates **DBSCAN (Density-Based Spatial Clustering)** on *Mall Customers* dataset to segment customers based on purchasing behavior and income patterns.

DBSCAN is a powerful unsupervised clustering algorithm that identifies **dense regions of data** and labels sparse points as **noise/outliers**.

---

## Overview

In this analysis, we:

- Load the *Mall Customers* dataset.
- Preprocess important features like **Annual Income** and **Spending Score**.
- Apply **DBSCAN** to discover natural clusters without predefining cluster count.
- Visualize clusters along with outliers.
- Interpret customer segments for potential marketing insights.

---

**Key properties:**
- Does **not require specifying the number of clusters** beforehand.
- Detects **clusters of varying shapes**.
- Identifies **noise/outliers** effectively.
- Sensitive to parameters: *epsilon (ε)* and *min_samples*.
