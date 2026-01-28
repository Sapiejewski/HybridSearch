# Hybrid Document Search Engine (Wolne Lektury) – BM25 + FAISS

A simple search engine project that allows querying the content of selected text documents (books from the Wolne Lektury service) and returns the most relevant fragments based on a **hybrid approach**:
- **keyword search (BM25)** – lexical matching,
- **vector / semantic search (FAISS + embeddings)** – semantic matching,
- combining results through **EnsembleRetriever**.

The project intentionally **does not include input data cleaning/normalization** — it works directly on downloaded `.txt` files.

---

## Features

- Downloading specified `.txt` books from Wolne Lektury to the `books/` folder
- Loading documents into `LangChain Document` format
- Splitting texts into larger fragments (chunking) using `SpacyTextSplitter`
- Search:
  - **BM25** with tokenization via `pl_core_news_sm`
  - **FAISS** with `JakubJanusz/roberta-8k-ownRep` embeddings
- Hybrid combination of results (BM25 + FAISS) through `EnsembleRetriever`
- Simple terminal interface (CLI): user enters a question, and the program returns top fragments + metadata (doc_id, chunk_id)

---

## Technologies / Libraries

- Python 3.x
- `langchain`, `langchain-community`, `langchain-text-splitters`
- `rank-bm25`
- `spacy` + Polish language model `pl_core_news_sm`
- `faiss` (via `langchain_community.vectorstores.FAISS`)
- Embeddings: `JakubJanusz/roberta-8k-ownRep` (HuggingFace)
- `requests` (file downloading)

> The project does not use `OpenAIEmbeddings` or `Morfeusz`, among others (environment/resource limitations).

---

## Data

The source of documents are public TXT files downloaded directly from:
- Wolne Lektury (`wolnelektury.pl`)

Example downloaded titles:
- *Przedwiośnie* (Early Spring)
- *Latarnik* (The Lighthouse Keeper)
- *Siłaczka* (The Strong Woman)
- *Pan Tadeusz* (Sir Thaddeus)
- *Mały Książę* (The Little Prince)
- *Tatry* (The Tatras)
- *Rok 1984* (1984)

The list of URLs is located in the code in the `books_urls` variable.

---

## How Does the Search Work?

### 1) Downloading and Loading Documents
The script downloads `.txt` files to the `books/` directory, then loads them using `DirectoryLoader` and `TextLoader`.

### 2) Chunking
Texts are divided into chunks using:
- `SpacyTextSplitter(pipeline="pl_core_news_sm", chunk_size=2000, chunk_overlap=300)`

The following are added to chunk metadata:
- `doc_id` (filename without extension)
- `chunk_id` (sequential chunk number within a given document)

### 3) BM25 (keyword search)
- `BM25Retriever.from_documents(...)`
- Tokenization via spaCy (`pl_core_news_sm`)
- Lemmatization + filter: only alphabetic tokens, no stopwords

### 4) FAISS (vector search)
- Document vectors created with embeddings:
  - `JakubJanusz/roberta-8k-ownRep`
- Then indexed by FAISS

### 5) EnsembleRetriever
BM25 and FAISS results are combined (weighted) through:
- `EnsembleRetriever(retrievers=[bm25, vector], weights=[0.5, 0.5])`

---

## Running the Project

### 1) Installing Dependencies
In the notebook I use:
```python
%pip install langchain langchain-community langchain-text-splitters rank-bm25 langchain_classic spacy
```
