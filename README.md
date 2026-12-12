# 🌸 Iris Flower Classification using Machine Learning

## 📌 Project Overview

This project implements a Machine Learning classification model using the Iris Flower Dataset. It uses the **Random Forest Classifier** algorithm to predict the species of an Iris flower based on its sepal and petal measurements.

The model is trained using a training dataset and tested on a separate testing dataset to predict flower species.

## 🎯 Objective

The main objective of this project is to build a Machine Learning model that can accurately classify Iris flowers into three species:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## 📊 Dataset Information

The dataset contains four numerical input features and one target column.

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |
| Class | Target flower species |

### Dataset Files
- `iris_train.xlsx` – Training dataset (116 records).
- `iris_test.xlsx` – Testing dataset.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Random Forest Classifier

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the Iris training dataset using Pandas.
3. Separate input features (X) and target labels (Y).
4. Initialize the Random Forest Classifier.
5. Train the model using `model.fit()`.
6. Make predictions using `model.predict()`.
7. Load the testing dataset.
8. Generate predictions for the test data.

## 🤖 Machine Learning Algorithm

### Random Forest Classifier

Random Forest is a supervised Machine Learning algorithm that uses multiple decision trees to perform classification.

In this project, the algorithm learns patterns from flower measurements and predicts the corresponding Iris species.

## 💻 Sample Prediction

**Input:**

```python
prediction = model.predict([[5.4, 3, 4.5, 1.5]])
```

**Output:**

```python
['Iris-versicolor']
```

## 📂 Project Structure

```text
Iris-Flower-Classification-ML/
│
├── iris_database.ipynb
├── iris_train.xlsx
├── iris_test.xlsx
└── README.md
```

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone "https://github.com/dev072007/Machine-Learning-Iris-Classifier"
```

**Step 2: Navigate to the project directory**

```bash
cd Iris-Flower-Classification-ML
```

**Step 3: Install required libraries**

```bash
pip install pandas scikit-learn openpyxl jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `iris_database.ipynb` and run all cells.

## 📈 Future Improvements

- Evaluate model performance using accuracy score.
- Generate a confusion matrix.
- Compare Random Forest with other classification algorithms.
- Build an interactive web application for flower prediction.
- Improve model performance through hyperparameter tuning.

## 👨‍💻 Author

**Dev Kumar**

B.Tech – Computer Science and Engineering

Interested in Data Science, Machine Learning, and Data Analytics.

---

⭐ If you find this project useful, consider giving it a star!
