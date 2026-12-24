# Autocomplete and Autocorrect Analysis Using NLP

## Project Overview
This project focuses on developing basic Autocomplete and Autocorrect systems using Natural Language Processing (NLP) techniques in Python.

The Autocomplete system predicts the next possible word based on previously entered words using Bigram and Trigram language models. The Autocorrect system identifies and suggests corrections for misspelled words using Edit Distance.

## Objectives
- Perform text preprocessing and cleaning.
- Analyze word frequency in a text corpus.
- Build a Bigram-based autocomplete model.
- Build a Trigram-based autocomplete model.
- Develop an autocorrect system using Edit Distance.
- Compare Bigram and Trigram autocomplete performance.
- Evaluate autocomplete using Recall@5.
- Evaluate autocorrect using exact-match accuracy.

## Dataset
- **Dataset:** Brown Corpus
- **Source:** NLTK Natural Language Toolkit
- **Description:** A collection of English text samples from different categories.

The dataset is accessed directly through the NLTK library.

## Technologies Used
- Python
- Pandas
- NumPy
- NLTK
- Matplotlib
- Seaborn
- Google Colab

## Methodology

### 1. Text Preprocessing
- Convert text into lowercase.
- Remove non-alphabetic characters.
- Tokenize sentences into words.

### 2. Word Frequency Analysis
Calculate word frequencies and identify the most frequently occurring words.

### 3. Bigram Autocomplete
Use the previous word to predict the next possible word based on word frequency.

### 4. Trigram Autocomplete
Use the previous two words to predict the next possible word.

### 5. Autocorrect
Use Edit Distance to identify the closest matching words from the vocabulary and suggest corrections.

### 6. Model Evaluation
- Autocomplete: Recall@5
- Autocorrect: Exact-match accuracy

## Project Outputs

The following CSV files are generated:

1. Word_Frequency_Analysis.csv
2. Bigram_Autocomplete_Results.csv
3. Trigram_Autocomplete_Results.csv
4. Autocorrect_Results.csv
5. Autocomplete_Model_Comparison.csv
6. Autocomplete_Performance.csv

## Conclusion
This project demonstrates how Natural Language Processing techniques can be used to develop basic autocomplete and autocorrect systems.

Bigram and Trigram models provide next-word suggestions based on context, while Edit Distance helps identify possible spelling corrections.

The project provides a practical introduction to language modeling and spelling correction using Python.

## Author
Data Analytics Internship Project – OASIS INFOBYTE
