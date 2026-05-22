# NLP Labs Quick Revision (expt2 to expt13)

## Expt II: NLTK Text Processing Basics (Tokenization and Corpus Setup)
File: `expt2.ipynb`

Libraries used:
- `nltk`
- `nltk.book`
- `nltk.tokenize` (`word_tokenize`, `sent_tokenize`)
- `nltk.text` (`Text`)

Downloaded files:
- NLTK `book` corpus via `nltk.download('book')`

## Expt III: Lexical Analysis (Token Count and Frequency)
File: `expt3.ipynb`

Libraries used:
- `nltk.tokenize` (`word_tokenize`)

Downloaded files:
- None

## Expt IV: Stopword Removal, Stemming, and Lemmatization
File: `expt4.ipynb`

Libraries used:
- `nltk.tokenize` (`word_tokenize`, `sent_tokenize`)
- `nltk.corpus` (`stopwords`)
- `nltk.stem` (`PorterStemmer`, `WordNetLemmatizer`)

Downloaded files:
- None explicitly in notebook

## Expt V: One-Hot Encoding for Text Tokens
File: `expt5.ipynb`

Libraries used:
- `nltk.tokenize` (`word_tokenize`)
- `sklearn.preprocessing` (`OneHotEncoder`)

Downloaded files:
- None

## Expt VI: Bag-of-Words using CountVectorizer
File: `expt6.ipynb`

Libraries used:
- `sklearn.feature_extraction.text` (`CountVectorizer`)

Downloaded files:
- None

## Expt VII: TF-IDF Vectorization
File: `expt7.ipynb`

Libraries used:
- `sklearn.feature_extraction.text` (`TfidfVectorizer`)

Downloaded files:
- None

## Expt VIII: Sentence Similarity using TF-IDF + Cosine Similarity
File: `expt8.ipynb`

Libraries used:
- `nltk.tokenize` (`word_tokenize`, `sent_tokenize`)
- `nltk.corpus` (`stopwords`)
- `sklearn.feature_extraction.text` (`TfidfVectorizer`)
- `sklearn.metrics.pairwise` (`cosine_similarity`)

Downloaded files:
- None

## Expt IX: Text Classification with Multinomial Naive Bayes
File: `expt9.ipynb`

Libraries used:
- `pandas`
- `nltk.tokenize` (`word_tokenize`, `sent_tokenize`)
- `nltk.corpus` (`stopwords`)
- `sklearn.feature_extraction.text` (`CountVectorizer`)
- `sklearn.model_selection` (`train_test_split`)
- `sklearn.naive_bayes` (`MultinomialNB`)
- `sklearn.metrics` (`accuracy_score`)

Downloaded files:
- None

## Expt X: POS Tagging with Hidden Markov Model (HMM)
File: `expt10.ipynb`

Libraries used:
- `nltk.corpus` (`treebank`, `stopwords`)
- `nltk.tag` (`hmm`, `pos_tag`)

Downloaded files:
- None

## Expt XI: Named Entity Recognition (NER) with NLTK
File: `expt11.ipynb`

Libraries used:
- `nltk`
- `nltk.tokenize` (`word_tokenize`)
- `nltk` (`pos_tag`, `ne_chunk`)

Downloaded files:
- NLTK `punkt`
- NLTK `averaged_perceptron_tagger`
- NLTK `maxent_ne_chunker`
- NLTK `words`
- NLTK `stopwords`

## Expt XII: Chatbot (Rule-Based + TF-IDF Retrieval)
File: `expt12.ipynb`

Libraries used:
- `nltk.chat.util` (`Chat`, `reflections`)
- `nltk.tokenize` (`word_tokenize`)
- `sklearn.feature_extraction.text` (`TfidfVectorizer`)
- `sklearn.metrics.pairwise` (`cosine_similarity`)

Downloaded files:
- None

## Expt XIII: Statistical Machine Translation (IBM Model 2)
File: `expt13.ipynb`

Libraries used:
- `nltk.translate` (`IBMModel2`, `AlignedSent`)

Downloaded files:
- None
