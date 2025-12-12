Titanic Survival Prediction using Logistic Regression

This project builds a binary classification model to predict whether a passenger survived the Titanic disaster. The model uses Logistic Regression and several engineered features from the dataset to learn survival patterns.

🔍 Features Used

Passenger class (pclass)

Gender (sex)

Age (age)

Fare (fare)

Number of siblings/spouses aboard (sibsp)

Number of parents/children aboard (parch)

Missing ages are filled using the mean, and all features are standardized using StandardScaler.

📈 Model

A Logistic Regression classifier is trained on the processed dataset.
Accuracy achieved on the training data: ~80%.

🎯 Decision Boundary Visualization

For interpretability, the decision boundary is visualized in a 2-D projection using:

x-axis: scaled passenger class

y-axis: scaled fare

Other features are fixed at their median values to generate a 2-dimensional slice of the 6-dimensional logistic regression boundary.

📚 What This Project Shows

Basic ML preprocessing (cleaning, encoding, scaling)

Training a logistic regression model

Evaluating prediction accuracy

Visualizing a decision boundary for a multidimensional classifier
