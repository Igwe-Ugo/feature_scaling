# 🔢 Feature Scaling in Machine Learning

This repository demonstrates different **feature scaling techniques** and why they matter in machine learning. Scaling ensures that all input features contribute equally to the training process, improving optimization and model performance.

---

## 📖 Overview

Feature scaling is a preprocessing step that transforms features into comparable ranges. Without scaling, features with large magnitudes (e.g., `sqft_lot` in a housing dataset) can dominate those with smaller magnitudes (e.g., `bedrooms`), leading to:

* Slow or unstable gradient descent convergence
* Skewed parameter updates
* Poor model performance

This repo illustrates:

* **Min-Max Scaling (Normalization)**
* **Mean Normalization**
* **Z-Score Standardization**
* Comparison with **unscaled (ordinary)** features

---

## ⚙️ Implemented Methods

### 1. Min-Max Scaling

$$
x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}
$$

Scales values into the range **\[0, 1]**, making features consistent and compact.

### 2. Mean Normalization

$$
x' = \frac{x - \mu}{x_{\max} - x_{\min}}
$$

Centers data around 0 and scales relative to the range.

### 3. Z-Score Standardization

$$
x' = \frac{x - \mu}{\sigma}
$$

Centers features at mean 0 with standard deviation 1, robust to outliers.

---

## 📊 Visualizations

* **Scatter plots**: Showing relationships between `sqft_lot` and `bedrooms` under each scaling method.
* **Cost function convergence plots**: Comparing how gradient descent converges with and without scaling.

### Example Plots

* **Ordinary (Unscaled):** Large horizontal spread, poor convergence.
* **Min-Max Scaling:** Compact and balanced, much faster convergence.
* **Mean Normalization:** Centered values, balanced scale.
* **Z-Score Standardization:** Centered at 0, good for normally distributed features.

---

## 📂 Project Structure

```
feature_scaling/
│── Housing.csv               # Housing dataset (or synthetic data)
│── feature_scaling.ipynb     # Implementation of scaling methods
│── plots/                    # Generated plots for comparisons
│── README.md                 # Project documentation
```

---

## 🚀 How to Run

1. Clone the repo:

```bash
git clone https://github.com/Igwe-Ugo/feature_scaling.git
cd feature_scaling
```

2. Install dependencies:

```bash
pip install numpy matplotlib pandas
```

3. Run the script:

```bash
jupyter notebook feature_scaling.ipynb
```

---

## 📌 Key Observations

* **Unscaled Data:** Features with large ranges dominate, slowing convergence.
* **Min-Max Scaling:** Normalizes into \[0,1], balances features effectively.
* **Mean Normalization:** Similar to Min-Max but recenters data around 0.
* **Z-Score Standardization:** Centers at mean 0, std 1 — stable optimization, robust to outliers.

---

## ✍️ Author

Developed by **[Igwe Ugochukwu Edwin](https://github.com/Igwe-Ugo)** as part of my journey to master **Machine Learning fundamentals by building concepts from scratch**.

---
