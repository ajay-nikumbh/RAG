<div align="center">

# RAG · From NLP Basics to Production

<img src="https://img.shields.io/badge/Parts-6-6366F1?style=for-the-badge" alt="parts"/> <img src="https://img.shields.io/badge/Groups-18-8B5CF6?style=for-the-badge" alt="groups"/> <img src="https://img.shields.io/badge/Chapters-166-0EA5E9?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-48-10B981?style=for-the-badge" alt="notes"/> <img src="https://img.shields.io/badge/Notebooks%20ready-11-F59E0B?style=for-the-badge" alt="notebooks"/>

**A hands-on course on Retrieval-Augmented Generation: NLP basics, ingestion, sparse, dense and hybrid retrieval, reranking, generation, evaluation and production.**

</div>

## Course map

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart LR
    p1["Part 01<br/>Basics for RAG"] --> p2["Part 02<br/>Ingestion<br/>Pipeline"] --> p3["Part 03<br/>Retrieval and<br/>Generation"] --> p4["Part 04<br/>Evaluation"] --> p5["Part 05<br/>Production"] --> p6["Part 06<br/>Projects"]
```

## Parts and groups

<table width="100%">
<thead><tr><th width="6%">Sr No</th><th width="14%">Part</th><th width="30%">What it covers</th><th width="30%">Groups</th><th width="7%">Chapters</th><th width="7%">Notes done</th><th width="6%">Open</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><b>Basics for RAG</b></td><td>The foundations: the NLP that retrieval needs and what RAG is</td><td>01 NLP Basics for RAG<br/>02 RAG Introduction</td><td align="center">6</td><td align="center">5</td><td align="center"><a href="01.%20Basics%20for%20RAG/README.md">Open</a></td></tr>
<tr><td align="center">02</td><td><b>Ingestion Pipeline</b></td><td>Getting documents ready for search: loading and parsing, chunking and metadata, and turning text into embeddings</td><td>03 Data Ingestion<br/>04 Chunking and Metadata<br/>05 Embeddings</td><td align="center">43</td><td align="center">4</td><td align="center"><a href="02.%20Ingestion%20Pipeline/README.md">Open</a></td></tr>
<tr><td align="center">03</td><td><b>Retrieval and Generation</b></td><td>Finding the right chunks and turning them into a grounded answer: sparse, dense, vector and hybrid search, query handling, reranking, generation and advanced RAG</td><td>06 Sparse Retrieval<br/>07 Dense Retrieval<br/>08 Vector Search and Vector Databases<br/>09 Hybrid Search<br/>10 Query Understanding and Transformation<br/>11 Advanced Retrieval Strategies<br/>12 Reranking<br/>13 Context and Generation<br/>14 Advanced RAG Architectures</td><td align="center">77</td><td align="center">18</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/README.md">Open</a></td></tr>
<tr><td align="center">04</td><td><b>Evaluation</b></td><td>Measuring retrieval and generation quality, with numerical practice for every metric</td><td>15 Evaluation</td><td align="center">21</td><td align="center">21</td><td align="center"><a href="04.%20Evaluation/README.md">Open</a></td></tr>
<tr><td align="center">05</td><td><b>Production</b></td><td>Running RAG for real users, frameworks, system design and interviews</td><td>16 Production RAG<br/>17 Frameworks System Design and Interviews</td><td align="center">16</td><td align="center">0</td><td align="center"><a href="05.%20Production/README.md">Open</a></td></tr>
<tr><td align="center">06</td><td><b>Projects</b></td><td>End-to-end builds that combine everything</td><td>18 Projects</td><td align="center">3</td><td align="center">0</td><td align="center"><a href="06.%20Projects/README.md">Open</a></td></tr>
</tbody>
</table>

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

## Part 01 · Basics for RAG

The foundations: the NLP that retrieval needs and what RAG is.

### 01 · NLP Basics for RAG

Only the NLP needed for retrieval: text cleaning, tokens and LLM basics.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01.01</td><td><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notes/01.%20Text%20Preprocessing%20for%20Retrieval.md"><b>Text Preprocessing for Retrieval</b></a></td><td>Normalization, stop words, stemming vs lemmatization, n-grams, why the same preprocessing must run on documents and queries</td><td align="center">Medium</td><td align="center"><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notes/01.%20Text%20Preprocessing%20for%20Retrieval.md">Read</a></td><td align="center"><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notebooks/01.%20Text%20Preprocessing%20for%20Retrieval.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">01.02</td><td><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notes/02.%20Tokens%20and%20Tokenization.md"><b>Tokens and Tokenization</b></a></td><td>BPE/WordPiece/SentencePiece, token-budget math, how tokenization silently breaks retrieval on non-English text</td><td align="center">Medium</td><td align="center"><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notes/02.%20Tokens%20and%20Tokenization.md">Read</a></td><td align="center"><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notebooks/02.%20Tokens%20and%20Tokenization.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">01.03</td><td><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/03.%20LLM%20Basics%20for%20RAG/notes/03.%20LLM%20Basics%20for%20RAG.md"><b>LLM Basics for RAG</b></a></td><td>What an LLM does, context window, token cost, temperature, why LLMs hallucinate and why retrieval helps</td><td align="center">Medium</td><td align="center"><a href="01.%20Basics%20for%20RAG/01.%20NLP%20Basics%20for%20RAG/03.%20LLM%20Basics%20for%20RAG/notes/03.%20LLM%20Basics%20for%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>

### 02 · RAG Introduction

What RAG is, why it exists, and the two retrieval families it builds on.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">02.01</td><td><b>RAG Fundamentals</b></td><td>What RAG is and isn't, the two pipelines, cosine similarity from scratch, a naive RAG system built with no framework, the retrieval-vs-generation debugging split</td><td align="center">High</td><td align="center">-</td><td align="center"><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/01.%20RAG%20Fundamentals/notebooks/01.%20RAG%20Fundamentals.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">02.02</td><td><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notes/02.%20What%20is%20Hybrid%20Search%20RAG.md"><b>What is Hybrid Search RAG</b></a></td><td>RAG recap, retrieval pipeline, sparse vs dense limits, hybrid architecture, when to use hybrid</td><td align="center">Medium</td><td align="center"><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notes/02.%20What%20is%20Hybrid%20Search%20RAG.md">Read</a></td><td align="center"><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notebooks/02.%20What%20is%20Hybrid%20Search%20RAG.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">02.03</td><td><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notes/03.%20Lexical%20vs%20Semantic%20Retrieval.md"><b>Lexical vs Semantic Retrieval</b></a></td><td>Exact keyword match, semantic similarity, vocabulary mismatch, synonyms, acronyms, IDs, numbers, negation</td><td align="center">Medium</td><td align="center"><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notes/03.%20Lexical%20vs%20Semantic%20Retrieval.md">Read</a></td><td align="center"><a href="01.%20Basics%20for%20RAG/02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notebooks/03.%20Lexical%20vs%20Semantic%20Retrieval.ipynb">Open</a></td><td align="center">Done</td></tr>
</tbody>
</table>

## Part 02 · Ingestion Pipeline

Getting documents ready for search: loading and parsing, chunking and metadata, and turning text into embeddings.

### 03 · Data Ingestion

Turning PDFs, scans, office files and structured data into clean, versioned, retrievable documents.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">03.01</td><td><b>Ingestion Overview</b></td><td>Why ingestion caps everything downstream, real PDF/OCR/DOCX parsing on real documents, metadata, dedup, versioning, incremental ingestion</td><td align="center">High</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/01.%20Ingestion%20Overview/notebooks/01.%20Ingestion%20Overview.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.02</td><td><b>Why Ingestion and Canonical Documents</b></td><td>The quality ceiling, ingestion ≠ chunking, canonical schema, `raw_text` vs `clean_text`, connectors</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/02.%20Why%20Ingestion%20and%20Canonical%20Documents/notebooks/02.%20Why%20Ingestion%20and%20Canonical%20Documents.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.03</td><td><b>PDF Parsing</b></td><td>PDF is not a text format, page provenance, reading order, heading detection by font weight, what `get_text()` silently misses</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/03.%20PDF%20Parsing/notebooks/03.%20PDF%20Parsing.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.04</td><td><b>OCR and Scanned Documents</b></td><td>Rendering to image, real Tesseract confidence scores, three-tier routing, character confusions, cost modelling</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/04.%20OCR%20and%20Scanned%20Documents/notebooks/04.%20OCR%20and%20Scanned%20Documents.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.05</td><td><b>DOCX HTML and Markdown</b></td><td>Native structure extraction, heading context, boilerplate removal</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/05.%20DOCX%20HTML%20and%20Markdown/notebooks/05.%20DOCX%20HTML%20and%20Markdown.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.06</td><td><b>Structured Data CSV JSON DB API</b></td><td>What is one retrievable unit, row serialization, nested JSON, when not to embed, live APIs</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/06.%20Structured%20Data%20CSV%20JSON%20DB%20API/notebooks/06.%20Structured%20Data%20CSV%20JSON%20DB%20API.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.07</td><td><b>Metadata and Provenance</b></td><td>Six metadata categories, filtering precision, deterministic vs LLM extraction, citation chains</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/07.%20Metadata%20and%20Provenance/notebooks/07.%20Metadata%20and%20Provenance.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.08</td><td><b>Cleaning and Normalization</b></td><td>Whitespace, line wrap, hyphenation, Unicode, header/footer detection on real pages, the over-cleaning trap</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/08.%20Cleaning%20and%20Normalization/notebooks/08.%20Cleaning%20and%20Normalization.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.09</td><td><b>Deduplication and Versioning</b></td><td>SHA-256, Jaccard similarity, MinHash/LSH at scale, effective vs publication date, amendments</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/09.%20Deduplication%20and%20Versioning/notebooks/09.%20Deduplication%20and%20Versioning.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.10</td><td><b>Incremental Ingestion</b></td><td>Change detection, deletion handling, stable IDs, idempotency, atomic replacement</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="02.%20Ingestion%20Pipeline/03.%20Data%20Ingestion/10.%20Incremental%20Ingestion/notebooks/10.%20Incremental%20Ingestion.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.11</td><td><b>Tables Images and Special Formats</b></td><td>Table serialization, figures, PowerPoint, Excel, email, code, legal documents</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.12</td><td><b>Security and Access Control in Ingestion</b></td><td>Permissions travel with the document, ACL inheritance, PII handling</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.13</td><td><b>Production Ingestion Architecture</b></td><td>Three-layer storage, batch vs event-driven, backpressure, retries, dead-letter queues, cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.14</td><td><b>Validation and Observability</b></td><td>Pre-chunking validation, anomaly detection, metrics, golden document sets, parser benchmarking</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.15</td><td><b>End-to-End Ingestion Pipeline</b></td><td>Anti-patterns, the debugging ladder, interview preparation</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 04 · Chunking and Metadata

How documents are split and labelled before indexing.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">04.01</td><td><b>Document Chunking Fundamentals</b></td><td>Why documents are split, chunk size and overlap, tokens vs characters, how chunking decides what retrieval can find</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.02</td><td><b>Fixed-Size and Sliding-Window Chunking</b></td><td>Character and token windows, overlap and stride, boundary cuts, storage cost of overlap</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.03</td><td><b>Recursive Character Chunking</b></td><td>Separator hierarchy (paragraph, line, sentence, word), size limits, why it is the common default</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.04</td><td><b>Sentence and Paragraph Chunking</b></td><td>Sentence splitters, grouping sentences up to a size limit, paragraph-level chunks, abbreviations and edge cases</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.05</td><td><b>Structure-Aware Chunking</b></td><td>Splitting by Markdown and HTML headings, sections, legal articles and clauses, keeping the heading path with each chunk</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.06</td><td><b>Semantic Chunking</b></td><td>Embedding-similarity breakpoints between sentences, percentile and gradient thresholds, cost and stability</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.07</td><td><b>Token-Aware Chunking and Size Tuning</b></td><td>Embedding-model token limits, tokenizer-based splitting, choosing size and overlap from retrieval metrics</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.08</td><td><b>Tables Code and List Chunking</b></td><td>Keeping table rows with headers, code by function or class, lists and FAQs as units, special content types</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.09</td><td><b>Hierarchical and Parent-Child Chunking</b></td><td>Small chunks for search and large parents for context, multi-level chunk trees, small-to-big retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.10</td><td><b>Proposition and LLM-Based Chunking</b></td><td>Atomic propositions, agentic chunking with an LLM, quality vs cost, validating LLM-made chunks</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.11</td><td><b>Late Chunking and Chunk Enrichment</b></td><td>Embedding the whole document before splitting, adding titles, heading paths and summaries to each chunk</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.12</td><td><b>Chunking for Hybrid Search</b></td><td>Fixed, recursive, semantic, paragraph, sliding-window, parent-child chunking</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.13</td><td><b>Evaluating and Choosing a Chunking Strategy</b></td><td>Recall and answer quality per strategy, chunk-size sweeps, cost and index size, a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.14</td><td><b>Metadata Design and Extraction</b></td><td>Which fields to store (source, section, date, version, access), extracting them by rules and LLMs, schema design</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.15</td><td><b>Metadata Indexing and Filtering</b></td><td>Metadata schema, pre-filtering vs post-filtering, structured + unstructured search; Pre- vs post-filtering, self-query retrieval, access-control filters, field-aware search</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04.16</td><td><b>Field-Aware Search</b></td><td>Title, summary and body fields, field weights, BM25F-style boosting</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 05 · Embeddings

Everything about embeddings in one place, from the first idea of turning text into numbers to training, evaluating and running embedding models.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">05.01</td><td><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md"><b>From Bag of Words to Embeddings</b></a></td><td>One-hot and bag-of-words vectors, word2vec intuition, contextual embeddings, why meaning needs dense vectors</td><td align="center">Medium</td><td align="center"><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.02</td><td><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md"><b>Embeddings Fundamentals</b></a></td><td>Dense vectors, model selection, domain-specific and multilingual embeddings</td><td align="center">High</td><td align="center"><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.03</td><td><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md"><b>Embedding Mathematics</b></a></td><td>Vector spaces, distance metrics, the curse of dimensionality</td><td align="center">Medium</td><td align="center"><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.04</td><td><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md"><b>Similarity Metrics for Dense Search</b></a></td><td>Cosine similarity, dot product, Euclidean distance, normalization effects</td><td align="center">Medium</td><td align="center"><a href="02.%20Ingestion%20Pipeline/05.%20Embeddings/04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.05</td><td><b>Sentence and Document Embeddings</b></td><td>From token vectors to one vector per text: mean pooling, CLS pooling, sentence-transformers, long-document strategies</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.06</td><td><b>Embedding Models for Retrieval</b></td><td>Choosing an embedding model: MTEB, dimensions, context length, query and passage prefixes, open vs hosted models</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.07</td><td><b>Embedding Dimensions Normalization and Matryoshka</b></td><td>Vector length and dimension trade-offs, L2 normalization, Matryoshka embeddings and cutting dimensions safely</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.08</td><td><b>Multilingual and Domain-Specific Embeddings</b></td><td>Cross-lingual retrieval, domain vocabulary (legal, medical, code), when a general model is not enough</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.09</td><td><b>Multimodal Embeddings</b></td><td>One space for text and images: CLIP, image and table embeddings, audio and video, cross-modal search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.10</td><td><b>Fine-Tuning Embedding Models</b></td><td>Training pairs, in-batch and hard negatives, contrastive loss, domain adaptation and evaluation before and after</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.11</td><td><b>Evaluating Embedding Models</b></td><td>MTEB and its limits, building your own retrieval benchmark, comparing models on Recall, NDCG and cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05.12</td><td><b>Embedding Pipelines in Production</b></td><td>Batching and throughput, caching, model versioning, re-embedding the corpus when the model changes, cost per million tokens</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

## Part 03 · Retrieval and Generation

Finding the right chunks and turning them into a grounded answer: sparse, dense, vector and hybrid search, query handling, reranking, generation and advanced RAG.

### 06 · Sparse Retrieval

Keyword search from the inverted index to BM25 and learned sparse models.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">06.01</td><td><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notes/01.%20Inverted%20Index%20Fundamentals.md"><b>Inverted Index Fundamentals</b></a></td><td>Forward vs inverted index, posting lists, TF, DF, Boolean AND/OR, phrase search, tokenization, stemming; Lexical vs semantic, inverted indexes, TF-IDF, BM25 from first principles, learned sparse retrieval</td><td align="center">High</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notes/01.%20Inverted%20Index%20Fundamentals.md">Read</a></td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notebooks/01.%20Inverted%20Index%20Fundamentals.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.02</td><td><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/02.%20TF-IDF/notes/02.%20TF-IDF.md"><b>TF-IDF</b></a></td><td>TF variants, DF, IDF, TF-IDF formula, sparse matrix, cosine ranking, OOV and synonym limits</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/02.%20TF-IDF/notes/02.%20TF-IDF.md">Read</a></td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/02.%20TF-IDF/notebooks/02.%20TF-IDF.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.03</td><td><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/03.%20BM25/notes/03.%20BM25.md"><b>BM25</b></a></td><td>BM25 formula, BM25 IDF, TF saturation (k1), length normalization (b), BM25 vs TF-IDF</td><td align="center">High</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/03.%20BM25/notes/03.%20BM25.md">Read</a></td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/03.%20BM25/notebooks/03.%20BM25.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.04</td><td><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notes/04.%20BM25%20Implementation%20in%20Practice.md"><b>BM25 Implementation in Practice</b></a></td><td>rank_bm25, simplified BM25 from scratch, tokenization pipeline, BM25 index to Top-K</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notes/04.%20BM25%20Implementation%20in%20Practice.md">Read</a></td><td align="center"><a href="03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notebooks/04.%20BM25%20Implementation%20in%20Practice.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.05</td><td><b>Sparse Neural Retrieval</b></td><td>Learned sparse representations, vocabulary-space neural retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06.06</td><td><b>SPLADE</b></td><td>SPLADE term expansion, BM25 + dense vs SPLADE + dense</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 07 · Dense Retrieval

Using embeddings to retrieve: the bi-encoder retrieval setup, query vs passage encoding and where dense search fails.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">07.01</td><td><a href="03.%20Retrieval%20and%20Generation/07.%20Dense%20Retrieval/01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md"><b>Dense Vector Retrieval</b></a></td><td>Embeddings, query and document vectors, embedding models, dense Top-K search; Bi-encoders, Dense Passage Retrieval, why dense alone misses exact matches</td><td align="center">High</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/07.%20Dense%20Retrieval/01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">07.02</td><td><b>Asymmetric Retrieval Queries vs Passages</b></td><td>Short questions vs long passages, query and passage prefixes, query expansion with embeddings, encoding at index time vs query time</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07.03</td><td><b>Dense Retrieval Failure Modes</b></td><td>Exact IDs, numbers, negation, rare names and out-of-domain text: where embeddings miss and how to detect it</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 08 · Vector Search and Vector Databases

From exact nearest-neighbour search to ANN indexes, quantization and the main vector databases.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">08.01</td><td><b>Vector Search Fundamentals</b></td><td>Exact k-nearest-neighbour search, cosine, dot product and L2, brute-force cost, why approximate search is needed</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.02</td><td><a href="03.%20Retrieval%20and%20Generation/08.%20Vector%20Search%20and%20Vector%20Databases/02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md"><b>Approximate Nearest Neighbor Search</b></a></td><td>Exact vs approximate nearest neighbor, recall vs latency, vector databases; HNSW, IVF, product quantization, the recall-vs-latency trade-off</td><td align="center">High</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/08.%20Vector%20Search%20and%20Vector%20Databases/02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">08.03</td><td><b>HNSW Fundamentals</b></td><td>HNSW graph layers, M, efConstruction, efSearch, recall and speed trade-offs</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.04</td><td><b>IVF-Flat and PQ Indexes</b></td><td>IVF clustering, nlist and nprobe, flat search, product quantization, memory vs accuracy</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.05</td><td><b>Scalar and Binary Quantization</b></td><td>int8 and binary vectors, memory savings, rescoring with full vectors, product vs scalar quantization</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.06</td><td><b>Advanced ANN Indexes</b></td><td>DiskANN and Vamana graphs, ScaNN, LSH, Annoy trees, GPU indexes (CAGRA), when each one fits</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.07</td><td><b>ANN Index Tuning and Benchmarking</b></td><td>Recall vs latency vs memory, efSearch, M, nprobe, ann-benchmarks style evaluation, build time</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.08</td><td><b>Filtered Vector Search</b></td><td>Pre-filtering vs post-filtering, payload indexes, filtered HNSW, why strict filters break ANN recall</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.09</td><td><b>Vector Databases</b></td><td>What a vector database adds to an index: collections, CRUD, persistence, metadata, APIs and a map of the main products</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.10</td><td><b>FAISS</b></td><td>Flat, IVF, HNSW and PQ indexes in FAISS, index factory strings, GPU search, saving and loading indexes</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.11</td><td><b>Chroma and LanceDB</b></td><td>Embedded local vector stores, collections and metadata filters, persistence, when a local store is enough</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.12</td><td><b>pgvector and Postgres</b></td><td>Vectors inside Postgres, HNSW and IVFFlat in pgvector, SQL filters and joins, hybrid search with full-text search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.13</td><td><b>Qdrant</b></td><td>Collections, payload filters, named and sparse vectors, quantization, hybrid queries and distributed mode</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.14</td><td><b>Weaviate</b></td><td>Schema and classes, vectorizer modules, hybrid BM25 + vector search, multi-tenancy</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.15</td><td><b>Milvus and Zilliz</b></td><td>Collections and partitions, index types (HNSW, IVF, DiskANN, GPU), segments, large-scale deployment</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.16</td><td><b>Pinecone</b></td><td>Managed serverless indexes, namespaces, metadata filtering, sparse-dense vectors, cost model</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.17</td><td><b>Elasticsearch and OpenSearch Vector Search</b></td><td>dense_vector and knn fields, HNSW in Lucene, combining BM25 and kNN in one engine</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.18</td><td><b>Redis MongoDB Atlas and Other Vector Stores</b></td><td>Vector search added to existing databases: Redis, MongoDB Atlas, Azure AI Search, Vertex AI Vector Search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.19</td><td><b>Multi-Vector and Hybrid Indexes</b></td><td>Several vectors per document, named vectors, sparse plus dense in one index, late-interaction storage</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.20</td><td><b>Scaling Vector Databases</b></td><td>Sharding, replication, upserts and deletes, re-indexing, consistency, backups and cost at scale</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.21</td><td><b>Choosing a Vector Database</b></td><td>Library vs database vs managed service, scale, filters, hybrid support, latency, cost and a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 09 · Hybrid Search

Combining sparse and dense retrieval: normalization, fusion, RRF and tuning.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">09.01</td><td><b>Why Combine BM25 and Dense Retrieval</b></td><td>Where BM25 wins, where dense wins, both succeed, both fail, complementary signals</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.02</td><td><b>Hybrid Search Architecture</b></td><td>Parallel sparse and dense branches, candidate pools, fusion, reranker, LLM; Why combine BM25 and dense, score normalization, weighted fusion, Reciprocal Rank Fusion, tuning alpha</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.03</td><td><b>Score Normalization</b></td><td>Min-max, z-score, score scaling, relative score normalization</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.04</td><td><b>Weighted Score Fusion</b></td><td>HybridScore = alpha x dense + (1 - alpha) x sparse, choosing weights</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.05</td><td><b>Dynamic Hybrid Weighting</b></td><td>Query-dependent alpha, exact vs semantic query detection, production heuristics</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.06</td><td><b>Reciprocal Rank Fusion RRF</b></td><td>RRF formula, k parameter, rank-based fusion, why RRF is robust, RRF vs weighted</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.07</td><td><b>Alpha Fusion Weight Optimization</b></td><td>Alpha grid search on evaluation sets, picking the best weight</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09.08</td><td><b>Top-K Strategy and Candidate Pool Tuning</b></td><td>Top-K per retriever, candidate pool size, recall vs reranker cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 10 · Query Understanding and Transformation

Cleaning, expanding and rewriting the query before retrieval.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">10.01</td><td><b>Query Preprocessing</b></td><td>Lowercasing, punctuation, stopwords, spell correction, preserving IDs and numbers; Spell correction, intent detection, entity extraction before retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10.02</td><td><b>Query Expansion</b></td><td>Synonym expansion, LLM expansion, metadata expansion, domain dictionaries</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10.03</td><td><b>Query Transformation</b></td><td>Query expansion, HyDE, Query2Doc, step-back prompting, multi-query retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10.04</td><td><b>Multi-Query Retrieval</b></td><td>LLM-generated sub-queries, parallel retrieval, fusing multiple result lists</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10.05</td><td><b>HyDE Hypothetical Document Embeddings</b></td><td>Hypothetical answer generation, embedding the answer, vector search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10.06</td><td><b>Query Rewriting for Conversational RAG</b></td><td>Conversational context, follow-up rewriting, standalone queries</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 11 · Advanced Retrieval Strategies

Retrieving the right unit of context, not just the most similar chunk.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">11.01</td><td><b>Retrieval Strategies MMR and Ensembles</b></td><td>MMR, parent-document retrieval, contextual retrieval, ensemble retrievers, Top-K and candidate pools</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11.02</td><td><b>Parent Document Retrieval</b></td><td>Small chunks for retrieval, parent documents for context</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11.03</td><td><b>Contextual Retrieval</b></td><td>Adding document context to chunks before embedding and BM25</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 12 · Reranking

A second, more precise pass over the retrieved candidates.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">12.01</td><td><b>Why Hybrid Search Still Needs Reranking</b></td><td>Hybrid gives candidates, reranker gives precision, Top-50 to Top-5; Cross-encoders vs bi-encoders, LLM reranking, why similar isn't relevant</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.02</td><td><b>Bi-Encoder vs Cross-Encoder</b></td><td>Bi-encoder vs cross-encoder, joint query-document scoring, speed vs accuracy</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.03</td><td><b>Cross-Encoder Reranking</b></td><td>BGE, Cohere and Jina rerankers, candidate size, latency budget</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.04</td><td><b>Late Interaction Reranking ColBERT</b></td><td>Token-level MaxSim scoring, why late interaction sits between bi- and cross-encoders, storage cost and PLAID-style pruning</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.05</td><td><b>LLM-Based Reranking Pointwise and Pairwise</b></td><td>Yes/no relevance probabilities, graded scores, pairwise preference prompts, position bias and cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.06</td><td><b>LLM Listwise Reranking</b></td><td>RankGPT-style permutation prompts, sliding windows, setwise and tournament reranking, parsing failures</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.07</td><td><b>Learning to Rank</b></td><td>Feature-based rerankers, pointwise, pairwise and listwise losses, RankNet, LambdaMART and NDCG-aware training</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.08</td><td><b>Diversity Reranking MMR</b></td><td>Maximal Marginal Relevance, near-duplicate removal, coverage of sub-topics and the relevance-diversity trade-off</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.09</td><td><b>Metadata and Business-Rule Reranking</b></td><td>Recency decay, authority and source boosts, permission filters after scoring and how to combine boosts with model scores</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.10</td><td><b>Reranker Score Calibration and Thresholds</b></td><td>Logits vs probabilities, sigmoid and temperature scaling, cut-off thresholds, dynamic K and abstaining when nothing is relevant</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.11</td><td><b>Multi-Stage Reranking Pipelines</b></td><td>Cascades from cheap to expensive rerankers, candidate depth, latency budgets, batching and caching</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.12</td><td><b>Fine-Tuning Rerankers</b></td><td>Training data from logs and LLM labels, hard-negative mining, cross-entropy and margin losses, distillation from large to small rerankers</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12.13</td><td><b>Choosing and Evaluating Rerankers</b></td><td>Open and hosted reranker families, evaluation with NDCG and MRR, latency and cost per query, a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 13 · Context and Generation

From retrieved chunks to a grounded, cited answer.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">13.01</td><td><b>Context Construction</b></td><td>The lost-in-the-middle problem, deduplication, ordering retrieved chunks</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13.02</td><td><b>Contextual Compression</b></td><td>Extractive vs LLM-based compression under a token budget</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13.03</td><td><b>Prompt Engineering for RAG</b></td><td>Grounding instructions, citation prompting, handling insufficient evidence</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13.04</td><td><b>Generation Layer</b></td><td>Temperature, faithfulness, structured and citation-backed output</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13.05</td><td><b>Conversational RAG</b></td><td>History-aware retrieval, query rewriting, short vs long-term memory, token-efficient history</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 14 · Advanced RAG Architectures

Corrective, self-reflective, agentic, graph, multimodal and structured-data RAG.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">14.01</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/01.%20Advanced%20RAG%20Architectures/notes/01.%20Advanced%20RAG%20Architectures.md"><b>Advanced RAG Architectures</b></a></td><td>Naive vs advanced vs modular RAG, where each variant earns its complexity</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/01.%20Advanced%20RAG%20Architectures/notes/01.%20Advanced%20RAG%20Architectures.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.02</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/02.%20Corrective%20RAG%20CRAG/notes/02.%20Corrective%20RAG%20CRAG.md"><b>Corrective RAG CRAG</b></a></td><td>Relevance grading and web-search fallback when retrieval confidence is low</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/02.%20Corrective%20RAG%20CRAG/notes/02.%20Corrective%20RAG%20CRAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.03</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/03.%20Self-RAG/notes/03.%20Self-RAG.md"><b>Self-RAG</b></a></td><td>Reflection tokens: the model checking its own retrieval and output</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/03.%20Self-RAG/notes/03.%20Self-RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.04</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/04.%20Adaptive%20RAG/notes/04.%20Adaptive%20RAG.md"><b>Adaptive RAG</b></a></td><td>Routing simple vs complex queries to different retrieval strategies</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/04.%20Adaptive%20RAG/notes/04.%20Adaptive%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.05</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/05.%20Agentic%20RAG/notes/05.%20Agentic%20RAG.md"><b>Agentic RAG</b></a></td><td>Tool-calling retrievers, multi-hop reasoning, retry loops with LangGraph</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/05.%20Agentic%20RAG/notes/05.%20Agentic%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.06</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/06.%20Multi-Hop%20RAG/notes/06.%20Multi-Hop%20RAG.md"><b>Multi-Hop RAG</b></a></td><td>Query decomposition and evidence chaining across documents</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/06.%20Multi-Hop%20RAG/notes/06.%20Multi-Hop%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.07</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/07.%20RAPTOR/notes/07.%20RAPTOR.md"><b>RAPTOR</b></a></td><td>Recursive summarization trees for hierarchical retrieval</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/07.%20RAPTOR/notes/07.%20RAPTOR.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.08</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/08.%20Graph%20RAG/notes/08.%20Graph%20RAG.md"><b>Graph RAG</b></a></td><td>Knowledge graphs, community detection, local vs global search</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/08.%20Graph%20RAG/notes/08.%20Graph%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.09</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/09.%20Knowledge%20Graph%20and%20RAG/notes/09.%20Knowledge%20Graph%20and%20RAG.md"><b>Knowledge Graph and RAG</b></a></td><td>Entity linking, Cypher/SPARQL, hybrid vector + graph retrieval</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/09.%20Knowledge%20Graph%20and%20RAG/notes/09.%20Knowledge%20Graph%20and%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.10</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/10.%20Multimodal%20RAG/notes/10.%20Multimodal%20RAG.md"><b>Multimodal RAG</b></a></td><td>Text + images, CLIP-style embeddings, vision-language retrieval</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/10.%20Multimodal%20RAG/notes/10.%20Multimodal%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.11</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/11.%20Table%20RAG/notes/11.%20Table%20RAG.md"><b>Table RAG</b></a></td><td>Why serialization alone fails on numeric tables, and what to do instead</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/11.%20Table%20RAG/notes/11.%20Table%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.12</td><td><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/12.%20Text-to-SQL%20and%20RAG/notes/12.%20Text-to-SQL%20and%20RAG.md"><b>Text-to-SQL and RAG</b></a></td><td>Schema retrieval, SQL generation, grounding results back to natural language</td><td align="center">Medium</td><td align="center"><a href="03.%20Retrieval%20and%20Generation/14.%20Advanced%20RAG%20Architectures/12.%20Text-to-SQL%20and%20RAG/notes/12.%20Text-to-SQL%20and%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>

## Part 04 · Evaluation

Measuring retrieval and generation quality, with numerical practice for every metric.

### 15 · Evaluation

Measuring retrieval and generation, and finding where a wrong answer came from.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">15.01</td><td><a href="04.%20Evaluation/15.%20Evaluation/01.%20RAG%20Evaluation%20Fundamentals/notes/01.%20RAG%20Evaluation%20Fundamentals.md"><b>RAG Evaluation Fundamentals</b></a></td><td>Why evaluating RAG is hard; offline vs online evaluation; retrieval evaluation basics; Relevance labels, offline evaluation, metric selection</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/01.%20RAG%20Evaluation%20Fundamentals/notes/01.%20RAG%20Evaluation%20Fundamentals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.02</td><td><a href="04.%20Evaluation/15.%20Evaluation/02.%20Precision%20at%20K%20and%20Recall%20at%20K/notes/02.%20Precision%20at%20K%20and%20Recall%20at%20K.md"><b>Precision at K and Recall at K</b></a></td><td>Precision@K, Recall@K, worked examples; Precision@K, Recall@K, Hit rate, MRR, MAP, NDCG derived and computed by hand</td><td align="center">High</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/02.%20Precision%20at%20K%20and%20Recall%20at%20K/notes/02.%20Precision%20at%20K%20and%20Recall%20at%20K.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.03</td><td><a href="04.%20Evaluation/15.%20Evaluation/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals/notes/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals.md"><b>Precision at K and Recall at K Numericals</b></a></td><td>Easy, medium and hard numerical problems on Precision@K and Recall@K, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals/notes/03.%20Precision%20at%20K%20and%20Recall%20at%20K%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.04</td><td><a href="04.%20Evaluation/15.%20Evaluation/04.%20Hit%20Rate%20Success%20at%20K/notes/04.%20Hit%20Rate%20Success%20at%20K.md"><b>Hit Rate Success at K</b></a></td><td>Hit rate, Success@K, when a single hit is enough</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/04.%20Hit%20Rate%20Success%20at%20K/notes/04.%20Hit%20Rate%20Success%20at%20K.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.05</td><td><a href="04.%20Evaluation/15.%20Evaluation/05.%20Hit%20Rate%20Success%20at%20K%20Numericals/notes/05.%20Hit%20Rate%20Success%20at%20K%20Numericals.md"><b>Hit Rate Success at K Numericals</b></a></td><td>Easy, medium and hard numerical problems on Hit Rate and Success@K, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/05.%20Hit%20Rate%20Success%20at%20K%20Numericals/notes/05.%20Hit%20Rate%20Success%20at%20K%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.06</td><td><a href="04.%20Evaluation/15.%20Evaluation/06.%20MRR%20Mean%20Reciprocal%20Rank/notes/06.%20MRR%20Mean%20Reciprocal%20Rank.md"><b>MRR Mean Reciprocal Rank</b></a></td><td>Reciprocal rank, MRR across queries</td><td align="center">High</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/06.%20MRR%20Mean%20Reciprocal%20Rank/notes/06.%20MRR%20Mean%20Reciprocal%20Rank.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.07</td><td><a href="04.%20Evaluation/15.%20Evaluation/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals/notes/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals.md"><b>MRR Mean Reciprocal Rank Numericals</b></a></td><td>Easy, medium and hard numerical problems on MRR, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals/notes/07.%20MRR%20Mean%20Reciprocal%20Rank%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.08</td><td><a href="04.%20Evaluation/15.%20Evaluation/08.%20MAP%20Mean%20Average%20Precision/notes/08.%20MAP%20Mean%20Average%20Precision.md"><b>MAP Mean Average Precision</b></a></td><td>Average precision, MAP across queries</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/08.%20MAP%20Mean%20Average%20Precision/notes/08.%20MAP%20Mean%20Average%20Precision.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.09</td><td><a href="04.%20Evaluation/15.%20Evaluation/09.%20MAP%20Mean%20Average%20Precision%20Numericals/notes/09.%20MAP%20Mean%20Average%20Precision%20Numericals.md"><b>MAP Mean Average Precision Numericals</b></a></td><td>Easy, medium and hard numerical problems on MAP, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/09.%20MAP%20Mean%20Average%20Precision%20Numericals/notes/09.%20MAP%20Mean%20Average%20Precision%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.10</td><td><a href="04.%20Evaluation/15.%20Evaluation/10.%20NDCG/notes/10.%20NDCG.md"><b>NDCG</b></a></td><td>Graded relevance, DCG, IDCG, NDCG@K</td><td align="center">High</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/10.%20NDCG/notes/10.%20NDCG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.11</td><td><a href="04.%20Evaluation/15.%20Evaluation/11.%20NDCG%20Numericals/notes/11.%20NDCG%20Numericals.md"><b>NDCG Numericals</b></a></td><td>Easy, medium and hard numerical problems on DCG, IDCG and NDCG, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/11.%20NDCG%20Numericals/notes/11.%20NDCG%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.12</td><td><a href="04.%20Evaluation/15.%20Evaluation/12.%20Compare%20Retrieval%20Strategies/notes/12.%20Compare%20Retrieval%20Strategies.md"><b>Compare Retrieval Strategies</b></a></td><td>BM25 vs dense vs weighted vs RRF vs reranker on Recall, MRR, NDCG, latency, cost</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/12.%20Compare%20Retrieval%20Strategies/notes/12.%20Compare%20Retrieval%20Strategies.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.13</td><td><a href="04.%20Evaluation/15.%20Evaluation/13.%20Compare%20Retrieval%20Strategies%20Numericals/notes/13.%20Compare%20Retrieval%20Strategies%20Numericals.md"><b>Compare Retrieval Strategies Numericals</b></a></td><td>Easy, medium and hard numerical problems on comparing retrieval strategies, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/13.%20Compare%20Retrieval%20Strategies%20Numericals/notes/13.%20Compare%20Retrieval%20Strategies%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.14</td><td><a href="04.%20Evaluation/15.%20Evaluation/14.%20Generation%20Metrics/notes/14.%20Generation%20Metrics.md"><b>Generation Metrics</b></a></td><td>Faithfulness, groundedness, hallucination rate</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/14.%20Generation%20Metrics/notes/14.%20Generation%20Metrics.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.15</td><td><a href="04.%20Evaluation/15.%20Evaluation/15.%20Generation%20Metrics%20Numericals/notes/15.%20Generation%20Metrics%20Numericals.md"><b>Generation Metrics Numericals</b></a></td><td>Easy, medium and hard numerical problems on generation and end-to-end metrics, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/15.%20Generation%20Metrics%20Numericals/notes/15.%20Generation%20Metrics%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.16</td><td><a href="04.%20Evaluation/15.%20Evaluation/16.%20RAG%20Evaluation%20Frameworks/notes/16.%20RAG%20Evaluation%20Frameworks.md"><b>RAG Evaluation Frameworks</b></a></td><td>RAGAS, DeepEval, TruLens, LLM-as-a-judge</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/16.%20RAG%20Evaluation%20Frameworks/notes/16.%20RAG%20Evaluation%20Frameworks.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.17</td><td><a href="04.%20Evaluation/15.%20Evaluation/17.%20RAG%20Evaluation%20Frameworks%20Numericals/notes/17.%20RAG%20Evaluation%20Frameworks%20Numericals.md"><b>RAG Evaluation Frameworks Numericals</b></a></td><td>Easy, medium and hard numerical problems on LLM judges and evaluation frameworks, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/17.%20RAG%20Evaluation%20Frameworks%20Numericals/notes/17.%20RAG%20Evaluation%20Frameworks%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.18</td><td><a href="04.%20Evaluation/15.%20Evaluation/18.%20Synthetic%20Evaluation%20Datasets/notes/18.%20Synthetic%20Evaluation%20Datasets.md"><b>Synthetic Evaluation Datasets</b></a></td><td>Generating ground truth, hard negatives, evaluation-set design</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/18.%20Synthetic%20Evaluation%20Datasets/notes/18.%20Synthetic%20Evaluation%20Datasets.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.19</td><td><a href="04.%20Evaluation/15.%20Evaluation/19.%20Synthetic%20Evaluation%20Datasets%20Numericals/notes/19.%20Synthetic%20Evaluation%20Datasets%20Numericals.md"><b>Synthetic Evaluation Datasets Numericals</b></a></td><td>Easy, medium and hard numerical problems on golden and synthetic datasets, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/19.%20Synthetic%20Evaluation%20Datasets%20Numericals/notes/19.%20Synthetic%20Evaluation%20Datasets%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.20</td><td><a href="04.%20Evaluation/15.%20Evaluation/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging/notes/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging.md"><b>Failure Analysis and Retrieval Debugging</b></a></td><td>Attributing a wrong answer to ingestion, retrieval or generation; retrieval debugging; Failure modes, diagnostic logging per stage, debugging retrieval</td><td align="center">High</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging/notes/20.%20Failure%20Analysis%20and%20Retrieval%20Debugging.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">15.21</td><td><a href="04.%20Evaluation/15.%20Evaluation/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals/notes/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals.md"><b>Failure Analysis and Retrieval Debugging Numericals</b></a></td><td>Easy, medium and hard numerical problems on failure analysis, plus frequently asked interview and OA problems, each with a step-by-step solution</td><td align="center">Medium</td><td align="center"><a href="04.%20Evaluation/15.%20Evaluation/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals/notes/21.%20Failure%20Analysis%20and%20Retrieval%20Debugging%20Numericals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>

## Part 05 · Production

Running RAG for real users, frameworks, system design and interviews.

### 16 · Production RAG

Running RAG for real users: architecture, speed, cost, security and monitoring.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">16.01</td><td><b>Production RAG Architecture</b></td><td>API layer, ingestion workers, retriever service, LLM gateway, production hybrid search; Services, async retrieval, caching, batching, timeouts, latency budget</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.02</td><td><b>RAG Optimization</b></td><td>Systematically tuning chunk size, top-K, thresholds and prompts</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.03</td><td><b>RAG Latency and Performance</b></td><td>Where time goes in a RAG request, and how to cut it</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.04</td><td><b>Caching in RAG</b></td><td>Embedding, retrieval and semantic caches with Redis</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.05</td><td><b>Incremental Indexing</b></td><td>Re-embedding only what changed, deduplication at scale</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.06</td><td><b>Security and Access Control</b></td><td>RBAC/ABAC, tenant isolation, why prompts aren't a security boundary</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.07</td><td><b>Multi-Tenant RAG</b></td><td>Shared vs isolated indexes, namespace design, cost trade-offs</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.08</td><td><b>RAG Guardrails</b></td><td>Prompt injection detection, output validation, grounding checks</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.09</td><td><b>Observability and Monitoring</b></td><td>Tracing retrieval, tracking hallucination rate in production</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.10</td><td><b>Feedback Loops</b></td><td>Turning thumbs-down signals into hard negatives and better retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16.11</td><td><b>RAG Cost Optimization</b></td><td>Model routing, small-vs-large-model strategy, where the money goes</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 17 · Frameworks System Design and Interviews

Frameworks, a full from-scratch build, system design and interview preparation.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">17.01</td><td><b>RAG Frameworks</b></td><td>LangChain, LangGraph, LlamaIndex, Haystack, and when to skip all of them</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">17.02</td><td><b>Building RAG From Scratch End to End</b></td><td>The entire pipeline with zero frameworks, end to end, including hybrid search; Full pipeline: BM25 + vector index, RRF, reranker, context builder, LLM answer</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">17.03</td><td><b>Production RAG System Design</b></td><td>Designing for 100M chunks and thousands of concurrent users</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">17.04</td><td><b>RAG Interview Case Studies</b></td><td>Legal, healthcare, financial and codebase RAG worked examples</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">17.05</td><td><b>FAANG RAG Interview Questions</b></td><td>The questions interviewers ask, with model answers</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

## Part 06 · Projects

End-to-end builds that combine everything.

### 18 · Projects

Three end-to-end hybrid RAG builds.

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">18.01</td><td><b>Hybrid Search From Scratch</b></td><td>BM25 + dense + fusion + reranking + evaluation, no frameworks</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">18.02</td><td><b>Production Hybrid RAG</b></td><td>Hybrid retrieval service with a vector DB, caching and an API</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">18.03</td><td><b>Enterprise Style Hybrid RAG</b></td><td>Metadata, access control, monitoring and evaluation at enterprise scale</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

## The whole curriculum as one flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TD
    A(("RAG")) --> B("Ingestion")
    A --> C("Retrieval")
    A --> D("Generation")
    B -.-> B1["Parsing"]
    B -.-> B2["Cleaning"]
    B -.-> B3["Chunking"]
    B -.-> B4["Metadata"]
    C -.-> C1["Embeddings"]
    C -.-> C2["Vector<br/>database"]
    C -.-> C3["BM25"]
    C -.-> C4["Hybrid<br/>search"]
    C --> E("Reranking")
    E --> F("Context<br/>assembly")
    D -.-> D1["Prompt"]
    D -.-> D2["Context"]
    D -.-> D3["LLM"]
    D -.-> D4["Citations"]
    F --> G("Evaluation")
    F --> H("Production")
    G -.-> G1["RAGAS /<br/>MRR"]
    G -.-> G2["Recall@K"]
    G -.-> G3["NDCG"]
    G -.-> G4["Faithfulness"]
    H -.-> H1["Scaling"]
    H -.-> H2["Security"]
    H -.-> H3["Caching"]
    H -.-> H4["Monitoring"]
    F --> I("Advanced<br/>RAG")
    I --> J1("Corrective<br/>RAG")
    I --> J2("Self-RAG")
    I --> J3("Agentic<br/>RAG")
    I --> J4("Graph<br/>RAG")
    J3 --> K("RAPTOR")
    K --> L("Multimodal<br/>RAG")
```

## Hybrid retrieval pipeline

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart LR
    Q(["User<br/>query"]) --> SP["Sparse<br/>BM25"]
    Q --> DE["Dense<br/>embeddings + ANN"]
    SP --> FU{{"Fusion<br/>normalize, weight, RRF"}}
    DE --> FU
    FU --> RR["Reranker<br/>cross-encoder / LLM"]
    RR --> CX["Context<br/>construction"]
    CX --> LLM["LLM<br/>grounded answer"]
    style SP fill:#DBEAFE,stroke:#2563EB
    style DE fill:#DCFCE7,stroke:#16A34A
    style FU fill:#FEF3C7,stroke:#D97706
    style RR fill:#EDE9FE,stroke:#7C3AED
```

## Setup (one time)

```bash
# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Add your API credentials, then edit .env
cp .env.example .env

# Launch Jupyter
jupyter lab
```

<table width="100%">
<thead><tr><th width="8%">Sr No</th><th width="18%">Purpose</th><th width="22%">Default model</th><th width="30%">Why this one</th><th width="22%">Where it is used</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td>Embeddings (API)</td><td><code>text-embedding-3-small</code></td><td>1536 dimensions, cheap enough to embed everything</td><td>notebooks that call the embeddings API</td></tr>
<tr><td align="center">02</td><td>Generation</td><td><code>gpt-4o-mini</code></td><td>Fast and cheap; strong enough to expose RAG failure modes clearly</td><td>answer generation in the notebooks</td></tr>
<tr><td align="center">03</td><td>Embeddings (local)</td><td><code>all-MiniLM-L6-v2</code></td><td>384 dimensions, runs on a laptop CPU</td><td>local examples and figures in the notes</td></tr>
</tbody>
</table>

Cost note: the whole course costs well under a dollar in API calls.
