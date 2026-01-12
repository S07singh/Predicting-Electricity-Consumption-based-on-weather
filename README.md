# Electricity Consumption Prediction Based on Weather

An end-to-end machine learning project that predicts daily electricity consumption using weather data. This project demonstrates the complete ML pipeline from data collection and preprocessing to model training, evaluation, and deployment.

![Python](https://img.shields.io/badge/python-3.10+-blue)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Regressor-red)
![Time Series](https://img.shields.io/badge/Time--Series-Forecasting-green)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter--Tuning-purple)
![License](https://img.shields.io/badge/License-Apache%202.0-blue)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project explores the relationship between weather conditions and electricity consumption patterns. By leveraging machine learning algorithms, it predicts daily electricity usage based on various weather parameters such as temperature, humidity, and other meteorological factors.

**Key Objectives:**
- Analyze the correlation between weather patterns and electricity consumption
- Build predictive models using classical machine learning algorithms
- Optimize model performance through hyperparameter tuning with Optuna
- Deploy a production-ready model for electricity demand forecasting

## ✨ Features

- **Comprehensive Data Pipeline**: End-to-end data processing from raw weather and electricity data
- **Exploratory Data Analysis**: In-depth analysis of weather patterns and consumption trends
- **Feature Engineering**: Creation of meaningful features from temporal and weather data
- **Multiple ML Models**: Implementation and comparison of various algorithms
- **Hyperparameter Optimization**: Advanced tuning using Optuna framework
- **Model Persistence**: Trained model saved for deployment and inference
- **Jupyter Notebooks**: Interactive notebooks for reproducibility and learning

## 📊 Dataset

The project uses two primary data sources:

1. **Weather Data**: Historical weather data from NOAA (National Oceanic and Atmospheric Administration)
   - Temperature, humidity, wind speed, precipitation, etc.
   - Station: USW00094728

2. **Electricity Consumption Data**: Time-series electricity usage data
   - Aggregated to daily consumption values
   - Merged with weather data for comprehensive analysis

## 📁 Project Structure

```
electricity consumption based on weather/
│
├── data/
│   ├── electricity/          # Raw electricity consumption data
│   ├── weather/             # Weather data from NOAA
│   └── merged_weather_electricity/  # Processed merged dataset
│
├── models/
│   └── electricity_consumption_model.pkl  # Trained model
│
├── NOAA_data.ipynb          # Weather data collection and processing
├── minute_to_daily.ipynb    # Electricity data aggregation
├── merged_data.ipynb        # Data merging and integration
├── electricity_consumption_prediction.ipynb  # Main ML pipeline
│
├── requirements.txt         # Project dependencies
├── README.md               # Project documentation
└── LICENSE                 # License file
```

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/4stack404/electricity-consumption-prediction.git
   cd electricity-consumption-prediction
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: env\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 💻 Usage

### Running the Notebooks

The project is organized in a sequential workflow:

1. **Data Collection** - `NOAA_data.ipynb`
   ```bash
   jupyter notebook NOAA_data.ipynb
   ```
   - Download and process NOAA weather data

2. **Data Aggregation** - `minute_to_daily.ipynb`
   ```bash
   jupyter notebook minute_to_daily.ipynb
   ```
   - Aggregate minute-level electricity data to daily consumption

3. **Data Merging** - `merged_data.ipynb`
   ```bash
   jupyter notebook merged_data.ipynb
   ```
   - Merge weather and electricity datasets

4. **Model Training & Prediction** - `electricity_consumption_prediction.ipynb`
   ```bash
   jupyter notebook electricity_consumption_prediction.ipynb
   ```
   - Exploratory Data Analysis (EDA)
   - Feature engineering
   - Model training and evaluation
   - Hyperparameter tuning with Optuna
   - Model persistence

### Making Predictions

```python
import pickle
import pandas as pd

# Load the trained model
with open('models/electricity_consumption_model.pkl', 'rb') as f:
    model = pickle.load(f)

# Prepare your input data
# new_data = pd.DataFrame({...})

# Make predictions
predictions = model.predict(new_data)
```

## 🔬 Methodology

### 1. Data Preprocessing
- Handling missing values
- Temporal feature extraction (day of week, month, season)
- Data normalization and scaling
- Train-test split

### 2. Feature Engineering
- Weather-based features (temperature, humidity, wind speed)
- Temporal features (time of year, day of week)
- Lagged features for time-series patterns
- Interaction features

### 3. Model Development
Classical machine learning algorithms evaluated:
- Linear Regression
- Random Forest Regressor
- XGBoost
- Gradient Boosting
- Other ensemble methods

### 4. Hyperparameter Tuning
- Optuna framework for automated optimization
- Cross-validation for robust evaluation
- Multiple evaluation metrics (RMSE, MAE, R²)

### 5. Model Evaluation
- Performance metrics comparison
- Residual analysis
- Feature importance analysis
- Cross-validation scores

## 📈 Results

> **Note**: Detailed results, visualizations, and model performance metrics can be found in the `electricity_consumption_prediction.ipynb` notebook.

Key findings:
- Strong correlation between temperature and electricity consumption
- Seasonal patterns significantly impact energy demand
- The optimized model achieves competitive performance metrics
- Feature importance analysis reveals critical weather predictors

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation and analysis
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning algorithms and utilities
- **XGBoost**: Gradient boosting framework
- **Optuna**: Hyperparameter optimization
- **Jupyter Notebook**: Interactive development environment

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**S07singh**

- GitHub: [@S07singh](https://github.com/S07singh)

## 🙏 Acknowledgments

- NOAA for providing comprehensive weather data
- The open-source community for the amazing ML libraries
- Contributors and supporters of this project

---

**⭐ If you found this project helpful, please consider giving it a star!**
