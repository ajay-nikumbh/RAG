<div align="center">

# 04 · Chunking and Metadata

<img src="https://img.shields.io/badge/Chapters-16-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-0-10B981?style=for-the-badge" alt="done"/>

**How documents are split and labelled before indexing.**

</div>

<p align="center"><a href="../03.%20Data%20Ingestion/README.md">Previous group: 03 Data Ingestion</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 02: Ingestion Pipeline</a> | <a href="../05.%20Embeddings/README.md">Next group: 05 Embeddings</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 04"]
        direction LR
        n1["01 Document<br/>Chunking<br/>Fundamentals"] --> n2["02 Fixed-Size<br/>and Sliding-<br/>Window Chunking"] --> n3["03 Recursive<br/>Character<br/>Chunking"] --> n4["04 Sentence and<br/>Paragraph<br/>Chunking"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["05 to 08"]
        direction LR
        n5["05 Structure-<br/>Aware Chunking"] --> n6["06 Semantic<br/>Chunking"] --> n7["07 Token-Aware<br/>Chunking and<br/>Size Tuning"] --> n8["08 Tables Code<br/>and List<br/>Chunking"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["09 to 12"]
        direction LR
        n9["09 Hierarchical<br/>and Parent-Child<br/>Chunking"] --> n10["10 Proposition<br/>and LLM-Based<br/>Chunking"] --> n11["11 Late Chunking<br/>and Chunk<br/>Enrichment"] --> n12["12 Chunking for<br/>Hybrid Search"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R3["13 to 16"]
        direction LR
        n13["13 Evaluating<br/>and Choosing a<br/>Chunking<br/>Strategy"] --> n14["14 Metadata<br/>Design and<br/>Extraction"] --> n15["15 Metadata<br/>Indexing and<br/>Filtering"] --> n16["16 Field-Aware<br/>Search"]
    end
    style R3 fill:#F8FAFC,stroke:#CBD5E1
    R0 --> R1
    R1 --> R2
    R2 --> R3
```

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><b>Document Chunking Fundamentals</b></td><td>Why documents are split, chunk size and overlap, tokens vs characters, how chunking decides what retrieval can find</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">02</td><td><b>Fixed-Size and Sliding-Window Chunking</b></td><td>Character and token windows, overlap and stride, boundary cuts, storage cost of overlap</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03</td><td><b>Recursive Character Chunking</b></td><td>Separator hierarchy (paragraph, line, sentence, word), size limits, why it is the common default</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04</td><td><b>Sentence and Paragraph Chunking</b></td><td>Sentence splitters, grouping sentences up to a size limit, paragraph-level chunks, abbreviations and edge cases</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05</td><td><b>Structure-Aware Chunking</b></td><td>Splitting by Markdown and HTML headings, sections, legal articles and clauses, keeping the heading path with each chunk</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06</td><td><b>Semantic Chunking</b></td><td>Embedding-similarity breakpoints between sentences, percentile and gradient thresholds, cost and stability</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07</td><td><b>Token-Aware Chunking and Size Tuning</b></td><td>Embedding-model token limits, tokenizer-based splitting, choosing size and overlap from retrieval metrics</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08</td><td><b>Tables Code and List Chunking</b></td><td>Keeping table rows with headers, code by function or class, lists and FAQs as units, special content types</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09</td><td><b>Hierarchical and Parent-Child Chunking</b></td><td>Small chunks for search and large parents for context, multi-level chunk trees, small-to-big retrieval</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10</td><td><b>Proposition and LLM-Based Chunking</b></td><td>Atomic propositions, agentic chunking with an LLM, quality vs cost, validating LLM-made chunks</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11</td><td><b>Late Chunking and Chunk Enrichment</b></td><td>Embedding the whole document before splitting, adding titles, heading paths and summaries to each chunk</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12</td><td><b>Chunking for Hybrid Search</b></td><td>Fixed, recursive, semantic, paragraph, sliding-window, parent-child chunking</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13</td><td><b>Evaluating and Choosing a Chunking Strategy</b></td><td>Recall and answer quality per strategy, chunk-size sweeps, cost and index size, a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">14</td><td><b>Metadata Design and Extraction</b></td><td>Which fields to store (source, section, date, version, access), extracting them by rules and LLMs, schema design</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">15</td><td><b>Metadata Indexing and Filtering</b></td><td>Metadata schema, pre-filtering vs post-filtering, structured + unstructured search; Pre- vs post-filtering, self-query retrieval, access-control filters, field-aware search</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">16</td><td><b>Field-Aware Search</b></td><td>Title, summary and body fields, field weights, BM25F-style boosting</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
