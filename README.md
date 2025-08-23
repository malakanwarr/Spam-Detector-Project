# SMS Spam Classifier

## Project Overview
This project implements a machine learning model to classify SMS messages as **spam** or **ham** (not spam). Using natural language processing (NLP) techniques, the model cleans and tokenizes text messages, converts them into numerical features, and applies a Naive Bayes classifier for accurate predictions.

## Features
- Text preprocessing: punctuation removal, stopword filtering, and tokenization.
- Feature extraction using **Bag of Words** and **TF-IDF** transformations.
- Classification using **Multinomial Naive Bayes**.
- Pipeline for streamlined preprocessing and model prediction.

## Results
- **Accuracy:** 96%
- **Ham messages:** Precision & recall ≈ 98%
- **Spam messages:** Precision ≈ 100%, Recall ≈ 69%
- The model effectively identifies spam messages while maintaining a low false positive rate for legitimate messages.

## Tools & Libraries
- Python
- pandas, numpy
- scikit-learn
- nltk
- matplotlib, seaborn

## Usage
1. Clone the repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Run the Jupyter notebook to explore preprocessing, model training, and evaluation.

## Conclusion
This project demonstrates how classical NLP techniques and machine learning can be applied to real-world problems like spam detection, providing a foundation for more advanced text classification projects.
