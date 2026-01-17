# Predictive Maintenance Dashboard

## Overview
An interactive web application for predictive maintenance of industrial machinery. Built with Streamlit and machine learning models to predict equipment failures and maintenance needs.

## Features
- **Dashboard Home:** Welcome page with application overview
- **Historical Data:** View machinery sensor readings and operational hours
- **Input Data:** Submit sensor readings manually or generate random test values
- **Prediction Results:** Get predictions for:
  - Remaining Useful Life (RUL)
  - Maintenance status (Normal/Needs Maintenance)
  - Anomaly detection
- **Data Visualizations:** Interactive charts including histograms, scatter plots, and line charts

## Technology Stack
- **Streamlit** - Web application framework
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **scikit-learn** - Machine learning models

## Installation & Setup
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Run the application: `streamlit run app.py`
4. Open your browser to `http://localhost:8501`

## Usage
1. **Home:** Start here for an overview of the application
2. **Historical Data:** Browse existing machinery data
3. **Input Data:** Enter sensor readings or generate random test data
4. **Results:** View maintenance predictions and recommendations
5. **Visualizations:** Explore data through interactive charts

## Machine Learning Models
- **Random Forest Regressor:** Predicts remaining useful life (RUL)
- **Random Forest Classifier:** Determines maintenance needs
- **K-Means Clustering:** Detects anomalies in sensor readings

## Data Features
The system analyzes four key parameters:
- Sensor 1 readings
- Sensor 2 readings  
- Sensor 3 readings
- Operational hours







