# Rising Waters - Flood Prediction System

## Overview
Rising Waters is a Flask-based web application that predicts the likelihood of flooding using a trained machine learning model. Users can enter weather-related parameters, and the application predicts whether flood conditions are likely.

## Features
- Predict flood risk using a trained ML model
- User-friendly web interface
- Displays prediction history
- Uses a saved machine learning model and scaler

## Technologies Used
- Python
- Flask
- Scikit-learn
- NumPy
- Joblib
- HTML/CSS

## Project Structure

```
Rising-Waters/
│── app.py
│── floods.save
│── transform.save
│── templates/
│── static/
│── README.md
```

## Before Running

Place these files in the project folder (same directory as `app.py`):

- `floods.save` – Trained machine learning model
- `transform.save` – StandardScaler used during training

## Install Dependencies

```bash
pip install flask joblib scikit-learn numpy
```

## Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

## Application Routes

| Route | Description |
|--------|-------------|
| `/` | Home page for entering weather data |
| `/predict` | Predicts flood risk |
| `/history` | Displays prediction history |

## Machine Learning Model

- Model: Gradient Boosting / XGBoost
- Feature Scaling: StandardScaler
- Saved using Joblib

## License

This project is developed for educational purposes."# Rising-Waters-Flood-Prediction-System" 
