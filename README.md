# Search Engine for Academic Papers on arXiv

Full-fledged information retrieval system that can find relevant articles from arXiv using Boolean queries, phrase proximity search, TF-IDF ranking, and text laws visualization.

## Main features

- Data collection up to 2,000 papers using arXiv API
- Preprocessing (tokenizing, removing stop words, stemming, removing punctuation)
- Inverted index
- Boolean search with AND/OR
- Phrase search
- Proximity search
- TF-IDF search and ranking using cosine similarity
- Visualization of text laws (Zipf's law and Benford's law)

## Directory structure
ir-system-for-academic-papers/
├── Data/
│ ├── arxiv_papers.json
│ └── preprocessed.json
├── Resources/
│ ├── queries.txt
│ └── stopwords.txt
├── main.ipynb
├── requirements.txt
└── README.md


## Quick start guide

1. Install dependencies
   ```
   pip install -r requirements.txt
   ```
2. Open Jupyter notebook
   ```
   jupyter notebook main.ipynb
   ```
3. Execute each cell in order

## Sample searches
Boolean query (AND):
```
boolean_and(['deep', 'learning', 'neural'])
```
Proximity query
```
proximity_search(['neural', 'network'], max_distance=5)
```
TF-IDF rank search
```
tf_idf_search(['machine', 'learning', 'classification'])
```

## Software stack

- Python 3.11+
- Requests
- Pandas
- Matplotlib
- NumPy
- Jupyter Notebook