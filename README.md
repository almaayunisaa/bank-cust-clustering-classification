# Clustering and Classification Pipeline

## 📌 Overview
This project demonstrates a **two-step machine learning pipeline** consisting of **clustering** followed by **classification** for bank customers habits clustering and classification:

1. **Clustering Stage** → Grouping the dataset into meaningful clusters without labels.  
2. **Classification Stage** → Using the cluster results as labels to train a supervised classifier.  

This approach is useful when ground-truth labels are not available, allowing the pipeline to first **discover hidden structures** in the data and then **generalize them for prediction**.

---

## 📂 Files
- `[Clustering]_Submission_Akhir_BMLP_Azizah_Salma_Ayunisa_Purnomo.ipynb`  
- `[Klasifikasi]_Submission_Akhir_BMLP_Azizah_Salma_Ayunisa_Purnomo.ipynb`  

---

## 🔎 Workflow Summary

| Stage            | Input                         | Process                                                                 | Output                                 |
|------------------|-------------------------------|-------------------------------------------------------------------------|----------------------------------------|
| **Clustering**   | Raw dataset                   | Preprocessing → Feature exploration → Apply clustering (e.g., K-Means)  | Dataset with additional **cluster labels** |
| **Classification** | Clustered dataset (with labels) | Train-test split → Train classifiers → Evaluate performance             | Trained model + evaluation metrics      |

---

## 📘 1. Clustering Notebook
**File**: `[Clustering]_Submission_Akhir_BMLP_Azizah_Salma_Ayunisa_Purnomo.ipynb`

### Main Steps:
- Data preprocessing (cleaning, normalization, handling missing values).  
- Exploratory Data Analysis (EDA) and visualization.  
- Applying clustering algorithms (K-Means)
- Determining the optimal number of clusters (Elbow Method, Silhouette Score).  
- Assigning **cluster membership** to each data point.  

✅ **Output**: Dataset with cluster labels for the classification phase.

---

## 📘 2. Classification Notebook
**File**: `[Klasifikasi]_Submission_Akhir_BMLP_Azizah_Salma_Ayunisa_Purnomo.ipynb`

### Main Steps:
- Load the clustered dataset generated from the previous step.  
- Split data into training and testing sets.  
- Train classification models (e.g., **KNN, Decision Tree, Random Forest**).  
- Evaluate models using:
  - Accuracy  
  - Precision  
  - Recall  
  - F1-Score  
  - Confusion Matrix  
- Analyze feature importance and classification results.  

✅ **Output**: A trained classifier that predicts cluster membership for new unseen data.

---

## 🚀 How to Run
1. Open and run the **Clustering Notebook**:
   - Run all cells until you obtain the clustered dataset.  
   - Save/export the dataset with the new cluster labels.  

2. Open and run the **Classification Notebook**:
   - Load the clustered dataset.  
   - Train the classification models and evaluate their performance.  

---

## ⚙️ Requirements
- Python 3.x  
- Colab Notebook
