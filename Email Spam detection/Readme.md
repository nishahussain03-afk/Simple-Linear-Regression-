
# Email Spam Detection

## Project Overview
Email Spam Detection is a Machine Learning project that identifies whether a message is Spam or Ham (Not Spam).

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
SMS Spam Collection Dataset from Kaggle.

## Machine Learning Algorithm
Multinomial Naive Bayes

## Feature Extraction
TF-IDF (Term Frequency-Inverse Document Frequency)

## Project Workflow
1. Load the dataset.
2. Explore the dataset.
3. Clean and preprocess the data.
4. Convert text into numerical features using TF-IDF.
5. Split the dataset into training and testing data.
6. Train the Naive Bayes model.
7. Predict spam and ham messages.
8. Evaluate model performance.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## How to Run

1. Clone the repository.
2. Install the required libraries.

```bash
python -m pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Open Email_Spam_Detection.ipynb.
5. Run all cells.

## Output
The model classifies messages into:
- Spam
- Ham (Not Spam)

## Conclusion
This project demonstrates how Machine Learning and Natural Language Processing can be used to detect spam messages using TF-IDF feature extraction and the Naive Bayes classification algorithm.
