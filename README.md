# 🤖 K-Nearest Neighbors (KNN) - Iris Classification

## 📌 Project Overview
This project implements the K-Nearest Neighbors (KNN) algorithm to classify iris flower species based on their features. It includes model training, hyperparameter tuning, and visualization of decision boundaries.

---

## 🎯 Objective
- Understand KNN algorithm
- Normalize features for distance-based learning
- Experiment with different K values
- Evaluate model using accuracy and confusion matrix
- Visualize decision boundaries

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Project Structure
KNN-Classification/  
│── Iris.csv  
│── database.sqlite  
│── knn_model.ipynb  
│── requirements.txt  
│── README.md  
│── images/  
  ├── confusion_matrix.png  
  ├── k_vs_accuracy.png  
  ├── decision_boundary.png  

---

## ▶️ How to Run

1. Clone the repository:
   git clone https://github.com/your-username/KNN-Classification.git

2. Navigate to folder:
   cd KNN-Classification

3. Install dependencies:
   pip install -r requirements.txt

4. Run the notebook:
   Open knn_model.ipynb

---

## ⚙️ Steps Performed

### 1. Data Preprocessing
- Removed unnecessary columns
- Encoded categorical values

### 2. Feature Scaling
- Applied StandardScaler for normalization

### 3. Model Training
- Trained KNN model with K=3

### 4. Model Evaluation
- Calculated accuracy
- Generated confusion matrix

### 5. Hyperparameter Tuning
- Tested K values from 1 to 20
- Selected best K using accuracy

### 6. Visualization
- K vs Accuracy plot
- Decision boundary visualization

---

## 📊 Visualizations

### 🔹 Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### 🔹 K vs Accuracy
![K vs Accuracy](images/k_vs_accuracy.png)

### 🔹 Decision Boundary
![Decision Boundary](images/decision_boundary.png)

---

## 📈 Model Performance

- Best K Value: **(your value)**
- Best Accuracy: **(your value)**

---

## 🔍 Key Insights
- KNN is sensitive to feature scaling
- Choosing optimal K improves performance
- Smaller K may overfit, larger K may underfit
- Decision boundaries show how KNN classifies regions

---

## 🚀 Conclusion
KNN is a simple yet effective algorithm for classification, especially for smaller datasets. Proper tuning of K and feature scaling significantly improves performance.

---

## 👨‍💻 Author
Prasanna