# Data Mining Project: Student Performance Prediction (SUD2026)

This repository contains the Data Mining project focused on predicting student performance. The central piece of work is `projetDM.ipynb`, a comprehensive Jupyter Notebook detailing the entire data science pipeline from data understanding to model building and API wrapping.

## 📌 Project Overview

The objective of this project is to analyze the various factors affecting student academic success and construct predictive models to classify if a student will pass or not based on their characteristics. 

![Project Flow](assets/project_flow.png)

## 📁 Repository Structure

```text
├── assets/
│   └── project_flow.png        # Visual representation of the data mining process map
├── data/
│   ├── student_performance_prediction.csv
│   └── student_performance_realistic.csv # Datasets used for training and evaluating
├── docs/
│   └── DM_projet_SUD2026.pdf   # The official project instructions/report document
├── models/
│   └── .gitkeep                # Directory for saved trained models
├── notebooks/
│   └── projetDM.ipynb          # Main Jupyter Notebook containing the data science pipeline
├── src/
│   └── __init__.py             # Source code modules (if refactored into Python scripts)
├── .gitignore
├── README.md
└── requirements.txt
```

## 🚀 Pipeline & Methodology

The project follows a structured Data Mining methodology:

1. **Data Selection & Understanding**:
   - Semantic description of variables.
   - Analysis of data types.
   - Identification of erroneous and missing values.

2. **Data Preparation**:
   - *Error Handling*: Resolving logical anomalies (e.g., grades > 100), often treating them as missing to avoid skewing the model.
   - *Imputation*: Using the median to replace missing or corrected values, providing a robust central measure (especially useful for variables like Attendance Rate).
   - *Categorical Encoding*: Transforming qualitative strings to numbers, maintaining hierarchical order where necessary (e.g., Parent Education Level).
   - *Feature Selection*: Dropping rows missing the target variable (`Passed`) and dropping irrelevant columns (like `Student ID`).

3. **Exploratory Data Analysis (EDA)**:
   - Descriptive statistics of the population.
   - Target variable distribution analysis.
   - Visualizing data via histograms and boxplots to understand relationships and identify outliers.

4. **Model Building & Evaluation**:
   - **Models**: Explored and trained multiple algorithms, with a focus on **Random Forest** and **Gradient Boosting**.
   - **Evaluation**: Assessed using Accuracy, Confusion Matrices, and Classification Reports.
   - **Comparison**: Evaluated which model performs best for this specific student risk-prediction scenario.

5. **API Wrapper**: 
   - A final interface/schema wrapped around the selected predictive model.

## ⚙️ Installation and Setup

To run this project locally, ensure you have Python 3.8+ installed.

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd DM-Projet
   ```

2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook or Jupyter Lab to open `projetDM.ipynb`:
   ```bash
   jupyter notebook notebooks/projetDM.ipynb
   ```

## 📝 Technologies Used
- Python (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn, Missingno, Graphviz)
- Machine Learning (Scikit-Learn)
- Jupyter Notebook / Google Colab
