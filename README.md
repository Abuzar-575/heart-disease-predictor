# Heart Disease Prediction System

A machine learning web app that predicts heart disease risk based on the CDC BRFSS 2015 dataset.

## Features
- Interactive web interface built with Streamlit
- 19 health and lifestyle input features
- Real-time risk prediction with probability scores
- Focused on 80%+ recall to minimize false negatives

## Dataset
- Source: CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015
- Total Samples: 253,680
- Class Balance: Undersampled 50-50

## Model
- Algorithm: Random Forest Classifier
- Trees: 200, Max Depth: 15
- Preprocessing: StandardScaler normalization
- Train-Test Split: 80-20 (Stratified)

## Tech Stack
- Python
- Scikit-learn
- Pandas, NumPy
- Streamlit

## How to Run
1. Install dependencies:
   pip install -r requirements.txt
2. Run the app:
   streamlit run app.py

## Course
Data Science / Machine Learning - FAST-NUCES Lahore
