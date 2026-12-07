# Spam SMS Classification using Artificial Neural Network

## Project Overview
This project focuses on classifying SMS messages as spam or ham (legitimate messages) using Natural Language Processing (NLP) and an Artificial Neural Network (ANN).

## Objectives
- Classify SMS messages into spam and ham categories.
- Convert text messages into numerical features using TF-IDF.
- Build and evaluate an Artificial Neural Network model.
- Compare ANN performance with traditional machine learning models.

## Technologies Used
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- NLTK

## Methodology
1. Load and preprocess the SMS dataset.
2. Perform text cleaning and preprocessing.
3. Convert messages into numerical representations using TF-IDF.
4. Train an Artificial Neural Network.
5. Evaluate model performance.
6. Compare results with Naive Bayes and Logistic Regression.

## ANN Architecture
- Input: TF-IDF features (up to 5,000 features)
- Hidden Layer 1: 64 neurons with ReLU activation
- Dropout: 0.3
- Hidden Layer 2: 32 neurons with ReLU activation
- Dropout: 0.3
- Output Layer: 1 neuron with Sigmoid activation

## Model Configuration
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Validation: 5-Fold Stratified Cross-Validation

## Results
- Test Accuracy: 97.78%
- Cross-Validation Accuracy: 98.30%

These are the results obtained in the notebook's evaluation.

## Project Structure
- Spam_SMS_Classification.ipynb – Data preprocessing, model training, evaluation and comparison.

## Future Improvements
- Improve model generalization.
- Test on larger and more diverse SMS datasets.
- Explore additional NLP techniques.
- Deploy the model as a web application.
