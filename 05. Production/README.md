<div align="center">

# Part 05 · Production

<img src="https://img.shields.io/badge/Groups-2-6366F1?style=for-the-badge" alt="groups"/> <img src="https://img.shields.io/badge/Chapters-16-0EA5E9?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-0-10B981?style=for-the-badge" alt="done"/>

**Running RAG for real users, frameworks, system design and interviews.**

</div>

<p align="center"><a href="../04.%20Evaluation/README.md">Previous part: 04 Evaluation</a> | <a href="../README.md">Home</a> | <a href="../06.%20Projects/README.md">Next part: 06 Projects</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["16 to 17"]
        direction LR
        g16["16 Production<br/>RAG"] --> g17["17 Frameworks<br/>System Design<br/>and Interviews"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
```

## Groups in this part

<table width="100%">
<thead><tr><th width="6%">Sr No</th><th width="16%">Group</th><th width="28%">What it covers</th><th width="14%">Start with</th><th width="10%">Chapter range</th><th width="6%">Chapters</th><th width="6%">Notes done</th><th width="7%">Status</th><th width="5%">Open</th></tr></thead>
<tbody>
<tr><td align="center">16</td><td><b>Production RAG</b></td><td>Running RAG for real users: architecture, speed, cost, security and monitoring</td><td>16.01 Production RAG Architecture</td><td align="center">16.01 to 16.11</td><td align="center">11</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="16.%20Production%20RAG/README.md">Open</a></td></tr>
<tr><td align="center">17</td><td><b>Frameworks System Design and Interviews</b></td><td>Frameworks, a full from-scratch build, system design and interview preparation</td><td>17.01 RAG Frameworks</td><td align="center">17.01 to 17.05</td><td align="center">5</td><td align="center">0</td><td align="center">Not started</td><td align="center"><a href="17.%20Frameworks%20System%20Design%20and%20Interviews/README.md">Open</a></td></tr>
</tbody>
</table>

## Chapters

**Done** = notes + notebook · **Notebook** = notebook ready, notes coming · **Planned** = folder ready

### 16 · Production RAG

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
