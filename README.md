🧪 Melting Point Prediction Using Ensemble Models
Project Overview

Predicting the melting point of organic molecules is a fundamental problem in chemistry and chemical engineering. Melting points are critical for drug design, material selection, and process safety, but experimental measurements are often expensive, time-consuming, or unavailable.

This project uses group contribution features — counts of functional groups in molecules — to predict melting points using an ensemble of machine learning models. The ensemble combines LightGBM and XGBoost to capture nonlinear patterns between molecular structure and melting behavior.

Dataset

The dataset consists of 3,328 compounds:

Train: 2,662 compounds with features and target melting point (Tm)

Test: 666 compounds with features only

Features:

id: Unique compound identifier

SMILES: Molecular string representation

Group 1 … Group 424: Group contribution counts

Tm: Melting point (°C) [train only]

Sample Submission: CSV with id and predicted Tm for test set

Modeling Approach

Data Preprocessing:

Drop non-numeric identifiers (id, SMILES)

Prepare feature matrix (X) and target vector (y)

Feature Engineering:

Optionally, add derived features like total groups, mean, std, max, min of group counts

Model Training:

LightGBM: Gradient boosting framework optimized for speed and accuracy

XGBoost: Gradient boosting implementation for high performance

Both models trained on the same features with train/validation split

Ensemble Strategy:

Average predictions from LightGBM and XGBoost to improve robustness and reduce MAE

Evaluation:

Validation performance measured using Mean Absolute Error (MAE)

Lower MAE indicates better predictive accuracy

Prediction:

Ensemble applied to test set

Submission CSV generated in Kaggle format (id,Tm)

Installation & Requirements

Run in Google Colab or any Python environment with:

pip install pandas numpy scikit-learn lightgbm xgboost

Usage
# Load dataset
train_df = pd.read_csv('train.csv')
test_df = pd.read_csv('test.csv')

# Prepare features
X = train_df.drop(columns=['id','SMILES','Tm'])
y = train_df['Tm']
X_test = test_df.drop(columns=['id','SMILES'])

# Train ensemble
# LightGBM + XGBoost training here
# Average predictions for ensemble

# Save submission
submission = pd.DataFrame({'id': test_df['id'], 'Tm': ensemble_predictions})
submission.to_csv('submission_ensemble.csv', index=False)

Results

Validation MAE (ensemble): 36.59909425867116

Ensemble predictions are generally more stable than single models

Averaging captures complementary strengths of LightGBM and XGBoost

Future Work / Improvements

Incorporate physics-informed features (polar/nonpolar groups, ratios)

Add residual neural network to model nonlinear residuals

Try K-fold cross-validation for robust performance

Explore feature selection to remove sparse or low-importance groups

References

Kaggle Melting Point Prediction Competition 2025

LightGBM: https://lightgbm.readthedocs.io/

XGBoost: https://xgboost.readthedocs.io/
