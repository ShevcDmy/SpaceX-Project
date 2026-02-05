🚀 SpaceX Falcon 9 Landing Prediction
📌 Project Overview

This project builds an end-to-end Machine Learning pipeline to predict whether the first stage of a SpaceX Falcon 9 rocket lands successfully after launch.

The project was originally completed as part of a Coursera Data Science specialization and later reworked and expanded with additional feature engineering, model comparison, and performance analysis.

Predicting landing success is important because reusable boosters significantly reduce launch costs, which is a key competitive advantage for SpaceX.

🎯 Project Objectives

Collect and prepare SpaceX launch data

Perform Exploratory Data Analysis (EDA)

Engineer meaningful predictive features

Train and compare multiple Machine Learning models

Evaluate model performance using classification metrics and ROC curves

📊 Dataset

The dataset includes historical Falcon 9 launch records containing:

Flight number

Payload mass

Orbit type

Launch site

Launch coordinates

Landing outcome

Data was collected from publicly available SpaceX launch datasets and processed for machine learning analysis.

🔍 Exploratory Data Analysis

EDA revealed several important patterns:

Landing success increases with launch experience

Payload mass impacts landing probability

Some orbit types are more difficult for booster recovery

Launch site location influences success rate

Visualizations were created using:

Matplotlib

Seaborn

🧪 Feature Engineering

Additional predictive features were created, including:

Payload mass categories

Orbit difficulty scoring

Distance from equator (absolute latitude)

Years since first launch

One-hot encoded categorical launch variables

🤖 Machine Learning Models

The following supervised learning models were trained and compared:

Logistic Regression

Support Vector Machine (SVM)

Decision Tree

Random Forest

Models were evaluated using:

Accuracy

Precision

Recall

F1-Score

ROC Curve & AUC

📈 Results
Key Findings

Landing success strongly correlates with historical launch experience

Orbit type and payload mass significantly affect landing probability

Ensemble methods like Random Forest showed strong predictive performance

Logistic Regression provided interpretable baseline results

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook / Kaggle

📂 Project Structure
spacex-landing-prediction/
│
├── spacex-project.ipynb
├── README.md
└── data/

🚀 Future Improvements

Possible next steps:

Include weather and environmental launch data

Implement time-series aware validation

Apply advanced ensemble or boosting algorithms

Perform hyperparameter optimization

Deploy prediction model as a web application

👨‍💻 Author

Dmytro Shevchuk
Laboratory/Test Engineer transitioning into Data Science and R&D roles.
