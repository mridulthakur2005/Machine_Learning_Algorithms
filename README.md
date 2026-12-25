# 🤖 Machine Learning Algorithms – Python Projects

Welcome to my **Machine Learning Algorithms Repository**! This repository contains practical Machine Learning projects developed using Python and Scikit-learn.

The main objective of this repository is to learn, implement, and understand different Machine Learning algorithms through practical projects and real-world examples.

## 👨‍💻 About This Repository

This repository includes Machine Learning projects covering:

- Supervised Learning
- Regression Algorithms
- Model Training and Testing
- Model Evaluation
- Data Prediction
- Data Visualization

## 🛠️ Technologies & Libraries

**Programming Language**
- Python

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

**Development Tools**
- Google Colab
- Jupyter Notebook
- GitHub

---

# 📂 Machine Learning Projects

## 1. 📊 Advertising Budget and Sales Prediction

<badge>Multiple Linear Regression</badge>

**Notebook:** `Advertising_BudgetLinearRegression.ipynb`

### Project Overview

This project uses Multiple Linear Regression to predict product sales based on advertising budgets spent on three different platforms: TV, Radio, and Newspaper.

### Dataset Features

| Feature | Description |
|---|---|
| TV | TV advertising budget |
| Radio | Radio advertising budget |
| Newspaper | Newspaper advertising budget |
| Sales | Target variable |

**Dataset Size:** 30 Records, 4 Columns.

### Project Workflow

1. Import required libraries.
2. Load the advertising dataset.
3. Select independent and dependent variables.
4. Split data into training and testing sets.
5. Train the Linear Regression model.
6. Make sales predictions.
7. Evaluate model performance.
8. Predict sales using new data.
9. Visualize actual vs predicted sales.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| RMSE | 0.6386 |
| R² Score | 0.9939 |
| Accuracy (R² interpretation) | 99.39% |

### Sample Prediction

**Input:**
- TV: 200
- Radio: 50
- Newspaper: 40

**Predicted Sales:** 21.66

---

## 2. 🏠 House Price Prediction System

<badge>Multiple Linear Regression</badge>

**Notebook:** `I_O_HousePricePrediction.ipynb`

### Project Overview

This project uses Multiple Linear Regression to predict house prices based on important property features.

The model takes three inputs from the user:

- House Size
- Number of Bedrooms
- Number of Bathrooms

Based on these inputs, the trained Machine Learning model predicts the estimated house price.

### Dataset Information

**Dataset Name:** `house_price.csv`

| Column | Description |
|---|---|
| Size | House size |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Price | House price (Target Variable) |

### Project Workflow

1. Import required Python libraries.
2. Load the house price dataset using Pandas.
3. Select features and target variables.
4. Split the dataset into training and testing sets (80:20).
5. Train the Multiple Linear Regression model.
6. Evaluate the model using R² Score and RMSE.
7. Take house details as input from the user.
8. Predict the house price using the trained model.

### User Input Example

```text
Enter House Size: 1500
Enter Number of Bedrooms: 3
Enter Number of Bathrooms: 2
```

### Prediction Output

```text
Predicted House Price: ₹ [Model Prediction]
```

*Note: The actual predicted price depends on the dataset and trained model. Model evaluation results will be added after running the notebook.*

### Model Evaluation

The project uses:

- **R² Score:** Measures how well the model explains variations in house prices.
- **RMSE:** Measures the average magnitude of prediction errors.

---

## 📁 Repository Structure

```text
Machine_Learning_Algorithms/
│
├── Advertising_BudgetLinearRegression.ipynb
│
├── I_O_HousePricePrediction.ipynb
│
├── advertising_sales.csv
│
├── house_price.csv
│
└── README.md
```

*Make sure both CSV datasets are uploaded to the repository if you want others to run the notebooks directly.*

## ⚙️ How to Run Projects

### Step 1: Clone Repository

```bash
git clone https://github.com/mridulthakur2005/Machine_Learning_Algorithms.git
```

### Step 2: Open Project Folder

```bash
cd Machine_Learning_Algorithms
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Step 4: Run Notebooks

Open the required `.ipynb` notebook using Google Colab or Jupyter Notebook.

Make sure the corresponding CSV dataset is available before executing the notebook.

## 🧠 Key Learning Outcomes

Through these projects, I have learned:

- Data loading and preprocessing using Pandas.
- Feature selection and target selection.
- Training and testing machine learning models.
- Implementing Multiple Linear Regression.
- Evaluating models using RMSE and R² Score.
- Making predictions using new user inputs.
- Visualizing machine learning results.

## 🚀 Future Goals

- Implement more Machine Learning algorithms.
- Explore Classification and Clustering.
- Work with real-world datasets.
- Build interactive Machine Learning applications.
- Develop AI and ML-based projects.

## 👨‍💻 About Me

**Mridul Thakur**

Aspiring AI & ML Engineer | Python Developer | Data Analytics Enthusiast

I am passionate about Python programming, Machine Learning, Artificial Intelligence, and Data Analytics. I enjoy learning new technologies and building practical projects to improve my technical skills.

**GitHub:** https://github.com/mridulthakur2005

---

⭐ If you find my projects useful, don't forget to give this repository a star!

**Thank You for Visiting My Repository!**
