# Experiment 16: Handling Outliers in Python

**Name:** Arhan Nair  
**PRN:** 25070123169  


---

## 1. Theory

### What are Outliers?
Outliers are data points that differ significantly from other observations in a dataset. They can be caused by measurement errors, data entry mistakes, or genuine extreme variations in the population. Identifying and handling outliers is essential because they can skew statistical measures like the mean and negatively impact the performance of machine learning models.

### Methods for Outlier Detection
The following techniques were explored in this experiment:
* **Interquartile Range (IQR) Method**:
    * This method defines outliers as any point that falls below $Q1 - 1.5 \times IQR$ or above $Q3 + 1.5 \times IQR$.
    * **$Q1$ (First Quartile)**: The 25th percentile of the data.
    * **$Q3$ (Third Quartile)**: The 75th percentile of the data.
    * **$IQR$**: Calculated as $Q3 - Q1$.
* **Z-Score Method**: 
    * Measures how many standard deviations a data point is from the mean.
    * Typically, a Z-score greater than 3 or less than -3 is considered an outlier.

---

## 2. Implementation Overview

### Student Marks Dataset
The experiment analyzed a "Marks" column containing values such as 85, 90, 78, and a clear outlier of 500.
* **IQR Calculation**: $Q1$ was identified as 83.25, $Q3$ as 90.5, and the $IQR$ as 7.25.
* **Lower/Upper Bounds**: The calculated lower bound was 72.375 and the upper bound was 101.375.
* **Detection**: The value **500** was correctly identified as an outlier because it exceeded the upper bound.
* **Handling**: The dataset was filtered to remove the outlier, resulting in a cleaned set of marks within the expected range.

### E-commerce Order Value Dataset
A second analysis was performed on e-commerce order values (e.g., 250, 450, 120, 1500).
* **Bounds**: Using the IQR method, a lower bound of -222.5 and an upper bound of 817.5 were established.
* **Detection**: The order value of **1500** was identified as an outlier.
* **Filtering**: The outlier was removed to ensure that average order value calculations were not disproportionately inflated.

---

## 3. Conclusion

This experiment demonstrates that the IQR method is a robust and effective way to identify anomalies in numeric data. Removing these extreme values ensures that subsequent statistical analysis and predictive modeling are based on a representative sample of the data.

**Key Takeaways:**
* **Statistical Accuracy**: Outlier removal prevents the "mean" from being pulled away from the true center of the data, which was observed when the marks shifted from an inflated average back to a realistic range.
* **Data Integrity**: Identifying outliers is a prerequisite for high-quality data science; it helps distinguish between faulty data and legitimate edge cases.
* **Filtering Proficiency**: Utilizing Boolean indexing in Pandas (e.g., `df[(df['column'] >= lower) & (df['column'] <= upper)]`) allows for precise and efficient data cleaning.

---
