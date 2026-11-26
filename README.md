# Iris Flower Classification 🌸

## Overview

This project focuses on predicting the species of Iris flowers using machine learning classification algorithms. It was completed as **Task 2 of the BharatIntern Internship Program**.

The project uses the Iris dataset, which contains flower measurements such as sepal length, sepal width, petal length, and petal width to classify flowers into three species: Setosa, Versicolor, and Virginica.

Multiple machine learning algorithms are implemented and evaluated to compare their classification performance.

## Dataset

The Iris dataset contains 150 observations with the following features:

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |
| Species | Target flower category |

**Target Classes:**
- Iris Setosa
- Iris Versicolor
- Iris Virginica

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle
- Jupyter Notebook

## Project Workflow

### 1. Data Loading
- Imported the Iris dataset using Pandas.
- Loaded the dataset from `iris.csv`.

### 2. Exploratory Data Analysis (EDA)
- Examined dataset structure and statistical summaries.
- Checked for missing values.
- Analyzed flower measurements.
- Created visualizations to understand feature relationships.
- Generated a correlation heatmap.

### 3. Data Preparation
- Separated input features and target labels.
- Split the dataset into training and testing sets using a 70:30 ratio.

### 4. Model Building

Implemented and evaluated three machine learning classification algorithms:

- **Logistic Regression:** Used for predicting flower species based on input measurements.
- **K-Nearest Neighbors (KNN):** Classified flowers based on the nearest data points.
- **Decision Tree Classifier:** Used a tree-based approach to classify flower species.

### 5. Model Evaluation

Evaluated the models using classification accuracy on the test dataset.

## Model Performance

The following accuracy scores were obtained in the notebook:

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 91.11% |
| K-Nearest Neighbors | 97.78% |
| Decision Tree | 95.56% |

**Best Performing Model:** K-Nearest Neighbors (KNN), with an accuracy of 97.78%.

*Note: These are the recorded results from the notebook. Accuracy may vary when the train-test split is performed again.*

## Model Saving and Prediction

The trained model is saved using Python's Pickle library.

The project also demonstrates:
- Saving the trained model as `saved_model.sav`.
- Loading the saved model for future predictions.
- Predicting flower species using new measurements.

Example prediction input:

```python
load_model.predict([[6.0, 2.2, 4.0, 1.0]])
```

Example output:

```text
versicolor
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/AlviyaZaheer/Iris-Classification.git
```

**2. Navigate to the project directory**

```bash
cd Iris-Classification
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**4. Run the Jupyter Notebook**

```bash
jupyter notebook
```

Open `IRIS CLASSIFICATION.ipynb` and execute the notebook cells.

Ensure that `iris.csv` is available in the project directory before running the notebook.

## Repository Structure


Iris-Classification/
│
├── IRIS CLASSIFICATION.ipynb   # Machine learning implementation
├── README.md                   # Project documentation
├── index.html                  # Web interface for predictions
└── iris.csv                    # Iris dataset

```

*The structure above represents the project files used or generated during execution; include only files actually present in your repository.*

## Learning Outcomes

- Understanding supervised machine learning.
- Performing exploratory data analysis.
- Working with Pandas, NumPy and Scikit-learn.
- Implementing classification algorithms.
- Comparing machine learning models using accuracy.
- Saving and loading trained machine learning models.
- Making predictions using new input data.

## Conclusion

The Iris Classification project demonstrates the application of supervised machine learning algorithms to classify flower species based on their physical measurements.

By implementing and comparing Logistic Regression, K-Nearest Neighbors, and Decision Tree classifiers, the project provides practical experience in data analysis, model training, evaluation, and prediction.

---

**Project:** BharatIntern – Task 2  
**Domain:** Machine Learning  
**Language:** Python  
**Author:** [Alviya Zaheer](https://github.com/AlviyaZaheer)

**GitHub Repository:** [Iris Classification](https://github.com/AlviyaZaheer/Iris-Classification)
