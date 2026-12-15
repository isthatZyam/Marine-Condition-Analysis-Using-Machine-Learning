# 🌊 Marine Condition Analysis Using Machine Learning

## 📌 Project Overview

**Marine Condition Analysis Using Machine Learning** is a machine learning-based project designed to predict fishing risk and fishing conditions using environmental and oceanographic data.

The system analyzes various marine and weather parameters such as wind speed, wave height, rainfall, temperature, humidity, visibility, ocean currents, and water depth to generate predictions.

It uses two separate **Random Forest Classification models** to predict fishing risk and fishing conditions. A user-friendly web interface is developed using **Gradio**.

## 🎯 Project Objectives

- Predict fishing risk based on environmental conditions.
- Analyze marine weather and oceanographic parameters.
- Predict fishing conditions using Machine Learning.
- Support data-driven fishing decisions.
- Develop an interactive web application for predictions.

## 📂 Dataset Information

- **Dataset Name:** `fishing_risk_condition_100k.csv`
- **Number of Records:** 100,000
- **Input Features:** 13
- **Target Variables:** 2
- **Learning Type:** Supervised Learning
- **Problem Type:** Classification

### Input Features

| Feature | Description |
|---|---|
| Hour | Fishing time |
| Location | Marine location |
| Wind_Speed_kmh | Wind speed |
| Wind_Direction | Wind direction |
| Wave_Height_m | Wave height |
| Rainfall_mm | Rainfall measurement |
| Temperature_C | Air temperature |
| Humidity_pct | Humidity percentage |
| Sea_Temperature_C | Sea temperature |
| Visibility_km | Visibility distance |
| Ocean_Current_ms | Ocean current speed |
| Chlorophyll_mg_m3 | Chlorophyll concentration |
| Water_Depth_m | Water depth |

### Target Variables

1. `Fishing_Risk` – Predicts the fishing risk category.
2. `Fishing_Condition` – Predicts the fishing condition category.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Gradio

## 🤖 Machine Learning Algorithms

**Random Forest Classifier**

Two separate Random Forest models are developed:

1. Fishing Risk Prediction Model
2. Fishing Condition Prediction Model

### Model Configuration

- Number of Estimators: 100
- Random State: 42
- Training Data: 80%
- Testing Data: 20%

## ⚙️ Project Workflow

1. Dataset Collection
2. Data Loading and Understanding
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Categorical Encoding using OneHotEncoder
6. Feature Selection
7. Train-Test Splitting
8. Random Forest Model Training
9. Model Evaluation
10. Feature Importance Analysis
11. Prediction for New Marine Conditions
12. Gradio Web Application Development

## 📊 Exploratory Data Analysis

The project includes the following visualizations:

- Fishing Risk Distribution
- Fishing Condition Distribution
- Correlation Heatmap
- Feature Importance Visualization
- Confusion Matrices

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🖥️ Web Application

An interactive web application is developed using **Gradio**.

Users can enter environmental and oceanographic conditions to obtain:

- Fishing Risk Prediction
- Fishing Condition Prediction

### Application Features

- User-friendly interface
- Environmental parameter inputs
- Separate prediction outputs
- Real-time model inference

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository.git
```

### 2. Navigate to the Project Folder

```bash
cd your-repository
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn gradio
```

### 4. Run the Jupyter Notebook

Open the project notebook and execute the cells to train the models.

### 5. Launch the Gradio Application

Ensure both trained models are available in the Python environment, then run:

```bash
python app.py
```

The Gradio application will generate a local web link that you can open in your browser.

## 📁 Project Structure

```text
Marine-Condition-Analysis/
│
├── fishing_risk_condition_100k.csv
├── marine_condition_analysis.ipynb
├── app.py
├── README.md
└── requirements.txt
```

## 🌍 Real-World Applications

- Fishing trip planning
- Marine environmental analysis
- Fishing risk assessment
- Fisheries decision support
- Marine safety awareness

**Note:** This project is intended as a machine learning decision-support system. Predictions should not replace official marine weather forecasts or safety warnings.

## 🔮 Future Improvements

- Real-time weather API integration
- Satellite-based marine data analysis
- GPS-based location analysis
- Advanced Machine Learning algorithms
- Mobile application development
- Cloud deployment

## 👨‍💻 Author

**Syam Krishna S.**

Data Science & Machine Learning Enthusiast

## ⭐ Acknowledgement

This project was developed as part of my Data Science and Machine Learning learning journey.

---

**If you find this project interesting, consider giving the repository a ⭐!**
