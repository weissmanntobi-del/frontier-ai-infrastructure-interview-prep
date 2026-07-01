# Data Processing Practice for AI Infrastructure

AI infrastructure depends heavily on data processing: parsing documents, cleaning text, chunking content, computing eval metrics, and processing production logs.

---

## Core skills

- Parsing JSON/CSV/logs
- Text normalization
- Chunking
- Deduplication
- Version comparisons
- Aggregation
- Data validation
- Error reporting

---

## Problem 1: Document chunker

Implement a function that splits a document into chunks with overlap.

Requirements:

- Maximum chunk size
- Configurable overlap
- Preserve section headings
- Return chunk metadata: document ID, chunk ID, start/end offsets

---

## Problem 2: Duplicate document detector

Given documents with text and metadata, detect near duplicates using normalized text fingerprints.

Discuss:

- Exact vs fuzzy duplicates
- Versioned documents
- Deletion handling
- Impact on retrieval quality

---

## Problem 3: Retrieval eval parser

Given expected document IDs and retrieved document IDs, compute recall@k.

Example:

```text
expected: [doc_1, doc_9]
retrieved@5: [doc_3, doc_1, doc_7, doc_8, doc_2]
recall@5 = 0.5
```

---

## Problem 4: Incident log summarizer

Given structured logs, group failures by:

- component
- error code
- tenant
- time bucket

Return top failure categories.

---

## Problem 5: Index freshness checker

Compare source document versions with indexed document versions and return stale/missing/deleted records.

Expected output:

- stale documents
- missing documents
- deleted-but-still-indexed documents
- freshness lag summary

---

## Strong answer pattern

> I would design the pipeline so malformed records are not silently ignored. I would produce a structured error report, keep source/version metadata, and make the processing step reproducible. For RAG systems, data quality directly becomes answer quality.

---

## Practice target

Build small utilities and test them with edge cases:

- empty input
- duplicate IDs
- missing metadata
- invalid JSON
- old versions
- very long documents
- multilingual text
