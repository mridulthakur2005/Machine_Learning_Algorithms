# 📊 Advertising Budget and Sales Prediction Using Linear Regression

## 📌 Project Overview

This project uses **Multiple Linear Regression**, a supervised machine learning algorithm, to predict product sales based on advertising budgets spent on three different platforms: TV, Radio, and Newspaper.

The model learns the relationship between advertising expenditure and sales using historical data and predicts sales for new advertising budgets.

## 🎯 Project Objective

- Understand the relationship between advertising budgets and sales.
- Build a Multiple Linear Regression model.
- Predict sales using TV, Radio, and Newspaper advertising budgets.
- Evaluate model performance using RMSE and R² Score.
- Visualize actual vs predicted sales.

## 🛠️ Technologies Used

- Python
- Google Colab
- Machine Learning
- Multiple Linear Regression

## 📚 Libraries Used

| Library | Purpose |
|---|---|
| Pandas | Data loading and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Model training and evaluation |

## 📂 Dataset Information

**Dataset Name:** `advertising_sales.csv`

The dataset contains **30 records and 4 columns**.

| Column | Description |
|---|---|
| TV | TV advertising budget |
| Radio | Radio advertising budget |
| Newspaper | Newspaper advertising budget |
| Sales | Product sales (Target Variable) |

- Total Records: 30
- Total Columns: 4
- Missing Values: 0

## ⚙️ Project Workflow

### Step 1: Import Libraries
Imported Pandas, NumPy, Matplotlib, and Scikit-learn libraries.

### Step 2: Load Dataset
Loaded the advertising dataset using Pandas.

### Step 3: Define Features and Target
- Independent Variables (X): TV, Radio, Newspaper
- Dependent Variable (y): Sales

### Step 4: Split the Dataset
Used `train_test_split()` to divide the dataset:
- Training Data: 80%
- Testing Data: 20%
- Random State: 0

### Step 5: Train the Model
Created and trained the Multiple Linear Regression model using `LinearRegression()`.

### Step 6: Make Predictions
Used the trained model to predict sales on the testing dataset.

### Step 7: Model Evaluation
Evaluated model performance using:
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

### Step 8: Predict New Sales
Provided new advertising budgets to predict sales.

### Step 9: Data Visualization
Created an Actual vs Predicted Sales scatter plot using Matplotlib.

## 📈 Model Performance

The model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| RMSE | 0.6386 |
| R² Score | 0.9939 |
| R² Score (%) | 99.39% |

**Model Interpretation:**

- RMSE of 0.6386 indicates a relatively low prediction error.
- R² Score of 99.39% indicates that the model explains approximately 99.39% of the variation in the test-set sales values.

*Note: Results are based on the current dataset and train-test split.*

## 🔮 Sample Prediction

**Input Advertising Budget:**

| Advertising Platform | Budget |
|---|---:|
| TV | 200 |
| Radio | 50 |
| Newspaper | 40 |

**Predicted Sales: 21.66**

## 📊 Visualization

The project includes an Actual vs Predicted Sales graph.

The visualization compares actual sales values with predicted sales values to understand model performance.

## 💻 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/mridulthakur2005/Machine_Learning_Algorithms.git
```

### 2. Open Project Folder

```bash
cd Machine_Learning_Algorithms
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### 4. Add Dataset

Make sure `advertising_sales.csv` is available in the project folder.

### 5. Run the Notebook

Open `Advertising_BudgetLinearRegression.ipynb` in Jupyter Notebook or Google Colab and execute all cells.

## 📁 Project Structure

```text
Machine_Learning_Algorithms/
│
├── Advertising_BudgetLinearRegression.ipynb
├── advertising_sales.csv
└── README.md
```

## 🧠 Machine Learning Algorithm

**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm used to predict a dependent variable using two or more independent variables.

In this project, the algorithm predicts product sales based on TV, Radio, and Newspaper advertising budgets.

## 🚀 Future Improvements

- Use a larger dataset.
- Add user input functionality for sales prediction.
- Compare different regression algorithms.
- Develop an interactive sales prediction dashboard.

## 👨‍💻 Author

**Mridul Thakur**

Aspiring AI & ML Engineer | Python Developer | Data Analytics Enthusiast

GitHub: https://github.com/mridulthakur2005

---

⭐ If you find this project useful, consider giving this repository a star!

**Thank You for Visiting My Repository!**
