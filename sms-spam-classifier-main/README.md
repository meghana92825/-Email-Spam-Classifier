
# SMS Spam Detection using Machine Learning

## Project Overview

This project is a Machine Learning based SMS Spam Detection System that classifies text messages as Spam or Ham (Not Spam).
The model is trained using a dataset of SMS messages and uses Natural Language Processing (NLP) techniques to analyze text and predict whether a message is spam.

This project demonstrates the use of Machine Learning, Text Processing, and Data Visualization in Python.


## Technologies Used

* Python
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* NLTK (Natural Language Toolkit)
* Streamlit (for web application interface)


## Dataset

The dataset used is SMS Spam Collection Dataset containing labeled SMS messages.

Dataset columns:

* label – Message type (Spam or Ham)
* message – Actual SMS content

Example:

| Label | Message                               |
| ----- | ------------------------------------- |
| ham   | I'm going to attend the meeting today |
| spam  | Congratulations! You won a free prize |


## Machine Learning Process

1. Data Collection
2. Data Preprocessing
3. Text Cleaning and Tokenization
4. Feature Extraction using TF-IDF Vectorization
5. Train-Test Split
6. Model Training using Naive Bayes Classifier
7. Model Evaluation using Accuracy Score
8. Spam Prediction


## Project Structure

sms-spam-classifier/
│
├── app.py                     # Web application for spam prediction
├── sms-spam-detection.ipynb   # Jupyter Notebook for model training
├── spam.csv                   # Dataset
├── model.pkl                  # Trained machine learning model
├── vectorizer.pkl             # TF-IDF vectorizer
├── requirements.txt           # Python libraries required
└── README.md                  # Project documentation


## Installation

Clone the repository or download the project folder.

Install required libraries:

pip install -r requirements.txt

Or install manually:

pip install pandas numpy scikit-learn nltk streamlit matplotlib


## How to Run the Project

### Run in Jupyter Notebook

Open the notebook file:

sms-spam-detection.ipynb

Run all cells to train the model and test predictions.

### Run the Web Application

Open terminal in project folder and run:

streamlit run app.py


Then open the browser and go to:

http://localhost:8501

Enter any SMS message to check whether it is Spam or Not Spam.


## Example Prediction

Input Message:


Congratulations! You have won a free lottery ticket.

Output:


Spam


## Model Used

The project uses the **Multinomial Naive Bayes Classifier**, which is commonly used for text classification tasks such as spam detection.

## Applications

* Email spam filtering
* SMS spam detection
* Social media message filtering
* Fraud message identification


## Future Improvements

* Improve model accuracy using advanced algorithms
* Add deep learning models
* Deploy the project on cloud platforms
* Improve user interface


## Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be used to automatically detect spam messages and help users avoid fraudulent or unwanted SMS messages.

