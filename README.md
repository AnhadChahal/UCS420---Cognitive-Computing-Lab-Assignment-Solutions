# UCS420 — Cognitive Computing Lab Assignment Solutions

Solutions to the lab assignments for **UCS420: Cognitive Computing** at Thapar Institute of Engineering and Technology. Each assignment is a Jupyter notebook that has already been run, so its outputs are visible without running it again.

## Author

| | |
|---|---|
| **Name** | Anhad Singh Chahal |
| **Roll Number** | 1024170202 |
| **Group** | 3Q22 |

## Assignments

| # | Topic | Highlights |
|---|---|---|
| 01 | Python Basics | Variables, control flow, functions, loops |
| 02 | Lists, Tuples, Sets & Dictionaries | List operations, tuple functions, prime filtering, set algebra, dictionary key renaming |
| 03 | Pandas I | DataFrame creation, `loc` / `iloc`, CSV I/O (Iris), employee dataset analysis, filtering, derived columns |
| 04 | Cognitive FAQ System (Nova 2.0) | Roll-number-personalised knowledge base, keyword-based hypothesis scoring, tie handling, `groupby` |
| 05 | NumPy I | Array operations, mode and indices, `linspace`, attributes, `reshape` vs `resize`, transpose |
| 06 | NumPy II | Vectorisation, Boolean indexing, axis-wise aggregation, views vs copies, `flatten` vs `ravel`, OLS regression |
| 07 | NLP I — Text Preprocessing | Tokenisation, stopwords, regex extraction, custom `RegexpTokenizer`, stemming vs lemmatisation, TTR, Zipf's law |
| 08 | NLP II — Features, Sentiment & Generation | Bag of Words, TF-IDF, Jaccard and cosine similarity, TextBlob / VADER sentiment, word cloud, LSTM text generation |
| 09 | Vision-based Cognitive System | LandingLens (Landing AI): medicine-label reader and emotion-aware assistant |
| 10 | Healthcare Cognitive Assistant | Heart Health Information Assistant: corpus, taxonomy, ontology, TF-IDF + classifier, rule-based reasoning, interactive interface |

## Repository Structure

```
.
├── assignment-01/ … assignment-10/   # one folder per assignment (notebook + any data files)
└── README.md
```

Some notebooks read or write their own data files, which are stored in the same folder:
- **03:** `Iris.csv`, `employees.csv`
- **04:** `1024170202_faq_data.csv`
- **07:** a dataset generated from the roll number

## Tech Stack

Python 3 · Jupyter / Google Colab · NumPy · Pandas · Matplotlib · NLTK · scikit-learn · TextBlob · VADER · WordCloud · TensorFlow / Keras · LandingLens

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/AnhadChahal/UCS420---Cognitive-Computing-Lab-Assignment-Solutions.git
   cd UCS420---Cognitive-Computing-Lab-Assignment-Solutions
   ```

2. Install the dependencies:

   ```bash
   pip install numpy pandas matplotlib nltk scikit-learn textblob vaderSentiment wordcloud tensorflow ipywidgets
   ```

3. Open a notebook in Jupyter, or upload it to [Google Colab](https://colab.research.google.com):

   ```bash
   jupyter notebook
   ```

4. Run the cells in order. The NLP notebooks download the NLTK data they need on their first run.

## Contact

Maintainer: [@AnhadChahal](https://github.com/AnhadChahal). Open an issue for any questions or corrections.
