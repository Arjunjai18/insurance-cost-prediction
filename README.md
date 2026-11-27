
# 🧬 Health Insurance Cost Prediction

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST_API-black?style=for-the-badge&logo=flask)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Predicting medical insurance costs using Machine Learning.**

An end-to-end machine learning project featuring model training, a Flask prediction API and a Tkinter desktop application.

</div>

---

## 🚀 Overview

Health Insurance Cost Prediction is a machine learning application that estimates individual medical insurance charges based on demographic and lifestyle information.

The project uses a Gradient Boosting Regressor trained on insurance data to learn relationships between personal attributes and medical expenses.

It provides two ways to interact with the trained model:
- A Flask API for sending prediction requests using JSON.
- A Tkinter desktop GUI for local predictions.

## 💡 Problem Statement

Medical insurance costs can vary depending on factors such as age, BMI, smoking status, number of children and geographical region.

This project explores how machine learning can use these factors to estimate insurance expenses and support better financial planning.

## 📊 Dataset

The dataset contains **1,339 records** with the following attributes:

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Sex | Male or Female |
| BMI | Body Mass Index |
| Children | Number of children |
| Smoker | Smoking status |
| Region | Residential region |
| Charges | Medical insurance cost (target) |

## ⚙️ Machine Learning Workflow

1. **Data Loading:** Load and inspect the insurance dataset.
2. **Preprocessing:** Convert categorical variables into numerical representations.
3. **Data Splitting:** Divide the dataset into training and testing sets.
4. **Model Training:** Train a Gradient Boosting Regressor.
5. **Evaluation:** Evaluate predictions using MAE, MSE and R².
6. **Deployment:** Integrate the trained model into a Flask API and Tkinter GUI.

## 🧠 Model Performance

Reported evaluation results:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | ~2,447 |
| Mean Squared Error (MSE) | ~18,944,595 |
| R² Score | ~0.88 |

The reported R² score indicates that the model explains approximately 88% of the variance in the test data.

## ✨ Key Features

- 📈 Machine learning-based insurance cost prediction.
- 🧠 Gradient Boosting Regressor.
- 🔌 Flask REST API with `/predict` endpoint.
- 🖥️ Tkinter desktop prediction interface.
- ✅ Input validation.
- 💾 Model persistence using Joblib.
- 📊 Model evaluation using regression metrics.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation |
| Scikit-learn | Machine learning |
| Flask | Prediction API |
| Tkinter | Desktop GUI |
| Joblib | Model serialization |

## 📂 Project Structure

```text
insurance_cost_prediction/
│
├── insurance.csv
├── preprocessing_and_training.py
├── app.py
├── gui_app.py
├── requirements.txt
├── README.md
└── venv/
```

## 💻 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Arjunjai18/insurance-cost-prediction.git
cd insurance-cost-prediction
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

**Activate on Windows:**

```powershell
venv\Scripts\activate
```

**Activate on macOS/Linux:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Train the machine learning model

```bash
python preprocessing_and_training.py
```

### 5. Launch the desktop GUI

```bash
python gui_app.py
```

### 6. Start the Flask API

```bash
python app.py
```

## 🔌 API Usage

**Endpoint:** `/predict`

Send a JSON request containing the individual's information.

Example request:

```json
{
    "age": 45,
    "sex": "male",
    "bmi": 30.5,
    "children": 2,
    "smoker": "no",
    "region": "northeast"
}
```

Use Postman or PowerShell to test the API.

## 🔐 Security Considerations

This project is designed for local demonstration and does not include authentication.

For production deployment, consider API authentication, input validation, secure configuration and appropriate protection of personal information.

## 🔮 Future Improvements

- [ ] API authentication and authorization.
- [ ] Docker containerization.
- [ ] Cloud deployment using AWS or Azure.
- [ ] Advanced feature engineering.
- [ ] Hyperparameter optimization.
- [ ] Interactive prediction analytics dashboard.

## ⚠️ Disclaimer

This project is an educational machine learning demonstration. Its predictions are estimates and should not be treated as actual insurance quotations or financial advice.

---

<div align="center">

**Built with Python, Machine Learning & Data Science.**

⭐ If you find this project interesting, consider giving it a star!

</div>
