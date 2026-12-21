<div align="center">

# Part 03 · Retrieval and Generation

<img src="https://img.shields.io/badge/Groups-9-6366F1?style=for-the-badge" alt="groups"/> <img src="https://img.shields.io/badge/Chapters-77-0EA5E9?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-18-10B981?style=for-the-badge" alt="done"/>

**Finding the right chunks and turning them into a grounded answer: sparse, dense, vector and hybrid search, query handling, reranking, generation and advanced RAG.**

</div>

<p align="center"><a href="../02.%20Ingestion%20Pipeline/README.md">Previous part: 02 Ingestion Pipeline</a> | <a href="../README.md">Home</a> | <a href="../04.%20Evaluation/README.md">Next part: 04 Evaluation</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["06 to 09"]
        direction LR
        g6["06 Sparse<br/>Retrieval"] --> g7["07 Dense<br/>Retrieval"] --> g8["08 Vector Search<br/>and Vector<br/>Databases"] --> g9["09 Hybrid Search"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["10 to 13"]
        direction LR
        g10["10 Query<br/>Understanding<br/>and<br/>Transformation"] --> g11["11 Advanced<br/>Retrieval<br/>Strategies"] --> g12["12 Reranking"] --> g13["13 Context and<br/>Generation"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["14 to 14"]
        direction LR
        g14["14 Advanced RAG<br/>Architectures"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    R0 --> R1
    R1 --> R2
```

## Groups in this part

<table width="100%">
<thead><tr><th width="6%">Sr No</th><th width="16%">Group</th><th width="28%">What it covers</th><th width="14%">Start with</th><th width="10%">Chapter range</th><th width="6%">Chapters</th><th width="6%">Notes done</th><th width="7%">Status</th><th width="5%">Open</th></tr></thead>
<tbody>
<tr><td align="center">06</td><td><b>Sparse Retrieval</b></td><td>Keyword search from the inverted index to BM25 and learned sparse models</td><td>06.01 Inverted Index Fundamentals</td><td align="center">06.01 to 06.06</td><td align="center">6</td><td align="center">4</td><td align="center">In progress</td><td align="center"><a href="06.%20Sparse%20Retrieval/README.md">Open</a></td></tr>
<tr><td align="center">07</td><td><b>Dense Retrieval</b></td><td>Using embeddings to retrieve: the bi-encoder retrieval setup, query vs passage encoding and where dense search fails</td><td>07.01 Dense Vector Retrieval</td><td align="center">07.01 to 07.03</td><td align="center">3</td><td align="center">1</td><td align="center">In progress</td><td align="center"><a href="07.%20Dense%20Retrieval/README.md">Open</a></td></tr>
<tr><td align="center">08</td><td><b>Vector Search and Vector Databases</b></td><td>From exact nearest-neighbour search to ANN indexes, quantization and the main vector databases</td><td>08.01 Vector Search Fundamentals</td><td align="center">08.01 to 08.21</td><td align="center">21</td><td align="center">1</td><td align="center">In progress</td><td align="center"><a href="08.%20Vector%20Search%20and%20Vector%20Databases/README.md">Open</a></td></tr>
<tr><td align="center">09</td><td><b>Hybrid Search</b></td><td>Combining sparse and dense retrieval: normalization, fusion, RRF and tuning</td><td>09.01 Why Combine BM25 and Dense Retrieval</td><td align="center">09.01 to 09.08</td><td align="center">8</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="09.%20Hybrid%20Search/README.md">Open</a></td></tr>
<tr><td align="center">10</td><td><b>Query Understanding and Transformation</b></td><td>Cleaning, expanding and rewriting the query before retrieval</td><td>10.01 Query Preprocessing</td><td align="center">10.01 to 10.06</td><td align="center">6</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="10.%20Query%20Understanding%20and%20Transformation/README.md">Open</a></td></tr>
<tr><td align="center">11</td><td><b>Advanced Retrieval Strategies</b></td><td>Retrieving the right unit of context, not just the most similar chunk</td><td>11.01 Retrieval Strategies MMR and Ensembles</td><td align="center">11.01 to 11.03</td><td align="center">3</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="11.%20Advanced%20Retrieval%20Strategies/README.md">Open</a></td></tr>
<tr><td align="center">12</td><td><b>Reranking</b></td><td>A second, more precise pass over the retrieved candidates</td><td>12.01 Why Hybrid Search Still Needs Reranking</td><td align="center">12.01 to 12.13</td><td align="center">13</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="12.%20Reranking/README.md">Open</a></td></tr>
<tr><td align="center">13</td><td><b>Context and Generation</b></td><td>From retrieved chunks to a grounded, cited answer</td><td>13.01 Context Construction</td><td align="center">13.01 to 13.05</td><td align="center">5</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="13.%20Context%20and%20Generation/README.md">Open</a></td></tr>
<tr><td align="center">14</td><td><b>Advanced RAG Architectures</b></td><td>Corrective, self-reflective, agentic, graph, multimodal and structured-data RAG</td><td>14.01 Advanced RAG Architectures</td><td align="center">14.01 to 14.12</td><td align="center">12</td><td align="center">12</td><td align="center">Complete</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/README.md">Open</a></td></tr>
</tbody>
</table>

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

### 06 · Sparse Retrieval

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">06.01</td><td><a href="06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notes/01.%20Inverted%20Index%20Fundamentals.md"><b>Inverted Index Fundamentals</b></a></td><td>Forward vs inverted index, posting lists, TF, DF, Boolean AND/OR, phrase search, tokenization, stemming; Lexical vs semantic, inverted indexes, TF-IDF, BM25 from first principles, learned sparse retrieval</td><td align="center">High</td><td align="center"><a href="06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notes/01.%20Inverted%20Index%20Fundamentals.md">Read</a></td><td align="center"><a href="06.%20Sparse%20Retrieval/01.%20Inverted%20Index%20Fundamentals/notebooks/01.%20Inverted%20Index%20Fundamentals.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.02</td><td><a href="06.%20Sparse%20Retrieval/02.%20TF-IDF/notes/02.%20TF-IDF.md"><b>TF-IDF</b></a></td><td>TF variants, DF, IDF, TF-IDF formula, sparse matrix, cosine ranking, OOV and synonym limits</td><td align="center">Medium</td><td align="center"><a href="06.%20Sparse%20Retrieval/02.%20TF-IDF/notes/02.%20TF-IDF.md">Read</a></td><td align="center"><a href="06.%20Sparse%20Retrieval/02.%20TF-IDF/notebooks/02.%20TF-IDF.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.03</td><td><a href="06.%20Sparse%20Retrieval/03.%20BM25/notes/03.%20BM25.md"><b>BM25</b></a></td><td>BM25 formula, BM25 IDF, TF saturation (k1), length normalization (b), BM25 vs TF-IDF</td><td align="center">High</td><td align="center"><a href="06.%20Sparse%20Retrieval/03.%20BM25/notes/03.%20BM25.md">Read</a></td><td align="center"><a href="06.%20Sparse%20Retrieval/03.%20BM25/notebooks/03.%20BM25.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.04</td><td><a href="06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notes/04.%20BM25%20Implementation%20in%20Practice.md"><b>BM25 Implementation in Practice</b></a></td><td>rank_bm25, simplified BM25 from scratch, tokenization pipeline, BM25 index to Top-K</td><td align="center">Medium</td><td align="center"><a href="06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notes/04.%20BM25%20Implementation%20in%20Practice.md">Read</a></td><td align="center"><a href="06.%20Sparse%20Retrieval/04.%20BM25%20Implementation%20in%20Practice/notebooks/04.%20BM25%20Implementation%20in%20Practice.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">06.05</td><td><b>Sparse Neural Retrieval</b></td><td>Learned sparse representations, vocabulary-space neural retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06.06</td><td><b>SPLADE</b></td><td>SPLADE term expansion, BM25 + dense vs SPLADE + dense</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 07 · Dense Retrieval

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">07.01</td><td><a href="07.%20Dense%20Retrieval/01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md"><b>Dense Vector Retrieval</b></a></td><td>Embeddings, query and document vectors, embedding models, dense Top-K search; Bi-encoders, Dense Passage Retrieval, why dense alone misses exact matches</td><td align="center">High</td><td align="center"><a href="07.%20Dense%20Retrieval/01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">07.02</td><td><b>Asymmetric Retrieval Queries vs Passages</b></td><td>Short questions vs long passages, query and passage prefixes, query expansion with embeddings, encoding at index time vs query time</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07.03</td><td><b>Dense Retrieval Failure Modes</b></td><td>Exact IDs, numbers, negation, rare names and out-of-domain text: where embeddings miss and how to detect it</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 08 · Vector Search and Vector Databases

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">08.01</td><td><b>Vector Search Fundamentals</b></td><td>Exact k-nearest-neighbour search, cosine, dot product and L2, brute-force cost, why approximate search is needed</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08.02</td><td><a href="08.%20Vector%20Search%20and%20Vector%20Databases/02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md"><b>Approximate Nearest Neighbor Search</b></a></td><td>Exact vs approximate nearest neighbor, recall vs latency, vector databases; HNSW, IVF, product quantization, the recall-vs-latency trade-off</td><td align="center">High</td><td align="center"><a href="08.%20Vector%20Search%20and%20Vector%20Databases/02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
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

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">11.01</td><td><b>Retrieval Strategies MMR and Ensembles</b></td><td>MMR, parent-document retrieval, contextual retrieval, ensemble retrievers, Top-K and candidate pools</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11.02</td><td><b>Parent Document Retrieval</b></td><td>Small chunks for retrieval, parent documents for context</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11.03</td><td><b>Contextual Retrieval</b></td><td>Adding document context to chunks before embedding and BM25</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>

### 12 · Reranking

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

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">14.01</td><td><a href="14.%20Advanced%20RAG%20Architectures/01.%20Advanced%20RAG%20Architectures/notes/01.%20Advanced%20RAG%20Architectures.md"><b>Advanced RAG Architectures</b></a></td><td>Naive vs advanced vs modular RAG, where each variant earns its complexity</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/01.%20Advanced%20RAG%20Architectures/notes/01.%20Advanced%20RAG%20Architectures.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.02</td><td><a href="14.%20Advanced%20RAG%20Architectures/02.%20Corrective%20RAG%20CRAG/notes/02.%20Corrective%20RAG%20CRAG.md"><b>Corrective RAG CRAG</b></a></td><td>Relevance grading and web-search fallback when retrieval confidence is low</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/02.%20Corrective%20RAG%20CRAG/notes/02.%20Corrective%20RAG%20CRAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.03</td><td><a href="14.%20Advanced%20RAG%20Architectures/03.%20Self-RAG/notes/03.%20Self-RAG.md"><b>Self-RAG</b></a></td><td>Reflection tokens: the model checking its own retrieval and output</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/03.%20Self-RAG/notes/03.%20Self-RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.04</td><td><a href="14.%20Advanced%20RAG%20Architectures/04.%20Adaptive%20RAG/notes/04.%20Adaptive%20RAG.md"><b>Adaptive RAG</b></a></td><td>Routing simple vs complex queries to different retrieval strategies</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/04.%20Adaptive%20RAG/notes/04.%20Adaptive%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.05</td><td><a href="14.%20Advanced%20RAG%20Architectures/05.%20Agentic%20RAG/notes/05.%20Agentic%20RAG.md"><b>Agentic RAG</b></a></td><td>Tool-calling retrievers, multi-hop reasoning, retry loops with LangGraph</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/05.%20Agentic%20RAG/notes/05.%20Agentic%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.06</td><td><a href="14.%20Advanced%20RAG%20Architectures/06.%20Multi-Hop%20RAG/notes/06.%20Multi-Hop%20RAG.md"><b>Multi-Hop RAG</b></a></td><td>Query decomposition and evidence chaining across documents</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/06.%20Multi-Hop%20RAG/notes/06.%20Multi-Hop%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.07</td><td><a href="14.%20Advanced%20RAG%20Architectures/07.%20RAPTOR/notes/07.%20RAPTOR.md"><b>RAPTOR</b></a></td><td>Recursive summarization trees for hierarchical retrieval</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/07.%20RAPTOR/notes/07.%20RAPTOR.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.08</td><td><a href="14.%20Advanced%20RAG%20Architectures/08.%20Graph%20RAG/notes/08.%20Graph%20RAG.md"><b>Graph RAG</b></a></td><td>Knowledge graphs, community detection, local vs global search</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/08.%20Graph%20RAG/notes/08.%20Graph%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.09</td><td><a href="14.%20Advanced%20RAG%20Architectures/09.%20Knowledge%20Graph%20and%20RAG/notes/09.%20Knowledge%20Graph%20and%20RAG.md"><b>Knowledge Graph and RAG</b></a></td><td>Entity linking, Cypher/SPARQL, hybrid vector + graph retrieval</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/09.%20Knowledge%20Graph%20and%20RAG/notes/09.%20Knowledge%20Graph%20and%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.10</td><td><a href="14.%20Advanced%20RAG%20Architectures/10.%20Multimodal%20RAG/notes/10.%20Multimodal%20RAG.md"><b>Multimodal RAG</b></a></td><td>Text + images, CLIP-style embeddings, vision-language retrieval</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/10.%20Multimodal%20RAG/notes/10.%20Multimodal%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.11</td><td><a href="14.%20Advanced%20RAG%20Architectures/11.%20Table%20RAG/notes/11.%20Table%20RAG.md"><b>Table RAG</b></a></td><td>Why serialization alone fails on numeric tables, and what to do instead</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/11.%20Table%20RAG/notes/11.%20Table%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">14.12</td><td><a href="14.%20Advanced%20RAG%20Architectures/12.%20Text-to-SQL%20and%20RAG/notes/12.%20Text-to-SQL%20and%20RAG.md"><b>Text-to-SQL and RAG</b></a></td><td>Schema retrieval, SQL generation, grounding results back to natural language</td><td align="center">Medium</td><td align="center"><a href="14.%20Advanced%20RAG%20Architectures/12.%20Text-to-SQL%20and%20RAG/notes/12.%20Text-to-SQL%20and%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>
