<div align="center">

# 08 · Vector Search and Vector Databases

<img src="https://img.shields.io/badge/Chapters-21-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-1-10B981?style=for-the-badge" alt="done"/>

**From exact nearest-neighbour search to ANN indexes, quantization and the main vector databases.**

</div>

<p align="center"><a href="../07.%20Dense%20Retrieval/README.md">Previous group: 07 Dense Retrieval</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 03: Retrieval and Generation</a> | <a href="../09.%20Hybrid%20Search/README.md">Next group: 09 Hybrid Search</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 04"]
        direction LR
        n1["01 Vector Search<br/>Fundamentals"] --> n2["02 Approximate<br/>Nearest Neighbor<br/>Search"] --> n3["03 HNSW<br/>Fundamentals"] --> n4["04 IVF-Flat and<br/>PQ Indexes"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["05 to 08"]
        direction LR
        n5["05 Scalar and<br/>Binary<br/>Quantization"] --> n6["06 Advanced ANN<br/>Indexes"] --> n7["07 ANN Index<br/>Tuning and<br/>Benchmarking"] --> n8["08 Filtered<br/>Vector Search"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["09 to 12"]
        direction LR
        n9["09 Vector<br/>Databases"] --> n10["10 FAISS"] --> n11["11 Chroma and<br/>LanceDB"] --> n12["12 pgvector and<br/>Postgres"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R3["13 to 16"]
        direction LR
        n13["13 Qdrant"] --> n14["14 Weaviate"] --> n15["15 Milvus and<br/>Zilliz"] --> n16["16 Pinecone"]
    end
    style R3 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R4["17 to 20"]
        direction LR
        n17["17 Elasticsearch<br/>and OpenSearch<br/>Vector Search"] --> n18["18 Redis MongoDB<br/>Atlas and Other<br/>Vector Stores"] --> n19["19 Multi-Vector<br/>and Hybrid<br/>Indexes"] --> n20["20 Scaling<br/>Vector Databases"]
    end
    style R4 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R5["21 to 21"]
        direction LR
        n21["21 Choosing a<br/>Vector Database"]
    end
    style R5 fill:#F8FAFC,stroke:#CBD5E1
    R0 --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> R5
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><b>Vector Search Fundamentals</b></td><td>Exact k-nearest-neighbour search, cosine, dot product and L2, brute-force cost, why approximate search is needed</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">02</td><td><a href="02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md"><b>Approximate Nearest Neighbor Search</b></a></td><td>Exact vs approximate nearest neighbor, recall vs latency, vector databases; HNSW, IVF, product quantization, the recall-vs-latency trade-off</td><td align="center">High</td><td align="center"><a href="02.%20Approximate%20Nearest%20Neighbor%20Search/notes/02.%20Approximate%20Nearest%20Neighbor%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">03</td><td><b>HNSW Fundamentals</b></td><td>HNSW graph layers, M, efConstruction, efSearch, recall and speed trade-offs</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04</td><td><b>IVF-Flat and PQ Indexes</b></td><td>IVF clustering, nlist and nprobe, flat search, product quantization, memory vs accuracy</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05</td><td><b>Scalar and Binary Quantization</b></td><td>int8 and binary vectors, memory savings, rescoring with full vectors, product vs scalar quantization</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06</td><td><b>Advanced ANN Indexes</b></td><td>DiskANN and Vamana graphs, ScaNN, LSH, Annoy trees, GPU indexes (CAGRA), when each one fits</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07</td><td><b>ANN Index Tuning and Benchmarking</b></td><td>Recall vs latency vs memory, efSearch, M, nprobe, ann-benchmarks style evaluation, build time</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08</td><td><b>Filtered Vector Search</b></td><td>Pre-filtering vs post-filtering, payload indexes, filtered HNSW, why strict filters break ANN recall</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09</td><td><b>Vector Databases</b></td><td>What a vector database adds to an index: collections, CRUD, persistence, metadata, APIs and a map of the main products</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10</td><td><b>FAISS</b></td><td>Flat, IVF, HNSW and PQ indexes in FAISS, index factory strings, GPU search, saving and loading indexes</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11</td><td><b>Chroma and LanceDB</b></td><td>Embedded local vector stores, collections and metadata filters, persistence, when a local store is enough</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12</td><td><b>pgvector and Postgres</b></td><td>Vectors inside Postgres, HNSW and IVFFlat in pgvector, SQL filters and joins, hybrid search with full-text search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13</td><td><b>Qdrant</b></td><td>Collections, payload filters, named and sparse vectors, quantization, hybrid queries and distributed mode</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">14</td><td><b>Weaviate</b></td><td>Schema and classes, vectorizer modules, hybrid BM25 + vector search, multi-tenancy</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">15</td><td><b>Milvus and Zilliz</b></td><td>Collections and partitions, index types (HNSW, IVF, DiskANN, GPU), segments, large-scale deployment</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16</td><td><b>Pinecone</b></td><td>Managed serverless indexes, namespaces, metadata filtering, sparse-dense vectors, cost model</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">17</td><td><b>Elasticsearch and OpenSearch Vector Search</b></td><td>dense_vector and knn fields, HNSW in Lucene, combining BM25 and kNN in one engine</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">18</td><td><b>Redis MongoDB Atlas and Other Vector Stores</b></td><td>Vector search added to existing databases: Redis, MongoDB Atlas, Azure AI Search, Vertex AI Vector Search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">19</td><td><b>Multi-Vector and Hybrid Indexes</b></td><td>Several vectors per document, named vectors, sparse plus dense in one index, late-interaction storage</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">20</td><td><b>Scaling Vector Databases</b></td><td>Sharding, replication, upserts and deletes, re-indexing, consistency, backups and cost at scale</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">21</td><td><b>Choosing a Vector Database</b></td><td>Library vs database vs managed service, scale, filters, hybrid support, latency, cost and a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
