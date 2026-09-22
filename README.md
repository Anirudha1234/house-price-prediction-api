# House Price Prediction API

A production-style **Machine Learning REST API** for predicting house prices using a **Random Forest Regressor**, built with **Scikit-learn, FastAPI, PostgreSQL, JWT authentication, Alembic, Docker, and Render**.

The project demonstrates an end-to-end machine learning workflow — from model training and evaluation to API development, authentication, database integration, automated testing, containerization, and cloud deployment.

---

## 🚀 Project Overview

This project predicts house prices based on features such as:

- Median income
- House age
- Average number of rooms
- Average number of bedrooms
- Population
- Average household size
- Geographic location

The trained machine learning model is integrated into a FastAPI backend. The application uses PostgreSQL for user data, JWT for authentication, SQLAlchemy for database interaction, and Alembic for database schema migrations.

### ML & Application Workflow

```text
Raw Dataset
     ↓
Data Preprocessing
     ↓
Train / Test Split
     ↓
Random Forest Regression
     ↓
Model Evaluation
     ↓
Save Trained Model
     ↓
FastAPI API
     ↓
JWT Authentication
     ↓
PostgreSQL
     ↓
SQLAlchemy + Alembic
     ↓
Automated Testing
     ↓
Docker
     ↓
Render Deployment
```

---

## 🧠 Machine Learning

### Algorithm

The project uses a **Random Forest Regressor**.

```python
RandomForestRegressor(
    n_estimators=100,
    random_state=42
)
```

Random Forest is an ensemble learning algorithm that combines multiple decision trees to make predictions. It can capture nonlinear relationships between input features and the target variable.

### Train/Test Split

The dataset was divided into training and testing sets using:

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

The model was trained on 80% of the data and evaluated on the remaining 20%.

### Model Evaluation

The final model achieved the following results on the test set:

- **MAE:** `0.3277`
- **R² Score:** `0.8046`

> The target variable is represented in the dataset's original scaled/normalized form, so the reported error values correspond to that target representation.

---

## 📊 Dataset

The project uses the **California Housing dataset**.

Important features include:

| Feature | Description |
|---|---|
| `MedInc` | Median income |
| `HouseAge` | Median house age |
| `AveRooms` | Average number of rooms |
| `AveBedrms` | Average number of bedrooms |
| `Population` | Population |
| `AveOccup` | Average household occupancy |
| `Latitude` | Geographic latitude |
| `Longitude` | Geographic longitude |

The dataset is not included in the repository.

---

## 🔧 Backend

The trained machine learning model is exposed through a **FastAPI REST API**.

The backend provides:

- User registration
- User login
- JWT authentication
- House price prediction
- CSV-based batch prediction
- Request validation
- PostgreSQL integration

---

## 🔐 Authentication

The application uses **JWT-based authentication** to protect prediction endpoints.

### Authentication flow

```text
Register
   ↓
Password Hashing
   ↓
Login
   ↓
JWT Access Token
   ↓
Authenticated API Request
   ↓
House Price Prediction
```

Passwords are securely hashed before being stored in PostgreSQL.

---

## 🔒 Password Security

The project uses:

```text
pwdlib[argon2]
```

with **Argon2** password hashing.

Plain-text passwords are never stored in the database.

---

## 📡 API Endpoints

The API provides authentication, health-check, single prediction, and CSV batch prediction endpoints.

Interactive API documentation is available through FastAPI Swagger UI:

```text
http://127.0.0.1:8000/docs
```

---

### 1. Home

```http
GET /
```

Returns basic information about the API.

**Response**

```json
{
  "message": "Welcome to the House Price Prediction API",
  "status": 200,
  "description": "This API predicts house prices based on various features."
}
```

---

### 2. Health Check

```http
GET /health
```

Returns the API status, model information, features used by the model, and the average model error.

**Response**

```json
{
  "status": "running",
  "model": "random_forest_regressor",
  "features": [
    "MedInc",
    "HouseAge",
    "AveRooms",
    "AveBedrms",
    "Population",
    "AveOccup",
    "Latitude",
    "Longitude"
  ],
  "avg_error": "$39,000"
}
```

---

### 3. Register User

```http
POST /register
```

Creates a new user account.

**Request Body**

```json
{
  "username": "testuser",
  "password": "testpassword123"
}
```

Validation rules:

- Username: 3–50 characters
- Password: 8–72 characters

**Response**

```json
{
  "message": "User registered successfully"
}
```

If the username already exists:

```json
{
  "detail": "Username already exists"
}
```

HTTP status:

```text
400 Bad Request
```

---

### 4. Login

```http
POST /login
```

Authenticates an existing user and generates a JWT access token.

The endpoint uses **OAuth2 form data**, so credentials are sent as form fields rather than JSON.

**Request**

```text
username=testuser
password=testpassword123
```

**Response**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

The returned access token is required for protected endpoints.

---

### 5. Predict House Price

```http
POST /predict
```

Predicts the house price for a single set of house features.

Authentication is required.

**Authorization Header**

```text
Authorization: Bearer <access_token>
```

**Request Body**

```json
{
  "MedInc": 8.3252,
  "HouseAge": 41,
  "AveRooms": 6.9841,
  "AveBedrms": 1.0238,
  "Population": 322,
  "AveOccup": 2.5556,
  "Latitude": 37.88,
  "Longitude": -122.23
}
```

### Feature Validation

The API validates input using Pydantic.

| Feature | Validation |
|---|---|
| `MedInc` | Greater than 0 |
| `HouseAge` | Greater than 0 |
| `AveRooms` | Greater than 0 |
| `AveBedrms` | Greater than 0 |
| `Population` | Greater than 0 |
| `AveOccup` | Greater than 0 |
| `Latitude` | Between -90 and 90 |
| `Longitude` | Between -180 and 180 |

**Response**

```json
{
  "prediction": "$452600.00",
  "predicted_price_short": "$4.53 hundred thousands",
  "confidence_range": "$413600 - $491600",
  "api_info": {
    "username": "testuser",
    "id": 1
  },
  "status": 200
}
```

> The prediction values depend on the trained model and input features. The `confidence_range` shown by the API is based on the project's approximate average error of `$39,000`; it is not a statistical confidence interval.

---

### 6. Batch House Price Prediction

```http
POST /predict-file
```

Predicts prices for multiple houses from an uploaded CSV file.

Authentication is required.

**Authorization Header**

```text
Authorization: Bearer <access_token>
```

The uploaded file must have a `.csv` extension.

### Required CSV Columns

```text
MedInc
HouseAge
AveRooms
AveBedrms
Population
AveOccup
Latitude
Longitude
```

**Example CSV**

```csv
MedInc,HouseAge,AveRooms,AveBedrms,Population,AveOccup,Latitude,Longitude
8.3252,41,6.9841,1.0238,322,2.5556,37.88,-122.23
7.2574,21,6.2381,0.9719,2401,2.1098,37.85,-122.22
5.6431,52,8.2881,1.0734,496,2.8023,37.85,-122.24
```

### Response

The endpoint returns a downloadable CSV file named:

```text
predictions.csv
```

Example response content:

```csv
MedInc,HouseAge,AveRooms,AveBedrms,Population,AveOccup,Latitude,Longitude,predicted_price
8.3252,41,6.9841,1.0238,322,2.5556,37.88,-122.23,$5
7.2574,21,6.2381,0.9719,2401,2.1098,37.85,-122.22,$4
5.6431,52,8.2881,1.0734,496,2.8023,37.85,-122.24,$4
```

The original input columns are preserved and a new `predicted_price` column is added.

---

### 🔑 Authentication Flow

The typical API workflow is:

```text
POST /register
       ↓
POST /login
       ↓
Receive JWT access token
       ↓
Add Bearer token
       ↓
POST /predict
       ↓
Receive house price prediction
```

For protected endpoints, provide the token using:

```text
Authorization: Bearer <access_token>
```

---

### ⚠️ Common API Errors

#### Invalid Credentials

```json
{
  "detail": "Invalid username or password"
}
```

HTTP status:

```text
401 Unauthorized
```

#### Existing Username

```json
{
  "detail": "Username already exists"
}
```

HTTP status:

```text
400 Bad Request
```

#### Invalid CSV Format

```json
{
  "detail": "Invalid file format. Please upload a CSV file."
}
```

HTTP status:

```text
400 Bad Request
```

#### Missing CSV Columns

```json
{
  "detail": "Missing required columns: AveRooms, Population"
}
```

HTTP status:

```text
400 Bad Request
```

#### Empty CSV

```json
{
  "detail": "The uploaded CSV file is empty."
}
```

HTTP status:

```text
400 Bad Request
```

#### Invalid House Feature Values

Pydantic automatically returns a validation error when a value violates the constraints defined in `HouseFeatures`.

For example, a negative `MedInc` is rejected because:

```python
MedInc: float = Field(gt=0)
```

---

## 🗄️ Database

The application uses **PostgreSQL** for storing user information.

**SQLAlchemy** is used as the ORM for database interaction.

**Alembic** is used for database schema migrations.

### Database architecture

```text
FastAPI
   ↓
SQLAlchemy
   ↓
PostgreSQL
   ↑
Alembic
```

Alembic allows database schema changes to be tracked and applied through version-controlled migration files.

---

## 🧪 Testing

The project includes automated tests using **pytest**.

Testing is used to verify important application and API functionality and to ensure that changes do not break existing behavior.

Run the tests with:

```bash
pytest
```

---

## 🐳 Docker

The application is containerized using Docker.

Docker provides a consistent environment for running the application locally and during deployment.

### Build Docker Image

```bash
docker build -t house-price-api .
```

### Run the Container

```bash
docker run -p 8000:8000 house-price-api
```

---

## 🐳 Docker Compose

The project uses Docker Compose to manage the application and PostgreSQL services together.

Run the application using:

```bash
docker compose up --build
```

This allows the FastAPI application and PostgreSQL database to run as part of the same development environment.

---

## ☁️ Deployment

The API is deployed using **Render**.

The project is containerized with Docker and deployed from the GitHub repository.

### Deployment Architecture

```text
GitHub
   ↓
Render
   ↓
Docker Container
   ↓
FastAPI
   ↓
Machine Learning Model

FastAPI
   ↓
PostgreSQL
```

The deployed FastAPI application also provides interactive Swagger documentation.

```text
/docs
```

---

## 📁 Project Structure

```text
house_price_prediction/
│
├── main.py
├── auth.py
├── database.py
├── models.py
├── schemas.py
│
├── src/
│   └── ...
│
├── models/
│   └── house_model.joblib
│
├── tests/
│   └── ...
│
├── alembic/
│   ├── versions/
│   └── ...
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

---

## ⚙️ Local Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd house_price_prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure PostgreSQL

Create the required PostgreSQL database and configure the database connection used by the application.

### 5. Run Database Migrations

Apply the Alembic migrations:

```bash
alembic upgrade head
```

### 6. Start the FastAPI Application

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Interactive Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 🧪 Running Tests

Run all automated tests using:

```bash
pytest
```

---

## 📦 Main Technologies

### Machine Learning

- Python
- Pandas
- NumPy
- Scikit-learn
- Random Forest
- Joblib

### Backend

- FastAPI
- Pydantic
- Uvicorn

### Database

- PostgreSQL
- SQLAlchemy
- Alembic

### Authentication & Security

- JWT
- pwdlib
- Argon2

### Testing

- Pytest

### Deployment & DevOps

- Docker
- Docker Compose
- Render
- Git
- GitHub

---

## 💡 Key Machine Learning Concepts Demonstrated

- Supervised Learning
- Regression
- Train/Test Split
- Random Forest Regression
- Ensemble Learning
- Model Evaluation
- Mean Absolute Error (MAE)
- R² Score
- Model Serialization
- Joblib
- ML model integration with REST APIs

---

## 💡 Key Backend & Engineering Concepts Demonstrated

- REST API development
- FastAPI
- Pydantic validation
- JWT authentication
- Password hashing
- PostgreSQL
- SQLAlchemy ORM
- Alembic database migrations
- Automated API testing
- Docker
- Docker Compose
- Cloud deployment
- Git/GitHub
- Machine Learning model serving

---

## 🎯 Project Objective

The objective of this project was to build a complete **machine learning application**, rather than only training a model inside a Jupyter Notebook.

The project combines:

```text
Machine Learning
       +
Backend Development
       +
Authentication
       +
Database
       +
Database Migrations
       +
Testing
       +
Docker
       +
Cloud Deployment
```

This demonstrates how a trained machine learning model can be integrated into a backend application, protected with authentication, connected to a relational database, containerized, tested, and deployed as a REST API.

---

## 🔮 Future Improvements

Possible improvements include:

- Add CI/CD using GitHub Actions
- Add ML experiment tracking using MLflow
- Add model versioning
- Add model monitoring
- Add automated API documentation examples
- Improve model performance through hyperparameter tuning
- Add a frontend dashboard
- Add more advanced model comparison

---

## 👨‍💻 Author

**Anirudha Hazra**

Machine Learning / Data Science Portfolio Project