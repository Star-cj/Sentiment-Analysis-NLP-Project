🧠 Sentiment Analysis NLP Project

📌 Project Overview

This project is an end-to-end Natural Language Processing (NLP) solution for performing sentiment analysis on text data. It classifies text into sentiment categories (e.g., Positive, Negative, Neutral) using multiple machine learning models and selects the best-performing model for deployment.

The project demonstrates the full machine learning workflow:

- Data preprocessing
- Text cleaning
- Feature engineering (TF-IDF)
- Model training & evaluation
- Hyperparameter tuning
- Model deployment readiness

---

🎯 Objectives

- Build a robust sentiment classification system
- Compare multiple machine learning algorithms
- Optimize performance using hyperparameter tuning
- Create a reusable and production-ready pipeline

---

📂 Project Structure

├── Analysis.ipynb          # Main Jupyter Notebook
├── sentiment_pipeline.pkl  # Saved trained pipeline
├── your_dataset.csv        # Dataset (user-provided)
├── README.md               # Project documentation

---

⚙️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- WordCloud
- Joblib

---

🔍 Data Preprocessing

The dataset undergoes several preprocessing steps:

✅ Text Cleaning

- Lowercasing
- Removing URLs, mentions, hashtags
- Removing punctuation and numbers
- Removing extra whitespace

✅ Handling Imbalanced Data

- Rare classes (less than 10 samples) are removed

✅ Label Encoding

- Sentiment labels converted to numeric format

---

🧪 Feature Engineering

We use TF-IDF (Term Frequency–Inverse Document Frequency):

- Max features: 15,000
- N-grams: (1,2)

This converts text into numerical vectors suitable for machine learning models.

---

🤖 Models Implemented

The project compares multiple models:

- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)
- Random Forest
- XGBoost
- LightGBM

---

📊 Model Evaluation

Models are evaluated using:

- Accuracy Score
- F1-Score (weighted)
- Classification Report

Visualization:

- Bar chart comparing model performance

---

🔧 Hyperparameter Tuning

RandomizedSearchCV is used to optimize:

- Random Forest parameters:
  - n_estimators
  - max_depth
  - min_samples_split

---

🏆 Best Model Selection

The best-performing model is selected based on accuracy and used for final predictions.

---

🔁 Pipeline (Production Ready)

A Scikit-learn Pipeline is used to combine:

- TF-IDF Vectorizer
- Logistic Regression model

This ensures:

- Cleaner code
- Easier deployment
- Reusability

---

💾 Model Saving

The trained pipeline is saved using Joblib:

sentiment_pipeline.pkl

---

🔮 Prediction Example

predict_sentiment("I love this product!")

Output:

Positive

---

▶️ How to Run the Project

1. Clone Repository

git clone https://github.com/Star-cj/Sentiment-Analysis-NLP-Project.git
cd sentiment-analysis

2. Install Dependencies

pip install -r requirements.txt

Or manually:

pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm wordcloud joblib

3. Run Notebook

jupyter notebook Analysis.ipynb

---

📈 Possible Improvements

- Use Deep Learning models (LSTM, BERT)
- Perform advanced text preprocessing (lemmatization, stopword removal)
- Add model explainability (SHAP, LIME)
- Deploy as a web app (Flask / FastAPI)
- Use cross-validation for all models

---

🚀 Future Work

- Build a REST API for real-time predictions
- Deploy on cloud platforms (AWS, Azure, GCP)
- Integrate with a frontend UI

---

👨‍💻 Author

CHIGOZIE EMEAFU

---

📜 License

This project is open-source and available under the MIT License.

---

🙌 Acknowledgements

- Scikit-learn documentation
- Open-source NLP community
- Dataset providers
