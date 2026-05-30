# 🛡️ Phishing Email Detection Model

## Overview

This project is a Machine Learning-based Phishing Email Detection System developed using Python, Scikit-learn, and Flask. The system analyzes email content and classifies emails as either **Phishing** or **Safe**.

The project uses Natural Language Processing (NLP) techniques with TF-IDF vectorization and Logistic Regression to identify potentially malicious emails.

---

## Features

* Detects phishing emails in real time
* Classifies emails as Phishing or Safe
* Uses Machine Learning with Scikit-learn
* TF-IDF text feature extraction
* Logistic Regression classifier
* Web-based interface using Flask
* Displays prediction results instantly
* Easy to train and extend with larger datasets

---

## Technologies Used

* Python
* Flask
* Pandas
* NumPy
* Scikit-learn
* Joblib
* HTML
* CSS

---

## Project Structure

```text
Phishing Email Detection Model
│
├── app.py
├── train_model.py
├── dataset.csv
├── requirements.txt
├── phishing_model.pkl
├── vectorizer.pkl
├── README.md
│
├── templates
│   └── index.html
│
└── static
    └── style.css
```

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/surajrai1390p-hue/Phishing-Email-Detection-Model.git
```

2. Open the project folder:

```bash
cd Phishing-Email-Detection-Model
```

3. Install required libraries:

```bash
pip install -r requirements.txt
```

---

## Train the Model

Run:

```bash
python train_model.py
```

This will generate:

```text
phishing_model.pkl
vectorizer.pkl
```

---

## Run the Application

Start the Flask server:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Example Phishing Email

```text
Your account has been suspended.
Click here immediately to verify your password.
```

Expected Output:

```text
PHISHING EMAIL DETECTED
```

---

## Example Safe Email

```text
Hello Team,

Please find attached the project report.

Regards
```

Expected Output:

```text
SAFE EMAIL
```

---

## Machine Learning Workflow

1. Load email dataset
2. Preprocess email text
3. Convert text into numerical features using TF-IDF
4. Train Logistic Regression model
5. Save trained model using Joblib
6. Predict whether incoming emails are phishing or safe

---

## Future Improvements

* Larger training datasets
* Deep Learning models (LSTM/BERT)
* Email header analysis
* URL reputation checking
* Browser extension integration
* Gmail API support

---

## Author

akash patel

## License

This project is developed for educational and internship purposes.
