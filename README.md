# task-5-Decision-Trees-and-Random-Forests-elevatelabs
This repo contains tasks from my internship "ElevateLabs"

🌳 Task 5: Decision Trees & Random Forests
📌 Objective

The goal of this task is to learn and implement tree-based models for classification using Decision Trees and Random Forests. We also analyze overfitting, feature importance, and model evaluation with cross-validation.

🛠 Tools & Libraries Used

Python

Pandas & NumPy

Scikit-learn

Matplotlib & Seaborn

Graphviz (for tree visualization)

📂 Dataset

I used the Heart Disease Dataset (from Kaggle).

Features: Patient health attributes (age, sex, cholesterol, etc.)

Target: Presence or absence of heart disease (1/0)

🔗 Heart Disease Dataset on Kaggle

🚀 Steps Performed
1. Data Preprocessing

Loaded dataset using Pandas

Checked null values and data types

Encoded categorical columns (if any)

Split dataset into features (X) and target (y)

Train-test split (80-20)

2. Decision Tree Classifier

Trained a Decision Tree model

Achieved baseline accuracy

Visualized the decision tree using Graphviz

3. Overfitting & Depth Control

Trained decision trees with different depths (1–10)

Observed accuracy changes to detect overfitting vs underfitting

4. Random Forest Classifier

Trained a Random Forest model (100 trees)

Compared performance with a single decision tree

5. Feature Importance

Extracted feature importances from Random Forest

Visualized using a bar chart (Seaborn)

6. Model Evaluation

Used cross-validation (CV=5)

Reported mean CV accuracy for reliable performance estimation

📊 Results

Decision Tree Accuracy: ~ (varies depending on depth, ~70–80%)

Random Forest Accuracy: Higher (~80–90%)

Best Depth: Around 3–5 (avoids overfitting)

Most Important Features: (e.g., age, cholesterol, max heart rate, etc.)

📸 Outputs

Decision Tree Visualization (saved as decision_tree.pdf)

Feature Importance Graph

📁 Repository Structure
Task-5/
│── task5.ipynb        # Jupyter Notebook with code
│── heart.csv          # Dataset (if small, else Kaggle link only)
│── decision_tree.pdf  # Decision tree visualization
│── README.md          # Documentation

🎯 Learnings

Decision Trees are easy to interpret but prone to overfitting

Random Forest improves performance using ensemble learning

Feature Importance helps understand key predictive variables

Cross-validation gives a more reliable accuracy estimate
