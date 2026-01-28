# Hybrydowa wyszukiwarka dokumentów (Wolne Lektury) – BM25 + FAISS

Prosty projekt wyszukiwarki, która pozwala zadawać pytania dotyczące treści wybranych dokumentów tekstowych (książek z serwisu Wolne Lektury) i zwraca najbardziej pasujące fragmenty na podstawie **hybrydowego podejścia**:
- **keyword search (BM25)** – dopasowanie leksykalne,
- **vector / semantic search (FAISS + embeddingi)** – dopasowanie semantyczne,
- połączenie wyników przez **EnsembleRetriever**.

Projekt celowo **nie zawiera czyszczenia/normalizacji danych wejściowych** — pracuje bezpośrednio na pobranych plikach `.txt`.

---

## Funkcjonalności

- Pobieranie wskazanych książek `.txt` z Wolnych Lektur do folderu `books/`
- Ładowanie dokumentów do formatu `LangChain Document`
- Dzielenie tekstów na większe fragmenty (chunking) przy pomocy `SpacyTextSplitter`
- Wyszukiwanie:
  - **BM25** z tokenizacją przez `pl_core_news_sm`
  - **FAISS** z embeddingami `JakubJanusz/roberta-8k-ownRep`
- Hybrydowe łączenie wyników (BM25 + FAISS) przez `EnsembleRetriever`
- Prosty interfejs terminalowy (CLI): użytkownik wpisuje pytanie, a program zwraca top fragmenty + metadane (doc_id, chunk_id)

---

## Technologie / biblioteki

- Python 3.x
- `langchain`, `langchain-community`, `langchain-text-splitters`
- `rank-bm25`
- `spacy` + model języka polskiego `pl_core_news_sm`
- `faiss` (przez `langchain_community.vectorstores.FAISS`)
- Embeddingi: `JakubJanusz/roberta-8k-ownRep` (HuggingFace)
- `requests` (pobieranie plików)

> W projekcie nie używam m.in. `OpenAIEmbeddings` ani `Morfeusz` (ograniczenia środowiska / zasobów).

---

## Dane

Źródłem dokumentów są publiczne pliki TXT pobierane bezpośrednio z:
- Wolne Lektury (`wolnelektury.pl`)

Przykładowe pobierane tytuły:
- *Przedwiośnie*
- *Latarnik*
- *Siłaczka*
- *Pan Tadeusz*
- *Mały Książę*
- *Tatry*
- *Rok 1984*

Lista URL-i znajduje się w kodzie w zmiennej `books_urls`.

---

## Jak działa wyszukiwanie?

### 1) Pobranie i ładowanie dokumentów
Skrypt pobiera pliki `.txt` do katalogu `books/`, a następnie ładuje je z użyciem `DirectoryLoader` i `TextLoader`.

### 2) Chunking
Teksty są dzielone na chunki przy pomocy:
- `SpacyTextSplitter(pipeline="pl_core_news_sm", chunk_size=2000, chunk_overlap=300)`

Do metadanych chunków dopisywane są:
- `doc_id` (nazwa pliku bez rozszerzenia)
- `chunk_id` (kolejny numer chunka w ramach danego dokumentu)

### 3) BM25 (keyword search)
- `BM25Retriever.from_documents(...)`
- Tokenizacja przez spaCy (`pl_core_news_sm`)
- Lematizacja + filtr: tylko tokeny alfabetyczne, bez stopwords

### 4) FAISS (vector search)
- Wektory dokumentów tworzone embeddingami:
  - `JakubJanusz/roberta-8k-ownRep`
- Następnie indeksowane przez FAISS

### 5) EnsembleRetriever
Wyniki BM25 i FAISS są łączone (ważone) przez:
- `EnsembleRetriever(retrievers=[bm25, vector], weights=[0.5, 0.5])`

---

## Uruchomienie

### 1) Instalacja zależności
W notebooku używam:
```python
%pip install langchain langchain-community langchain-text-splitters rank-bm25 langchain_classic spacy
