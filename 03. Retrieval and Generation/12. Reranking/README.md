<div align="center">

# 12 · Reranking

<img src="https://img.shields.io/badge/Chapters-13-6366F1?style=for-the-badge" alt="chapters"/> <img src="https://img.shields.io/badge/Notes%20done-0-10B981?style=for-the-badge" alt="done"/>

**A second, more precise pass over the retrieved candidates.**

</div>

<p align="center"><a href="../11.%20Advanced%20Retrieval%20Strategies/README.md">Previous group: 11 Advanced Retrieval Strategies</a> | <a href="../../README.md">Home</a> | <a href="../README.md">Part 03: Retrieval and Generation</a> | <a href="../13.%20Context%20and%20Generation/README.md">Next group: 13 Context and Generation</a></p>

## Learning flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#EEF2FF','primaryBorderColor':'#6366F1','primaryTextColor':'#1E1B4B','lineColor':'#6366F1'}}}%%
flowchart TB
    subgraph R0["01 to 04"]
        direction LR
        n1["01 Why Hybrid<br/>Search Still<br/>Needs Reranking"] --> n2["02 Bi-Encoder vs<br/>Cross-Encoder"] --> n3["03 Cross-Encoder<br/>Reranking"] --> n4["04 Late<br/>Interaction<br/>Reranking<br/>ColBERT"]
    end
    style R0 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R1["05 to 08"]
        direction LR
        n5["05 LLM-Based<br/>Reranking<br/>Pointwise and<br/>Pairwise"] --> n6["06 LLM Listwise<br/>Reranking"] --> n7["07 Learning to<br/>Rank"] --> n8["08 Diversity<br/>Reranking MMR"]
    end
    style R1 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R2["09 to 12"]
        direction LR
        n9["09 Metadata and<br/>Business-Rule<br/>Reranking"] --> n10["10 Reranker<br/>Score<br/>Calibration and<br/>Thresholds"] --> n11["11 Multi-Stage<br/>Reranking<br/>Pipelines"] --> n12["12 Fine-Tuning<br/>Rerankers"]
    end
    style R2 fill:#F8FAFC,stroke:#CBD5E1
    subgraph R3["13 to 13"]
        direction LR
        n13["13 Choosing and<br/>Evaluating<br/>Rerankers"]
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
<tr><td align="center">01</td><td><b>Why Hybrid Search Still Needs Reranking</b></td><td>Hybrid gives candidates, reranker gives precision, Top-50 to Top-5; Cross-encoders vs bi-encoders, LLM reranking, why similar isn't relevant</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">02</td><td><b>Bi-Encoder vs Cross-Encoder</b></td><td>Bi-encoder vs cross-encoder, joint query-document scoring, speed vs accuracy</td><td align="center">High</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">03</td><td><b>Cross-Encoder Reranking</b></td><td>BGE, Cohere and Jina rerankers, candidate size, latency budget</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">04</td><td><b>Late Interaction Reranking ColBERT</b></td><td>Token-level MaxSim scoring, why late interaction sits between bi- and cross-encoders, storage cost and PLAID-style pruning</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">05</td><td><b>LLM-Based Reranking Pointwise and Pairwise</b></td><td>Yes/no relevance probabilities, graded scores, pairwise preference prompts, position bias and cost</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">06</td><td><b>LLM Listwise Reranking</b></td><td>RankGPT-style permutation prompts, sliding windows, setwise and tournament reranking, parsing failures</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">07</td><td><b>Learning to Rank</b></td><td>Feature-based rerankers, pointwise, pairwise and listwise losses, RankNet, LambdaMART and NDCG-aware training</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">08</td><td><b>Diversity Reranking MMR</b></td><td>Maximal Marginal Relevance, near-duplicate removal, coverage of sub-topics and the relevance-diversity trade-off</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">09</td><td><b>Metadata and Business-Rule Reranking</b></td><td>Recency decay, authority and source boosts, permission filters after scoring and how to combine boosts with model scores</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">10</td><td><b>Reranker Score Calibration and Thresholds</b></td><td>Logits vs probabilities, sigmoid and temperature scaling, cut-off thresholds, dynamic K and abstaining when nothing is relevant</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">11</td><td><b>Multi-Stage Reranking Pipelines</b></td><td>Cascades from cheap to expensive rerankers, candidate depth, latency budgets, batching and caching</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">12</td><td><b>Fine-Tuning Rerankers</b></td><td>Training data from logs and LLM labels, hard-negative mining, cross-entropy and margin losses, distillation from large to small rerankers</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
<tr><td align="center">13</td><td><b>Choosing and Evaluating Rerankers</b></td><td>Open and hosted reranker families, evaluation with NDCG and MRR, latency and cost per query, a decision checklist</td><td align="center">Medium</td><td align="center">-</td><td align="center">-</td><td align="center">Planned</td></tr>
</tbody>
</table>
