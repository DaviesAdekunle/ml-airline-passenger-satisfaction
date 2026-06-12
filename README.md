# Airline Passenger Satisfaction Machine Learning Project

## Overview
This project uses machine learning to predict airline passenger satisfaction from passenger survey data. The dataset includes travel details, customer type, flight class, service ratings, delay information, and a satisfaction label.

## Academic Context
This project was completed as part of my MSc Computer Science (Artificial Intelligence) studies at the University of Kent.

## Aim
The aim of this project was to build and evaluate machine learning models that can predict whether a passenger is satisfied or neutral/dissatisfied based on survey and travel-related features.

## Dataset
The dataset is stored in:

```text
data/dataset.csv
```

It includes passenger survey information such as:

- Gender
- Customer type
- Type of travel
- Class
- Flight distance
- Service ratings
- Departure and arrival delay
- Satisfaction

## Tools Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## What I Did
- Loaded and explored the dataset.
- Checked the dataset shape, columns, missing values, and target classes.
- Removed the `id` column because it was not useful for prediction.
- Filled missing values in `Arrival Delay in Minutes` using the median.
- Encoded categorical columns so they could be used by machine learning models.
- Analysed feature relationships and correlations.
- Split the data into training and testing sets.
- Scaled the data for Logistic Regression.
- Trained and evaluated Logistic Regression and Random Forest models.
- Compared model performance using classification metrics.
- Used feature importance to identify the strongest predictors of satisfaction.

## Models Used
- Logistic Regression
- Random Forest Classifier

## Key Findings
The Random Forest model performed better than Logistic Regression. This suggests that passenger satisfaction is affected by non-linear relationships between service quality, travel experience, and passenger characteristics.

Important features included:

- Online boarding
- Inflight entertainment
- Seat comfort
- On-board service
- Class of travel

## How to Run
1. Clone this repository:

```bash
git clone https://github.com/DaviesAdekunle/ml-airline-passenger-satisfaction.git
```

2. Move into the project folder:

```bash
cd ml-airline-passenger-satisfaction
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook airline_passenger_satisfaction_ml.ipynb
```

5. Run the notebook from top to bottom.

## Project Structure
```text
ml-airline-passenger-satisfaction/
│
├── README.md
├── requirements.txt
├── .gitignore
├── airline_passenger_satisfaction_ml.ipynb
└── data/
    └── dataset.csv
```

## What I Learned
This project helped me practise the full machine learning workflow, including data cleaning, missing value handling, categorical encoding, train-test splitting, feature scaling, model training, model evaluation, and feature importance analysis.

