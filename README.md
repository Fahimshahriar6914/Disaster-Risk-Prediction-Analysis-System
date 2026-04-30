# Disaster-Risk-Prediction-Analysis-System
# 🌍 Global Disaster Risk Prediction & Analysis System

## 📌 Overview

This project presents a data-driven system for analyzing and predicting the severity of global disasters using historical data. By combining data preprocessing, feature engineering, machine learning, and geospatial visualization, the system provides insights into disaster patterns and risk levels across the world.

The goal is to demonstrate how data science can support decision-making in high-impact, real-world scenarios such as disaster management and risk assessment.

---

## 🎯 Objectives

* Analyze global disaster trends over time
* Classify disasters into **Low, Medium, and High risk levels**
* Build a machine learning model to predict disaster severity
* Visualize disaster distribution and patterns
* Create an interactive **world map of disaster events**

---

## 🧠 Methodology

### 🔹 Data Preprocessing

* Cleaned and standardized raw dataset
* Handled missing values using statistical methods
* Dynamically detected relevant columns (robust pipeline design)

### 🔹 Feature Engineering

* Converted disaster impact into categorical **risk levels**
* Applied seasonal encoding using sine/cosine transformations
* Encoded categorical variables for machine learning

### 🔹 Machine Learning

* Model: **Random Forest Classifier**
* Applied class balancing to handle imbalanced data
* Used **cross-validation** to ensure model reliability

### 🔹 Evaluation

* Classification report (precision, recall, F1-score)
* Confusion matrix for performance analysis

---

## 📊 Visualizations

* 📈 Disaster trends over time
* 📊 Distribution of disaster types
* ⚖️ Risk level distribution
* 🌍 **Interactive global map of disaster locations (Folium)**

---

## 🌍 Interactive Map

An interactive map is generated using **Folium**, allowing visualization of disaster events geographically. Each point represents a disaster event, with risk levels indicated visually.

---

## 🛠 Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Folium (Geospatial Visualization)

---

## 📂 Project Structure

```
📁 Disaster-Risk-Project
│── disaster.ipynb          # Main notebook
│── disaster_data.csv       # Dataset
│── README.md               # Project documentation
```

---

## 🚀 Key Highlights

* Built a **robust and flexible data pipeline** adaptable to different datasets
* Avoided data leakage by selecting pre-event features
* Applied **real-world ML practices** (cross-validation, class balancing)
* Integrated **geospatial intelligence** into analysis
* Focused on a **real-world global problem**, not a toy dataset

---

## 🌐 Real-World Applications

* Disaster risk assessment systems
* Government and NGO planning tools
* Emergency response optimization
* Climate and environmental analytics

---

## 📈 Future Improvements

* Deploy as a **Streamlit web application**
* Integrate real-time disaster data APIs
* Enhance model performance with advanced algorithms
* Add deep learning or time-series forecasting

---

## 👤 Author

**Fahim Shahriar**
Aspiring Data Scientist | Interested in real-world problem solving, analytics, and intelligent systems

---

## 📌 Note

This project is developed for educational and portfolio purposes, demonstrating practical applications of data science in global disaster analysis.
