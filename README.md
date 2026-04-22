# Day-104-TF-IDF

###  Overview

**TF-IDF (Term Frequency – Inverse Document Frequency)** is a technique used in **Natural Language Processing (NLP)** to convert text into **numerical features**.

It helps identify **important words in a document** by reducing the impact of common words like *“the”, “is”, “and”*.

---

##  What is TF-IDF?

TF-IDF measures how important a word is in a document relative to a collection of documents.

---

##  Components of TF-IDF

### 1️ Term Frequency (TF)

Measures how often a word appears in a document.

```text id="tf1"
TF = (Number of times word appears) / (Total words in document)
```

---

### 2️ Inverse Document Frequency (IDF)

Measures how important a word is across all documents.

```text id="idf1"
IDF = log(Total Documents / Number of documents containing the word)
```

---

### 3️ TF-IDF Formula

```text id="tfidf1"
TF-IDF = TF × IDF
```

---

##  Implementation (Python)

```python id="tfidfcode1"
from sklearn.feature_extraction.text import TfidfVectorizer

documents = [
    "I love AI",
    "AI is powerful",
    "I love machine learning"
]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(documents)

print(vectorizer.get_feature_names_out())
print(X.toarray())
```

---

##  Why Use TF-IDF?

- Highlights important words
- Reduces impact of common words
- Converts text into numerical format

---

##  Use Cases

* Text classification
* Search engines
* Document ranking
* Sentiment analysis

---

##  Key Takeaways

- Converts text to numbers
- Identifies important words
- Widely used in NLP tasks

---

