# DecodeLabs - Project 2: Data Classification Using AI

**Industrial Training Kit | Batch 2026**

---

## 📋 Project Overview

This project demonstrates a complete **supervised learning classification pipeline** using the **Iris dataset** as per the DecodeLabs AI training material.

**Goal**: Build a basic classification model using a small dataset.

### Key Requirements Fulfilled
- Load and understand the dataset (Iris)
- Split data into training and testing sets (80/20)
- Apply a simple classification algorithm (K-Nearest Neighbors with K=5)

---

## 🛠 Technologies Used

- **Python 3**
- **scikit-learn** (Dataset, Preprocessing, Model, Metrics)
- **Matplotlib + Seaborn** (Visualization)

**Core Concepts Implemented** (Directly from the slides):
- Iris Dataset (150 samples, 3 classes, 4 features)
- StandardScaler for feature scaling
- Train-Test Split with stratification
- K-Nearest Neighbors (K=5)
- Confusion Matrix
- F1 Score, Precision & Recall

---

## 🚀 How to Run

1. Install required packages:
   ```bash
   pip install numpy scikit-learn matplotlib seaborn

Run the script:Bashpython iris_knn_project2.py


📊 Expected Output

Dataset information
Model training with KNN (K=5)
Accuracy score (~96-100%)
Detailed Classification Report (including F1 scores)
Confusion Matrix visualization ()
Real-world predictions on new samples


📁 Project Files

 → Main implementation
 → This file
 → Generated Confusion Matrix


🔍 Real-World Application
The model can classify new iris flower measurements (e.g., from field botanists or sensors).
Real-world sample predictions are included in the script.

📚 Learning Outcomes

End-to-end supervised learning workflow
Importance of data scaling
Model evaluation using multiple metrics
Practical use of KNN algorithm
Building a portfolio-ready ML project

This project follows all slides from the Project 2 PDF and aligns with the hands-on approach recommended in the Conclusion.
