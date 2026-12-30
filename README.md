
# 🏠 Tehran House Price Prediction

A Machine Learning project focused on predicting residential property prices in Tehran, Iran, using Python and supervised learning techniques.

This project explores real-world housing data, performs data cleaning and feature engineering, and builds a Random Forest Regression model to estimate property prices based on housing characteristics.

## 🎯 Problem

Estimating house prices is a challenging task because property values depend on several factors, including:

- Property area
- Number of rooms
- Neighborhood and location
- Parking availability
- Warehouse availability
- Elevator availability

The goal of this project is to develop a regression model that learns relationships between these features and residential property prices in Tehran.

## 📊 Dataset

The project uses a Tehran house price dataset stored in:

`tehran_houses.csv`

### Dataset Overview

| Property | Value |
|---|---|
| Initial number of records | 3,479 |
| Number of features | 8 |
| Records after cleaning | 3,450 |
| Problem type | Regression |
| Target variable | Price |

### Dataset Features

| Feature | Description |
|---|---|
| `Area` | Property area in square meters |
| `Room` | Number of rooms |
| `Parking` | Parking availability |
| `Warehouse` | Warehouse availability |
| `Elevator` | Elevator availability |
| `Address` | Neighborhood or property location |
| `Price` | Property price in Iranian Rials |
| `Price(USD)` | Property price in USD |

The target variable is `Price`.

`Price(USD)` is excluded from the model features.

## 🛠️ Project Workflow

The project follows a typical Machine Learning workflow.

### 1. Data Loading and Exploration

- Load the dataset using Pandas.
- Inspect the first rows and dataset dimensions.
- Explore statistical summaries.
- Examine data types and missing values.

### 2. Data Cleaning

The following preprocessing steps are performed:

- Convert `Area` into a numeric column.
- Remove rows with missing or invalid area values.
- Remove rows with missing or empty neighborhood information.
- Remove properties with an area of 2,000 square meters or more.
- Remove rows with missing area or price values.
- Remove records with non-positive prices.

After cleaning, the dataset contains 3,450 records.

### 3. Exploratory Data Analysis (EDA)

Explore housing characteristics and their relationships with property prices through statistical analysis and data visualization.

### 4. Feature Engineering

Two additional transformations are performed:

- **Neighborhood Price Representation:** Calculate the average price per square meter for each neighborhood and use it as a numerical representation of location.
- **Total Amenities:** Create a new feature by adding the availability indicators for parking, warehouse, and elevator.

The resulting `Total_Amenities` feature represents the number of available amenities.

### 5. Feature Selection

The target variable is:

- `Price`

The input features include:

- `Area`
- `Room`
- `Parking`
- `Warehouse`
- `Elevator`
- `Address`
- `Total_Amenities`

### 6. Train-Test Split

The dataset is divided into training and testing sets using:

- Test size: 20%
- Random state: 42

### 7. Feature Scaling

`StandardScaler` is applied to:

- `Area`
- `Address`

The scaler is fitted on the training data and then applied to the test data.

### 8. Model Training

A Random Forest Regressor is trained using the prepared training dataset.

### 9. Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- R² Score

## 🤖 Models

### Random Forest Regressor

The project uses `RandomForestRegressor` from Scikit-learn.

Random Forest is an ensemble learning algorithm that combines multiple decision trees to produce a prediction.

For regression tasks, predictions from individual trees are aggregated to estimate the target value.

**Model configuration:**

| Parameter | Value |
|---|---|
| Model | RandomForestRegressor |
| Random State | 42 |
| Number of Estimators | 100 (Scikit-learn default) |

The model is trained to estimate house prices using the selected property features.

## 🏆 Results

The model was evaluated on the test dataset.

### Evaluation Metrics

| Metric | Result |
|---|---:|
| Model | Random Forest Regressor |
| MAE | Approximately 1.26 billion IRR |
| R² Score | Approximately 0.84 |

### Understanding the Results

- **MAE:** Represents the average absolute difference between actual and predicted house prices.
- **R² Score:** Measures how much of the variation in the target variable is explained by the model.

The recorded R² score indicates that the model explains approximately 84% of the variance in the test targets under the current evaluation setup.

**Important:** These results should be interpreted cautiously because the neighborhood-based price feature is calculated before the train-test split. This creates a potential data leakage issue and may make the reported evaluation overly optimistic.

## 💡 Key Takeaways

Through this project, I practiced:

- Loading and exploring real-world datasets.
- Performing data cleaning and preprocessing.
- Identifying and handling missing values.
- Working with numerical and categorical data.
- Creating new features through feature engineering.
- Understanding supervised learning and regression.
- Training a Random Forest model.
- Applying feature scaling with StandardScaler.
- Splitting data into training and testing sets.
- Evaluating regression models using MAE and R².
- Recognizing potential data leakage during model development.

## ⚠️ Limitations

The current implementation has several limitations:

- **Potential Data Leakage:** Neighborhood average price per square meter is calculated using the full dataset before splitting into training and testing sets.
- **Limited Model Comparison:** Only one regression algorithm is evaluated.
- **No Cross-Validation:** Model performance is evaluated using a single train-test split.
- **Limited Hyperparameter Tuning:** The Random Forest model uses default hyperparameters apart from `random_state`.
- **Feature Representation:** Neighborhood information is converted into a target-derived numerical feature, which requires a leakage-safe implementation.
- **Dataset Limitations:** The model is based on a particular housing dataset and may not generalize to other cities or future market conditions.

The reported evaluation metrics should not be considered a reliable estimate of real-world performance until the data leakage issue is addressed.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git
- GitHub

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/house-price-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd house-price-prediction
```

### 3. Install Dependencies

Install the required libraries:

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Project Notebook

Open `house_price_prediction.ipynb` and execute the notebook cells sequentially.

Make sure the dataset file `tehran_houses.csv` is in the same directory as the notebook.

## 📖 What I Learned

This project helped me develop a better understanding of the end-to-end Machine Learning workflow.

Key learning outcomes include:

- Understanding how to work with real-world housing datasets.
- Performing exploratory data analysis.
- Cleaning and preparing data for regression tasks.
- Creating meaningful features from existing variables.
- Understanding Random Forest Regression.
- Applying Scikit-learn preprocessing techniques.
- Evaluating regression models.
- Understanding why data leakage can lead to misleading evaluation results.

## 🚀 Future Improvements

Potential improvements for future versions include:

- Fixing data leakage by calculating neighborhood statistics using training data only.
- Building a proper Scikit-learn preprocessing pipeline.
- Comparing multiple regression algorithms, such as:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
  - Gradient Boosting Regressor
  - XGBoost
- Applying cross-validation.
- Performing hyperparameter tuning with GridSearchCV or RandomizedSearchCV.
- Analyzing feature importance.
- Improving neighborhood representation.
- Adding more relevant housing features.
- Developing an interactive web application for house price prediction.

## 📁 Project Structure

```text
house-price-prediction/
│
├── house_price_prediction.ipynb   # Data analysis, preprocessing,
│                                  # feature engineering, model training
│                                  # and evaluation
├── tehran_houses.csv              # Tehran housing dataset
├── requirements.txt               # Python dependencies
├── .gitignore
└── README.md                      # Project documentation
```

## ▶️ How to Run

1. Clone the repository.
2. Install the required libraries with `pip install -r requirements.txt`.
3. Make sure `tehran_houses.csv` is in the project directory.
4. Launch Jupyter Notebook.
5. Open `house_price_prediction.ipynb`.
6. Run the notebook cells sequentially.

## 👩‍💻 Author

**Pardis Aghamohammadrafi**
