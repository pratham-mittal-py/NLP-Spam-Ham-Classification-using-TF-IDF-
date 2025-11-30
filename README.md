Spam Ham Classification Using BOW and TF-IDF with Machine Learning

This project implements a spam detection system using Natural Language Processing techniques. It uses the SMS Spam Collection dataset to train a classifier that can distinguish between spam and ham messages.

Techniques Used:
- Text preprocessing (cleaning, lowercasing, stemming, stopword removal)
- Bag of Words (BOW) and Term Frequency-Inverse Document Frequency (TF-IDF) vectorization
- Multinomial Naive Bayes classifier
- Model evaluation using accuracy, precision, recall, and F1-score

Dataset:
- Source: UCI SMS Spam Collection
- Format: Tab-separated values (TSV)
- Columns: label (ham/spam), message

How to Run:
1. Clone the repository
2. Create and activate a virtual environment:
   python -m venv venv
   venv\Scripts\activate  # Windows
   source venv/bin/activate  # macOS/Linux
3. Install dependencies:
   pip install -r requirements.txt
4. Open the Jupyter notebook:
   jupyter notebook "27.2-Spam Ham Classification Project Using BOW And TFIDF And ML.ipynb"
5. Run all cells to train and test the model
6. Use the interactive prediction loop at the end to classify your own messages

Dependencies:
- pandas
- numpy
- scikit-learn
- nltk
- Flask (optional, not used in current version)

Note:
The model achieves ~98% accuracy on the test set. Precision for spam is 82%, indicating some false positives. The preprocessing step removes non-alphabetic characters, which may affect performance on messages containing numbers or symbols.

Author: Pratham Mittal