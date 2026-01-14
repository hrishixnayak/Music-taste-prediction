📌 Project Overview

Music streaming platforms rely heavily on personalization.
In this project, we build a machine learning model that predicts a user’s preferred music genre or taste using historical listening data and song features.

The goal is to:

Analyze user music behavior

Extract meaningful patterns

Train a model that predicts music preferences accurately

🧠 Problem Statement

Given user listening data and song attributes, can we predict:

Preferred genre

Music mood

Listening category (e.g., energetic, calm, focus, party)

📊 Dataset

The dataset includes features such as:

User age / demographics (if available)

Listening frequency

Genre history

Audio features (tempo, energy, loudness, danceability)

User feedback (likes / skips)

📌 Dataset used is either publicly available or synthetically generated for learning purposes.

⚙️ Technologies Used

Python

Pandas – data manipulation

NumPy – numerical operations

Matplotlib / Seaborn – data visualization

Scikit-learn – machine learning models

Jupyter Notebook

🔍 Exploratory Data Analysis (EDA)

Key analysis includes:

Genre popularity distribution

Correlation between audio features

User listening patterns

Feature importance analysis

🤖 Machine Learning Models

Models implemented:

Logistic Regression

K-Nearest Neighbors (KNN)

Decision Tree / Random Forest (if used)

Support Vector Machine (optional)

Model performance is evaluated using:

Accuracy score

Confusion matrix

Classification report

📈 Results

The model successfully predicts music taste with good accuracy

Audio features like energy, tempo, and danceability play a major role

Demonstrates real-world applicability for recommendation systems
