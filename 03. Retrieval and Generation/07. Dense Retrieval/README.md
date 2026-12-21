<div align="center">

# 07 · Dense Retrieval

<img src="https://img.shields.io/badge/Chapters-3-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-1-10B981?style=for-the-badge" alt="done"/>

**Using embeddings to retrieve: the bi-encoder retrieval setup, query vs passage encoding and where dense search fails.**

</div>

<p align="center"><a href="../06.%20Sparse%20Retrieval/README.md">Previous group: 06 Sparse Retrieval</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 03: Retrieval and Generation</a> | <a href="../08.%20Vector%20Search%20and%20Vector%20Databases/README.md">Next group: 08 Vector Search and Vector Databases</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 03"]
        direction LR
        n1["01 Dense Vector<br/>Retrieval"] --> n2["02 Asymmetric<br/>Retrieval<br/>Queries vs<br/>Passages"] --> n3["03 Dense<br/>Retrieval<br/>Failure Modes"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><a href="01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md"><b>Dense Vector Retrieval</b></a></td><td>Embeddings, query and document vectors, embedding models, dense Top-K search; Bi-encoders, Dense Passage Retrieval, why dense alone misses exact matches</td><td align="center">High</td><td align="center"><a href="01.%20Dense%20Vector%20Retrieval/notes/01.%20Dense%20Vector%20Retrieval.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
<tr><td align="center">02</td><td><b>Asymmetric Retrieval Queries vs Passages</b></td><td>Short questions vs long passages, query and passage prefixes, query expansion with embeddings, encoding at index time vs query time</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03</td><td><b>Dense Retrieval Failure Modes</b></td><td>Exact IDs, numbers, negation, rare names and out-of-domain text: where embeddings miss and how to detect it</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
