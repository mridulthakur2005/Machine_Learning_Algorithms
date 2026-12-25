# 📊 Sales Prediction Using Multiple Linear Regression

## 📌 Project Overview

This project uses **Multiple Linear Regression**, a supervised machine learning algorithm, to predict product sales based on advertising budgets spent on three different platforms:

- TV Advertising
- Radio Advertising
- Newspaper Advertising

The model learns the relationship between advertising expenditure and sales using historical data and predicts sales for new advertising budgets.

## 🎯 Project Objective

The main objective is to understand how advertising investments influence sales and build a machine learning model that can predict future sales based on advertising expenditure.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook / Google Colab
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

Dataset Name: `advertising_sales.csv`

The dataset contains **30 records and 4 columns**.

| Column | Description |
|---|---|
| TV | TV advertising budget |
| Radio | Radio advertising budget |
| Newspaper | Newspaper advertising budget |
| Sales | Product sales (Target Variable) |

**Dataset Overview:**
- Total Records: 30
- Total Columns: 4
- Missing Values: 0
- Data Type: Integer

## ⚙️ Project Workflow

### Step 1: Import Libraries
Imported Pandas, NumPy, Matplotlib and Scikit-learn libraries.

### Step 2: Load Dataset
Loaded the advertising dataset using Pandas.

### Step 3: Define Features and Target
- Independent Variables (X): TV, Radio, Newspaper
- Dependent Variable (y): Sales

### Step 4: Split the Dataset
Used `train_test_split()` to divide the dataset:

- Training Data: 80%
- Testing Data: 20%

### Step 5: Train the Model
Created and trained the Multiple Linear Regression model using `LinearRegression()`.

### Step 6: Make Predictions
Used the trained model to predict sales on the testing dataset.

### Step 7: Model Evaluation
Evaluated model performance using:

- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

### Step 8: Predict New Sales
Provided new advertising budgets:

- TV: 200
- Radio: 50
- Newspaper: 40

The model predicts sales based on these inputs.

### Step 9: Data Visualization
Created an Actual vs Predicted Sales scatter plot using Matplotlib to compare actual and predicted values.

## 📈 Model Performance

The model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| RMSE | 0.6386 |
| R² Score | 0.9939 |
| R² Score (%) | 99.39% |

**Model Interpretation:**

- The RMSE value of 0.6386 indicates a relatively low prediction error.
- The R² score of 0.9939 indicates that the model explains approximately 99.39% of the variation in the test-set sales values.

## 🔮 Sample Prediction

**Input:**

| Advertising Platform | Budget |
|---|---:|
| TV | 200 |
| Radio | 50 |
| Newspaper | 40 |

**Predicted Sales: 21.66**

## 📊 Visualization

The project includes an Actual vs Predicted Sales visualization.

The graph helps compare actual sales values with the sales values predicted by the machine learning model.

## 💻 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/mridulthakur2005/Sales-Prediction.git
```

### 2. Open the Project Folder

```bash
cd Sales-Prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### 4. Add Dataset

Place `advertising_sales.csv` in the project folder.

### 5. Run the Notebook

Open the `.ipynb` file in Jupyter Notebook or Google Colab and execute the cells.

## 📁 Project Structure

```text
Sales-Prediction/
│
├── advertising_sales.csv
├── Sales_Prediction.ipynb
└── README.md
```

## 🧠 Machine Learning Algorithm

**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm that predicts a dependent variable using two or more independent variables.

In this project, it learns how TV, Radio and Newspaper advertising budgets are related to product sales.

## 🚀 Future Improvements

- Use a larger dataset for better model validation.
- Add user input functionality for sales prediction.
- Compare different regression algorithms.
- Develop an interactive sales prediction dashboard.

## 👨‍💻 Author

**Mridul Thakur**

Aspiring AI & ML Engineer | Python Developer | Data Analytics Enthusiast

Interested in Machine Learning, Python Programming, Data Analysis and building real-world projects.

---

⭐ If you find this project useful, consider giving this repository a star!

**Thank You for Visiting My Repository!**
