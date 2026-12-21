<div align="center">

# 05 · Embeddings

<img src="https://img.shields.io/badge/Chapters-12-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-4-10B981?style=for-the-badge" alt="done"/>

**Everything about embeddings in one place, from the first idea of turning text into numbers to training, evaluating and running embedding models.**

</div>

<p align="center"><a href="../04.%20Chunking%20and%20Metadata/README.md">Previous group: 04 Chunking and Metadata</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 02: Ingestion Pipeline</a> | <a href="../../03.%20Retrieval%20and%20Generation/06.%20Sparse%20Retrieval/README.md">Next group: 06 Sparse Retrieval</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 04"]
        direction LR
        n1["01 From Bag of<br/>Words to<br/>Embeddings"] --> n2["02 Embeddings<br/>Fundamentals"] --> n3["03 Embedding<br/>Mathematics"] --> n4["04 Similarity<br/>Metrics for<br/>Dense Search"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["05 to 08"]
        direction LR
        n5["05 Sentence and<br/>Document<br/>Embeddings"] --> n6["06 Embedding<br/>Models for<br/>Retrieval"] --> n7["07 Embedding<br/>Dimensions<br/>Normalization<br/>and Matryoshka"] --> n8["08 Multilingual<br/>and Domain-<br/>Specific<br/>Embeddings"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["09 to 12"]
        direction LR
        n9["09 Multimodal<br/>Embeddings"] --> n10["10 Fine-Tuning<br/>Embedding Models"] --> n11["11 Evaluating<br/>Embedding Models"] --> n12["12 Embedding<br/>Pipelines in<br/>Production"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    R0 --> R1
    R1 --> R2
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><a href="01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md"><b>From Bag of Words to Embeddings</b></a></td><td>One-hot and bag-of-words vectors, word2vec intuition, contextual embeddings, why meaning needs dense vectors</td><td align="center">Medium</td><td align="center"><a href="01.%20From%20Bag%20of%20Words%20to%20Embeddings/notes/01.%20From%20Bag%20of%20Words%20to%20Embeddings.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">02</td><td><a href="02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md"><b>Embeddings Fundamentals</b></a></td><td>Dense vectors, model selection, domain-specific and multilingual embeddings</td><td align="center">High</td><td align="center"><a href="02.%20Embeddings%20Fundamentals/notes/02.%20Embeddings%20Fundamentals.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">03</td><td><a href="03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md"><b>Embedding Mathematics</b></a></td><td>Vector spaces, distance metrics, the curse of dimensionality</td><td align="center">Medium</td><td align="center"><a href="03.%20Embedding%20Mathematics/notes/03.%20Embedding%20Mathematics.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">04</td><td><a href="04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md"><b>Similarity Metrics for Dense Search</b></a></td><td>Cosine similarity, dot product, Euclidean distance, normalization effects</td><td align="center">Medium</td><td align="center"><a href="04.%20Similarity%20Metrics%20for%20Dense%20Search/notes/04.%20Similarity%20Metrics%20for%20Dense%20Search.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">05</td><td><b>Sentence and Document Embeddings</b></td><td>From token vectors to one vector per text: mean pooling, CLS pooling, sentence-transformers, long-document strategies</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06</td><td><b>Embedding Models for Retrieval</b></td><td>Choosing an embedding model: MTEB, dimensions, context length, query and passage prefixes, open vs hosted models</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07</td><td><b>Embedding Dimensions Normalization and Matryoshka</b></td><td>Vector length and dimension trade-offs, L2 normalization, Matryoshka embeddings and cutting dimensions safely</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08</td><td><b>Multilingual and Domain-Specific Embeddings</b></td><td>Cross-lingual retrieval, domain vocabulary (legal, medical, code), when a general model is not enough</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09</td><td><b>Multimodal Embeddings</b></td><td>One space for text and images: CLIP, image and table embeddings, audio and video, cross-modal search</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10</td><td><b>Fine-Tuning Embedding Models</b></td><td>Training pairs, in-batch and hard negatives, contrastive loss, domain adaptation and evaluation before and after</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11</td><td><b>Evaluating Embedding Models</b></td><td>MTEB and its limits, building your own retrieval benchmark, comparing models on Recall, NDCG and cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12</td><td><b>Embedding Pipelines in Production</b></td><td>Batching and throughput, caching, model versioning, re-embedding the corpus when the model changes, cost per million tokens</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
