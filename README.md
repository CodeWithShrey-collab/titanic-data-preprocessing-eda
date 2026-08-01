# Titanic Data Preprocessing and Exploratory Data Analysis

This repository contains **Machine Learning Laboratory 1 and Laboratory 2** work performed on the Titanic dataset.

The project demonstrates the initial stages of a machine learning workflow, including data inspection, preprocessing, exploratory data analysis, feature scaling, and train-test splitting.

> This notebook prepares the dataset for machine learning. It does not train or evaluate a prediction model yet.

## Objectives

- Load and inspect the Titanic dataset
- Understand the dataset's shape, columns, data types, and statistics
- Identify and handle missing values
- Remove unnecessary columns
- Check for duplicate records
- Detect and remove outliers using the IQR method
- Encode categorical variables
- Perform univariate, bivariate, and multivariate analysis
- Visualize relationships using Matplotlib and Seaborn
- Scale numerical features using `StandardScaler`
- Divide the data into training and testing sets

## Lab 1: Data Preprocessing

Lab 1 includes:

- Displaying the first and last records
- Checking dataset shape and column names
- Viewing dataset information and descriptive statistics
- Finding missing values
- Filling missing `Age` values using the median
- Filling missing `Embarked` values using the mode
- Removing the `Cabin` column
- Checking duplicate rows
- Detecting outliers using box plots
- Removing `Age` and `Fare` outliers using the IQR method
- Encoding the `Sex` and `Embarked` columns

## Lab 2: Exploratory Data Analysis and Feature Preparation

Lab 2 includes:

- Age distribution analysis
- Gender count analysis
- Embarkation distribution analysis
- Gender versus survival analysis
- Age versus fare analysis
- Correlation heatmap for numerical features
- Separation of features and target variable
- Removal of non-predictive identifier and text columns
- Standard scaling of `Age` and `Fare`
- Train-test split using an 80:20 ratio

## Repository Structure

```text
titanic-data-preprocessing-eda/
├── Titanic_Data_Preprocessing_and_EDA.ipynb
├── titanic.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Recommended File Renaming

Before pushing the project to GitHub, use clear filenames:

```text
ML.ipynb          → Titanic_Data_Preprocessing_and_EDA.ipynb
titanic (1).csv   → titanic.csv
```

After renaming the CSV file, update the dataset-loading line in the notebook:

```python
df = pd.read_csv("../data/Titanic-Dataset.csv")
```

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Installation

Clone the repository:

```bash
git clone https://github.com/CodeWithShrey-collab/titanic-data-preprocessing-eda.git
cd titanic-data-preprocessing-eda
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Titanic_Data_Preprocessing_and_EDA.ipynb` and run all cells in sequence.

## Dataset

The project uses the Titanic passenger dataset. The CSV file must be placed in the repository root as:

```text
titanic.csv
```

The dataset contains passenger information such as age, gender, passenger class, fare, embarkation point, and survival status.

## Important Notes

- Run the notebook from the first cell to the last cell because Lab 2 uses the processed DataFrame produced in Lab 1.
- Before committing, restart the kernel and run all cells to confirm that the notebook executes without errors.
- Save the notebook with its visualizations and outputs so they are visible directly on GitHub.

## Future Improvements

- Train classification models such as Logistic Regression and Decision Tree
- Evaluate models using accuracy, precision, recall, F1-score, and a confusion matrix
- Compare the performance of multiple classification algorithms
- Create a reusable preprocessing pipeline

## Author

**Shreyank Nipane**  
B.Tech Computer Science and Engineering — Artificial Intelligence and Machine Learning
