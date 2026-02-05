🚀 SpaceX Falcon 9 Landing Prediction
📌 Project Overview

This project builds an end-to-end Machine Learning pipeline to predict whether the first stage of a SpaceX Falcon 9 rocket lands successfully after launch.
The project is a reworked and expanded version of a Data Science project originally completed during a Coursera specialization, enhanced with additional feature engineering, model comparison, and performance evaluation.

🔗 Live Project

👉 Main Kaggle Notebook (Full Implementation):
https://www.kaggle.com/code/dmytroshevchuk108/spacex-project

This Kaggle notebook contains:
- Complete data pipeline
- Visualizations
- Model training
- Evaluation results
- Final conclusions

🎯 Project Objectives
- Collect and prepare SpaceX launch data
- Perform Exploratory Data Analysis (EDA)
- Engineer predictive features
- Train multiple Machine Learning models
- Compare model performance

📊 Dataset Description
- The dataset contains historical Falcon 9 launch records including:
-  Flight number
- Payload mass
- Orbit type
- Launch site
- Launch coordinates
- Booster landing success
The data was cleaned and transformed to support supervised learning.

🔍 Exploratory Data Analysis
Key findings from EDA:
✅ Landing success improves with launch experience
✅ Payload mass influences landing probability
✅ Orbit type impacts mission difficulty
✅ Launch site location affects success rates

🧪 Feature Engineering
- Custom features were introduced to improve prediction quality:
- Payload mass categories
- Orbit difficulty scoring
- Absolute latitude (distance from equator)
- Years since first Falcon 9 launch
- One-hot encoding of categorical variables

🤖 Machine Learning Models

The following models were trained and compared:
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest

📈 Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC Curve and AUC

Key Insights:
- Launch experience is the strongest predictor of landing success
- Orbit type and payload mass significantly influence outcomes
- Random Forest delivered strong predictive performance
- Logistic Regression provided interpretable baseline results

🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebooks

🚀 Future Improvements
- Include weather and environmental launch data
- Apply time-series aware validation
- Explore gradient boosting models
- Deploy model as an interactive application

👨‍💻 Author

Dmytro Shevchuk
Laboratory/Test Engineer transitioning toward Data Science and R&D roles with interests in Machine Learning and Aerospace applications.
