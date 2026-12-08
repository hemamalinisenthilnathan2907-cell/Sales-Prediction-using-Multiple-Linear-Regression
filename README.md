# Sales-Prediction-using-Multiple-Linear-Regression
# Multiple Linear Regression – Sales Prediction

## Project Description
This project is based on Multiple Linear Regression, a supervised machine learning algorithm used to predict sales based on multiple independent variables.

In this project, the Sample Superstore dataset is used to predict Sales using Quantity, Discount, and Profit.

## Objective
The main objective of this project is to build a Multiple Linear Regression model to predict sales using more than one independent variable.

## Dataset
**Dataset Name:** Sample - Superstore.csv

The dataset contains sales-related information about products and orders.

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Independent and Dependent Variables

**Independent Variables (X):**
- Quantity
- Discount
- Profit

**Dependent Variable (Y):**
- Sales

## Project Workflow

1. Import the required Python libraries.
2. Load the Superstore CSV dataset.
3. Display the first five records using `head()`.
4. Check dataset information using `info()`.
5. Check the shape, columns, and data types.
6. Check for missing values.
7. Select independent and dependent variables.
8. Split the dataset into training and testing data.
9. Create a Multiple Linear Regression model.
10. Train the model using `fit()`.
11. Predict sales using `predict()`.
12. Compare actual and predicted sales.
13. Evaluate the model using MAE and R-squared.
14. Visualize actual and predicted sales using Matplotlib.

## Model Evaluation

The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.
- **R-squared (R²):** Measures how well the model explains the variation in sales.

## Sales Prediction

The trained model can predict sales for new input values using Quantity, Discount, and Profit.

## Visualization

A scatter plot is used to display actual sales, and a line plot is used to display predicted sales.

## Conclusion

This project demonstrates how Multiple Linear Regression can be used for sales prediction using multiple independent variables. The model helps understand the relationship between Quantity, Discount, Profit, and Sales.

## Author
Hemamalini S.

B.Sc. Computer Science with Artificial Intelligence
