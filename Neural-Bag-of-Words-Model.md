## Neural `Bag-of-Words` Model for Sentiment Analysis

Movie reviews can be classified as either favorable or not. The evaluation of movie review text
is a classification problem often called sentiment analysis. A popular technique for developing
sentiment analysis models is to use a bag-of-words model that transforms documents into vectors
where each word in the document is assigned a score.

## Contents
1. Movie Review Dataset
2. Data Preparation
3. Bag-of-Words Representation
4. Sentiment Analysis Models
5. Comparing Word Scoring Methods
6. Predicting Sentiment for New Reviews

### Movie Review Polarity Dataset
Movie Review Polarity Dataset. http://www.cs.cornell.edu/people/pabo/movie-review-data/review_polarity.tar.gz

### Data Preparation
1. Separation of data into training and test sets.
2. Loading and cleaning the data to remove punctuation and numbers.
3. Defining a vocabulary of preferred words.

### Bag-of-Words Representation

### Sentiment Analysis Models

### Comparing Word Scoring Methods
The `texts_to_matrix()` function for the Tokenizer in the Keras API provides 4 different methods for scoring words; they are:
- `binary` Where words are marked as present (1) or absent (0).
- `count` Where the occurrence count for each word is marked as an integer.
- `tfidf` Where each word is scored based on their frequency, where words that are common
across all documents are penalized.
- `freq` Where words are scored based on their frequency of occurrence within the document.

### Predicting Sentiment for New Reviews