# phishing_url_detection
# Phishing URL Detection Using Machine Learning

## Project Overview

This project aims to detect whether a URL is **legitimate** or **phishing** using Machine Learning techniques. Phishing websites are commonly used by attackers to steal sensitive information such as passwords, banking credentials, and personal data. The goal of this project is to build an intelligent system that can automatically identify suspicious URLs before users interact with them.

## Objectives

* Collect and analyze phishing and legitimate URL datasets.
* Extract meaningful lexical and structural features from URLs.
* Train multiple Machine Learning models for phishing detection.
* Compare model performance and select the best-performing classifier.
* Evaluate model robustness using validation, testing, and cross-validation techniques.

## Datasets Used

This project utilizes three different datasets:

1. Balanced URL Dataset
2. External Feature-Based Dataset
3. Skewed Dataset

Using multiple datasets helps evaluate model performance under different real-world scenarios and class distributions.

## Feature Engineering

Several URL-based features were extracted, including:

* URL Length
* Number of Dots
* Number of Dashes
* HTTPS Usage
* Presence of IP Address
* Number of Digits
* Special Characters Count
* URL Entropy
* Suspicious Keywords Detection
* Domain and Path Characteristics

These features help distinguish phishing URLs from legitimate ones.

## Machine Learning Models

The following supervised learning algorithms were implemented and compared:

* Random Forest
* Decision Tree
* Logistic Regression
* Gradient Boosting
* K-Nearest Neighbors (KNN)

## Methodology

1. Data Collection and Loading
2. Data Cleaning and Preprocessing
3. Feature Extraction
4. Train/Validation/Test Split (80/10/10)
5. Model Training
6. Validation-Based Model Selection
7. Final Testing
8. Cross-Validation Performance Analysis

## Results

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Cross-Validation Scores

The best-performing model was selected based on validation performance and then evaluated on unseen test data.

## Key Contributions

* Built a complete phishing URL detection pipeline.
* Designed custom URL feature extraction techniques.
* Compared multiple Machine Learning algorithms.
* Implemented proper Train/Validation/Test evaluation methodology.
* Generated reusable trained model artifacts for future deployment.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib

## Future Improvements

* Deploy the model as a web application.
* Integrate real-time URL scanning.
* Explore Deep Learning approaches.
* Use larger and more diverse phishing datasets.

## Conclusion

This project demonstrates how Machine Learning can be used to identify phishing URLs effectively by analyzing URL characteristics and patterns. The developed pipeline provides a practical foundation for building cybersecurity tools that help users avoid phishing attacks and improve online safety.
