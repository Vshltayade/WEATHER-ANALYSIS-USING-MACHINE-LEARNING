# 🌦️ Weather Analysis Using Machine Learning

This project focuses on analyzing historical weather data and predicting weather conditions using Machine Learning techniques. The system is developed as a **Data Mining & Warehouse (DMW) Mini Project** for **B.E. Computer Engineering**.

We use **K-Nearest Neighbors (KNN)** and **Naïve Bayes** algorithms to forecast weather conditions and compare their performance based on accuracy.

---

## 📌 Problem Statement

To analyze previous atmospheric conditions using parameters like temperature, humidity, wind speed, and pressure, and to determine the most accurate machine learning algorithm for weather prediction.

---

## 🎯 Objectives

- Analyze historical weather data
- Implement KNN and Naïve Bayes algorithms
- Predict future weather conditions
- Compare accuracy of both algorithms
- Visualize weather parameters using charts
- Select the best-performing model for weather forecasting

---

## 💡 Motivation

Traditional weather forecasting relies heavily on complex physical equations, which limit prediction accuracy beyond a short period. Machine Learning techniques help improve prediction accuracy by learning patterns from historical data.

---

## 📊 Dataset Description

- Total Records: **2286**
- Features Used:
  - Max Temperature
  - Min Temperature
  - Wind Speed (3 AM, 9 PM)
  - Pressure (3 AM, 9 PM)
  - Humidity (3 AM, 9 PM)
  - Rain Today
  - Rain Tomorrow
  - Wind Speed

---

## 🧠 Algorithms Used

### 🔹 K-Nearest Neighbors (KNN)
- Supervised learning algorithm
- Classifies data based on majority voting of nearest neighbors
- Performance depends on the value of **K**

### 🔹 Naïve Bayes
- Probabilistic classifier based on **Bayes’ Theorem**
- Assumes independence between features
- Performs well with large datasets

---

## 📈 Accuracy Comparison

| Algorithm     | Accuracy |
|---------------|----------|
| Naïve Bayes   | **95%**  |
| KNN           | 89%      |

📌 **Naïve Bayes performed better for this dataset**

---

## 🏗️ System Architecture

1. Data Collection
2. Data Preprocessing (Handling Missing Values)
3. Feature Selection
4. Model Training (KNN & Naïve Bayes)
5. Prediction
6. Accuracy Evaluation
7. Result Visualization

---

## 🧪 Testing

- **Unit Testing**
  - Library Used: `unittest`

- **Selenium Testing**
  - Used for automated testing of web-based components

---

## 🛠️ Technologies Used

### Software Requirements
- Python
- Anaconda
- Jupyter Notebook

### Python Libraries
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OS

### Hardware Requirements
- Standard PC / Laptop

---

## 📊 Visualizations

- Bar Charts
- Pie Charts
- Multiple Bar Charts
- Weather intensity analysis (rain, wind speed, humidity)

---

## 📌 Conclusion

The project successfully analyzes and predicts weather conditions using Machine Learning. Naïve Bayes achieved higher accuracy compared to KNN, making it more suitable for this dataset. The system also provides clear visual insights into weather parameters.

---

## 🔮 Future Scope

- Include additional parameters like:
  - Cloud distribution
  - Wind direction
  - Solar radiation
- Apply advanced ML algorithms
- Improve prediction accuracy for long-term forecasting

---

## 👨‍💻 Project Team

- **Akshay Shekade**
- **Amit Wakade**
- **Vishal Tayade**
- **Shubham Makar**

---

## 🏫 Academic Details

- **Department:** Computer Engineering  
- **Institute:** Sinhgad College of Engineering  
- **Subject:** Data Mining and Warehouse (DMW)

---

## ⭐ Acknowledgment

Thank you for checking out this project!  
Feel free to ⭐ star the repository if you find it useful.
