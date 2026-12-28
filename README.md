# Heart Disease Machine Learning Model

## Overview
This project was developed as a university assignment for the **Artificial Intelligence** course.
Cardiovascular diseases are among the leading causes of death worldwide, making early detection and preventive action extremely important.
The original goal of this project was to develop a machine learning classification model capable of identifying patients who may be at risk of heart disease, based on data collected by the Centers for Disease Control and Prevention (CDC).
One of the main objectives was to achieve a reliable model while minimizing false negative predictions — cases in which a person with a relevant health condition is incorrectly classified as healthy.

**Note:** The implementation uses the `HadHeartAttack` variable as its classification target. This variable indicates whether a respondent has previously experienced a heart attack. Therefore, the implemented model classifies previous heart attack history rather than directly predicting future cardiovascular disease risk.

## Dataset
The project uses the [Personal Key Indicators of Heart Disease (2022)](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) dataset.
The dataset contains health-related indicators and potential risk factors based on research conducted by the Centers for Disease Control and Prevention (CDC).
The original dataset contains approximately 300 variables. A reduced selection of approximately 40 relevant variables was used for the purposes of data preparation, analysis, and machine learning.

## Technologies and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Project Workflow
The notebook covers the following stages:
1. **Data Loading and Exploration** – importing the dataset and examining its structure and statistical characteristics.
2. **Exploratory Data Analysis** – investigating relationships between selected health indicators and the target variable through visualizations.
3. **Data Preprocessing** – handling missing values, encoding categorical variables, and scaling numerical features.
4. **Model Training** – training and comparing two machine learning classification algorithms.
5. **Model Evaluation** – examining accuracy, classification reports, and confusion matrices.
6. **Results and Discussion** – discussing model performance, class imbalance, advantages, disadvantages, and possible applications.

## Machine Learning Models
Two classification algorithms were implemented and compared:

### Logistic Regression
**Advantages:**
- Fast training and relatively simple implementation.
- Easy to interpret.
- Provides insight into how individual factors influence the predicted probability.
**Disadvantages:**
- Assumes a linear relationship between features and the log-odds of the outcome.
- May struggle to capture complex non-linear relationships.

### Random Forest Classifier
**Advantages:**
- Captures non-linear relationships and interactions between different risk factors.
- Less sensitive to individual extreme observations.
- Combines multiple decision trees to produce predictions.
**Disadvantages:**
- More difficult to interpret than simpler models.
- Can require more computational resources.

## Class Imbalance and Model Limitations
One of the main challenges in this project was the imbalance between the two target classes: respondents who had experienced a heart attack and those who had not.
Initial models tended to favor the majority class, potentially overlooking examples from the minority class.
To address this issue, the `class_weight='balanced'` parameter was used in both classifiers to assign greater importance to the underrepresented class during training.
Although this approach helps address class imbalance, it does not guarantee that false negative predictions will be minimized. Further evaluation and optimization would be necessary for that objective.

## Potential Applications
Machine learning models of this type could potentially support preventive medicine and healthcare decision-making, for example:
- Supporting the identification of individuals who may require further medical examination.
- Assisting healthcare professionals in analyzing health-related indicators.
- Serving as a foundation for research into decision-support systems.
- Providing a starting point for future mobile health applications or integration into hospital information systems.

**Important:** This project is an academic machine learning exercise and is not intended for clinical diagnosis, medical decision-making, or independent assessment of a patient's health.

## Language
The original university project, including its explanations and analysis, was written in **Serbian** to meet the course requirements. This README provides an English-language description of the project for documentation and portfolio purposes.

## Running the Project
The project was developed in Google Colab.

To explore it:
1. Open the `main.ipynb` notebook.
2. Upload the dataset or configure access to its CSV file.
3. Run the notebook cells sequentially.

The notebook contains the data analysis, preprocessing, model training, and evaluation steps.

---

**Project type:** University Assignment  
**Course:** Artificial Intelligence  
**Implementation:** Python / Google Colab
