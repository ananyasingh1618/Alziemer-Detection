This project implements a multi-modal machine learning system for early Alzheimer’s detection by combining:

MRI neuroimaging analysis

Speech audio processing

Blood biomarker data

Predictions from individual models are fused using a weighted ensemble approach to improve diagnostic reliability.

----- Features

Transfer learning (MobileNetV2) for MRI classification

MFCC-based speech feature extraction and ML classification

XGBoost model for clinical biomarker analysis

Weighted ensemble fusion of multimodal predictions

 ----Tech Stack

Python, TensorFlow/Keras, Scikit-learn, XGBoost, Librosa, NumPy, Pandas, Matplotlib

----- Workflow

Data preprocessing for each modality

Model training (MRI, Speech, Blood datasets)

Probability-based ensemble fusion

Final Alzheimer risk prediction

------ Evaluation

Accuracy, Precision, Recall, F1-score, ROC-AUC

 ------Learning Outcomes

Multimodal ML system design

Transfer learning in medical imaging

Audio signal processing for healthcare AI
