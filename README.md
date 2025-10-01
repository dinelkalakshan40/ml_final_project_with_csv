Medical Cases Classification - Project

Structure:
- notebooks/
  - 1_eda_and_preprocessing.ipynb
  - 2_classification_modeling.ipynb
  - 3_clustering_analysis.ipynb
- artifacts/
  - preprocessing_pipeline.joblib (created after running notebook 1)
  - model_pipeline.joblib (created after running notebook 2)
- requirements.txt

Instructions:
1. Upload the three dataset CSVs to /mnt/data/:
   - medical_cases_train.csv
   - medical_cases_validation.csv
   - medical_cases_test.csv
2. Open and run the notebooks in order. They are designed to run from top-to-bottom.
3. The final saved pipeline artifact will be at artifacts/model_pipeline.joblib.