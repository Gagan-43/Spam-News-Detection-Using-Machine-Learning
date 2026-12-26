# 📰 Spam News Detection Using Machine Learning

An intelligent **Fake News Detection System** built using Python, Natural Language Processing (NLP), and Machine Learning to classify news articles as **Fake or Real**.

The project analyzes textual content, processes news data, extracts meaningful features, and applies machine learning techniques to identify potentially misleading news.

## 🚀 Project Overview

The rapid spread of misinformation on digital platforms makes it difficult to distinguish authentic news from fake information.

This project aims to address this problem by developing a machine learning-based classification system that analyzes news text and predicts whether an article is Fake or Real.

The model uses text preprocessing, TF-IDF feature extraction, and a Multinomial Naive Bayes classifier to perform classification.

## ✨ Key Features

- **News Classification:** Identifies news articles as Fake or Real.
- **Text Preprocessing:** Cleans and prepares textual data for analysis.
- **NLP Integration:** Uses Natural Language Processing techniques.
- **TF-IDF Vectorization:** Converts text into numerical features.
- **Machine Learning:** Uses Multinomial Naive Bayes for classification.
- **Model Evaluation:** Supports evaluating classification performance.
- **Jupyter Notebook:** Provides an interactive environment for experimentation and analysis.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Development and experimentation |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and model evaluation |
| NLTK | Text preprocessing |
| TF-IDF | Text feature extraction |
| Multinomial Naive Bayes | News classification |
| Matplotlib | Data visualization |

## ⚙️ Machine Learning Workflow

The project follows these steps:

1. **Data Collection:** Load fake and real news datasets.
2. **Data Preprocessing:** Clean text, remove unnecessary characters, and prepare news content.
3. **Feature Extraction:** Apply TF-IDF vectorization to convert text into numerical representations.
4. **Model Training:** Train a Multinomial Naive Bayes classifier.
5. **Model Evaluation:** Evaluate the trained model using appropriate classification metrics.
6. **Prediction:** Classify news articles as Fake or Real.

## 📂 Project Structure

```text
Spam-News-Detection-Using-Machine-Learning/
│
├── Spam News detection and classification.ipynb
│
├── README.md
│
├── true_news_10.csv          # Real news dataset (if included)
│
└── fake_news_extended.csv    # Fake news dataset (if included)
```

*Note: Keep the dataset files in the appropriate location expected by your notebook. They are not currently included in the GitHub repository.*

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Gagan-43/Spam-News-Detection-Using-Machine-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd Spam-News-Detection-Using-Machine-Learning
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open:

`Spam News detection and classification.ipynb`

Run the notebook cells sequentially to execute preprocessing, model training, evaluation, and prediction.

## 📊 Model and Evaluation

The project uses the following machine learning approach:

- **Algorithm:** Multinomial Naive Bayes
- **Feature Extraction:** TF-IDF Vectorization
- **Learning Approach:** Supervised Machine Learning
- **Input:** News article text
- **Output:** Fake News or Real News

Model performance can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

*Actual performance values should be added after verifying the notebook's evaluation results.*

## 🔮 Future Enhancements

- Develop an interactive web application using Streamlit.
- Allow users to enter news articles directly for prediction.
- Save the trained machine learning model for reuse.
- Add prediction confidence visualization where supported.
- Improve model performance using additional ML and NLP techniques.
- Deploy the application using Streamlit Community Cloud.

## 🎯 Project Objective

The primary objective is to explore how Natural Language Processing and Machine Learning can help identify misinformation and improve the reliability of digital news consumption.

## 👨‍💻 Author

**Gagandeep Singh**

B.Tech Computer Science (AI & Robotics)

GitHub: [@Gagan-43](https://github.com/Gagan-43)

---

⭐ If you find this project useful, consider giving this repository a star!

*Developed as a Machine Learning and Natural Language Processing project.*
