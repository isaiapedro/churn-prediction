# Churn Predictor and Dashboard
### (Random Forest Classifier for unbalanced discrete data)

The code is a Python script that is part of a larger project, a machine learning model for predicting churn based on customer data. Here's a breakdown of the different sections and their purposes:

## Contents

- [How to run](#how-to-run)
- [Architecture](#architecture)
- [Sugestions](#sugestions)
- [Conclusion](#conclusion)
  
## How to Run

<br>

**To run the ML notebook:**
With Docker installed and running, build the Docker image with the following command

<br>

```
docker build -t churn-app .
```

<br>

And run it

<br>

```
docker run -p 8501 churn-app
```

## Architecture

**Data Preprocessing**

* The `preprocess.py` file contains functions for preprocessing the data:
	+ `fillType(df)`: fills missing values in the dataset
	+ `resampleData(df)`: resamples the data to balance the number of churned and non-churned customers
	+ `prepareData(df)`: scales the features using Min-Max Scaler and returns the preprocessed data

**Scalering**

* The `scaler.pkl` file contains a saved instance of the Min-Max Scaler, which is used to scale the features in the dataset.

**Model Training and Prediction**

* The main script (not shown) likely uses the preprocessed data to train a machine learning model for predicting churn.
* The prediction logic is not shown, but it's likely that the trained model is used to make predictions on new, unseen data.

**Notes**

* The code appears to be using a technique called "oversampling" to balance the number of churned and non-churned customers. This can help improve the accuracy of the model by reducing class imbalance.
* The `resampleData` function uses the `resample` function from scikit-learn to resample the data. This is done to ensure that the number of churned and non-churned customers is roughly balanced in the dataset.
* The `prepareData` function scales the features using Min-Max Scaler, which is a common technique for feature scaling.

## Sugestions

* Add more comments and docstrings to explain the purpose of each section and function.
* Consider using more robust techniques for handling missing values and class imbalance, such as imputation or oversampling with SMOTE.
* The use of Min-Max Scaler for feature scaling is a common technique, but you may want to consider other scaling methods, such as StandardScaler or RobustScaler, depending on the nature of your data.

## Conclusion

Thanks for reading up until here. I had a ton of fun doing this notebook and got a lot of useful insights on Unbalanced data and how to work with Streamlit applications.

If you want to see more projects, go to my github page. Feel free to reach me on [LinkedIn](https://www.linkedin.com/in/isaiapedro/) or my [Webpage](https://github.com/isaiapedro/Portfolio-Website).

Bye! 👋


