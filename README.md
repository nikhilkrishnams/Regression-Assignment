# Regression-Assignment
# California Housing Regression Assignment

## Project Overview

This project is a regression analysis assignment using the California Housing dataset from the Scikit-learn library. The objective is to implement and compare different regression algorithms for predicting house prices.

## Dataset

The California Housing dataset is provided by the Scikit-learn library using the `fetch_california_housing()` function.

The dataset contains information about different housing features such as:

* Median Income (MedInc)
* House Age (HouseAge)
* Average Rooms (AveRooms)
* Average Bedrooms (AveBedrms)
* Population
* Average Occupancy (AveOccup)
* Latitude
* Longitude

The target variable is **Price**, which represents the median house value.

## Preprocessing

The following preprocessing steps were performed:

* Loaded the California Housing dataset.
* Converted the dataset into a Pandas DataFrame.
* Checked for missing values.
* Split the dataset into training and testing sets.
* Applied feature scaling using `StandardScaler`.

## Regression Algorithms Used

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

## Model Evaluation

The models were evaluated using the following performance metrics:

* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)
* R-squared Score (R²)

The results of all models were compared to identify the best-performing and worst-performing algorithms.

## Libraries Used

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

## How to Run the Project

1. Open the Jupyter Notebook (`Regression_Assignment.ipynb`).
2. Run all cells in order.
3. View the preprocessing steps, model training, evaluation metrics, and comparison results.

## Project Structure

```
Regression-Assignment/
│── Regression_Assignment.ipynb
│── README.md
```

## Conclusion

This project demonstrates the use of different regression algorithms on the California Housing dataset. After comparing the evaluation metrics, the best-performing model can be identified based on the lowest error values (MSE and MAE) and the highest R² score.
