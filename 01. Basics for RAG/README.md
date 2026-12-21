<div align="center">

# Part 01 · Basics for RAG

<img src="https://img.shields.io/badge/Groups-2-6366F1?style=for-the-badge" alt="groups"/> <img src="https://img.shields.io/badge/Chapters-6-0EA5E9?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-5-10B981?style=for-the-badge" alt="done"/>

**The foundations: the NLP that retrieval needs and what RAG is.**

</div>

<p align="center"><a href="../README.md">Home</a> | <a href="../02.%20Ingestion%20Pipeline/README.md">Next part: 02 Ingestion Pipeline</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 02"]
        direction LR
        g1["01 NLP Basics<br/>for RAG"] --> g2["02 RAG<br/>Introduction"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
```

## Groups in this part

<table width="100%">
<thead><tr><th width="6%">Sr No</th><th width="16%">Group</th><th width="28%">What it covers</th><th width="14%">Start with</th><th width="10%">Chapter range</th><th width="6%">Chapters</th><th width="6%">Notes done</th><th width="7%">Status</th><th width="5%">Open</th></tr></thead>
<tbody>
<tr><td align="center">01</td><td><b>NLP Basics for RAG</b></td><td>Only the NLP needed for retrieval: text cleaning, tokens and LLM basics</td><td>01.01 Text Preprocessing for Retrieval</td><td align="center">01.01 to 01.03</td><td align="center">3</td><td align="center">3</td><td align="center">Complete</td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/README.md">Open</a></td></tr>
<tr><td align="center">02</td><td><b>RAG Introduction</b></td><td>What RAG is, why it exists, and the two retrieval families it builds on</td><td>02.01 RAG Fundamentals</td><td align="center">02.01 to 02.03</td><td align="center">3</td><td align="center">2</td><td align="center">In progress</td><td align="center"><a href="02.%20RAG%20Introduction/README.md">Open</a></td></tr>
</tbody>
</table>

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

### 01 · NLP Basics for RAG

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">01.01</td><td><a href="01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notes/01.%20Text%20Preprocessing%20for%20Retrieval.md"><b>Text Preprocessing for Retrieval</b></a></td><td>Normalization, stop words, stemming vs lemmatization, n-grams, why the same preprocessing must run on documents and queries</td><td align="center">Medium</td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notes/01.%20Text%20Preprocessing%20for%20Retrieval.md">Read</a></td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/01.%20Text%20Preprocessing%20for%20Retrieval/notebooks/01.%20Text%20Preprocessing%20for%20Retrieval.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">01.02</td><td><a href="01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notes/02.%20Tokens%20and%20Tokenization.md"><b>Tokens and Tokenization</b></a></td><td>BPE/WordPiece/SentencePiece, token-budget math, how tokenization silently breaks retrieval on non-English text</td><td align="center">Medium</td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notes/02.%20Tokens%20and%20Tokenization.md">Read</a></td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/02.%20Tokens%20and%20Tokenization/notebooks/02.%20Tokens%20and%20Tokenization.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">01.03</td><td><a href="01.%20NLP%20Basics%20for%20RAG/03.%20LLM%20Basics%20for%20RAG/notes/03.%20LLM%20Basics%20for%20RAG.md"><b>LLM Basics for RAG</b></a></td><td>What an LLM does, context window, token cost, temperature, why LLMs hallucinate and why retrieval helps</td><td align="center">Medium</td><td align="center"><a href="01.%20NLP%20Basics%20for%20RAG/03.%20LLM%20Basics%20for%20RAG/notes/03.%20LLM%20Basics%20for%20RAG.md">Read</a></td><td align="center">-</td><td align="center">Done</td></tr>
</tbody>
</table>

### 02 · RAG Introduction

<table width="100%">
<thead><tr><th width="6%">Sr&nbsp;No</th><th width="22%">Chapter</th><th width="46%">Key Concepts</th><th width="8%">Interview Priority</th><th width="6%">Notes</th><th width="6%">Notebook</th><th width="6%">Status</th></tr></thead>
<tbody>
<tr><td align="center">02.01</td><td><b>RAG Fundamentals</b></td><td>What RAG is and isn't, the two pipelines, cosine similarity from scratch, a naive RAG system built with no framework, the retrieval-vs-generation debugging split</td><td align="center">High</td><td align="center">-</td><td align="center"><a href="02.%20RAG%20Introduction/01.%20RAG%20Fundamentals/notebooks/01.%20RAG%20Fundamentals.ipynb">Open</a></td><td align="center">Notebook</td></tr>
<tr><td align="center">02.02</td><td><a href="02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notes/02.%20What%20is%20Hybrid%20Search%20RAG.md"><b>What is Hybrid Search RAG</b></a></td><td>RAG recap, retrieval pipeline, sparse vs dense limits, hybrid architecture, when to use hybrid</td><td align="center">Medium</td><td align="center"><a href="02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notes/02.%20What%20is%20Hybrid%20Search%20RAG.md">Read</a></td><td align="center"><a href="02.%20RAG%20Introduction/02.%20What%20is%20Hybrid%20Search%20RAG/notebooks/02.%20What%20is%20Hybrid%20Search%20RAG.ipynb">Open</a></td><td align="center">Done</td></tr>
<tr><td align="center">02.03</td><td><a href="02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notes/03.%20Lexical%20vs%20Semantic%20Retrieval.md"><b>Lexical vs Semantic Retrieval</b></a></td><td>Exact keyword match, semantic similarity, vocabulary mismatch, synonyms, acronyms, IDs, numbers, negation</td><td align="center">Medium</td><td align="center"><a href="02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notes/03.%20Lexical%20vs%20Semantic%20Retrieval.md">Read</a></td><td align="center"><a href="02.%20RAG%20Introduction/03.%20Lexical%20vs%20Semantic%20Retrieval/notebooks/03.%20Lexical%20vs%20Semantic%20Retrieval.ipynb">Open</a></td><td align="center">Done</td></tr>
</tbody>
</table>
