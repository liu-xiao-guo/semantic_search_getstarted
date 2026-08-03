# Semantic Search with Elasticsearch — Getting Started

A minimal Python example that demonstrates semantic (vector) search using Elasticsearch and a local sentence-transformer model. The script encodes book titles into dense vector embeddings and runs kNN queries against an Elasticsearch index.

## How it works

1. Loads a book dataset ([data.json](data.json)) containing 10 programming books.
2. Encodes each book's title into a 384-dimensional embedding using the `all-MiniLM-L6-v2` sentence-transformer model.
3. Creates an Elasticsearch index with a `dense_vector` mapping and bulk-indexes the books.
4. Runs two kNN semantic search queries:
   - A basic query for `"javascript books"`.
   - The same query filtered to a specific publisher (`addison-wesley`).

## Prerequisites

- Python 3.9+
- A running Elasticsearch instance (local or Elastic Cloud Serverless)

## Setup

**1. Clone / navigate to this directory**

```bash
cd semantic_search_get_started
```

**2. Create and activate a virtual environment**

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure credentials**

Copy the example env file and fill in your Elasticsearch details:

```bash
cp env.example .env
```

Edit `.env`:

```
ES_URL="https://<your-host>:9200"
ES_API_KEY="<your-api-key>"
```

| Variable    | Description                                  |
|-------------|----------------------------------------------|
| `ES_URL`    | Elasticsearch endpoint (default: `https://localhost:9200`) |
| `ES_API_KEY`| API key for authentication                   |

## Run

```bash
python semantic_search.py
```

The script will print cluster info, then display search results for each query in the following format:

```
ID: <doc-id>
Publication date: YYYY-MM-DD
Title: <book title>
Summary: <book summary>
Publisher: <publisher>
Reviews: <num_reviews>
Authors: [<author>, ...]
Score: <cosine similarity score>
```

## Project structure

```
.
├── data.json            # 10-book dataset (title, authors, summary, publisher, etc.)
├── semantic_search.py   # Main script
├── requirements.txt     # Pinned Python dependencies
├── env.example          # Environment variable template
└── .env                 # Your local credentials (not committed)
```

## Key dependencies

| Package                | Purpose                                      |
|------------------------|----------------------------------------------|
| `elasticsearch`        | Official Elasticsearch Python client         |
| `sentence-transformers`| Local embedding model (`all-MiniLM-L6-v2`)   |
| `python-dotenv`        | Load credentials from `.env`                 |
| `torch`                | PyTorch backend for the transformer model    |

## Notes

- The script drops and recreates `book_index` on every run.
- `verify_certs=False` is set for convenience with self-signed local certificates; remove or adjust for production.
- The embedding model is downloaded automatically by `sentence-transformers` on first run (≈ 90 MB).

## License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

```
Copyright 2024 Elastic N.V.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
