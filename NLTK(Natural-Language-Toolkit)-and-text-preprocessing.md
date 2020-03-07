### What is nltk?
It stands for [Natural Language Toolkit](https://www.nltk.org/). Textbook for Python2 is available [here](http://www.datascienceassn.org/sites/default/files/Natural%20Language%20Processing%20with%20Python.pdf)

### What tasks can be done with nltk?
You can access the corpus, process strings, collocation discovery(t-test, chi-squared, point wise mutual information), Part of speech tagging, classification, chunking, parsing, semantic interpretation, evaluation metrics, probability and estimation.

### What is lexical analysis?
Lexical analysis, lexing or tokenization is the process of converting a sequence of characters into a sequence of tokens. Tokens are strings with an assigned and an identified meaning. A program that performs lexical analysis may be termed a lexer, tokenizer.

### What are the various text preprocessing techniques?
Tokenization, Stop word removal, Lemmatization and Stemming.

### What is the idea behind text preprocessing?
In order to retrieve useful information from a corpora of text, we do text preprocessing. So, we need to decide which documents in a collection should be retrieved to satisfy a user's need for information. A user has a query, which contain one or more search term, plus some additional information, like weight associated with that word. Hence the retrieval decision is made by comparing the terms of the query with the index terms(important words) appearing in the document itself. 

The decision may be binary, whether to retrieve or reject, or it may involve estimating the degree of relevance that the document has to the query.

Often, the words that appear in documents and in queries have many structural variants. So before information retrieval from the documents, the data preprocessing techniques are applied on the target data set to reduce the size of the data which will eventually increase the effectiveness of the Information Retrieval System.

### What are the steps for text-preprocessing?
1. Begin by removing the html tags.
2. Remove any punctuations or limited set of special characters like , or . or # etc.
3. Check if the word is made up of english letters and is not alpha-numeric.
4. Check to see if the length of the word is greater than 2 (as it was researched that there is no adjective in 2-letters).
5. Convert the word to lowercase.
6. Remove Stopwords.
7. Finally Snowball Stemming the word (it was obsereved to be better than Porter Stemming.
[Follow the complete steps here](https://github.com/dataenthusiast092/instruction-notebooks/blob/master/Amazon%20Fine%20Food%20Reviews%20Analysis.ipynb)

### What is tokenization?
It is the process of breaking a stream of text into words, phrases, symbols, or other meaningful elements called tokens. It is to figure out words in a sentence. The list of tokens becomes input for further processing such as parsing or text mining.

The main use of tokenization is identifying the meaningful keywords.

It is useful both in linguistics and computer science where it forms part of lexical analysis. 

### What are stop words and why we remove it from the text?
Stop words are those which re-occur very frequently and are meaningless as they are used to join words together in a sentence. Since they don't contribute to the context or content of textual documents, their presence in text mining presents an obstacle in understanding the content of the documents. Some of the category of stop words are: numbers, date formats and most common words like preposition, articles and pro-nouns, which can be eliminated. 

Some examples of stop words are: and, are, this, [etc](https://gist.github.com/sebleier/554280). They are not useful in classification of documents, so they must be removed.

### What is meant by Lemmatization?
Lemmatisation is the algorithmic process of determining the lemma of a word based on its intended meaning. Lemmatization depends on correctly identifying the intended part of speech and meaning of a word in a sentence, as well as within the larger context surrounding that sentence, such as neighboring sentences or even an entire document. 

For eg: beautiful and beautifully are lemmatised to beautiful and beautifully respectively without changing the meaning of the words. But, good, better and best are lemmatised to good since all the words have similar meaning.

### What is meant by stemming?
Stemming is a process of reducing words to its root form even if the root has no dictionary meaning. 

For eg: beautiful and beautifully will be stemmed to beauti which has no meaning in English dictionary.(Every term is reduced to the root term)

### What will be the lemmatised word for tasty and tasteless?
```
nltk.download('wordnet')
lemmatizer = WordNetLemmatizer()

print(lemmatizer.lemmatize("tasty"))
tasty
print(lemmatizer.lemmatize("tasteless"))
tasteless 
```

### What will be the lemmatised word for studies and studying?
```
print(lemmatizer.lemmatize("studies"))
study
print(lemmatizer.lemmatize("studying"))
studying 
```