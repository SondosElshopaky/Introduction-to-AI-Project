# Introduction to Artificial Intelligence – Course Project

## Project Overview

This project explores three applications of Artificial Intelligence using Python and machine learning techniques. It covers supervised learning, unsupervised learning, and image processing through three practical problems: Credit Fraud Detection, E-commerce Customer Segmentation, and Medical Image Segmentation.

The project demonstrates how machine learning algorithms can analyze datasets, identify patterns, classify records, and extract meaningful insights.

---

## Problem 1 – Credit Fraud Detection

### Objective
Analyze financial transaction data to distinguish between normal and fraudulent transactions using classification and clustering techniques.

### Methodology

1. **Stratified Dataset Splitting:** Split the dataset into 70% training and 30% testing sets while preserving the original class proportions.
2. **Perceptron Classification:** Standardize the features using `StandardScaler`, train a Single Perceptron classifier, and evaluate its performance on the testing set.
3. **K-Means Clustering:** Apply K-Means with K = 2, 3, and 4 to explore how well transactions naturally separate into clusters.
4. **Nearest-Centroid Classification:** Use the optimal K-Means clusters and their majority classes to classify training records based on their nearest centroid.

### Results

- The dataset was successfully divided into training and testing sets while maintaining class proportions.
- The Single Perceptron achieved **100% testing accuracy**.
- K-Means achieved perfect class separation for K = 2, 3, and 4.
- K = 2 was selected as the optimal number of clusters because it represents the two transaction classes without unnecessary subdivision.
- Nearest-centroid classification achieved **100% training accuracy**.

---

## Problem 2 – E-commerce Customer Segmentation

### Objective
Group e-commerce customers into meaningful segments based on their demographic information, purchasing behavior, and engagement to support business decision-making.

### Methodology

1. **Data Preprocessing:**
   - Apply Standardization to all numerical features.
   - Apply One-Hot Encoding to categorical features (`DeviceType` and `SubscriptionTier`).
   - Exclude `UserID` from the clustering process.
2. **K-Means Clustering:** Apply K-Means with K = 2, 3, and 4 to identify different customer segments.
3. **Business Insights:** Analyze each cluster by calculating:
   - Number of users.
   - Average annual income.
   - Average spending across technology, fashion, books, and home decor.
   - Average reward points.

### Results

Three clustering configurations were compared:

- **K = 2:** Identified high-value customers and lower-value customers.
- **K = 3:** Identified three meaningful segments: high-value, medium-value, and budget-conscious customers.
- **K = 4:** Divided high-value customers into two smaller groups with relatively similar characteristics.

**Optimal K: 3**

K = 3 was selected because it provides a useful balance between simplicity and detailed customer segmentation. The resulting groups can support targeted marketing strategies, personalized recommendations, discounts, and loyalty programs.

---

## Problem 3 – Image Segmentation Using K-Means

### Objective
Apply unsupervised learning techniques to segment medical images by grouping pixels according to their intensity values and comparing the results using different distance metrics.

### Dataset

Four medical images were used:

- **Image A:** Brain image.
- **Image B:** Chest X-ray.
- **Image C:** Lateral knee X-ray.
- **Image D:** Frontal knee X-ray.

### Methodology

1. **Image Preprocessing:**
   - Load the four images using PIL.
   - Convert images to RGB format.
   - Transform each image into a two-dimensional array of pixel values.
2. **K-Means Segmentation:**
   - Apply clustering with K = 2, 3, and 4.
   - Use two distance metrics:
     - **Euclidean Distance:** Uses the arithmetic mean to update cluster centroids.
     - **Manhattan Distance:** Uses the median to update cluster centers (K-Medians).
3. **Visualization and Comparison:**
   - Reconstruct the segmented images using the resulting cluster assignments.
   - Display the original and segmented images.
   - Compare the results based on boundary sharpness, preservation of small regions, visual details, and differences in cluster assignments.

### Results

- **K = 2:** Produces simplified images with only two dominant intensity groups, resulting in significant loss of detail.
- **K = 3:** Preserves more intensity variations and reveals additional anatomical structures.
- **K = 4:** Retains more subtle intensity differences and smaller regions, although it may also make noise more visible.

**Euclidean vs. Manhattan:**

Both methods preserve the general anatomical structures. However, they may assign pixels differently, particularly around boundaries and smaller regions, due to their different distance calculations and centroid update methods.

Increasing K generally preserves more visual details, but does not necessarily produce more anatomically accurate boundaries.

---

## Technologies and Libraries

The project was implemented using Python and the following libraries:

| Library | Purpose |
|---|---|
| Pandas | Dataset loading, manipulation, and analysis |
| NumPy | Numerical operations and pixel manipulation |
| Scikit-learn | Classification, preprocessing, and clustering |
| Matplotlib | Data visualization and image comparison |
| PIL (Pillow) | Loading and processing medical images |

### Machine Learning Algorithms and Techniques

- Single Perceptron Classification
- K-Means Clustering
- Nearest-Centroid Classification
- K-Medians Clustering
- Feature Standardization
- One-Hot Encoding
- Image Segmentation

---

## Conclusion

This project demonstrates the application of different AI and machine learning techniques to real-world problems.

Credit Fraud Detection demonstrates supervised classification and unsupervised clustering for financial transaction analysis. E-commerce Customer Segmentation demonstrates how clustering can identify customer groups and generate actionable business insights. Medical Image Segmentation explores how different clustering configurations and distance metrics affect image segmentation results.

Overall, the three problems provide practical experience with data preprocessing, machine learning model implementation, performance evaluation, clustering analysis, and visualization.
