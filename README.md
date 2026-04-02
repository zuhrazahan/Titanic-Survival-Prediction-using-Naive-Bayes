 Titanic Survival Prediction using Naive Bayes
📌 Project Overview

This project predicts whether a passenger survived the Titanic disaster using the Naive Bayes Machine Learning algorithm. It is a beginner-friendly classification project that demonstrates data preprocessing, training, and prediction.

🎯 Objective

To build a model that predicts survival (Survived = 1 or 0) based on features like:

Passenger Class (Pclass)
Gender (Sex)
Age
Fare
🛠️ Technologies Used
Python 🐍
Pandas
NumPy
Scikit-learn
Google Colab
📂 Dataset
File used: titanicsurvival.csv
Contains passenger details such as:
Pclass
Sex
Age
Fare
Survived
⚙️ Steps Performed
1. Import Libraries

Basic libraries like pandas and numpy are used for data handling.

2. Load Dataset

Dataset is uploaded and read using pandas.

3. Data Preprocessing
Converted categorical data (Sex) into numerical:
female → 0
male → 1
Handled missing values in Age using mean.
4. Feature Selection
Input features (X): All columns except Survived
Output (Y): Survived
5. Train-Test Split

Dataset is split into:

75% Training data
25% Testing data
6. Model Training

Used Gaussian Naive Bayes from sklearn:

from sklearn.naive_bayes import GaussianNB
model = GaussianNB()
model.fit(X_train, y_train)
7. Prediction

User inputs:

Pclass
Gender
Age
Fare

Model predicts survival outcome.

8. Model Evaluation

Accuracy is calculated using:

from sklearn.metrics import accuracy_score
📊 Sample Output
Accuracy of the Model: 78%

(Accuracy may vary depending on dataset)

▶️ How to Run
Open in Google Colab
Upload titanicsurvival.csv
Run all cells
Enter input values when prompted
💡 Example Input
Enter Person's Pclass number: 3
Enter Person's Gender 0-female 1-male: 1
Enter Person's Age: 22
Enter Person's Fare: 7.25
🚀 Future Improvements
Use more features (Cabin, Embarked)
Try other algorithms (Logistic Regression, Decision Tree)
Improve accuracy with feature engineering
Deploy as a web app
