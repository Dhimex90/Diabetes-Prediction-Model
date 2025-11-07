# Diabetes-Prediction-Model
Logistic regression model to predict diabetes
# Diabetes Prediction Model

This project builds a logistic regression model to predict the likelihood of a diabetes diagnosis based on various diagnostic parameters and medical indicators. The dataset used for this project is available on [Kaggle](https://www.kaggle.com/datasets/akshaydattatraykhare/diabetes-dataset/data).

## Project Overview

The goal of this project is to create a prediction model using logistic regression, a type of generalized regression model, to estimate the likelihood that a person would receive a diabetes diagnosis. The dataset consists of various features like glucose levels, age, BMI, and more, and the binary outcome is whether the patient is diagnosed with diabetes.

### Steps Involved:

1. Data Preprocessing
2. Model Building
3. Evaluation of the Model
4. Visualization of the Results

## Files

- `data/diabetes.csv`: The raw dataset containing the features and target variable.
- `R/data_preprocessing.R`: Contains scripts for cleaning and preparing the dataset.
- `R/logistic_regression_model.R`: Contains the code to build and evaluate the logistic regression model.
- `plots/`: Folder for storing visualizations generated during analysis.
- `analysis/`: Markdown files containing detailed analysis of results.

## How to Run

1. Clone this repository:
    ```bash
    git clone https://github.com/yourusername/Diabetes-Prediction-Model.git
    ```

2. Install the required libraries (R):
    ```R
    install.packages(c("ggplot2", "caret", "car"))
    ```

3. Run the preprocessing and modeling script:
    ```R
    source("R/data_preprocessing.R")
    source("R/logistic_regression_model.R")
    ```

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
