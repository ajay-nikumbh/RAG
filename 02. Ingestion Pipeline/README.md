<div align="center">

# Part 02 · Ingestion Pipeline

<img src="https://img.shields.io/badge/Groups-3-6366F1?style=for-the-badge" alt="groups"/> <img src="https://img.shields.io/badge/Chapters-43-0EA5E9?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-4-10B981?style=for-the-badge" alt="done"/>

**Getting documents ready for search: loading and parsing, chunking and metadata, and turning text into embeddings.**

</div>

<p align="center"><a href="../01.%20Basics%20for%20RAG/README.md">Previous part: 01 Basics for RAG</a> | <a href="../README.md">Home</a> | <a href="../03.%20Retrieval%20and%20Generation/README.md">Next part: 03 Retrieval and Generation</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["03 to 05"]
        direction LR
        g3["03 Data<br/>Ingestion"] --> g4["04 Chunking and<br/>Metadata"] --> g5["05 Embeddings"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
```

## Groups in this part

<table width="100%">
<thead><tr><th width="6%">Sr No</th><th width="16%">Group</th><th width="28%">What it covers</th><th width="14%">Start with</th><th width="10%">Chapter range</th><th width="6%">Chapters</th><th width="6%">Notes done</th><th width="7%">Status</th><th width="5%">Open</th></tr></thead>
<tbody>
<tr><td align="center">03</td><td><b>Data Ingestion</b></td><td>Turning PDFs, scans, office files and structured data into clean, versioned, retrievable documents</td><td>03.01 Ingestion Overview</td><td align="center">03.01 to 03.15</td><td align="center">15</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="03.%20Data%20Ingestion/README.md">Open</a></td></tr>
<tr><td align="center">04</td><td><b>Chunking and Metadata</b></td><td>How documents are split and labelled before indexing</td><td>04.01 Document Chunking Fundamentals</td><td align="center">04.01 to 04.16</td><td align="center">16</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="04.%20Chunking%20and%20Metadata/README.md">Open</a></td></tr>
<tr><td align="center">05</td><td><b>Embeddings</b></td><td>Everything about embeddings in one place, from the first idea of turning text into numbers to training, evaluating and running embedding models</td><td>05.01 From Bag of Words to Embeddings</td><td align="center">05.01 to 05.12</td><td align="center">12</td><td align="center">4</td><td align="center">In progress</td><td align="center"><a href="05.%20Embeddings/README.md">Open</a></td></tr>
</tbody>
</table>

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

### 03 · Data Ingestion

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">03.01</td><td><b>Ingestion Overview</b></td><td>Why ingestion caps everything downstream, real PDF/OCR/DOCX parsing on real documents, metadata, dedup, versioning, incremental ingestion</td><td align="center">High</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/01.%20Ingestion%20Overview/notebooks/01.%20Ingestion%20Overview.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.02</td><td><b>Why Ingestion and Canonical Documents</b></td><td>The quality ceiling, ingestion ≠ chunking, canonical schema, `raw_text` vs `clean_text`, connectors</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/02.%20Why%20Ingestion%20and%20Canonical%20Documents/notebooks/02.%20Why%20Ingestion%20and%20Canonical%20Documents.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.03</td><td><b>PDF Parsing</b></td><td>PDF is not a text format, page provenance, reading order, heading detection by font weight, what `get_text()` silently misses</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/03.%20PDF%20Parsing/notebooks/03.%20PDF%20Parsing.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.04</td><td><b>OCR and Scanned Documents</b></td><td>Rendering to image, real Tesseract confidence scores, three-tier routing, character confusions, cost modelling</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/04.%20OCR%20and%20Scanned%20Documents/notebooks/04.%20OCR%20and%20Scanned%20Documents.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.05</td><td><b>DOCX HTML and Markdown</b></td><td>Native structure extraction, heading context, boilerplate removal</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/05.%20DOCX%20HTML%20and%20Markdown/notebooks/05.%20DOCX%20HTML%20and%20Markdown.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.06</td><td><b>Structured Data CSV JSON DB API</b></td><td>What is one retrievable unit, row serialization, nested JSON, when not to embed, live APIs</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/06.%20Structured%20Data%20CSV%20JSON%20DB%20API/notebooks/06.%20Structured%20Data%20CSV%20JSON%20DB%20API.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.07</td><td><b>Metadata and Provenance</b></td><td>Six metadata categories, filtering precision, deterministic vs LLM extraction, citation chains</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/07.%20Metadata%20and%20Provenance/notebooks/07.%20Metadata%20and%20Provenance.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.08</td><td><b>Cleaning and Normalization</b></td><td>Whitespace, line wrap, hyphenation, Unicode, header/footer detection on real pages, the over-cleaning trap</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/08.%20Cleaning%20and%20Normalization/notebooks/08.%20Cleaning%20and%20Normalization.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.09</td><td><b>Deduplication and Versioning</b></td><td>SHA-256, Jaccard similarity, MinHash/LSH at scale, effective vs publication date, amendments</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/09.%20Deduplication%20and%20Versioning/notebooks/09.%20Deduplication%20and%20Versioning.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.10</td><td><b>Incremental Ingestion</b></td><td>Change detection, deletion handling, stable IDs, idempotency, atomic replacement</td><td align="center">Medium</td><td align="center">-</td><td align="center"><a href="03.%20Data%20Ingestion/10.%20Incremental%20Ingestion/notebooks/10.%20Incremental%20Ingestion.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">03.11</td><td><b>Tables Images and Special Formats</b></td><td>Table serialization, figures, PowerPoint, Excel, email, code, legal documents</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.12</td><td><b>Security and Access Control in Ingestion</b></td><td>Permissions travel with the document, ACL inheritance, PII handling</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.13</td><td><b>Production Ingestion Architecture</b></td><td>Three-layer storage, batch vs event-driven, backpressure, retries, dead-letter queues, cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.14</td><td><b>Validation and Observability</b></td><td>Pre-chunking validation, anomaly detection, metrics, golden document sets, parser benchmarking</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03.15</td><td><b>End-to-End Ingestion Pipeline</b></td><td>Anti-patterns, the debugging ladder, interview preparation</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 04 · Chunking and Metadata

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

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">05.01</td><td><a href="05.%20Embeddings/01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md"><b>From Bag of Words to Embeddings</b></a></td><td>One-hot and bag-of-words vectors, word2vec intuition, contextual embeddings, why meaning needs dense vectors</td><td align="center">Medium</td><td align="center"><a href="05.%20Embeddings/01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.02</td><td><a href="05.%20Embeddings/02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md"><b>Embeddings Fundamentals</b></a></td><td>Dense vectors, model selection, domain-specific and multilingual embeddings</td><td align="center">High</td><td align="center"><a href="05.%20Embeddings/02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.03</td><td><a href="05.%20Embeddings/03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md"><b>Embedding Mathematics</b></a></td><td>Vector spaces, distance metrics, the curse of dimensionality</td><td align="center">Medium</td><td align="center"><a href="05.%20Embeddings/03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05.04</td><td><a href="05.%20Embeddings/04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md"><b>Similarity Metrics for Dense Search</b></a></td><td>Cosine similarity, dot product, Euclidean distance, normalization effects</td><td align="center">Medium</td><td align="center"><a href="05.%20Embeddings/04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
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
