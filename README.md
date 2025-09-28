# Lung Cancer Risk Prediction 
This project uses machine learning model which enables to predict lung cancer using input data from patients. 

## Dataset
- Dataset Source: [Kaggle - Lung Cancer Dataset]  
- Contains features like: 
	- Age, Gender, smoking status, Obesity, diet
	- chronic lung disease, weight loss, etc. 
- Target: Binary Classification --> Lung Cancer (Yes/No)

## Features Implemented
- Data Preprocessing 
- Train-test split
- Decision Tree Classifier Model
- Model evaluation with precision, recall, F1-score

## Model 
- **Algorithm**:  Decision Tree Classifier ('scikit-learn')
- Trained locally and saved as 'model.pkl' for deployment

## Run  locally

```bash
pip install -r requirements.txt
python main.py

## Project Structure
-Lung_Cancer_Risk_Prediction/
-main.py
-fdt.pkl
-Requirements.txt
-README.md

## Acknowledgements
Dataset: Kaggle Contributors
Libraries: Scikit-learn, Pandas. 
Developed as part of my transition from Life Sciences -> Data Science & Ai in Healthcare