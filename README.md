# Phishing Email Detection Using Machine Learning

## Project Overview

This project uses Machine Learning and Scikit-learn to detect phishing emails based on extracted email features such as word count, links, spelling errors, urgent keywords, and email statistics.

The model classifies emails as:
- Phishing
- Safe

## Features

- Email phishing detection
- Machine Learning classification
- Random Forest algorithm
- Accuracy calculation
- Confusion matrix generation
- Classification report generation

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset Features

The dataset contains:
- Number of words
- Number of unique words
- Stopwords count
- Number of links
- Email addresses count
- Spelling errors
- Urgent keywords
- Label

## How to Run

Install required libraries:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python train_model.py
```

## Output

The program displays:
- Accuracy Score
- Confusion Matrix
- Classification Report

## Expected Outcome

The Machine Learning model successfully classifies phishing and safe emails using extracted email features with good accuracy.

## Author

Pravalika G