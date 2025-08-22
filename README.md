# Credit-Card-Fraud-Detection-Using-State-of-the-Art-Machine-Learning-and-Deep-Learning
Detect fraudulent credit card transactions using advanced ML and DL techniques to improve security and reduce financial risks.

📌 Table of Contents

Overview

Dataset

Technologies Used

Installation

Project Structure

How to Use

Model Performance

Future Work

License

Acknowledgments

📖 Overview

This project focuses on identifying fraudulent credit card transactions using state-of-the-art Machine Learning (ML) and Deep Learning (DL) models. Given the high class imbalance in such datasets, the project also incorporates techniques such as SMOTE, under-sampling, and anomaly detection.

📊 Dataset

Source: Kaggle - Credit Card Fraud Detection

Size: 284,807 transactions

Features: 30 (anonymized)

Positive (Fraudulent) Cases: ~0.17%

🛠️ Technologies Used

Python 3.8+

Libraries:

Pandas, NumPy

Scikit-learn

XGBoost, LightGBM, CatBoost

TensorFlow, Keras

Matplotlib, Seaborn

Imbalanced-learn (SMOTE)

🔧 Installation
# Clone the repo
git clone https://github.com/yourusername/credit-card-fraud-detection.git
cd credit-card-fraud-detection

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

📁 Project Structure
credit-card-fraud-detection/
│
├── data/                   # Dataset files
├── models/                 # Saved ML/DL models
├── notebooks/              # Jupyter Notebooks for experiments
├── src/                    # Python scripts
│   ├── preprocessing.py
│   ├── train_ml_models.py
│   ├── train_dl_model.py
│   └── evaluation.py
├── requirements.txt
├── README.md
└── main.py                 # Entry point for running the pipeline

🚀 How to Use
1. Train ML Models
python src/train_ml_models.py

2. Train Deep Learning Model
python src/train_dl_model.py

3. Evaluate Models
python src/evaluation.py

📈 Model Performance
Model	Precision	Recall	F1-Score	AUC-ROC
Logistic Regression	0.89	0.77	0.82	0.95
Random Forest	0.93	0.84	0.88	0.97
XGBoost	0.94	0.86	0.90	0.98
Neural Network	0.91	0.88	0.89	0.98
Autoencoder	0.90	0.89	0.89	0.97

Note: Scores vary slightly depending on data splits and sampling.

🔮 Future Work

Deploy as a REST API using Flask or FastAPI

Real-time fraud detection

Integration with streaming platforms (e.g., Kafka)

Hyperparameter tuning with Optuna or Ray Tune

