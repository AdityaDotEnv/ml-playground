# ML Playground

ML Playground is an experimental repository created to study basic machine learning concepts, algorithms and the general workflow of performing data analysis.

---

# Setup

**Step 1: Clone this repository**
```bash
git clone github.com/AdityaDotEnv/ml_playground.git
```

**Step 2: Install a Python virtual environment (v 3.11)**
```bash
python -m venv venv
```

**Step 3: Activate the virtual environment**
```bash
.venv\Scripts\activate
```

**Step 4: Explore the repository, or alternatively, look at the outputs and findings already present in the notebooks!!**

---

# Datasets

## 1. Iris Classification Dataset

The Iris dataset is a classic supervised learning dataset containing 150 flower samples across three species: `Setosa`, `Versicolor`, and `Virginica`. Each sample consists of four numerical features describing sepal and petal dimensions.

### Workflow

- Dataset exploration and EDA
- Feature selection
- Target encoding
- Train-test split
- Logistic Regression baseline
 -Model evaluation

### Key Observations

- Setosa is linearly separable from the other two species.
- Versicolor and Virginica exhibit partial overlap.
- Petal measurements are significantly more informative than sepal measurements.
- Petal length and petal width show strong positive correlation.

### Concepts Covered

- Exploratory Data Analysis (EDA)
- Feature selection
- Label encoding
- Stratified train-test splitting
- Logistic Regression
- Confusion Matrix
- Classification Report
- Model evaluation and interpretation

### Key Takeaways
- EDA should always precede model selection.
- Simple baseline models are valuable before exploring more complex algorithms.
- Model performance should be evaluated using more than just accuracy.
- Data understanding is often more important than algorithm complexity.

---

More datasets and algorithms will be added as this repository grows, with each notebook documenting the complete thought process from data exploration to model evaluation.