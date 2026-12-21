<div align="center">

# 06 · Dense Retrieval

<img src="https://img.shields.io/badge/Chapters-3-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-1-10B981?style=for-the-badge" alt="done"/>

**Meaning-based retrieval with embedding models: how queries and documents become vectors and are matched.**

</div>

<p align="center"><a href="../05.%20Sparse%20Retrieval/README.md">Previous group: 05 Sparse Retrieval</a> | <a href="../README.md">Home</a> | <a href="../07.%20Vector%20Search%20and%20Vector%20Databases/README.md">Next group: 07 Vector Search and Vector Databases</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 03"]
        direction LR
        n1["01 Dense Vector<br/>Retrieval"] --> n2["02 Embedding<br/>Models for<br/>Retrieval"] --> n3["03 Fine-Tuning<br/>Embedding Models<br/>for Retrieval"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><a href="01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md"><b>Dense Vector Retrieval</b></a></td><td>Embeddings, query and document vectors, embedding models, dense Top-K search; Bi-encoders, Dense Passage Retrieval, why dense alone misses exact matches</td><td align="center">High</td><td align="center"><a href="01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">02</td><td><b>Embedding Models for Retrieval</b></td><td>Choosing an embedding model: MTEB, dimensions, context length, multilingual models, query and passage prefixes</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03</td><td><b>Fine-Tuning Embedding Models for Retrieval</b></td><td>Training pairs, in-batch and hard negatives, contrastive loss, domain adaptation and evaluation before and after</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
