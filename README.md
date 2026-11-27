# 🏠 House Price Prediction System
 
## 📌 Project Overview
 
This project is an end-to-end Machine Learning web application developed as part of the **ITI Machine Learning Training Program**.
 
The application predicts house prices based on several property features such as location, status, transaction type, furnishing, ownership, facing direction, carpet area, floor number, bathrooms, balconies, and overlooking.
 
The project demonstrates the complete Machine Learning workflow, including:
 
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training & Evaluation
- FastAPI Backend
- React Frontend
- REST API Integration
---
 
# 🏗️ System Architecture
 
```text
                 +----------------------+
                 |   React Frontend     |
                 |     (Vite + React)   |
                 +----------+-----------+
                            |
                      HTTP Requests
                            |
                            ▼
                 +----------------------+
                 |    FastAPI Backend   |
                 |      REST API        |
                 +----------+-----------+
                            |
                      Prediction Logic
                            |
                            ▼
                 +----------------------+
                 | Random Forest Model  |
                 | house_price_model.pkl|
                 +----------+-----------+
                            |
                      Predicted Price
                            |
                            ▼
                 +----------------------+
                 |   React Frontend     |
                 | Displays Prediction  |
                 +----------------------+
```
 
---
 
# ✨ Features
 
- Predict house prices using a trained Machine Learning model
- Random Forest Regressor model
- FastAPI REST API
- React + Vite frontend
- Dynamic location dropdown
- Real-time predictions
- Price estimates for sale properties (rental listings are excluded from training)
- Responsive and user-friendly interface
---
 
# 📊 Dataset
 
This project uses the **House Price** dataset by **Juhi Bhojani** from Kaggle.
 
## Dataset Link
 
https://www.kaggle.com/datasets/juhibhojani/house-price
 
## Download Instructions
 
1. Download the dataset from Kaggle.
2. Extract the ZIP file.
3. Create the folder if needed and place the CSV file at:
```text
notebooks/data/house_prices.csv
```
 
4. Run:
```text
notebooks/house_price_model.ipynb
```
 
The notebook performs:
 
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training
- Model Evaluation
- Model Export
---
 
# 🛠️ Technologies Used
 
## Machine Learning
 
- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
## Backend
 
- FastAPI
- Pydantic
- Uvicorn
## Frontend
 
- React
- Vite
- JavaScript
- CSS
## Version Control
 
- Git
- GitHub
---
 
# 📂 Project Structure
 
```text
house-price-project/
 
├── backend/
│   ├── app.py
│   ├── predictor.py
│   ├── schemas.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── models/
│   ├── house_price_model.pkl
│   ├── feature_columns.pkl
│   └── locations.json
│
├── notebooks/
│   ├── data/
│   └── house_price_model.ipynb
│
├── screenshots/
│   ├── before_prediction.png
│   └── after_prediction.png
│
├── .gitignore
└── README.md
```
 
---
 
# 🚀 Setup Instructions
 
## 1. Clone the Repository
 
```bash
git clone https://github.com/saraallam714-code/house-price-project.git
 
cd house-price-project
```
 
---
 
## 2. Create a Virtual Environment
 
```bash
python -m venv .venv
```
 
Activate it.
 
### Windows
 
```bash
.venv\Scripts\activate
```
 
### macOS / Linux
 
```bash
source .venv/bin/activate
```
 
---
 
## 3. Backend Setup
 
Run these commands from the **main project folder**:
 
```bash
pip install -r backend/requirements.txt
 
python -m uvicorn backend.app:app --reload
```
 
Backend runs on:
 
```
http://127.0.0.1:8000
```
 
To retrain the model, also install the notebook packages, then run all cells in the notebook:
 
```bash
pip install matplotlib seaborn ipykernel
```
 
---
 
## 4. Frontend Setup
 
Open a second terminal in the main project folder:
 
```bash
cd frontend
 
npm install
```
 
Inside the `frontend` folder, create a file named:
 
```text
.env
```
 
Add the following line:
 
```text
VITE_API_URL=http://127.0.0.1:8000
```
 
Then start the frontend:
 
```bash
npm run dev
```
 
Frontend runs on:
 
```
http://localhost:5173
```
 
---
 
# 🔐 Environment Variables
 
| Variable | Description | Example |
|----------|-------------|---------|
| VITE_API_URL | Backend API URL | http://127.0.0.1:8000 |
 
> **Note:** The `.env` file is intentionally ignored by Git for security and configuration purposes. If it is missing, the frontend uses `http://127.0.0.1:8000`. The backend accepts requests from `http://localhost:5173`.
 
---
 
# 🔗 API Reference
 
## GET /locations
 
Returns all available locations.
 
### Example Response
 
```json
{
  "locations": [
    "bhopal",
    "mumbai",
    "indore"
  ]
}
```
 
---
 
## POST /predict
 
### Request
 
```json
{
  "location":"bhopal",
  "status":"Ready To Move",
  "transaction":"Resale",
  "furnishing":"Semi-Furnished",
  "facing":"North",
  "overlooking":"Main Road",
  "ownership":"Freehold",
  "carpet_area_sqft":1500,
  "floor_num":2,
  "bathroom":1,
  "balcony":2
}
```
 
### Response
 
The value below is illustrative.
 
```json
{
  "predicted_price":5825300
}
```
 
---
 
## cURL Example
 
```bash
curl -X POST http://127.0.0.1:8000/predict \
-H "Content-Type: application/json" \
-d "{\"location\":\"bhopal\",\"status\":\"Ready To Move\",\"transaction\":\"Resale\",\"furnishing\":\"Semi-Furnished\",\"facing\":\"North\",\"overlooking\":\"Main Road\",\"ownership\":\"Freehold\",\"carpet_area_sqft\":1500,\"floor_num\":2,\"bathroom\":1,\"balcony\":2}"
```
 
---
 
# 📈 Machine Learning Model
 
**Selected Model**
 
- Random Forest Regressor
### Data Preprocessing
 
- Price conversion from Lac and Crore to rupees
- Area conversion to square feet (rows with missing or unsupported units are removed)
- Removal of rental listings and duplicate rows
- Area filter: 150 to 10,000 sqft
- Price per sqft filter: ₹1,000 to ₹100,000
- Floor number extraction
- Missing value handling
- One-Hot Encoding
- Log transformation of the target price
The cleaned dataset contains **34,719 rows** and is split into 80% training and 20% testing data.
 
---
 
# 📊 Model Performance
 
| Model | MAE | RMSE | R² |
|------|----:|----:|---:|
| Linear Regression | 3.83e+06 | 2.00e+07 | -0.503 |
| **Random Forest (Selected Model)** | **2.93e+06** | **9.29e+06** | **0.675** |
 
Random Forest was selected because it performed best on all three metrics.
 
### Improvement over the first version
 
| Random Forest | MAE | RMSE | R² |
|------|----:|----:|---:|
| First version | 1.92e+06 | 7.63e+07 | 0.0024 |
| Improved version | 2.93e+06 | 9.29e+06 | 0.675 |
 
The improvement was made after the training program. The two versions were tested on differently filtered data, so their scores are not directly comparable.
 
---
 
# ⚠️ Limitations
 
- The average absolute error is about ₹29 lakh, so predictions are rough estimates.
- Results apply to data within the filtering limits above.
- Rental prices are not supported.
## Possible Improvements
 
- Cross-validation and hyperparameter tuning
- Trying other models, such as gradient boosting
- Better handling of missing area values
---
 
# 📷 Application Screenshots
 
## Before Prediction
 
![Before Prediction](screenshots/before_prediction.png)
 
---
 
## After Prediction
 
![After Prediction](screenshots/after_prediction.png)
 
---
 
# ✅ Conclusion
 
This project demonstrates a complete Machine Learning deployment pipeline, starting from data preprocessing and model training to building a REST API with FastAPI and integrating it with a React frontend. It showcases how a trained Machine Learning model can be deployed as a user-friendly web application for real-time house price prediction.
 
---
 
# 👨‍💻 Developed By
 
**Sara Ahmed Farouk Allam**
 
 