# 🚦 DSA Kota Essen — Traffic Condition Prediction

An interactive traffic condition prediction system built with **Python and Streamlit**, leveraging Machine Learning and Fuzzy Logic to analyze and predict road traffic conditions in Essen, Germany.

The project combines data analysis, predictive modeling, and fuzzy inference to provide insights into traffic patterns and classify road conditions into three categories: **Lancar (Smooth), Padat (Moderate), and Macet (Congested)**.

---

## 📌 Project Overview

Understanding traffic conditions is essential for improving transportation efficiency and urban mobility. This project aims to analyze historical traffic data from Essen, Germany, and develop an interactive application that predicts traffic conditions based on selected date and time inputs.

By integrating Machine Learning models with Fuzzy Logic, the application provides a comparison between data-driven predictions and rule-based fuzzy classification.

### ✨ Key Features

- **Exploratory Data Analysis (EDA)** — Interactive dashboard to explore historical traffic patterns and data distributions.
- **Data Preprocessing** — Data cleaning, aggregation, and preparation for model development.
- **Temporal Feature Engineering** — Extracting relevant time-based features to identify traffic patterns.
- **Traffic Prediction** — Interactive predictions based on user-selected date and time.
- **Machine Learning Models** — Implementation of Random Forest and XGBoost for traffic prediction.
- **Fuzzy Logic Classification** — Applying fuzzy membership functions and defuzzification to determine traffic conditions.
- **Prediction Comparison** — Comparing fuzzy classification results with Machine Learning predictions.

---

## 🧠 Methodology

This project combines two approaches to analyze and predict traffic conditions.

### 1. Machine Learning

Machine Learning models are used to identify patterns in historical traffic data and generate predictions.

| Algorithm | Application |
|---|---|
| Random Forest | Traffic condition prediction |
| XGBoost | Traffic condition prediction |

### 2. Fuzzy Logic

Fuzzy Logic is implemented to classify traffic conditions based on traffic parameters using membership functions and fuzzy inference.

The classification results are grouped into three categories:

| Traffic Status | Description |
|---|---|
| 🟢 Lancar | Smooth traffic flow |
| 🟡 Padat | Moderate traffic |
| 🔴 Macet | Congested traffic |

The application also visualizes fuzzy membership values and defuzzification results to make the classification process more understandable.

---

## 📊 Prediction Outputs

Given a selected date and time, the application provides the following traffic indicators:

| Parameter | Description |
|---|---|
| Speed | Average vehicle speed |
| Flow | Traffic volume or flow |
| Occupancy | Road occupancy percentage |
| Traffic Status | Classified traffic condition |

The predicted traffic status can then be compared between the Machine Learning and Fuzzy Logic approaches.

---

## 🛠️ Tech Stack

**Programming Language**
- Python

**Web Application**
- Streamlit

**Data Processing**
- Pandas
- NumPy

**Data Visualization**
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn
- XGBoost

**Fuzzy Logic**
- Fuzzy Inference System
- Membership Functions
- Defuzzification

---

## 📂 Project Structure

```text
PredikLalin-Essen/
│
├── app.py              # Main Streamlit application
├── essen.csv           # Traffic dataset
├── requirements.txt    # Python dependencies
│
└── README.md           # Project documentation
```

---

## 🚀 Getting Started

Follow these steps to run the application locally.

### Prerequisites

- Python 3.9 or newer
- pip package manager
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd DSA-Kota-Essen
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will automatically open in your browser, typically at:

```text
http://localhost:8501
```

---

## 🖥️ Application Preview

<!-- Add application screenshots here -->

| Dashboard | Traffic Prediction |
|---|---|
| Add EDA Dashboard Screenshot | Add Prediction Interface Screenshot |

*Replace the placeholders with actual screenshots of the application.*

---

## 👥 Contributors

This project was collaboratively developed by:

| Contributor | Role |
|---|---|
| **Fattah Ahmad Rasyad** | Data Analysis, Machine Learning, Documentation and Report |
| **Syauqi Akmal Fadhali** | Data Analysis,  Machine Learning, Web Development, Web Deployment |

---

## 🎯 Project Objectives

Through this project, we aim to:

1. Explore and understand historical traffic patterns in Essen.
2. Apply Machine Learning algorithms to predict traffic-related parameters and conditions.
3. Implement Fuzzy Logic for traffic condition classification.
4. Develop an interactive web application for exploring data and generating predictions.
5. Compare different approaches to traffic condition prediction.

---

## 📄 License

This project was developed for educational and academic purposes.

---

<p align="center">
  <b>DSA Kota Essen — Turning Traffic Data into Meaningful Insights.</b>
  <br>
  Built with Python, Machine Learning, and Fuzzy Logic.
</p>
