# 📊 Telco Customer Churn Prediction

An end-to-end Machine Learning project that predicts whether a telecommunications customer is likely to leave (churn) a service based on customer information.

## 🚀 Project Overview

Customer churn is a major challenge for telecommunications companies. Retaining existing customers is important for business growth.

This project uses a Machine Learning model to predict customer churn based on:
- Customer tenure
- Monthly charges
- Total charges
- Contract type

The application provides churn predictions and estimated churn probability through a user interface and REST API.

## ✨ Features

- Customer churn prediction using Machine Learning.
- Logistic Regression classification model.
- Data preprocessing and feature scaling.
- Missing value handling.
- Categorical feature encoding.
- Churn probability estimation.
- Single customer prediction.
- Batch prediction API.
- MLflow experiment tracking.
- Interactive Streamlit and Gradio interfaces.
- Docker support.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas & NumPy | Data processing |
| Scikit-learn | Machine Learning |
| Logistic Regression | Prediction model |
| FastAPI | Backend REST API |
| Streamlit | Interactive UI |
| Gradio | Demo interface |
| MLflow | Experiment tracking |
| Joblib | Model serialization |
| Docker | Containerization |

## 📂 Project Structure

```text
Project-Telco-Customer-model/
│
├── front-page-project/
├── train.py
├── main.py
├── ui.py
├── demo.py
├── Telco-Customer-Churn.csv
├── telco-churn.joblib
├── requirements.txt
├── Dockerfile
├── Dockerfile.ui
├── compose.yaml
├── mlflow.db
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Santoshm063/Project-Telco-Customer-model.git
```

### 2. Open the project folder

```bash
cd Project-Telco-Customer-model
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Train the Machine Learning model

```bash
python train.py
```

This trains the Logistic Regression model and saves it as `telco-churn.joblib`.

## ▶️ Run the Application

### Start the FastAPI backend

```bash
uvicorn main:app --reload --port 8000
```

API documentation:

http://127.0.0.1:8000/docs

### Start the Streamlit interface

Open another terminal:

```bash
streamlit run ui.py
```

### Run the Gradio demo

```bash
python demo.py
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API status |
| POST | `/predict` | Predict individual customer churn |
| POST | `/batch_predict` | Predict multiple customers |

### Example Input

```json
{
  "tenure": 2,
  "MonthlyCharges": 70.5,
  "TotalCharges": 141.0,
  "Contract": "Month-to-month"
}
```

### Example Output

```json
{
  "prediction": "Yes",
  "churn_probability": 0.75
}
```

*Example output for illustration.*

## 📈 Model Evaluation

The project evaluates the model using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The model uses an 80/20 train-test split with stratification.

## 🎯 Learning Outcomes

- Understanding Machine Learning workflows.
- Data preprocessing and feature engineering.
- Building classification models.
- Developing REST APIs using FastAPI.
- Creating interactive applications.
- Tracking experiments using MLflow.
- Deploying applications using Docker.

## 🔮 Future Improvements

- Add more customer features.
- Compare multiple Machine Learning algorithms.
- Improve model performance.
- Add visual analytics and dashboards.
- Enhance deployment and monitoring.

## 👨‍💻 Author

**Santosh Mamadapure**

BCA Student | Machine Learning Enthusiast

GitHub: [@Santoshm063](https://github.com/Santoshm063)

---

⭐ If you find this project useful, consider giving it a star!

**Thank you for visiting my project!**
