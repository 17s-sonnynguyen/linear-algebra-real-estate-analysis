# Linear Algebra Real Estate Analysis

This project demonstrates how **linear algebra** can be used to model and understand real-world data using a real estate dataset.

Instead of relying on high-level machine learning libraries, the model is built from first principles using **NumPy**, highlighting the mathematical structure behind predictive modeling.

---

## Objective

The goal of this project is to explore how core linear algebra concepts such as:

- vectors
- matrices
- dot products
- linear combinations
- matrix inversion

can be applied to model the relationship between real estate features and house prices.

---

## Core Idea

We represent the dataset in matrix form:

- Feature matrix: **X ∈ ℝ^(n × d)**
- Target vector: **y ∈ ℝ^n**

Predictions are modeled as:

**ŷ = Xw**

where **w** is the weight vector.

---

## Methodology

### 1. Data Representation
- Converted tabular data into NumPy arrays
- Represented features as a matrix and target as a vector

### 2. Feature Analysis
- Interpreted features as vectors in ℝⁿ
- Computed norms and cosine similarity to understand relationships

### 3. Linear Modeling
- Built predictions using matrix multiplication
- Interpreted predictions as linear combinations of features

### 4. Solving the Model
Used the normal equation:

**w = (XᵀX)⁻¹Xᵀy**

to compute the optimal weights.

### 5. Model Evaluation
- Computed the error vector: **e = y - ŷ**
- Evaluated performance using:
  - RMSE
  - cosine similarity
- Interpreted results geometrically

---

## Results

- **RMSE ≈ 8.78**
- **Cosine similarity ≈ 0.976**

These results indicate that the model captures the overall structure of the data well.

---

## Key Insights

- Older houses tend to have lower prices
- Properties farther from MRT stations are less valuable
- More nearby stores increase property value
- Geographic location plays a major role in price prediction

---

## Mathematical Perspective

This project highlights that:

- Predictions are **linear combinations of feature vectors**
- The solution is obtained through **matrix operations**
- The predicted vector is the **projection of y onto the column space of X**
- The error represents a **distance in vector space**

---

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib

---

## Project Files

- `Real estate.csv`
- `notebook.ipynb`
- `README.md`

---

## Why This Project Matters

This project shows that:

- Linear algebra is a foundation of data science
- Models can be built without black-box libraries
- Mathematical understanding leads to deeper insight

---

## Final Thought

Data science is not just about tools or libraries.

It is about understanding structure.

And **linear algebra is the language that reveals that structure**.