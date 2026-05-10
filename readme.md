# RAG-Based News Summarization System

This project demonstrates a Retrieval-Augmented Generation (RAG) system for summarizing news articles using semantic search, vector embeddings, and Large Language Models.

The system collects articles from different news sources, converts them into embeddings, retrieves related contextual information, and generates summaries using an LLM.

---

# Project Objective

The goal of this project is to design a scalable RAG workflow that:

* Scrapes and processes news articles
* Generates embeddings for semantic retrieval
* Stores embeddings in a vector database
* Retrieves relevant chunks during summarization
* Uses an LLM to generate summaries
* Reduces repeated processing using caching

---

# System Architecture

The project contains two major workflows:

1. Indexing Pipeline
2. Query Pipeline

![Example](./rag_workflow_architecture.png)

## Indexing Pipeline

The indexing pipeline processes and stores article embeddings.

### Data Sources

Articles are collected from:

* RSS feeds
* Article URLs
* Historical datasets
* Metadata such as topic, source, and date

### Document Chunking

Articles are cleaned and split into smaller chunks.

Tasks performed:

* Remove HTML tags
* Preserve article metadata
* Split content paragraph-wise

### Embedding Generation

Each chunk is converted into vector embeddings using models such as:

* `text-embedding-3-small`

### Vector Database

The embeddings are stored in a vector database such as:

* Pinecone
* OpenSearch

This enables semantic retrieval of related article chunks.

### DynamoDB Cache

Previously generated summaries are stored in DynamoDB.

Benefits:

* Faster responses
* Reduced API calls
* Lower cost

---

## Query Pipeline

The query pipeline handles user requests.

### User Request

The user submits a news article URL.

Example:

```json
{
  "url": "https://news-site.com/article"
}
```

### AWS API Gateway

API Gateway routes the request to AWS Lambda.

### AWS Lambda

The Lambda function:

1. Receives the URL
2. Checks the cache
3. Scrapes the article if needed
4. Retrieves related chunks
5. Builds the prompt
6. Sends the prompt to the LLM

### Article Scraping

The system uses:

* Axios
* Cheerio

to fetch and clean article content.

### Query Embedding and Retrieval

The scraped article is converted into embeddings and compared against stored embeddings in the vector database.

Relevant chunks are retrieved and used as context.

### Groq LLM

The final prompt is sent to the Groq LLM to generate the summary.

The generated summary is cached in DynamoDB.

---

# Technologies Used

| Component       | Technology            |
| --------------- | --------------------- |
| Backend         | Node.js               |
| API Layer       | AWS API Gateway       |
| Compute         | AWS Lambda            |
| Scraping        | Axios + Cheerio       |
| Embeddings      | OpenAI Embeddings     |
| Vector Database | Pinecone / OpenSearch |
| Cache           | DynamoDB              |
| LLM             | Groq                  |

---

# Workflow Summary

## Indexing Workflow

```text
News Sources → Chunking → Embeddings → Vector Database
```

## Query Workflow

```text
User URL → API Gateway → Lambda → Cache Check
                 ↓
           Scraper → Query Embedding → Vector Search
                 ↓
            Prompt Builder → Groq LLM → Summary
```

---

# Advantages

* Semantic retrieval using vector search
* Faster responses using caching
* Improved summaries using contextual retrieval
* Scalable cloud-based architecture

---

# Future Improvements

* Multi-language support
* Hybrid keyword + semantic search
* Personalized recommendations
* Fine-tuned summarization models

---

# Conclusion

This project demonstrates how Retrieval-Augmented Generation (RAG) improves news summarization by combining semantic retrieval with Large Language Models.

The architecture is scalable, modular, and suitable for modern AI-powered applications.
